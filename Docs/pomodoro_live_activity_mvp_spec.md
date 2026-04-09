# Pomodoro Live Activity App — MVP Implementation Spec

## 1) Product goal
Build an iPhone-first Pomodoro timer app that feels native to modern Apple platforms.

The MVP should focus on:
- A polished Pomodoro timer flow
- A single Live Activity that persists for the full running cycle
- Short, phase-based motivational messages
- On-device AI generation of one message bundle per focus block when available
- A curated local fallback message system when on-device generation is unavailable
- Clean state management, predictable behavior, and Apple-native UI/UX

This is **not** an AI chat app, productivity suite, or social app. It is a focused timer app with subtle coaching.

---

## 2) Target platform and assumptions
### Platforms
- Primary target: **iPhone**
- Secondary target: iPad support can be considered later, but is not required for MVP
- Apple Watch-specific work is out of scope for MVP

### Deployment target
- Minimum deployment target: **iOS 26.0**
- Build and test using the current stable Apple toolchain available as of April 2026: **Xcode 26.4** with the **iOS 26.4 SDK**
- Do not add compatibility shims for pre-iOS 26 in MVP

### OS / framework assumptions
Build using the latest stable Apple platform stack available to users:
- SwiftUI for app UI
- SwiftUI Observation for state and model observation
- ActivityKit for Live Activities
- WidgetKit + App Intents for Live Activity interactivity
- Foundation Models for on-device message generation
- Local persistence using SwiftData or a lightweight equivalent
- App Groups for safe data sharing between the main app and the widget / Live Activity extension
- SwiftData models that may sync later (history, future settings, future streaks) must remain CloudKit-friendly from day one

### Availability assumptions
- Foundation Models / Apple Intelligence is **not** available on every iPhone running the deployment target
- Model availability must still be checked at runtime
- The app must work fully without on-device model availability
- AI-generated messages are an enhancement, not a requirement for basic app functionality

---

## 3) MVP scope
### In scope
- Start a configurable Pomodoro cycle
- Configure:
  - focus duration (default 25 min)
  - short break duration (default 5 min)
  - long break duration (default 15 min)
  - number of focus blocks per cycle (default 3 or 4)
- Optional text input: “What are you focusing on?”
- Generate one short motivational message bundle per focus block
- Show a Live Activity for the currently running cycle
- Support pause / resume
- Support start break / skip break / end session
- Show a celebratory completion state when a focus block ends
- Trigger a Live Activity alert when a focus block ends
- Persist enough state to recover active session UI after app relaunch
- Save lightweight history of completed focus blocks and cycles

### Out of scope for MVP
- ARKit / gaze detection
- Cloud AI fallback
- User accounts / sync
- CloudKit-backed SwiftData sync in V1
- Team / social features
- Deep analytics dashboards
- Apple Watch custom UI
- Advanced adaptive coaching
- AlarmKit-specific timer implementation unless needed later

---

## 4) Core product model
There are two different concepts:

### A) Focus block
A single work timer, for example 25 minutes.

Rules:
- One focus block gets **one AI message bundle**
- The bundle is used only during that block
- When the next focus block starts, a new bundle is created

### B) Session / cycle
A multi-step Pomodoro run made of one or more focus blocks and breaks.

Example:
1. Focus
2. Short break
3. Focus
4. Short break
5. Focus
6. Long break
7. End or repeat depending on user settings

Rules:
- One **Live Activity** persists for the whole running cycle
- The Live Activity should not be ended at each focus block boundary
- The Live Activity is ended only when the user ends the session or the full cycle is completed

---

## 5) State machine
This state machine should be treated as the source of truth.

## States
- `idle`
- `focusRunning`
- `pausedFocus`
- `focusComplete`
- `breakRunning`
- `pausedBreak`
- `breakComplete`
- `sessionFinished`
- `sessionCancelled`

