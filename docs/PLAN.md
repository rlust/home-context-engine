# Home Context Controls — Working Log

Sanitized export of the project's running log. Internal IPs, the Apple ID, and
device/account identifiers have been replaced with placeholders.

## Current handoff - 2026-12-12

### Newark Home 3D · Z-Wave dimmer migration

- The owner ordered eight Zooz ZEN72 800LR dimmers. No installation,
  inclusion or cutover has been verified. Keep the existing integration
  available to the remaining devices.
- Next, have an electrician verify each lighting load and control location.
  Exclude motor loads. Start with one suitable circuit and pair it with the
  existing Z-Wave adapter. Confirm the correct physical fixture, wall and
  dashboard controls, group membership, normal automation behavior and
  Replay before migrating another circuit.
- Read-only review found 21 automations with direct references, four more
  through groups and 15 dashboards with direct references. Check bundled
  room controls separately. See the private ZEN72 checklist and dependency
  list. No live settings, rules or device states were changed by this review.

### Newark Home 3D · Wired lighting follow-up

- The owner replaced the hub cable. The hub missed 18 of 85 pings while
  the switch and Home Assistant answered every ping. The switch recorded
  two more link drops. Two dimmers answered device reads. The third timed
  out twice and the retry overlapped an outage. One light later reported
  on and off. Physical output remains unverified.
- The owner deferred the port swap. After the move, compare link counters,
  repeat hub and device checks and compare normal light use with Replay.
  The agent sent no light commands and made no switch or automation changes.
  See the private lighting recovery record for evidence and test details.

### Newark Home 3D · Lighting availability review

- Next, verify the intermittent wired link and the dimmer connection, then
  confirm power or replacement for three missing lights. Check sustained
  reporting and physical response in normal use against Replay. A cached
  off state does not establish connectivity.
- Three lights resumed reporting after reconnecting their shared hub.
  Further link drops prevent closing the issue. A fourth light rejoined
  intermittently. One obsolete mapping was removed from Rooms, retaining
  the verified local control. No entity deletion or automation changes.
- Backed up the dashboard and module reference. Deployed the revised
  Rooms module and verified its assets and the signed-in light panel.
  Tests covered 21 rooms, 30 controls and 18 simulated commands. No light
  power commands or Home Assistant restart. AI Actions stayed off.
  Keep detailed diagnostics, backups and rollback in the private project.

### Newark Home 3D · Manual controls in Live

- Rooms now offers user-operated lighting, TV, shade and garage door controls.
  Replay, offline views and the original pilot remain read-only. Unavailable
  devices cannot receive commands. AI Actions stayed off. No rule changes.
- Check physical responses during normal use with someone present. Compare
  the selected target, actual outcome and Replay before marking it verified.
  Review unavailable lights and possible duplicate mappings first. Continue
  the lamp reliability review. Never use Replay to trigger a device.
- Signed-in browser checks covered all four control types. Commands were
  tested with simulated devices only, including door confirmation, changed
  readings, cancellation and loss of connection. No physical test or restart.
- Three versioned assets matched on readback. Only the Rooms module changed.
  The private manual controls folder holds code, tests, backups and rollback.
  Keep the household configuration, mappings and models out of GitHub.

## Earlier deployments - 2026-12-12

### Newark Home 3D · Two-floor room browser

- The read-only Rooms view is live alongside the original room pilot. Select
  a floor and a room, rotate the model or choose the rendered interior. Replay
  keeps the selected time while moving between rooms and hides live badges.
- Verified all 21 views in signed-in Chrome. Nineteen have room readings, two
  have model coverage only. Confirmed a shared Replay timestamp across floors
  and the original five views after deployment. The screenshot engine used
  the interior fallback. Local browser tests covered missing history, offline
  behavior, mobile layout and rapid navigation. No restart or rule changes.
- Next, verify unmapped spaces, ambiguous light and equipment associations,
  and unavailable readings against physical observations. Continue the lamp
  reliability review below. Keep house-level activity separate from room-level
  evidence. Preserve all existing action and review gates.
