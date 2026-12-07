# A call that knows who's really there

How I built video and audio calls between practitioners and patients that run right in the browser. Only the right people can join, and the system only counts the time when both people are on the call.

![Call timeline: the practitioner is on the call for 21 minutes, the patient joins at 3:20, drops at 9:00 and rejoins at 9:40. Only the 17 minutes when both are connected are counted.](images/call-timeline.png)

*The practitioner waits over three minutes, and the patient's Wi-Fi drops once. Only the time when both are on the call counts.*

## Overview

The client runs a healthcare platform in the UK. Practitioners and clinics use it to see their patients. I built the backend for its video and audio calls. They run in the browser, with nothing to install, through Whereby, a video call service.

I also built the meter: the part that works out how long each call really lasted.

> **The highlight:** the easy way to measure a call is to time how long the room is open. But that also counts the minutes when the practitioner is waiting alone, and the minutes when someone's internet drops. So I made the meter count only the time when both people are on the call. I owned the backend from start to finish.

Billing and payments use this time, but they live in their own module. I'll cover them in my next posts.

## Requirements

### What it had to do

A practitioner can start a call right away, or add one to a booked appointment. For booked appointments, a background job emails both people their links in the hour before the start.

Patients don't need an account. They get a link with a one-time token, a long secret code that works only for them.

Every room is locked, so the practitioner decides who comes in. A practice can turn on live transcription, which writes down what is said, and it only starts once a second person joins. And the system counts only the time when two people are on the call.

### How well it had to work

**Private and secure.** This came first.

- Every join link holds a random code that nobody can guess. The patient and the practitioner get different codes, and room names are random too.
- If you open a link that isn't yours, you get "not found" (404). So nobody can try links to find real ones.
- A link stops working if the appointment is cancelled or missed. Once the call is over, it says the call has ended (`410 Gone`).
- Every message from Whereby must carry a valid signature (**HMAC-SHA256**) and be less than five minutes old, so nobody can fake one or send an old one again.

**Reliable.** Whereby tells our server about every join, leave and call end by sending a **webhook**, a short message to our server. We save each message first, reply quickly, and do the real work in the background. If the work fails, we try again every 10 seconds, up to seven times.

Whereby may send the same message more than once. So every step is **idempotent**: doing it twice gives the same result as doing it once.

**Easy to change.** All the Whereby code sits behind an **adapter**, so moving to another call provider means writing one new class. Each part has one job: the adapter talks to Whereby, the processor handles messages, and the meter measures time.

## How a call works

**Starting a call.** The practitioner's portal calls `POST /sessions`. It checks that the practice is allowed to start a call, creates a locked Whereby room, and saves the call with two random tokens, one for each person. Then it sends the practitioner's link back straight away.

The patient's email is sent by a **background task**, so a slow email server never makes the practitioner wait.

![Initiate meeting: POST /sessions books a locked Whereby room, saves the session, emails the patient our own join link and returns the host link.](images/initiate-meeting.png)

*Starting a call: one request books the room, saves the call and hands the email to a background task.*

**Joining a call.** Patients never see a Whereby link. Their link points to our own server first, at `GET /join/{token}`.

Our server finds the call, checks that the link belongs to this person and is still valid, and creates the room if it doesn't exist yet. Only then does it send them on to Whereby. Because every link passes through us first, we can switch a link off even after it has been shared.

![Visitor to granted visitor: GET /join/{token} finds the session, checks owner and expiry, creates the room lazily, returns the room URL, and the host admits the visitor.](images/visitor-to-granted-visitor.png)

*Joining a call: every link goes through our server first, so it can be checked, switched off or refused.*

**Ending a call.** A call can end in two ways: Whereby tells us it ended, or the practitioner clicks End. Whichever happens first, both run the same end-of-call step.

## How I built it

The backend uses Python and FastAPI, with PostgreSQL as the database and APScheduler for background jobs. Four decisions shaped it.

### 1. Abstraction and the Adapter pattern

Before writing any Whereby code, I wrote down what our app needs from *any* call provider. It came to four things: create a room, delete a room, check that a webhook really came from the provider, and turn a webhook into our own event format.

I wrote this as a Python `Protocol`, a list of methods a class must have. Any class with these four methods can be our call provider. This is an **abstraction**: it describes *what* a provider does, not *how* Whereby does it.

```python
class BrowserCallProvider(Protocol):
    async def create_room(self, enable_transcription: bool = False) -> RoomHandle: ...
    async def delete_room(self, meeting_id: Optional[str]) -> None: ...
    def verify_webhook_signature(self, payload: bytes, signature_header: str) -> bool: ...
    def parse_webhook_event(self, event: dict) -> NormalizedCallEvent: ...
```

All the Whereby details, like its web address, login headers and signature format, live in one class: the adapter. This is the **Adapter pattern**, which makes Whereby fit the interface our app expects. The rest of the app only sees these four methods. Keeping the details hidden in one place like this is called **encapsulation**.

The rest of the app depends on these four methods, not on Whereby itself. This is called **dependency inversion**. It means another provider, or a fake one for tests, can be swapped in without changing anything else.

The adapter also turns Whereby's data into our own names as it comes in, so Whereby's naming never spreads through our code. And its requests give up after 10 seconds, so a slow Whereby can't hold up our app.

### 2. Webhook signature verification

Anyone can send a message to a public web address, so we must check that each webhook really came from Whereby.

