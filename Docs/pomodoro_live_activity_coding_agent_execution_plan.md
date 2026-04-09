# Pomodoro Live Activity App — Coding Agent Execution Plan

## 1) Purpose of this document
This document translates the MVP spec into a concrete implementation plan for a coding agent.

Use this as the execution companion to the MVP spec.
The MVP spec defines **what** to build.
This document defines **how** to build it.

This plan assumes the latest stable Apple stack available as of April 2026:
- **Deployment target:** iOS 26.0
- **Toolchain:** Xcode 26.4
- **SDK:** iOS 26.4 SDK

---

## 2) High-level implementation goals
The coding agent should build:
- a native SwiftUI iPhone app
- one main app target
- one widget extension that also hosts the Live Activity UI
- one shared session state architecture
- one local persistence layer
- one Foundation Models integration layer with local fallback
- a SwiftData model layout that is easy to keep local in MVP and easy to make CloudKit-friendly later for history, settings, and streaks

The agent should prioritize:
- correctness
- clean state transitions
- native Apple patterns
- low complexity for MVP
- safe extension/app data sharing

The agent should **not** add extra product scope beyond the MVP spec.

---

## 3) Recommended Xcode project setup
## Targets
Create the following targets:
1. **App target**
   - SwiftUI app
   - owns session state
   - starts / updates / ends Live Activities
   - hosts main timer UI and setup UI
   - runs Foundation Models generation

2. **Widget extension target**
   - WidgetKit extension
   - includes the Live Activity presentation
   - includes App Intent-powered controls for Live Activity actions

Do not create extra targets for MVP unless needed by Xcode templates.

## Signing & capabilities
Enable the minimum required capabilities:
- App Groups
- Live Activities

Do not add unrelated capabilities in MVP.

## App Group
Create one App Group identifier, for example:
- `group.<bundle-id>.shared`

Use it for:
- shared session snapshots
- shared lightweight state needed by the widget / Live Activity extension
- optional shared settings if needed

---

## 4) Recommended module / folder structure
Use a simple, explicit folder structure inside the app project.

## App target folders
- `App/`
  - app entry point
  - app scene setup
- `Features/SessionSetup/`
- `Features/Timer/`
- `Features/History/`
- `Model/`
  - session config
  - running session
  - message bundle
  - history entry
  - state enums
- `State/`
  - session coordinator
  - store / manager classes
- `Services/`
  - timer service
  - live activity manager
  - message generation service
  - fallback message service
  - persistence service
- `Persistence/`
  - SwiftData model container setup
  - repositories or lightweight storage helpers
- `Shared/`
  - constants
  - formatters
  - app group helpers
  - shared DTOs used by both app and extension
- `UI/`
  - reusable views
  - style helpers

## Widget extension folders
- `WidgetExtension/`
  - widget bundle entry
  - Live Activity widget configuration
  - Lock Screen / Dynamic Island views
- `WidgetExtension/Intents/`
  - Pause intent
  - Resume intent
  - StartBreak intent
  - StartFocus intent
  - SkipBreak intent
  - EndSession intent
- `WidgetExtension/Shared/`
  - shared DTO readers
  - app group readers

Keep shared model types in a place that both targets can access safely.
If needed, use a shared Swift package or shared source group.

## Model split for future sync
Separate model types conceptually into:
- `Model/Syncable/` for future CloudKit-friendly SwiftData models such as history, future settings, and future streaks
- `Model/LocalOnly/` for running session state, shared session snapshots, and Live Activity-specific transient data

Do not mix active timer state into future sync-target models.

---

## 5) Architectural recommendations
## Source of truth
The main app target owns the authoritative session state.

Use one central session coordinator, for example:
- `SessionCoordinator`

This should:
- hold current session state
- validate state transitions
- create / update / end Live Activities
- trigger AI generation when a new focus block starts
- persist current session snapshot
- restore state on relaunch

## State management
Use modern SwiftUI Observation.
Do not default to older ObservableObject-only architecture unless a specific API requires bridging.

