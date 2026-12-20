# StatusStar

State shown as a small star whose colour and shape both change, alone or inside a pill.

| class | meaning | light | shape |
| --- | --- | --- | --- |
| `is-run` | working, in flight | `sirius` | four-point star, pulsing |
| `is-wait` | waiting on you | `sol` | four-point star in a ring |
| `is-fail` | failed, blocked | `antares` | the star turned 45°, a cross |
| `is-done` | done, merged | `aurora` | a settled disc |
| `is-plan` | planning, to plan | `comet` | a diamond |
| `is-idle` | idle, queued, off | `dust` | a hollow ring |

## Rules

- The star is `aria-hidden`; the state is always also written in words beside it or in the control's label.
- `.si-pill` = star + word, on that state's wash. Use the pill where the state is the point (a session card's header), the bare star where space is tight (a list row).
- `.si-badge` is only ever `sol`: it counts things that wait on the person, nothing else.
- `sol` is the one warm colour in the system. Do not use it for anything that is not yours to act on.