## Valid transitions
- `idle -> focusRunning`
- `focusRunning -> pausedFocus`
- `pausedFocus -> focusRunning`
- `focusRunning -> focusComplete`
- `focusComplete -> breakRunning`
- `focusComplete -> sessionFinished` (if cycle is fully complete and no break should follow)
- `breakRunning -> pausedBreak`
- `pausedBreak -> breakRunning`
- `breakRunning -> breakComplete`
- `breakComplete -> focusRunning` (if another focus block remains)
- `breakComplete -> sessionFinished` (if the cycle is complete)
- any active state -> `sessionCancelled` if user ends the session early

## Important rules
- Only one session can be active at a time
- Only one Live Activity can be active for this app at a time
- A focus block completion should not immediately end the Live Activity
- A new focus block must generate a new message bundle before or as it enters `focusRunning`

---

## 6) Live Activity behavior
The Live Activity should follow Apple’s “glanceable ongoing task” pattern.

### General behavior
- Start when a session begins
- Update as the session transitions through focus, break, paused, and completion states
- Remain alive for the whole cycle
- End only when the cycle is finished or cancelled

### Surfaces to support
- Lock Screen
- Dynamic Island (compact, minimal, expanded where relevant)
- StandBy-compatible layouts where possible

### Live Activity content by state
#### `focusRunning`
Show:
- current phase label: Focus
- remaining time
- progress bar or time-based progress view
- short motivational message for the current message phase
- quick actions: Pause, End Session

#### `pausedFocus`
Show:
- Paused state
- frozen remaining time
- actions: Resume, End Session

#### `focusComplete`
Show:
- celebratory completion card
- short success message
- next-step action: Start Break
- optional secondary action: Skip Break / End Session
- trigger Live Activity alert sound for this transition

#### `breakRunning`
Show:
- current phase label: Short Break or Long Break
- remaining break time
- lighter, calmer copy (non-AI is acceptable here for MVP)
- actions: Pause, Skip Break, End Session

#### `pausedBreak`
Show:
- Paused state
- frozen remaining time
- actions: Resume, Skip Break, End Session

#### `breakComplete`
Show:
- break completion card
- action: Start Focus
- optional action: End Session

#### `sessionFinished`
Show:
- final completion summary card
- encouraging final message
- action: Start New Session
- optionally keep visible briefly or until explicit dismissal logic is applied

### Live Activity design rules
- Keep layouts glanceable and concise
- Avoid long paragraphs
- Avoid overly frequent text churn
- Prioritize remaining time and next meaningful action
- Use phase changes, not constant content churn, for message swaps

---

## 7) Live Activity interactivity
Use WidgetKit + App Intents for lock-screen and Dynamic Island actions.

### MVP actions
- Pause
- Resume
- Start Break
- Start Focus
- Skip Break
- End Session

### Rules
- Actions must be safe, fast, and deterministic
- Actions should update the source-of-truth session state first, then update the Live Activity
- Lock-screen actions should not depend on opening the app UI

---

## 8) AI message generation behavior
Use Foundation Models only for **focus blocks**, not breaks, in MVP.

### Generation timing
Generate exactly one message bundle when a new focus block begins.

### Bundle shape
A bundle should contain short lines for phase-based use during one focus block:
- `early`
- `mid`
- `late`
- `final`

Optional later addition:
- `complete` success line

### Prompting goals
Messages should be:
- short
- supportive
- calm
- not cheesy
- not overly intense
- not repetitive within the same block
- appropriate for lock-screen display

### Prompt constraints
The coding agent should implement generation constraints such as:
- max 8–12 words per line
- no profanity
- no medical / mental health framing
- no guilt or shame language
- no excessive punctuation
- optionally reference the user’s focus text when provided
- keep developer instructions static; do not interpolate untrusted user input into the instruction string

### Example prompt intent
Generate 4 short motivational lines for one focus timer block:
- early
- mid
- late
- final
Keep them warm, concise, and supportive. Each line must be under 12 words. Avoid cringe, hype, guilt, or exclamation spam. If focus text is provided, lightly tailor the message.

### Determinism / tone control
Prefer consistent tone over maximum novelty.
The app should feel like it has a stable voice.