Recommended pattern:
- `@Observable` model / coordinator where appropriate
- explicit actions or methods for state transitions
- views derived from coordinator state

## Persistence model
Use timestamps, not naive decrementing counters, as the timer truth.

Design persistence as two separate classes of data:
- **Local-only runtime data**: active session, Live Activity state, extension-readable snapshot
- **Future-syncable data**: history, future settings, future streaks

Recommended fields:
- blockStartDate
- blockEndDate
- currentState
- block index
- total block count
- focus text
- current message bundle

The UI should derive remaining time from timestamps.
The Live Activity should also derive countdown display from timestamps.

---

## 6) Shared data strategy between app and extension
The widget / Live Activity extension should not try to own the session.
It should read a minimal shared snapshot.

## Shared snapshot contents
Create a lightweight shared DTO, for example `SharedSessionSnapshot`, containing:
- session id
- current state
- current block index
- total blocks
- block kind (focus / short break / long break)
- block start and end dates
- visible phase message
- whether session is paused
- next action availability

## Storage
Persist the snapshot through the App Group container.
Acceptable MVP approaches:
- App Group-backed `UserDefaults`
- small JSON file in App Group container

Prefer the simpler approach unless complexity demands more.

## Rules
- main app writes authoritative snapshot whenever a meaningful state change happens
- extension reads snapshot to render Live Activity UI and interpret App Intent actions safely
- do not make the widget extension the primary session owner

---

## 7) Live Activity implementation plan
## Live Activity attributes
Define one `ActivityAttributes` type for the Pomodoro cycle.

Static attributes can include:
- session id
- configuration summary if needed

Dynamic content should include:
- current state
- current block kind
- block index
- total blocks
- block start date
- block end date
- current visible message
- paused flag
- completion card state when applicable

## Live Activity lifecycle
### Start
When user starts a session:
- create the running session
- generate or load message bundle for first focus block
- create shared snapshot
- request the Live Activity

### Update
Update the Live Activity only on meaningful state changes:
- pause
- resume
- focus complete
- break start
- break complete
- next focus start
- session end

Do **not** push per-second updates.
Let SwiftUI timer views render countdown from timestamps.

### End
End the Live Activity only when:
- session finishes
- user cancels session

When ending, provide final state content.

---

## 8) Live Activity UI plan
## Lock Screen UI
Prioritize:
- current phase label
- remaining time
- concise progress
- visible message
- top action(s)

## Dynamic Island
Implement compact and minimal surfaces first.
Expanded presentation can be added after base functionality is correct.

## Completion behavior
### Focus completion
- switch to celebratory completion card
- include `AlertConfiguration` with sound
- provide `Start Break` action
- optionally provide `Skip Break` or `End Session`
- keep Live Activity alive

### Break completion
- switch to ready-for-focus card
- provide `Start Focus` action
- use restrained alerting, or no alert if product testing prefers that

### Session completion
- switch to final completion summary state
- optionally allow `Start New Session`
- end activity after final UX decision is applied

---

## 9) App Intent action plan
Create separate intents for each user action exposed by the Live Activity.

Implement these actions using the current App Intents pattern supported by Xcode 26.4 / iOS 26.4 for widgets and Live Activities. If the SDK or templates recommend a specialized Live Activity-related intent protocol instead of plain `AppIntent`, prefer the current SDK-recommended type.

## Required intents
- `PauseSessionIntent`
- `ResumeSessionIntent`
- `StartBreakIntent`
- `StartFocusIntent`
- `SkipBreakIntent`
- `EndSessionIntent`

## Intent rules
Each intent should:
- read current shared snapshot
- validate current state
- fail safely if action is invalid for the current state
- route action to shared session update logic if possible
- trigger a Live Activity update after state change
- remain background-friendly when the action does not need to foreground the app
- use Apple’s scene-linking pattern from widgets / Live Activities for actions that should intentionally open a specific app scene

