# Audit a game screen by the decision the player came to make

## Incident • 2026-12-28

An army on the campaign map had a full sheet. It repeated its route, gave an old order a button as prominent as a live command, and made the routine option to change destination look urgent. The same card showed training as stars and rank text, alongside streaks on every row. A small popover would have hidden the roster and the effects that matter when the player assigns a new commander or detaches troops. We kept the full sheet and changed what earns space on it.

## Before editing

1. Trace each entry from play, including the same screen opened from a map marker, overlapping markers, a report, a tutorial, a keyboard shortcut or a resumed save. State what should happen on back, cancel, confirm and stale selection. Write down the selection, camera, list position or pause state that must survive the trip.
2. Record a reproducible baseline. Use the same save, language, viewport, mode and timing on both sides. Mark fixtures and distinguish emulation, physical devices and design studies.
3. Inspect existing actions, state transitions, calculations, components and tutorials first. Extend the owner of the rule. Add a surface only when the existing flow cannot answer the decision.
4. Write a short plan for each family. Record the entry, player question, evidence needed, permitted action, things to remove, and a concrete acceptance check. Address wrong outcomes, unsafe actions and broken return paths before visual density.

## Information hierarchy

- Keep identity, present composition and outcome visible together when comparing units. Pair portraits, unit insignia and skill art with short labels. Display each state once. Rank stars can stand for training. A distinct win streak belongs in detail if it changes a calculation.
- Explain active effects with their actual cause, scope and amount. Separate applied values from forecasts, locked skills and past costs. Derive the preview and the commit from the same rules. Never convert an example bonus into a game rule.
- Let a known map location or army name perform navigation. Reserve a return arrow for going up a level and a close mark for dismissal. Use the entry context, not a hard-coded favorite parent.
- Emphasize the pending choice, exception or danger the player can act on. Routine redirects stay quiet. Give a selected candidate a persistent shape or label. Pair warnings with numbers or words. Motion is optional and may be suppressed.
- Keep illegal commands out of routine rows. Explain a missing prerequisite near the relevant decision if the player can fix it. Show origin, cost, destination, remaining resources and a warning before a consequential transfer. Do not charge, write or advance time on inspection or cancel.
- Reuse controls the player already knows. In an army whose soldiers belong to their officers, detach the officer and intact company. Preserve position, ration balance and unique equipment. Lock recruitment and troop conversion to the authorized phase.

## Verify and deliver

Build a route inventory from the shipping target. Inspect generated action names separately. Static registration is evidence of a possible route only. Exercise the route by normal input and record the actual destination. Test an empty list, a crowded list, an unavailable command, a low-resource warning and cancel followed by reopen. Verify the action commits once, survives reload and cannot duplicate resources. Check compact landscape, rotated shell, scroll reachability and the normal renderer. Include physical-device gaps in the handoff.

Use a paired report with the exact baseline and candidate versions, step-by-step entry, matched images, changed decision and test evidence. Label a new state with its real predecessor or show the new state alone. Record unchanged screens with a reason. Keep private saves, screenshots and credentials out of the shared knowledge repo.
