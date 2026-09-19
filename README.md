# Evony Resource Advisor

A browser-based gathering and production planner for **Evony: The King's Return**.

Model any number of gathering marches across all four field resources — Food, Lumber, Stone
and Ore — set targets, and see when you'll actually hit them.

**Live site:** https://warden-cmyk.github.io/evony-resource-advisor/
**Part of:** [Evony Tools](https://warden-cmyk.github.io/evony-tools/)

Plain HTML, CSS and ES modules. No build step, no backend, no framework, no tracking, no
data leaves your browser.

## Features

- **Any number of marches.** Add or remove gathering marches freely — there is no fixed
  count. Each march has its own enabled/disabled state, resource, tile level and gathering
  rate.
- **Simple mode** covers the common case: one resource, tile level and rate per march for
  the whole forecast.
- **Advanced mode** gives each march multiple time-of-day schedule segments (for example
  Food 00:00–12:00, then Lumber 12:00–24:00), each with its own resource, tile level, rate
  and duration. Segments that cross midnight are supported, and overlapping segments within
  a march are detected and flagged rather than silently double-counted.
- **Repeat patterns.** A march can run every day, every N days, weekdays only or weekends
  only — for marches you don't run every single day.
- **Forecast horizons** from one hour to multiple days, or a custom duration.
- **Four independent resources.** Enter current balances, optional targets and city
  production per hour for Food, Lumber, Stone and Ore. Gold and Gems are not field-gathering
  resources and are not modelled.
- **Gathering bonuses** for General, General Gear, Subordinate City and Monarch Talent. All
  four are extra-resource-*yield* bonuses; none of them affect gathering speed.
- **Forecast results** show current amount, gathered amount, city production, ending
  balance, target, shortfall and whether each target is reached — plus the overall
  **limiting resource** (the largest unmet shortfall) and a **goal completion estimate** for
  each target.
- **Gathering Plan summary** table above the march cards, so the whole schedule is auditable
  at a glance without opening every card.

## Usage

Open the [live site](https://warden-cmyk.github.io/evony-resource-advisor/), or clone the
repository and serve the folder locally:

```bash
git clone https://github.com/warden-cmyk/evony-resource-advisor.git
cd evony-resource-advisor
npx serve .          # or: python3 -m http.server 8000
```

Then open the printed URL in a browser. The app uses ES modules, so it must be served over
HTTP rather than opened directly from the filesystem.

State is held in memory only and resets on page reload.

## Modelling assumptions

- Tile capacities cover levels 1–18 and are used for all four resource types.
- Forecasts assume a march can move straight to another tile of the same level as soon as
  one is cleared (continuous back-to-back gathering); tile respawn delay and travel time are
  not modelled. The **March downtime %** input (default 0%) lets you discount this if it
  doesn't match your experience.
- Advanced-mode schedule segments are assumed to repeat every 24 hours for forecasts longer
  than one day.
- A repeat pattern is applied as an average active-day fraction across the forecast window
  (for example "every 2 days" halves that march's contribution) rather than a day-by-day
  calendar simulation.
- The goal completion estimate is a straight-line projection at the configured average daily
  pace. It does not account for future changes to bonuses, tile availability or your
  schedule.

## Project structure

```
index.html                  Page shell and panel containers
css/styles.css              Tool-specific styles (imports the shared theme)
assets/theme.css            Shared Evony Tools design system
js/app.js                   UI state, rendering and event wiring
js/engine.js                Calculation engine (pure functions, no DOM)
js/tiles.js                 Tile capacity data (levels 1–18)
tests/run-tests.mjs         Node test suite for the engine
.github/workflows/          GitHub Pages deployment
```

## Development

There is no build step. Edit the files and reload the page.

`js/engine.js` and `js/tiles.js` contain pure functions with no DOM access, so the browser
app and the test suite run against exactly the same code.

## Tests

```bash
npm test          # or: node tests/run-tests.mjs
```

The suite requires Node 18 or newer and no dependencies. It covers all four resources,
varying and non-sequential march counts, mixed resources/rates/tiles/durations,
multi-segment and midnight-crossing schedules, schedule-conflict detection, repeat patterns,
goal-completion estimates, city production, all four gathering bonuses,
current/target/shortfall/limiting-resource logic, disabled marches, duration formatting and
invalid-input handling.

## Deployment

The site is static and deploys to GitHub Pages from the repository root via
`.github/workflows/deploy-pages.yml` on every push to `main`. The workflow runs the test
suite before publishing.

## Contributing

Issues and pull requests are welcome. Please run `npm test` before opening a pull request,
and keep calculation logic in `js/engine.js` (pure and testable) rather than in the
rendering layer.

## Disclaimer

This is an unofficial community planning tool. It is not affiliated with, endorsed by or
sponsored by TG Inc. or the developers of Evony: The King's Return. Figures are estimates
based on the values you enter.

## License

Released under the [MIT License](LICENSE).
