# Components design, December 2026 (#172)

Design produced with Claude Design from the brief of issue #172. It is the visual reference of the child issues #219 to #227.

- `components.dc.html`: the design canvas (needs `support.js`; fonts load from Google Fonts, so it is not readable offline). Open it in a browser.
- `shots/`: one capture per section, for viewing without opening the canvas.
- `uploads/`: the maintainer's annotated picks (timeline 03A, agenda 05A).

| Capture | Section | Child issue |
| --- | --- | --- |
| `00-foundations` | palette, type scale, spacing | all |
| `01-stats` | key figures (variant 01A) | #219 |
| `02-compare` | comparison (02A) | #222 |
| `03-timeline`, `04-bars`, `05-agenda`, `06-checklist`, `11-layers` | list structures | #220 |
| `07-exercise-lab` | exercise and lab popup | #221, #223 |
| `08-terminal`, `09-device-frame`, `10-logos`, `12-badges`, `13-statement` | small dressings | #224 |
| `14-people` | team cards (study) | #226 |
| `15-animations` | count-up, stagger, hover | #225 |
| `16-contrast` | computed WCAG ratios | all |
| `17-not-built` | what we would not build | #172 |
| `18-deck-three-themes` | a deck in three themes | #172 |

Decisions taken when reading the design: key figures use the sober variant; surface, line and secondary-text tokens are derived at the point of use (no new public token); admonitions are restyled with the palette (#221); badges use the inline code syntax `` `info: Beginner` ``.