### Availability checks
Before generation:
- check model availability
- check locale/language support
- gracefully fall back if unsupported

### Fallback behavior
If Foundation Models is unavailable or generation fails:
- use curated local message packs
- pick one line per phase from a local bundle
- the rest of the session should still behave normally

---

## 9) Message phase selection
Each focus block uses a single generated bundle, but only one line is visible at a time.

Use percent remaining or elapsed time to decide which message to show.

### Suggested phase thresholds
For a focus block:
- `early`: 100% to 70% remaining
- `mid`: 70% to 35% remaining
- `late`: 35% to 10% remaining
- `final`: 10% to 0% remaining

These values can be tuned later.

### Rules
- only switch message when phase changes
- do not regenerate during the block
- do not change text every minute
- preserve message stability inside each phase

---

## 10) Session setup screen
The initial screen should let the user configure a cycle clearly and quickly.

### Fields
- Focus duration
- Short break duration
- Long break duration
- Number of focus blocks in the cycle
- Optional: “What are you focusing on?”

### CTA
- Start Session

### Defaults
- Focus: 25 min
- Short break: 5 min
- Long break: 15 min
- Blocks per cycle: 3 or 4

### UX notes
- Keep setup lightweight
- Avoid too many options in V1
- Make the optional focus text feel useful, not required

---

## 11) Main in-app timer screen
This is the full app experience when unlocked.

### Required elements
- current state label (Focus / Break / Paused / Complete)
- large timer
- progress indicator
- current phase message
- session progress indicator (e.g. block 2 of 4)
- controls relevant to current state

### Controls by state
#### Focus running
- Pause
- End Session

#### Focus paused
- Resume
- End Session

#### Focus complete
- Start Break
- Skip Break (optional)
- End Session

#### Break running
- Pause
- Skip Break
- End Session

#### Break paused
- Resume
- Skip Break
- End Session

#### Break complete
- Start Focus
- End Session

### Visual tone
- calm
- readable
- focused
- low-clutter
- high contrast for timer legibility

---

## 12) Timer implementation guidance
Prefer time-driven UI components that match Apple’s current system patterns.

### Recommendations
- Use SwiftUI timer interval text where appropriate for countdown display
- Use time-based progress views where appropriate for visually showing the block’s progress
- Keep the timer source in a single authoritative session model, not duplicated across screens and widget code
- Let the system render the countdown from timestamps; do not drive the UI by sending per-second Live Activity updates

### Rules
- Timer accuracy should survive backgrounding / foregrounding
- State should be derived from start/end timestamps where possible, not only repeated per-second counters
- Recompute remaining time from timestamps on resume/relaunch
- Use Activity.update only for meaningful state changes such as pause, resume, focus complete, break start, break complete, and session end

---

## 13) Completion and alert behavior
### Focus completion
When a focus block ends:
- transition to `focusComplete`
- update the Live Activity to a celebratory completion card
- attach a Live Activity alert configuration with sound
- do **not** end the Live Activity yet
- wait for the user to start the break or skip it

### Break completion
When a break ends:
- transition to `breakComplete`
- update the Live Activity to a “ready for next focus” state
- optionally alert, but this should be more restrained than focus completion

### Session completion
When the final block/cycle ends:
- transition to `sessionFinished`
- update the Live Activity to a final completion summary
- the app may end the Live Activity after final confirmation or a brief final state

---

## 14) Data model
Suggested model shapes:

## SessionConfig
- focusDuration
- shortBreakDuration
- longBreakDuration
- blockCount

## RunningSession
- id
- config
- currentState
- currentBlockIndex
- totalBlocks
- currentBlockStartDate
- currentBlockEndDate
- isLongBreakNext
- focusText (optional)
- messageBundle for current focus block (optional)

## MessageBundle
- early
- mid
- late
- final
- source (`foundationModel` or `localFallback`)
- locale

## SessionHistoryEntry
- id
- startedAt
- endedAt
- completedBlockCount
- totalBlockCount
- cancelledOrFinished
- optional focusTextSnapshot

