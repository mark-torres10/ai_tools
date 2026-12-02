# Schedule daily jobs on a shared queue and restore production publishing

## Summary

Adds three scheduled jobs: the daily invitations job, the profile upkeep step, and the idle demo reset. A scheduler sends each job to the existing background-jobs queue, where the existing worker runs it. The rules replace a cron job that called an HTTP route with a shared secret. The production API role also gains permission to send to the production queue, so production can publish its jobs again.

```diff
 Profile upkeep, invitations, and idle demo reset
-  Cron job -> HTTP route with shared secret
+  Scheduler rule -> background-jobs queue -> jobs worker
```

## Purpose

Production could not publish jobs. Its role had no permission to send to the production background-jobs queue, so each send failed while the reply still succeeded, and no alarm fired. The production queue received no jobs after a cutoff date, so the safety, memory, and summary jobs did not run in production. The daily invitations job was built but not deployed, so no user got the daily check-in card or the reminder to return to unfinished work.

The scheduled work runs on the queue, worker, and alarms that already exist. No new queue, worker, or image is added. The change does not alter what any job decides.

## User journeys

Each journey starts with why it matters and what the person sees, then shows the route with the component that does each step. Steps and notes marked **New**, and green boxes, are added by this PR. Everything else already exists. Times are UTC.

### Shared path for every scheduled job

**Why it matters.** Several things happen when the person is not in the app: cards are prepared, old cards are cleared, memory is tidied, and demo accounts are reset. Before this PR these ran in different ways, and one never ran at all. Now they all take one route that the team can watch in one place, so a job that stops working is noticed the same day.

**What the app does.** Nothing visible on its own. Each job runs once a day at a fixed time, writes one line saying what it did, and raises an alert if it fails or does not run.

```mermaid
flowchart LR
  EB["Scheduler rule<br/>(daily schedule)"] -->|"job message:<br/>job name + dry_run=false"| Q["Job queue"]
  Q --> L["Jobs worker"]
  L --> J{"Which job?"}
  J -->|"generate_invitations<br/>08:00"| I["Invitations job"]
  J -->|"profile_upkeep<br/>08:00"| S["Profile upkeep"]
  J -->|"idle_demo_reset<br/>09:00"| W["Idle demo reset"]
  I & S & W --> CW["Logs<br/>one closing line per run"]
  Q -. "fails 3 times" .-> DLQ["Dead-letter queue"]
  classDef new fill:#e6f4ea,stroke:#1e8e3e;
  class EB,J,I,S,W new;
```

### 1. A regular user gets a daily check-in nudge (new in production)

**Why it matters.** A daily check-in is the lightest way for someone to say how they are doing, and regular check-ins give the product a better picture of the person over time. People who use the app often still forget unless something prompts them. A daily card on Home is that prompt. Until now the job that makes these cards was built but never scheduled, so no one in production received them.

**What the app does.** Anyone who used the app in the last 30 days and has not checked in today finds a check-in card on Home each morning. Saving a check-in clears it. Tapping "Not now" means no card for 3 days, so the nudge never turns into nagging. If the person ignores it, the next morning's run replaces it with a fresh one, as long as they still qualify.

```mermaid
sequenceDiagram
  autonumber
  actor P as Person
  participant App as App
  participant API as API
  participant EB as Scheduler<br/>rule 08:00
  participant Q as Job queue
  participant L as Jobs worker
  participant CFG as Feature flags
  participant DB as Database
  P->>App: Uses the app (any day in the last 30 days)
  App->>API: POST /v1/messages
  API->>DB: Saves the activity
  Note over EB,L: New: the schedule replaces a job that was never deployed
  EB->>Q: generate_invitations job
  Q->>L: Delivers the job
  L->>CFG: Is the invitations flag on?
  CFG-->>L: Yes
  L->>DB: Expires stale cards, creates today's check-in card
  P->>App: Opens Home
  App->>API: GET /v1/cards
  API->>DB: Reads open cards
  API-->>App: Check-in card
  alt Saves a check-in
    App->>API: Card is done
  else Taps "Not now"
    App->>API: No new card for 3 days
  else Ignores it
    Note over L,DB: Tomorrow's 08:00 run closes it and makes a new one
  end
```

### 2. Someone who left unfinished work is invited back (new in production)

**Why it matters.** Guided tasks are pieces of work a person starts in the app, and their value comes from finishing them. People often stop partway and then forget where they were. A reminder brings them back to work they already chose to start.

**What the app does.** If a person leaves a task untouched for 3 days, Home shows "Pick up where you left off", and tapping it returns them to that task. Tapping "Not now" means the app waits 7 days before asking about that item again. An unanswered card goes away after 14 days, so Home does not fill up with old reminders. Items in a paused session are never suggested.