Whereby signs each one. It adds a timestamp, plus a signature made from the timestamp, the message and a secret that only we and Whereby know. We reject the message if the timestamp is more than 5 minutes off. This stops **replay attacks**, where someone sends an old, real message again.

Then we make the signature ourselves and compare it with Whereby's. We compare them in **constant time**: the check takes the same time whether the first character is wrong or the last, so timing gives an attacker no clues. If anything is missing or broken, the message is rejected.

### 3. The inbox pattern: save first, process later

For this I used the **inbox pattern**. When a webhook arrives, our endpoint saves it and does as little as possible before it replies:

- It checks the signature.
- It saves the message in the database.
- It replies to Whereby and hands the real work to a background task.

If saving fails, it replies with an error, so Whereby sends the message again. If we have already saved a message with the same ID, it replies "duplicate" and stops.

![Webhook management: signature and timestamp check, store event, schedule processing, return 200; background tasks route events through EVENT_HANDLERS, with a retry job every 10 seconds.](images/webhook-management.png)

*Webhook management: check, save, reply, then do the work in the background, and retry anything that fails.*

Receiving a message and processing it are kept apart. Receiving only has to be fast and safe. Processing only has to be correct.

To process a message, the code looks up its type in a table and runs the matching function, instead of using a long if/else chain. Adding a new message type means adding one function and one line to the table.

```python
EVENT_HANDLERS = {
    CallEventType.participant_joined:     _handle_participant_event,
    CallEventType.participant_left:       _handle_participant_event,
    CallEventType.session_started:        _handle_session_started,
    CallEventType.session_ended:          _handle_session_ended,   # → runs the meter
    CallEventType.transcription_finished: _handle_transcription_finished,
    ...
}
```

If a function fails, all its database changes are undone (**rolled back**), and we record the error and the number of tries. A retry job picks up unfinished messages every 10 seconds, oldest first. After 7 failed tries it stops and reports the error to Sentry, our error tracking tool.

The retry job only runs while there is work to do. It removes itself when nothing is left, so it isn't checking the database all day for no reason.

### 4. The meter: a sweep-line over call events

When a call ends, we load its join and leave events in time order. The meter then goes through them once, from first to last. This is called a **sweep-line**: like sliding a line across the call's timeline from start to end.

As it goes, it keeps a **set** of the people who are connected. A set is a list that can't hold the same item twice.

- When two people are connected, counting starts.
- When one of them leaves, counting stops and those seconds are added to the total.
- If counting is still on when the call ends, it stops at the end time.

Because it's a set, a repeated "joined" message can't count someone twice, and a "left" message for someone who never joined changes nothing. "Knocking" events are ignored, so time spent waiting outside the locked room never counts.

```text
10:00:00  Practitioner joins       → 1 connected, not counting
10:03:20  Patient joins            → 2 connected, counting starts
10:09:00  Patient's Wi-Fi drops    → 1 connected, 5m 40s counted
10:09:40  Patient rejoins          → 2 connected, counting starts
10:21:00  Practitioner ends call   → 11m 20s counted

Room open: 21 minutes      Counted: 17 minutes
```

## Idempotent: safe to run twice

Whereby can send the same message twice, late, or in the wrong order. So every step is built so that a repeat changes nothing, and each message counts exactly once:

| What could happen twice | What stops it |
|---|---|
| Whereby sends the same webhook twice | We check the message ID, and the database won't store the same ID twice. The second copy is skipped. |
| Processing fails halfway | All its changes are undone. The message was saved first, so the retry job tries it again. |
| "Call started" or "call ended" arrives twice | Start and end times are only written once, and calls that are already closed are ignored. |
| Whereby and the End button both end the call | Both run the same end-of-call step, and it skips a call that is already closed. |
| The link email job runs again | It only picks calls whose links haven't been sent yet. |

## Small details that matter in production

- **One copy of each job at a time.** A background job can't start again while its last run is still going, so two runs never handle the same rows.
- **"Too many requests" is passed on.** If Whereby says we're sending too many requests (`429`), our API says the same, so the portal knows to try again later instead of showing a confusing error.
- **Whereby being down doesn't block us.** Deleting a Whereby room is best effort. If Whereby is down, cancelling an appointment still works, because our side has already switched the link off.
- **Everyone sees their own time.** The link email shows the patient and the practitioner the appointment time in their own time zone.
- **Rooms set up for healthcare.** Locked rooms with random names are what Whereby recommends for healthcare, and each room has a small limit on how many people can join.
- **Rooms always close.** Every room is created with an end time, so no room stays open forever, even if something else fails.

## What I learned

1. **Send people through your own link.** Patients never get the raw Whereby link. They get ours, and it passes through our server first. That one extra step lets us switch a link off, check it belongs to the right person, and show a friendly "this call has ended" page.
2. **Don't rely on code alone to stop duplicates.** A check in code catches most repeats, but if two copies of the same message arrive at almost the same moment, both can get past it. The database refuses to store the same message twice, so even then it only counts once.
3. **Decide what you need before picking the tool.** I wrote down what our app needs from any call provider before writing a line of Whereby code. All the Whereby code ended up in one file, so switching providers later means changing that one file.

---

**Built with:** Python, FastAPI, Pydantic, SQLModel, PostgreSQL, Alembic, APScheduler, Whereby, Sentry.