## CloudKit-future-friendly modeling rules
- Treat `SessionHistoryEntry` and any future `Settings` / `StreakEntry` models as potential future CloudKit sync targets.
- Keep `RunningSession`, shared session snapshots, and Live Activity state local-only and out of future CloudKit-backed stores.
- For any future sync-target SwiftData models:
  - avoid unique constraints / `#Unique`
  - keep relationships optional
  - prefer optional or defaulted sync-target attributes where practical

---

## 15) Persistence and recovery
The app should be resilient to interruption.

### Required behavior
- If the app is relaunched during an active session, restore the current session state
- Recompute remaining time from timestamps
- Reconnect to the Live Activity if still active
- If the timer elapsed while the app was away, derive the correct next state on launch
- Share any extension-readable session snapshot through an App Group container or App Group-backed defaults so the widget / Live Activity extension can read the latest authoritative state safely

### V1 persistence scope
- Store current session locally
- Store recent history locally
- Keep the active timer session and Live Activity snapshot local-only via App Group-backed storage
- Use local-only SwiftData for history in MVP
- Design future sync-target SwiftData models such as history, settings, and streaks to remain CloudKit-friendly from day one
- No account or cross-device sync required in V1

---

## 16) Accessibility and UX requirements
Follow Apple’s current HIG and accessibility expectations.

### Requirements
- Dynamic Type support for in-app views where feasible
- VoiceOver labels for timer state, controls, and session progress
- Adequate contrast
- Avoid tiny tap targets in the app UI
- Keep Live Activity copy short and legible
- Avoid overloading compact Live Activity layouts

### Tone requirements
- supportive, not manipulative
- no shame-based productivity language
- no “you’re failing” style copy
- messages should feel gentle and motivating

---

## 17) Privacy and trust
### MVP privacy position
- Focus text is session-local by default
- On-device AI generation only
- No cloud AI fallback in MVP
- No user account required

### Suggested user-facing note
“Your focus text and generated session messages stay on your device when on-device generation is available.”

---

## 18) Non-goals / explicit exclusions for coding agent
Do **not** add the following in MVP unless explicitly requested:
- ARKit
- cloud generation
- chat UI
- social / sharing features
- watchOS app
- gamification systems beyond very light streak/history
- complex settings panel
- database sync backend
- custom analytics service

---

## 19) Acceptance criteria
The MVP is successful if all of the following are true:

1. A user can start a Pomodoro cycle with configurable durations and block count.
2. A single Live Activity starts and persists across focus and break transitions for the whole cycle.
3. A new message bundle is generated only when a new focus block starts.
4. If Foundation Models is unavailable, the app uses a curated local fallback without breaking the session flow.
5. The Live Activity exposes at least Pause and End Session, and supports next-step actions at completion points.
6. Focus completion triggers a celebratory Live Activity update with alert sound.
7. The session can be paused, resumed, ended, and advanced through valid transitions only.
8. The app restores an active session correctly after relaunch.
9. The UI feels glanceable, native, and not overloaded.
10. The coding architecture keeps session state centralized and predictable.

---

## 20) Suggested implementation order for coding agent
1. Build session config + state machine
2. Build in-app timer screen with state transitions
3. Add local persistence and restore logic
4. Add Live Activity with state-driven rendering
5. Add App Intent actions for Pause / Resume / Start Break / Skip Break / End Session
6. Add local fallback message packs
7. Add Foundation Models generation with availability checks, locale support checks, and explicit error handling for unsupported language / guardrail / context issues
8. Add session history
9. Polish copy, accessibility, and edge cases

---

## 21) Final product summary for agent
Build a native iPhone Pomodoro app where:
- the **Live Activity** represents the whole running cycle,
- each **focus block** gets its own short AI-generated motivational message bundle,
- the app remains useful without AI by using local fallback messages,
- and all state transitions are explicit, safe, and easy to reason about.

The MVP should feel deeply Apple-native, calm, and polished — not experimental, gimmicky, or overengineered.