```mermaid
sequenceDiagram
  autonumber
  actor P as Person
  participant App as App
  participant API as API
  participant EB as Scheduler<br/>rule 08:00
  participant L as Jobs worker
  participant DB as Database
  P->>App: Starts a guided task, then stops
  App->>API: Progress saved
  API->>DB: Item marked unfinished
  Note over P,DB: 3 days pass with no activity on it
  EB->>L: generate_invitations job
  L->>DB: Finds the idle item, creates "Pick up where you left off"
  P->>App: Opens Home
  App->>API: GET /v1/cards
  API-->>App: Return-to-task card
  alt Taps it
    App->>P: Back in the task
  else Taps "Not now"
    Note over L,DB: Not asked about this item again for 7 days
  else Ignores it
    Note over L,DB: A later 08:00 run expires it after 14 days
  end
```

### 3 and 4. Cards the app creates in the moment, and the job that cleans them up

**Why it matters.** Some cards are offered during a session. When someone finishes a task, it is a natural time to ask how they feel. If the task suggested a small practice, asking a few days later whether they tried it helps the advice turn into action. After a hard session, a check-in the next morning shows the product noticed, without intruding. These cards only help while they are timely. A question about last month's practice, still sitting on Home, makes the app feel neglected.

**What the app does.** The app already creates these cards. The practice question appears 3 days after the item, and "Not yet" pauses practice questions for a week. The next-morning check-in never appears before 6:00 in the person's own time zone, and it stays available even if the session was paused. What this PR adds is the daily cleanup: any of these cards left unanswered for 14 days is closed, so Home only shows questions that still make sense.

```mermaid
sequenceDiagram
  autonumber
  actor P as Person
  participant App as App
  participant API as API
  participant DB as Database
  participant EB as Scheduler<br/>rule 08:00
  participant L as Jobs worker
  rect rgb(240,240,240)
  Note over P,DB: Journey 3: finishing a task
  P->>App: Finishes a guided task
  App->>API: Item complete
  API->>DB: Creates a check-in offer now
  API->>DB: If the item named a practice, creates "Did you get to it?" due in 3 days
  end
  rect rgb(240,240,240)
  Note over P,DB: Journey 4: after a hard session
  P->>App: Has a heavy session
  API->>DB: Creates a next-morning check-in, shown from 6:00 in the person's time zone
  end
  Note over EB,L: New: daily cleanup of unanswered cards
  EB->>L: generate_invitations job
  L->>DB: Expires cards unanswered for 14 days
```

### 5. The product's picture of the person stays current (moved from a cron job)

**Why it matters.** The product feels personal because it remembers what matters to each person. That memory has to be looked after. Useful facts need to be kept, a weekly summary written, and facts that newer activity contradicts retired. Otherwise the product repeats outdated things, which erodes trust. This upkeep already existed. This PR moves it onto the shared, monitored route and removes a private HTTP route that was protected only by a shared secret.

**What the app does.** The person does nothing and sees no screen. Each morning the job finds everyone with new memories or summaries that week and queues one tidy-up job per person. The next session then starts from a more accurate picture: the weekly summary is fresh, and contradicted facts are no longer used.

```mermaid
sequenceDiagram
  autonumber
  participant EB as Scheduler<br/>rule 08:00
  participant Q as Job queue
  participant L as Jobs worker
  participant DB as Database
  participant M as Model
  Note over EB,L: Before: a cron job called a private HTTP route with a shared secret
  Note over EB,L: New: the rule sends the job straight to the queue
  EB->>Q: profile_upkeep job
  Q->>L: Delivers the job
  L->>DB: Finds people with new memories or summaries this week
  loop One message per eligible person
    L->>Q: weekly summary or upkeep job, grouped by person
  end
  Q->>L: Delivers each person's job
  L->>M: Writes the weekly summary, checks for contradicted facts
  L->>DB: Saves the summary, retires outdated facts
  Note over L,DB: The person's next session starts from a more accurate picture
```

### 6. A slower review runs after every message (fixed in production)

**Why it matters.** The product talks with people about personal things. Each reply already gets a fast check. A second, slower review runs after the reply, so the person is never kept waiting. This is the check that catches risk the fast one can miss and brings in support and a person on the team. In production this review, along with memory and summaries, had silently stopped, because the API lacked permission to queue the work. This PR fixes that and adds an alarm, so it cannot fail silently again.

**What the app does.** After every message, the person gets their reply at once and sees nothing else in normal cases. In the background, the review records how serious the session was. If something needs attention, the session is paused, support is offered, and a person on the team is told. If the review itself fails, it is retried, and the team is alerted if it still fails. If the API cannot queue the review at all, the team is alerted straight away.

