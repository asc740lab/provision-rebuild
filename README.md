# Make Tax Provision Fun

A free practice game from ASC 740 Lab. Build one full ASC 740 provision, one worksheet at a time. Each worksheet has to tie out before the next one unlocks.

Play as a **domestic** company (5 worksheets) or **multinational** (7 worksheets).

1. TI calculation (classify permanent and temporary items, tie to taxable income)
2. Current tax (state, NOLs, credits, payments)
3. Deferred taxes (applicable tax rate, NOL asset, deferred expense)
4. Stat to GAAP (multinational only: local statutory income, local current and deferred tax)
5. Foreign operations (multinational only: branch, CFC, NCTI, total provision and ETR)
6. Rate rec (ASU 2023-09 categories)
7. TARF (income tax account rollforward, with a trial balance review)

Cases are seeded and shareable: `#case=N&lvl=easy|medium|hard&scope=dom|multi`. Progress saves in the browser. Night mode follows the device.

## Levels

| | Easy | Medium | Hard |
|---|---|---|---|
| Worksheet 1 items | 6 | 8 | 11 |
| NOLs | one post-2017 | adds a pre-2018 NOL with a section 382 limit | adds a second pre-2018 layer |
| Research credit | no | yes | yes |
| Rate rec | one line per permanent item, no categories | adds categories | adds a state rate change and a branch valuation allowance (multinational) |
| Deferred taxes | one state rate | one state rate | state rate change enacted this year, remeasure the beginning balance |
| Trial balance errors in TARF | 1 | 1 | 2 |

## Free to use and adapt

MIT license (see LICENSE). Download it, change it and make your own version. Please keep the copyright line.

## Simplifications

Practice data only, not tax advice. NOL applied to domestic income only; no branch deferred taxes; no state modifications; one branch, one CFC; fictional country archetypes. Confirm 2026 high-tax exclusion availability before relying on that step.

## Deploy

Upload `index.html`, `sw.js`, `manifest.webmanifest`, the icons, `README.md` and `LICENSE` to the repo root and enable GitHub Pages. Bump `VERSION` in `sw.js` on each release.

## Release notes

### v25

- CFC question: no longer says "only". The CFC earns all its income in Country X with no U.S. business, and the answer is inclusions such as NCTI and subpart F.
- Service worker cache: provision-v25.

### v24

- Worksheet 3: the beginning net DTA/(DTL) is broken out into the temporary difference DTA/(DTL) and the NOL DTA, in the givens and in the deferred expense question.
- Service worker cache: provision-v24.

### v23 (review of v22)

- Rate rec categories follow ASU 2023-09: the categories from changes in tax laws or rates through nontaxable or nondeductible items cover U.S. federal items only. The state rate change line now goes in state and local income tax, and the CFC nondeductible expenses and the permanent GAAP adjustment go in foreign tax effects only.
- The rate change explanations now depend on whether the beginning balance is a net DTA or a net DTL.
- The state rate change is stated as enacted this year and effective for this year, which matches current state tax at the new rate.
- Service worker cache: provision-v23.

### v22

- Fixed a double period in the "Federal tax after credits" explanation.
- Zero now reads as 0 or $0 in sentences and arithmetic (a dash remains only in table cells).
- Rate rec intro grammar on Easy.
- Local rates for the foreign subsidiary are 7.5%, 9%, 10%, 12.5%, 20% and 25%. The 0% case is gone, so Worksheet 4 always has something to compute, and most cases run the full NCTI steps.
- Rate rec shows one line per permanent item from Worksheet 1 instead of one combined line, so the rate rec grows with the level.
- Hard: the blended state rate changes during the year. Worksheet 3 adds the rate and the remeasurement of the beginning balance, and the rate rec adds a state rate change line (effect of changes in tax laws or rates).
- TARF: a distractor no longer repeats the tax type of a trial balance error in the same case.
- Added LICENSE (MIT). Service worker cache: provision-v22.

### Earlier releases (v4 to v21)

- Chapters became worksheets, and the rate rec and TARF became standalone worksheets.
- Stat to GAAP redesign, NOL layers with section 382, branch and CFC steps (NCTI, section 78, section 250, foreign tax credit limit, valuation allowance).
- Domestic or multinational scope, saved cases, personal best times, night mode, Start fresh.
- Wording passes for plain, generic terminology (DTA (DTL), deferred income tax expense (benefit), ETR, local statutory rate), renamed to Make Tax Provision Fun.
