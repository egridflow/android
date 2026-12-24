# EGridFlow for Android

Power systems editor and analysis for Android. Draw a single-line diagram of a substation or network, then run load flow, contingency, short circuit and sensitivity studies on your phone or tablet.

[Get it on Google Play](https://play.google.com/store/apps/details?id=com.circuitworkbench.egridflow) · [Help](https://egridflow.github.io/android/help/) · [Community](https://github.com/egridflow/android/discussions) · [Privacy policy](https://egridflow.github.io/android/privacy.html)

## Features

**Diagram editor**
- Single-line diagrams with buses, external feeds, loads, breakers, disconnectors, fuses, reclosers, lines, HVDC links, two- and three-winding transformers, generators, batteries, inverters, shunts, SVCs and STATCOMs.
- Node-breaker topology: open and close switches to study a switching state.
- Symbols in your choice of standard, light and dark themes, grid and snapping.
- Files are plain-text `.sld` XML, one element per line, so Git diffs and merges stay small.

**Analyses**
- **Load flow:** Newton-Raphson, reactive limits, flat start, loading against rating tier A, B or C.
- **Contingency analysis:** N-1 and N-2 outages, ranked by severity, with new and worse violations told apart from those already in the base case. Lost power can be made up by the slack bus, or shared by participation factor, rated power or headroom.
- **Short circuit:** Basic, IEC 60909-0 (maximum and minimum) and IEEE C37.010; three-phase, single line to ground, line to line and double line to ground faults, with fault impedance.
- **Sensitivity analysis:** DC transfer factors (PTDF), outage flows and factors (LODF) and transfer factors after an outage (OTDF).

Results appear as badges on the diagram and as a summary and sortable tables in the Results tab. Results are marked out of date when you change the diagram.

**Files and Git**
- Folders, recent and starred files, open from any storage provider.
- Git repositories: clone over HTTPS, edit, commit, pull and push. Access tokens are stored encrypted. Export and import your repository list between devices.

## Editions

| | Free | Pro |
|---|---|---|
| Load flow, contingency analysis | Up to 30 buses | Any size |
| Short circuit, sensitivity analysis | 30-day trial | Yes |

Pro is a one-time purchase in Google Play after a free 30-day trial that starts the first time you need it. It is not a subscription.

## Documentation

The [help](https://egridflow.github.io/android/help/) has two parts: the app (files, editor, analysis wizard, results, Git) and the power framework (every model with its properties and defaults, every analysis with its settings and results, definitions, limits and validation).

## Desktop

EGridFlow is also available as a desktop program built on Eclipse RCP, with the same calculation engine and the same `.sld` files, so a diagram opens on either. The desktop program adds voltage stability, time series, study cases, outage groups and remedial actions, AC sensitivities and result export.

## Feedback

Questions, ideas and bug reports are welcome in [Discussions](https://github.com/egridflow/android/discussions), or write to admin@egridflow.com. For a bug, say what you did, what you expected and what happened, and attach the diagram if you can.

## Limits of the calculations

EGridFlow is a steady-state tool. It is not a dynamic simulator and does not do protection coordination, arc flash or harmonics. Results are only as good as the data, and the calculations have not been compared with commercial programs or with measurements from a real system. The help lists what has and has not been validated. Use the results as an engineer would use any tool: check them.

## License

Eclipse Public License 2.0.
