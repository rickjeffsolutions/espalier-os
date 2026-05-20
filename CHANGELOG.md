# CHANGELOG

All notable changes to EspalierOS will be noted here. I try to keep this up to date but no promises.

---

## [2.4.1] - 2026-04-30

- Hotfix for the cordon arm sync bug that was causing phantom spur positions to appear after a sensor reconnect — turns out this was a race condition in the frost calendar polling loop (#1337). Sorry to anyone who pruned based on bad data.
- Bumped degree-day accumulation API timeout from 8s to 20s because apparently some regional endpoints are just slow and we were failing silently

---

## [2.4.0] - 2026-03-12

- Rewrote the pruning schedule generator to properly weight canopy vigor scores against varietal training style — the old logic was basically ignoring vigor for VSP-trained blocks which is embarrassing in retrospect (#892)
- Soil moisture sensor thresholds are now configurable per-block instead of being a global setting. Should have been this way from the start.
- Added Grenache and Mourvèdre to the default spur spacing profiles
- Performance improvements

---

## [2.3.2] - 2025-11-03

- Fixed a crash when importing fruit wall layouts with more than 64 cordon arms per row. Nobody mentioned this was a real scenario until it was (#441)
- Minor fixes to the frost calendar UI — date ranges were rendering wrong in certain timezone configurations, classic
- The degree-day chart on the block detail view now actually reflects the selected season instead of always defaulting to the current year

---

## [2.2.0] - 2025-08-19

- First pass at automated pruning window recommendations — pulls from regional frost calendars and cross-references accumulated degree days to give you an actual date range rather than "sometime in late winter." Still rough around the edges but usable.
- Wired up soil moisture sensor sync to the block-level canopy vigor scoring pipeline so the two systems are finally talking to each other
- Minor fixes