```mermaid
sequenceDiagram
  autonumber
  actor P as Person
  participant API as API<br/>(production role)
  participant Q as Job queue
  participant L as Jobs worker
  participant M as Model
  participant DB as Database
  participant CW as Alarm
  participant N as Team notification
  P->>API: Sends a message
  API-->>P: Reply (the person sees no delay)
  Note over API,Q: Before: production lacked permission, so every send failed silently
  Note over API,Q: New: the role policy allows the send
  API->>Q: review, memory, and summary jobs
  alt Send fails
    API->>CW: Logs an enqueue failure
    CW->>N: New: enqueue failure alarm
  end
  Q->>L: Delivers the review job
  L->>M: Slower, deeper review
  L->>DB: Records the outcome and an audit row
  alt Something needs attention
    L->>DB: Pauses the session and starts support and team follow-up
  end
  alt Check fails
    Q->>L: Retried, then moved to the dead-letter queue
    CW->>N: Dead-letter queue alarm
  end
```

### 7. A teammate running a demo starts clean (moved from a cron job)

**Why it matters.** The team shows the product to partners using shared demo accounts. A demo goes badly if the account still holds a stranger's sessions or profile photo from last week. It also matters for privacy: whatever someone typed in a demo should not stay around for the next person. This reset already existed, but it ran as a side effect of the upkeep job's HTTP call. It now runs as its own job, with its own alerts.

**What the app does.** Each morning at 09:00, any demo account that nobody has used for 7 days is reset. Every session is signed out, and its conversations and profile photo are deleted. The next teammate who signs in starts from an empty account.

```mermaid
sequenceDiagram
  autonumber
  participant EB as Scheduler<br/>rule 09:00
  participant L as Jobs worker
  participant CFG as Feature flags
  participant ID as Identity provider
  participant DB as Database
  participant OBJ as Object storage<br/>profile photos
  actor T as Next teammate
  Note over EB,L: Before: ran inside the cron job's HTTP call
  Note over EB,L: New: its own daily job, with its own alarms
  EB->>L: idle_demo_reset job
  L->>CFG: Reads the demo account flag
  L->>ID: Lists demo accounts
  loop Each demo account unused for 7 days
    L->>ID: Signs out every session
    L->>DB: Deletes its conversations and data
    L->>OBJ: Deletes its profile photo
  end
  T->>ID: Signs in to the demo account
  Note over T,DB: Starts from an empty account
```

### 8. The team knows when a job did not run (new alarms)

**Why it matters.** Every journey above happens out of sight, so when one breaks, users simply stop getting something and nobody complains. The production failure behind the missing jobs went unnoticed for weeks for exactly this reason. Alerts are how the team finds out about a silent failure the same day.

**What the app does.** Nothing changes for users. The team gets one notification that names the job and links the runbook when any of these happens:

- a daily job did not run
- a scheduled message could not be delivered
- a job reported failed items
- messages piled up in the dead-letter queue
- the API could not queue its background work

```mermaid
flowchart LR
  subgraph Signals["Monitoring watches"]
    A["Closing line missing<br/>for 26 hours"]
    B["Scheduler could not<br/>deliver to the queue"]
    C["A job reports failed items"]
    D["Messages in the<br/>dead-letter queue"]
    E["API could not<br/>send a job"]
  end
  A --> M["Missed-run alarm<br/>(one per job)"]
  B --> F["Failed-delivery alarm<br/>(one per job)"]
  C --> X["Failed-items alarms<br/>(invitations, demo reset)"]
  D --> Y["Dead-letter queue alarm"]
  E --> Z["Enqueue failure alarm"]
  M & F & X & Y & Z --> N["Notification<br/>names the job"]
  N --> R["Jobs runbook"]
  classDef new fill:#e6f4ea,stroke:#1e8e3e;
  class A,B,C,E,M,F,X,Z new;
```

## Architecture

Components:

- `Scheduler rules` send one job message per schedule to the background-jobs queue.
- `API` sends the per-turn memory, review, and summary jobs to the same queue.
- `Background-jobs queue` already exists. Scheduled jobs use a message group named after their job type.
- `Jobs worker` already exists. It reads one job envelope, checks its payload, and runs the job for its job type.
- `Database` stores the cards, the upkeep runs, and the memory data that the jobs write.

Business rules stay in each job's own module. The handler checks only the envelope and the payload type.

The invitations job was never deployed, so the before flow shows only profile upkeep.

```mermaid
flowchart LR
  subgraph before [Before]
    CJ[Cron job] -->|HTTP POST with shared secret| R[API upkeep route]
    R -->|per-user runs| Q1[(background-jobs queue)]
    Q1 --> L1[Jobs worker]
  end
```