- The private Rooms directory holds the source, tests, checksums, pre-change
  dashboard and rollback instructions. Model files, mappings, raw observations
  and private configuration stay out of this repository.

### Newark Home 3D · Read-only room pilot

- A new room view is live alongside the four existing views. It combines two
  rendered angles and a rotatable model with light levels, occupancy, motion,
  media and Home Context. The viewer sends no device commands. Automation
  rules, scene settings and action permissions are unchanged.
- Verified the dashboard backup and readback, original views, deployed assets,
  desktop and phone layouts, and interactive Replay in a signed-in browser at
  one, six and 24 hours. Local tests also covered interrupted history, missing
  brightness, offline state and fallback without WebGL. No restart was needed.
- A separate Recorder check matched the 24-hour lamp review. Availability gaps
  are recurring. A recovery does not establish a switch event. A long motion
  signal does not establish a new entry. Keep conflicting media power reports
  visible and classify unverified placements only at room level.
- Next, compare a natural entry, a sustained occupied period and a clear exit
  with Replay and a household observation. Check the lamp against peer lights
  across the same window. Confirm the physical lamp and sensor locations and
  compare panel power with both sources during a normal TV session. Leave any
  gap or disagreement unresolved until corroborated. A controlled lamp test
  cannot validate the complete overnight motion rule.
- This is a visualization milestone only. Keep the existing action gates and
  review criteria. The private deployment notes, rollback, browser tests, model,
  configuration and household history stay with the local Home 3D project.

## Previous handoff - 2026-09-13

- September 14 bedroom handoff: desired capability is a bedroom relaxing scene
  while quietly following computer work. The eventual goal is recognizing that
  activity and applying the preferred scene, after detection is validated.
- Two phases: Relaxing in Bedroom, then an explicit Sleep On command ends
  relaxation and begins the existing bedtime shutdown routine. Keep user intent,
  observed device outcomes and actual sleep distinct.
- Bedroom status: planning and local scene-reference capture completed; no
  bedroom automation deployed. Automatic relaxation-start detection is undefined.
- Bedroom next steps: agree an observable relaxation-start signal; define an
  observation-only episode model and user feedback; observe the Sleep On
  transition while preserving existing bedtime behavior; validate detection
  before proposing automated scene activation.
- Cross-machine handoff: private scene values and device mappings are not in
  GitHub. Inspect them on the correct local/live system before implementation.
  The Family Room Watching TV preview is a separate isolated simulation, not
  deployed control. This planning update does not deploy either capability.
- Direction: follow VISION_ROADMAP.md and the root AGENTS.md working agreement.
- Next unfinished task: verify observer fingerprint provenance end-to-end.
  Inspect how the live exporter declares the rule version, define a canonical
  configuration digest, compare it with deployed rules and add tests for
  missing/mismatched/version-changed evidence. Preserve historical attribution.
- Completion criterion: reviews can be associated with a verified rule version,
  and unknown provenance is explicitly ineligible for current-rule claims.
  A fixed supplied hash alone does not meet this criterion.
- Then: refresh private aggregate evidence and collect prospective start/stop/
  vacancy reviews before implementing the server-side, no-device-call TV trial.
- Last evidence: September 10, not a September 13 live recheck. See
  operations/WATCHING_TV_AUDIT_FOLLOWUP_2026_09_10.md and
  operations/WATCHING_TV_READINESS_2026_09_10.md. Overall calibration 12.3 points
  exceeded the 10-point gate; current-rule provenance remains unverified.
- Local artifact: dashboard/tv-preview is a synthetic rehearsal only. Target
  brightness 11% is user-selected; preserve-warmth/leave-off defaults are proposed.
  No live dashboard deployment, device change or action enablement occurred.
- September 13 work: aligned vision, measurement gates and execution order;
  added cross-session instructions and this handoff. This is repository work,
  not a live HA validation. No background schedule was created.
