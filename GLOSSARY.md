# Telescope glossary

The project's shared vocabulary. Use these terms in code, tests, specs and tickets. Specs live in
`plans/`, tickets in `issues/`.

- **Lesson** — the authored MDX page for a constellation (sections: an epithet heading,
  Mythology or History, Notable stars, How to find it). A constellation *has a lesson* when its
  MDX file exists in the constellation content folder.
- **Draft lesson** — a lesson produced by the lesson-drafting script. It is an ordinary lesson
  file once merged; the review PR is the only record that it began as a draft.
- **Fact sheet** — the catalog-derived facts for one constellation (brightest stars, Messier
  objects, season, hemisphere) that a draft is grounded in and checked against.
- **Observer** — the viewer's location (lat/lng, optionally zip/city/state), saved in the
  browser and, for signed-in users, in user settings.
- **Virtual time** — the time the sky map is currently showing, driven by the time controller.
  It is not necessarily the wall-clock time.
- **Tour** — a hand-written route through the sky: five to seven stops, a tour window, and
  short per-stop commentary, in one file under `content/tours/`. See `plans/v4-guided-tours.md`.
- **Stop** — one point on a tour: a constellation, a named star, or a Messier object (never a
  planet, the Sun or the Moon, which drift). Has its own heading and commentary.
- **Tour window** — the part of the year (e.g. Dec–Mar) in which a tour is meant to be seen.
- **Tour time** — the earliest evening (Sun below −12°) within the tour window at which every
  stop is above 20° from the observer. Starting a tour sets the virtual time to it; the
  observer is never changed. A tour has no tour time from a location where some stop never
  gets that high (parts of Alaska, for example), and can't be started there.
- **Night-of date** — the date of the evening a tour time belongs to, used in labels because
  an evening instant can fall after 12am on the next calendar date.
