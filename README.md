# NICET III Special Hazards Practice Exam

Practice app for NICET Special Hazards Systems Level III, built like the ENSLD, ISSAP, AZ-900, and NGFW apps. Weighted to the updated content outline (exams released Nov 2, 2026).

| Domain | Outline weight | Bank | Per full exam |
|---|---|---|---|
| 1. Inspection, Testing, and Maintenance | 1-10% | 19 | 5 |
| 2. Repair and Recharge | 5-15% | 25 | 9 |
| 3. Installation | 5-15% | 25 | 9 |
| 4. System Design | 25-35% | 65 | 27 |
| 5. System Configuration | 21-31% | 55 | 24 |
| 6. Work Management | 9-19% | 32 | 13 |
| 7. Safety | 1-10% | 16 | 4 |

- **Full exam**: 91 questions, 200 minutes, like the real one. NICET style by default: timed, move back and forth, flag, scored at the end. Switch to Study for no timer and answers as you go.
- **Calculations**: 35 worked problems (halocarbon and inert gas quantities, altitude correction, CO2 local application, foam tank and seal protection, high-expansion foam, batteries, voltage drop, ASD ports, CPM schedules).
- **5-question test, quick practice, domain drills, missed questions**: 5, 10, 20, 50, or all, unseen first.
- Offline PWA with backup/restore of progress.

References the exam is built on: NFPA 11 (2024), 12 (2022), 72 (2022), 76 (2024), 2001 (2022) in the test center, plus AIA A201-2017, NFPA 17/17A/25/55/70, and OSHA 1910 as study references.

## Files

- `index.html`: the app
- `bank/d1.js` to `bank/d7.js`: questions (`{id, d, c, q, o, a, e}`; `c:1` marks calculation items, `a` is an array of correct option indexes, match items use `t:"m"`, `items`, `cats`)
- `sw.js`, `manifest.webmanifest`, `icon-*.png`: offline support and install

Host with GitHub Pages (Settings > Pages > deploy from branch `main`, root).

Questions are original study material, not exam dumps. Check anything critical against the code books.