- Publication validation: 127 Python tests and 28 Node preview tests passed;
  staged diff whitespace check passed. The first Python run had 11 socket-bind
  permission failures in the sandbox (116 passed); the full rerun with local
  loopback access passed. No production receiver or HA restart was involved.

Future sessions: replace this handoff with verified progress and the next
unfinished task as part of each substantive change. Do not repeatedly advance
review dates without doing the investigation or documenting the blocker.

## Adopted direction - 2026-09-13

The user approved moving forward with a trustworthy, understandable home that
reduces household effort while preserving human control. VISION_ROADMAP.md is
the authoritative direction and execution order. Older deployment snapshots
below are historical, not current live-state assertions.

Immediate priority: verify review-to-observer-version provenance, then gather
prospective evidence and build a server-side shadow trial. The local TV browser
rehearsal is not a live control. User-selected target brightness is 11%; no
device-action enablement, restart or broader control is authorized by this
roadmap adoption. Preserve the existing stricter advancement gates, including
overall calibration error at most 10 percentage points. Suggestion acceptance
is usefulness feedback, never a substitute for accuracy.

## Verified deployment status — 2026-08-24

- The private Mac mini receiver is running the diagnostics return path from
  commit `87a85d0`, bound only to loopback behind the existing private HTTPS
  route. BriefDash remains on its separate existing route.
- Newark Home Assistant is running with
  `sensor.home_context_signal_diagnostics` Healthy on schema 5, zero issues,
  local-only processing, and AI Actions OFF.
- The live `home-command/context` view contains a read-only signal diagnostics
  panel plus a persistent `Last recorded feedback` receipt directly beneath
  Confirm / Wrong / Unsure. Desktop and responsive-mobile QA passed.
- The latest Confirm was recorded as Active / Working at 88% in Office;
  confirmations total 32. The private aggregate review remains below the
  Phase 4 advancement gates, so device-capable actions remain locked.
- The Home Context feedback section now shows a read-only freshness warning
  beside Confirm / Wrong / Unsure. Ratings are identified as eligible only
  when `sensor.home_context_observer_age` is 10 minutes or less; stale presses
  remain auditable but are explicitly not presented as clean accuracy labels.
- The Goals & present state surface was redesigned on 2026-08-24 as a compact,
  renderer-safe Apple-style Markdown card to the right of Unsure. It keeps the
  current activity, mode, room, confidence, observer age, progress toward 50
  scored reviews, the 20-sample/activity target, the <=10% calibration target,
  next likely activity, and the AI Actions safety lock visible without treating
  recorded confirmation taps as scored outcomes.
- Full credential-free rollout evidence, hashes, rollback instructions, and
  the current advancement decision are versioned under
  `docs/operations/`.

## Current system

- **Context helpers:** `home_context_mode`, `home_current_activity`, `home_context_confidence`, `home_context_summary`, `home_next_likely_activity`, `home_context_guest_mode`, `sleep_no_lights`; `ai_context_enabled` (ON), `ai_actions_enabled` (**OFF — safety lock**).
- **Presence:** `sensor.residents_present`; `person.randy` (carried iPhone), `person.kim` (carried iPhone Pro Max via iCloud3), `person.alex`.
- **12 room-occupancy helpers** + `binary_sensor.home_room_presence` + `sensor.home_active_room`.
- **Signals:** `residents_home`, `tv_active` (LG TV only), `music_playing` (music AND TV off), `night_time`, `exterior_door_open`, `recent_arrival`.
- **Observer:** `automation.home_context_evening_observer` — startup, every 5 min, or on any room/signal/door change. Writes only Home Context helpers; never controls devices.
- **Branch order:** Sleeping → Entertaining → Away → Working → Cooking → Watching TV → Listening to Music → Waking → Active → Unknown.

## Work log (most recent first)