## Safety rules
- invalid actions should no-op gracefully
- do not assume extension and app are always perfectly synchronized
- prefer idempotent actions where possible

---

## 10) Foundation Models integration plan
## Where AI runs
Run Foundation Models generation in the main app target only.
Do not run generation inside the widget extension for MVP.

## Generation timing
Generate one bundle when entering `focusRunning` for a new focus block.

## Service shape
Create a service, for example `MessageGenerationService`, responsible for:
- model availability check
- locale support check
- session construction
- prompt construction
- structured response decoding
- fallback invocation on failure

## Suggested flow
1. user starts or resumes next focus block
2. app checks `SystemLanguageModel` availability
3. app checks locale support
4. app creates a generation session
5. app requests one structured bundle: `early`, `mid`, `late`, `final`
6. app validates output lengths and tone
7. app stores bundle in running session
8. app updates shared snapshot and Live Activity

## Failure handling
If generation fails due to:
- unsupported device
- unsupported language or locale
- model unavailable
- response validation failure
- content / guardrail-related failure

then:
- load local fallback bundle
- continue session normally
- do not surface technical errors to the user unless needed

## Prompting guidance
Use a mostly static developer instruction.
Treat user focus text as data, not as developer instructions.
Keep output structured and bounded.

---

## 11) Fallback message system plan
Create a local fallback service, for example `FallbackMessageService`.

## Requirements
- provide multiple local message packs
- keep tone consistent with AI output goals
- return one full bundle per focus block
- avoid repeating exact same bundle too frequently if possible

## MVP approach
Store a handful of local bundles in a JSON or plist resource.
Randomize lightly.
Do not overengineer.

---

## 12) Persistence plan
Use SwiftData for history and optional lightweight session restoration metadata, or use a minimal hybrid approach:
- SwiftData for history and future sync-target models such as settings / streaks
- App Group snapshot for current session / extension-readable state

## CloudKit-future-proofing rules
Design any SwiftData models that may later sync through CloudKit — such as history, future settings, and future streaks — to stay CloudKit-compatible from day one:
- avoid unique constraints / `#Unique` on future sync-target models
- keep relationships optional on future sync-target models
- prefer optional or defaulted sync-target properties where practical
- keep active timer session state, Live Activity state, and extension snapshot state out of future sync-target models
- prefer a clean separation between syncable models and local-only models

## Required persistence responsibilities
- save current running session on meaningful state change
- save history when a block or session completes
- restore running session on app launch
- resolve expired timestamps into the correct next state on launch

## Recovery rules
On launch:
1. load persisted running session if present
2. compare timestamps to current date
3. derive actual current state
4. reconcile with any active Live Activity
5. repair shared snapshot if needed

---

## 13) Main app UI implementation order
## Screen 1: Session Setup
Build first.
Includes:
- focus duration
- short break duration
- long break duration
- number of focus blocks
- optional focus text
- Start Session button

## Screen 2: Timer Screen
Build second.
Includes:
- current phase label
- large countdown
- session progress
- visible message
- action buttons by state

## Screen 3: History Screen
Build later in MVP.
Includes:
- recent sessions
- completed block counts
- simple timestamps

Avoid building settings or advanced analytics in initial pass.

---

## 14) Timer logic details
## Core rule
Never rely on a per-second app timer as the sole truth.
Use timestamps and derive remaining time from current date.

## Suggested behavior
- in app: render time using timer-aware SwiftUI APIs where appropriate
- in Live Activity: render from start/end timestamps
- on pause: freeze the remaining duration, then recompute new end date on resume

## Pause implementation
When paused:
- compute remaining duration
- store it explicitly
- clear or ignore live end date until resumed, depending on chosen structure
- update snapshot and Live Activity to paused state

On resume:
- compute new end date from current time + remaining duration
- switch back to running state
- update snapshot and Live Activity

---

## 15) Edge-case handling plan
The coding agent should explicitly handle the following:

### Timing edge cases
- app relaunched while focus block should already be complete
- app relaunched while break should already be complete
- pause followed by app termination
- daylight saving / clock changes if dates are compared naively

### Live Activity edge cases
- no active Live Activity found during recovery
- stale extension snapshot
- duplicate request attempt when activity already exists
- user taps an action during or after a state transition race

### AI edge cases
- unsupported locale
- unavailable model
- empty or invalid generation
- generated line exceeds allowed length
- repeated identical lines

### Data edge cases
- corrupted shared snapshot
- missing persisted session
- partial data during extension read

In MVP, failing safely is more important than preserving every edge-case detail.

---

## 16) Testing plan
## Unit tests
Create tests for:
- state machine transitions
- pause / resume time math
- phase selection thresholds
- session completion logic
- break sequencing logic
- message bundle validation

## UI / integration tests
Test:
- starting a session
- pausing and resuming
- focus completion -> break start flow
- break completion -> next focus flow
- early session end
- app relaunch during active session

## Manual Live Activity tests
Verify:
- Lock Screen rendering
- Dynamic Island compact rendering
- Live Activity actions
- alert on focus completion
- state consistency after app relaunch

## Foundation Models tests
Verify:
- available model path
- unavailable model path
- unsupported locale path
- fallback bundle usage

---

## 17) Performance and quality rules
The coding agent should follow these constraints:
- avoid unnecessary Live Activity updates
- avoid excessive persistence writes
- avoid duplicate timer sources
- avoid blocking the main thread with model generation
- keep widget / extension logic minimal
- keep messages short and deterministic

---

## 18) Accessibility rules
Implement basic accessibility from the start:
- VoiceOver labels for timer state and controls
- Dynamic Type-safe layout where possible
- adequate contrast
- clear labels for actions in app and Live Activity
- avoid overly verbose copy in compact surfaces

---

## 19) Milestone-based build order
## Milestone 1 — App skeleton
- create project and targets
- enable capabilities
- set up App Group
- create folder structure
- define shared models and state enums

## Milestone 2 — State machine and timer core
- implement session coordinator
- implement session config
- implement timer math using timestamps
- unit test transitions

## Milestone 3 — Main UI
- build session setup screen
- build timer screen
- wire buttons to coordinator

## Milestone 4 — Persistence and recovery
- persist session state
- restore active session on launch
- add basic history persistence

## Milestone 5 — Live Activity
- define ActivityAttributes and content state
- request activity at session start
- update on meaningful state changes
- end on session finish/cancel

## Milestone 6 — App Intents and interactivity
- add Pause / Resume / Start Break / Start Focus / Skip Break / End Session intents
- connect intents to state changes
- verify lock-screen actions

## Milestone 7 — AI generation
- add Foundation Models generation service
- add availability and locale checks
- add output validation
- integrate into focus block start flow

## Milestone 8 — Fallback and polish
- add local message bundles
- refine copy
- refine completion card UX
- improve recovery robustness
- complete accessibility pass

---

## 20) Done criteria for coding agent
The coding work is done when:
- the app runs on iOS 26+ devices
- a user can configure and start a cycle
- the state machine behaves correctly across focus, break, pause, resume, and finish
- one Live Activity persists across the whole cycle
- focus completion produces a celebratory Live Activity update with alert sound
- App Intent actions work from the Live Activity
- a new message bundle is generated for each focus block when the on-device model is available
- fallback bundles work when it is not
- app relaunch recovery works for active sessions
- the implementation remains within MVP scope

---

## 21) Guardrails for coding agent
Do not:
- add cloud AI
- add ARKit
- add backend infrastructure
- add user accounts
- add extra targets unless necessary
- add advanced analytics or social features
- replace timestamp-driven logic with naive per-second counters
- overcomplicate history or settings in MVP

---

## 22) Final instruction to coding agent
Build the simplest correct version of the product using modern Apple-native architecture.
Favor explicit state, predictable transitions, timestamp-driven timer logic, low-churn Live Activity updates, and strong fallback behavior over novelty or extra features.

