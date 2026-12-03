# Visual lens: interaction, state and motion

## Purpose

Review controls, state completeness, feedback and motion as user-visible behaviour. Motion is admitted only when it serves a named purpose at an appropriate interaction frequency.

## Triggers

Load for authored motion in a build, or when Review includes controls, forms, stateful navigation, dialogs/popovers, async/data states, keyboard paths, carousels, animation/transition work, or unclear affordance or feedback.

## Required context

Use real browser interaction, accessibility tree, current mechanical findings, surface goal, established design authority and the frequency/context of affected actions. Evidence must name the control/action/state and viewport.

## Outputs and handoff

In Review, report findings only. Inventory meaningful controls and reachable loading/empty/error/partial/degraded states; test affordance, hover/pointer feedback where relevant, active acknowledgement, keyboard/focus, disabled reasons, async duplicate-submit prevention, success/failure feedback, overlay Escape/focus return and mobile touch behaviour. For routed motion work, record the purpose/frequency decision and any deliberately rejected motion opportunity in run evidence so a later pass does not re-propose it without new evidence.

## Authority boundary

This leaf owns experiential interaction/state/motion judgement. Exact source semantics, contrast, viewport and target measurements remain mechanical evidence. Existing project motion tokens and the brief outrank generic timing heuristics. Do not turn upstream framework-specific prescriptions into universal bans.

## Failure behavior

If an interaction or state is unreachable, report it as unverified. Leave purposeless motion instant. High-frequency or keyboard-driven actions default to instant or near-imperceptible feedback. For reduced motion, remove or soften spatial movement while preserving clear state and feedback. Instant changes or gentler colour or opacity changes can carry the meaning.

## Evaluation hooks

Motion purpose must be one of feedback, spatial continuity, state indication, preventing a jarring change, explanation, or rare delight. Treat frequency as a pressure toward less motion: repeated/high-frequency actions should be fastest/subtlest; occasional overlays may use standard motion; rare explanatory moments may carry more.

When the direction earns expressive motion, author one focal moment. Keep supporting states quiet and content visible by default. Avoid repeating the same entrance across sections.

Use project tokens first. Treat these ranges as review heuristics:

| Use | Typical duration |
| --- | --- |
| Button feedback | 100–160 ms |
| Small popover | 125–200 ms |
| Dropdown or select | 150–250 ms |
| Larger modal or drawer | 200–500 ms |
| Rare authored focal entrance | 500–800 ms |

Motion above about 300 ms needs a reason. Retarget rapid repeats from the current state. Keep gestures interruptible, connect anchored transitions to their trigger, and preserve continuity on exit.

Blocker: broken primary control, inaccessible keyboard path, focus trap, silent destructive failure or motion that prevents task completion. Quality: unclear affordance, missing feedback/state/recovery, non-interruptible dynamic UI, or unjustified distracting motion. Polish: local timing/transition refinement.

## Source provenance

Adopted local method slices: `emilkowalski/skills` at revision `d23d7f88a2e21c9e4b1418c7abe420f5c1052ba7`, MIT. This is provenance only; the upstream project is not required at runtime.

Design Studio adapts (1) the purpose/frequency gate from `skills/improve-animations/SKILL.md`, (2) bounded timing/interruptibility heuristics from `skills/animate/SKILL.md`, and (3) concise evidence for rejected animation opportunities. Values are contextual review ranges, not framework-specific prescriptions. No upstream animation toolchain is vendored.

From `pbakaus/impeccable` at revision `1eda166070263196764cdbe838a2ad66c1522179`, Apache-2.0: `craft-floor.md` and `animate.md` for one focal moment, rare entrance timing and gentler reduced motion. Existing interaction guidance continues to govern routine transitions.