### Presence fix (Kim) + iCloud3
- iCloud3 (Apple Find My integration) had failed auth ("Apple Login Failed, trust token expired"); re-authenticated (Apple ID + 2FA).
- `person.kim` had been tracking devices *left at home* (an old iPhone + a watch). Repointed it to her **carried** iPhone Pro Max (iCloud3 tracker) only. Verified she now reads her real location; `residents_present` updates correctly.
- Tradeoff: single-tracker person — accurate for a carried phone, shows away if that phone is off.
- Duplicate-tracker "cleanup": investigated — the stale ones were already gone; the rest are live integration entities (Companion app / iCloud / UniFi) that must be removed at the source, and one (`iot2`) is in use on `person.randy`. Nothing force-deleted. Flag: two Apple integrations (core `icloud` + iCloud3) run in parallel — consider consolidating.

### Sensor audit + door / arrival integration
- Audited all working sensors. Doors were the big untapped category and are now integrated (front, garage-entry, deck + 2 garage covers).
- Built `binary_sensor.exterior_door_open`; observer re-classifies within seconds of a door/garage event; arrival layer (`home_last_entry` → `recent_arrival`) suppresses premature Away for 8 min after an entry-door event.
- Dead ends: no kitchen appliance power (Cooking stays inference), no dining sensor, no house door lock.

### Dashboard
- Full professional redesign — hero status card + 7 logical sections (Home Context · Controls & Safety · Engine Health · Who's Home · Suggestions · Room Presence · Context Signals · Last 24 Hours). Observe-only. Engine-health/stall monitoring added.
- Added a fail-closed signal-diagnostics panel and a persistent visual receipt
  for Confirm / Wrong / Unsure feedback. Both surfaces are read-only and expose
  no repair or device-control action.
- Refined the Goals & present state card into a compact Apple-style status and
  progress surface; the live dashboard was updated through the managed API and
  visually verified with current Home Assistant state.
- Moved Present state into a full-width one-line status strip above the feedback
  controls on 2026-08-24. The adjacent card now contains only Phase 1 progress
  and the AI Actions safety status, reducing vertical density and avoiding
  duplicate state information.

### Phase 4 audit + integration
- Suggestion layer (3 automations): `dynamic_suggestions` (text only), `dismiss_suggestion` (feedback only), `approve_denon_music_lighting` (only device-capable).
- **Safety fix:** the approve automation now requires `ai_actions_enabled` = on. With the gate OFF, pressing Approve records feedback and changes nothing.
- Wired 3 new rooms (Theater/Shop/Basement Landing) into the aggregates → 11 rooms. Added per-person presence.

### TV signal fix
- `tv_active` previously counted the DVR, which reports "playing" ~24/7, so it fired constantly. Now keys off the LG TV only. Also fixed `music_playing`, whose DVR-based guard had been suppressing all music detection.

### Phase 2 — activity vocabulary
- Working (office 5+ min, weekday hours), Cooking (kitchen 5+ min, meal window), Listening to Music (music on, TV off). Dining blocked pending hardware.

### Phase 1.5 / 1.6 + earlier
- Room-level awareness (grew to 11 rooms). Fixed: kitchen presence counted as family room; office presence didn't register. Sleep corroborated by a "still human" mmWave target (manual `sleep_no_lights` remains authoritative).
- Optimization: eliminated confidence flapping, DRY refactor to derived helpers, evidence-based dynamic confidence, removed junk person entities.
- Repaired an unrelated "House Mode" lighting automation that used `input_select.set_options` (which destroys the option list) instead of `select_option`.

## Known-open items

- Repair a stuck HAI Family Room motion zone (excluded until fixed).
- Two YAML-defined duplicate person entities need manual removal + reload.
- Consider consolidating the two Apple location integrations onto iCloud3.
- Hardware wishlist: dining-room presence, kitchen appliance power, living-room presence.
- Continue Phase 3 feedback until at least 50 reviewed outcomes and all
  calibration, target-sample, precision, signal-health, and drift gates pass.
- Per-person activity attribution; stale-evidence confidence decay; shower +
  laundry detection.

**Safety gate `input_boolean.ai_actions_enabled` remains OFF.** The one
device-capable automation (approve music lighting) is gated behind it.
