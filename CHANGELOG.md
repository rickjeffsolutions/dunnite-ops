# CHANGELOG

All notable changes to DunniteOps will be documented here.

---

## [2.4.1] - 2026-05-30

- Fixed a regression in the detonator lot number validator that was rejecting perfectly valid 14-digit DIN codes — this broke for a handful of customers after the 2.4.0 deploy and I didn't catch it until Monday morning (#1337)
- Post-blast NOx threshold alerts now correctly respect site-level override values instead of always falling back to the global default
- Minor fixes

---

## [2.4.0] - 2026-04-11

- Added shot-hole pattern export to CSV and PDF; the PDF layout still isn't perfect on wider burdens but it's good enough to hand to an MSHA inspector without embarrassment (#892)
- ANFO mix ratio history now shows a 90-day trend chart per magazine location — been meaning to add this for a while and finally got around to it
- Improved load time on the compliance dashboard when you have more than ~300 blast events logged; was getting sluggish and a customer in Nevada finally complained loudly enough (#441)
- Performance improvements

---

## [2.3.2] - 2026-01-28

- Patched an issue where the initiation system checklist wasn't saving the "verified by" field under certain conditions — not sure exactly how long this was broken, but it's fixed now
- Updated the MSHA Part 57 reference codes in the violation tagging screen to reflect the 2025 revision; a few subcategories had been renumbered and we were mapping them wrong

---

## [2.2.0] - 2025-08-14

- First pass at multi-crew support — you can now assign blast events to named crews and filter the inventory log by crew, which should help larger operations that were hacking around this with the notes field
- Detonator lot tracking now flags when a lot number spans more than one supplier shipment, which apparently happens more than I realized and can matter for post-incident traceability (#817)
- Reworked the NOx monitoring import to handle the export format from the newer Casella and Aeroqual data loggers; the old parser was choking on their updated CSV headers
- Minor fixes and some internal refactoring that users won't notice