# Japan Lanchester Location Screening Pack — Report (2026-12-18)

Every number in this report is measured from official Japanese statistics in
the accompanying files. Sources and licences are in `source_ledger.csv`;
formulas are in `data_dictionary.csv`. Nothing here is a forecast, and
nothing here promises that a location will succeed. This pack measures one
thing well: **how many counted competitors already sit in each municipality,
relative to the people who live there** — the ground a small entrant would
have to fight on.

## 1. The Lanchester idea, translated honestly

Lanchester's laws describe combat between forces; the small-force lesson
usually drawn from them is to avoid the strong opponent's chosen ground and
concentrate on a narrow local front where the local balance is favourable.
Translated to location choice, that means: do not ask "where is Japan's
biggest market?" (the strong already hold it). Ask "where is the resident
population holding up while the counted competitor density is still thin?"
That is a screening question, and it can be answered from official counts.

Two warnings belong at the front, not in a footnote:

- **Establishment counts measure the number of competitors, not their
  strength.** One large store and one kiosk each count once. Sales, floor
  space, brand and rent are not in these counts.
- **Low density can mean thin demand, not open ground.** A commuter town
  whose residents shop and eat in the neighbouring city will show low
  density precisely because spending leaks out. Low density is a prompt to
  investigate the catchment, never proof of unmet demand.

## 2. The national picture (measured)

- Japan's 2025 census population is **122,972,528** in
  **57,324,619** households, down from
  126,146,099 in 2020. Foreign residents number
  **3,461,758**.
- Only **169 of 1,741
  municipalities grew between 2020 and 2025**, but they hold
  32,144,236 people
  (26.1% of the
  population). Growth is concentrated; most of the map is shrinking.
- The 2021 Economic Census counts **4,870,898
  private establishments** nationally (55,700,098
  employees). Of these, wholesale & retail trade accounts for
  **1,178,810** establishments and accommodation &
  food services for **551,905**.
- National competitor density (2021 establishments per 10,000 residents in
  2025): **wholesale & retail 95.86**,
  **accommodation & food 44.88**.
  Using the temporally closer 2020 population instead gives
  93.45 and
  43.75; both denominators are in the
  CSVs so you can choose.
- The median municipality is more crowded than the national figure for
  wholesale & retail (107.8 per 10,000)
  because large cities pull the national average down. The middle spread is
  wide: the 10th–90th percentile range across municipalities is
  63.0–165.8 for wholesale & retail and
  25.3–105.2 for accommodation & food.
  That spread is the screening opportunity — and the trap, per the warnings
  above.
- Among municipalities of 10,000+ people, competitor density and population
  change are negatively associated (correlation of log density with
  2020–2025 population change: -0.55
  for wholesale & retail, -0.41
  for accommodation & food, n=1,176). In plain terms, growing
  places tend to have thinner counted density — consistent with new housing
  arriving before shops and restaurants do, and with commuter towns whose
  spending leaks to a neighbouring hub. The data cannot separate those two
  stories; your site visit has to.

## About this free sample

This sample contains all 77 municipalities of Nagano
Prefecture with the full 47-column schema, the matching
1,309 industry-density rows, the Nagano prefecture row,
the data dictionary and the source ledger. The full pack covers all
1,741 municipalities and 47 prefectures, with quadrant
summaries, shortlists and the complete report.