```mermaid
flowchart LR
  subgraph after [After]
    EB1[Scheduler rule for profile upkeep] --> Q2[(background-jobs queue)]
    EB2[Scheduler rule for invitations] --> Q2
    EB3[Scheduler rule for idle demo reset] --> Q2
    API[API per-turn jobs] --> Q2
    Q2 --> L2[Jobs worker]
    L2 -->|per-user runs| Q2
    L2 --> DB[(Database)]
  end
```

## Interfaces

### Queue message

Each scheduled job arrives as the same job envelope the API already sends. The scheduler builds the envelope from the event id and the event time. The idempotency key is built from the job type and the event id.

```json
{
  "id": "<event id>",
  "job_type": "generate_invitations",
  "created_at": "2026-11-16T08:00:00Z",
  "idempotency_key": "generate_invitations:<event id>",
  "payload": {"dry_run": false}
}
```

### Job types

| Job type | Payload | What it does |
| --- | --- | --- |
| `generate_invitations` | `dry_run` (boolean, default `false`) | Expires stale cards and creates the two kinds the daily job owns. A dry run writes nothing and logs counts. |
| `profile_upkeep` | `dry_run` (boolean, default `false`) | Enqueues one upkeep run for each eligible user. A dry run counts eligible users and enqueues nothing. |
| `idle_demo_reset` | `dry_run` (boolean, default `false`) | Resets idle demo accounts. A dry run resets nothing and logs counts. |

Each payload accepts only `dry_run`, a boolean. Other keys are rejected.

Each job logs one closing line with its counts and a `failed` count. Metric filters read these lines, so their format matters.

Jobs that belong to a user share a message group named after the user, so they run in order. Scheduled jobs have no user, so each one uses a message group named after its job type.

### Permissions

The production API role gets permission to send to the production jobs queue. The grant is in the role policy and in the permissions boundary, and both must allow it.

The worker role gets permission to send to its own queue, read the feature flags the invitations job reads, and the identity and profile-photo access the idle demo reset needs.

A new alarm fires when the API cannot enqueue a job. Its runbook is the enqueue-failure runbook. The scheduled jobs are documented in the jobs runbook.

### Deviations from the proposal

- Rule names follow the existing jobs-queue prefix.
- There is no separate dead-letter queue for the scheduler. The existing dead-letter queue is ordered, and the scheduler cannot use an ordered queue for that.
- The new alarms notify the jobs alarm topic, not the model-usage topic.
- The idle demo reset has a failed-items alarm.
- The worker needed send permission on its own queue, which the proposal did not list.

## Rollout

Staging has all three rules enabled, with profile upkeep and the invitations job on 08:00 UTC and the idle demo reset on 09:00 UTC. Dry runs and real runs are verified. One real invitations run created the check-in and return-to-task cards for the QA user.

Staging testing found four problems, and this PR fixes each one. Scheduler deliveries to the ordered queue failed until content-based deduplication was turned on. The feature-flag poll ran twice per job, so it now respects the poll interval. The worker needed the extra permissions listed above. Queue state moved to remote state storage, with a workspace guard.

Still to confirm in staging: the next 08:00 UTC run. It checks that profile upkeep publishes per user, and that the cron job and the rule can run side by side.

Production has the send permission and the enqueue alarms applied. The queue is applied with its rules disabled. The production worker image is not updated yet, and the production schedules are not enabled. Enabling them needs operator approval after the staging evidence is in.

This PR does not change production runtime configuration.

## How to run

```bash
uv run pytest tests/jobs/test_scheduled_jobs.py
```

For a staging dry run, publish a message by hand to the staging queue with `payload.dry_run` set to `true`. Then read the closing line in the worker logs. Dry runs do not count toward the missed-run alarm.

## Merge Danger

**Door:** one-way

Merging deploys the worker image to staging through the existing push trigger. It changes nothing in production by itself. Infrastructure applies run only through the release runbook. The steps below are not cleanly reversible. Production memory and summary data written after step 1 stays even if the permission is removed.

Release checklist, in this order:

1. In production, deploy the worker image from this branch and enable the `profile_upkeep`, `generate_invitations`, and `idle_demo_reset` rules. Do this before the release that ships the API image, because that release deletes the internal upkeep route.
2. After each environment's release, delete the old cron job by hand. The release applies without prune, so the cron job stays otherwise.
3. Apply the plan that destroys the old upkeep filters and alarms. Run it only after the cron job is gone.
4. Remove the upkeep shared secret from the secrets store out of band.

**Blast radius:** production memory and summary jobs, and the production upkeep and invitations jobs once their rules are enabled

If the permission is wrong, sends fail and the enqueue alarm reports them. After the production rules are enabled, a mistake runs the invitations and upkeep jobs against production data.
