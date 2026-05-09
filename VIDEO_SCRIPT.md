# NYC FHV Operations Console — 3-minute walkthrough

Recording target: 1440×900 viewport, full screen, no browser chrome distractions. Open `index.html` directly. Cursor visible.

Italic bracketed lines are screen actions; everything else is the spoken script.

---

## 0:00 – 0:15 · Setup

> "I'm the GM for Uber's NYC region. Before standup every morning I open this. It answers two questions: what changed overnight, and where do I act today."

*[Show full dashboard from the top — top bar, KPI strip, time-series visible. Cursor at rest.]*

> "Eleven panels, three reading zones — Today, Diagnose, Act. Built on the FiveThirtyEight Uber FOIL release for July through September 2014, joined to Open-Meteo historical weather."

---

## 0:15 – 0:50 · Today — what changed

> "Top strip — yesterday came in six-point-nine percent above forecast. The amber rule on that card means it broke the eighty-percent prediction band, so the model wants me to look."

*[Hover the "Yesterday vs forecast" KPI to surface the tooltip with actual vs forecast.]*

> "The time-series shows ninety days of real ride counts plus a fourteen-day seasonal-naive forecast. The model is a seven-day seasonal naïve plus linear trend — sigma is shown in the legend. Five anomalies above the band are labeled — US Open opening weekend, World Cup final, fashion-week kickoff."

*[Slow cursor across the time-series, briefly hover one labeled anomaly dot.]*

> "Borough leaderboard, sorted by week-over-week change. Bronx is up twelve percent — small base but accelerating. Brooklyn six. Manhattan is actually down two-and-a-half — that's where I'd dig first."

*[Click the Brooklyn row.]*

> "One click cross-filters the page — chip in the top bar, dashed outline on the row, map dims to Brooklyn zones, the rain panel and tension grid follow."

*[Pause one beat to let the cross-filter visibly land. Click the chip × to clear.]*

---

## 0:50 – 1:30 · Diagnose — where

> "Diagnose section. The map is a stylized cartogram of thirty zones, sized to footprint, colored by week-over-week growth. Manhattan core is green, Coney Island is red."

*[Hover Coney Island circle — tooltip with current vs prior, WoW delta.]*

*[Switch the map toggle to "Rain elasticity".]*

> "Same map, recolored by rain elasticity — how each zone's daily ride share moves with each ten-millimeter increase in rainfall. Computed as ordinary-least-squares regression on the full six-month window with day-of-week controls. Manhattan zones come out positive — riders flee the subway in rain. Outer-borough zones go negative — leisure trips just don't happen in heavy weather."

*[Move to the heatmap. Hover a Friday-evening cell.]*

> "Hour by day-of-week heatmap, real averages from the last thirty days, deltas versus the prior thirty. Friday and Saturday late nights are the strongest cells — that's where the demand is showing up."

*[Toggle "Δ vs prior 30d" → "Δ vs forecast", briefly.]*

---

## 1:30 – 2:30 · Act — what to do

> "Act section. Pricing × supply tension grid — sixteen featured zones, color-coded by status. Surge multiplier is the fill, driver-pay status is the border."

*[Cycle the time-band toggle: PM peak → Late.]*

> "PM peak is mostly aligned. Switch to Late — Coney Island and Bay Ridge flip to underpaid, red border. That means surge is high but the driver bonus hasn't followed. Riders are going to wait, drivers are going to make less than they should."

*[Hover one underpaid tile to show the diagnosis tooltip ("raise driver pay").]*

> "Incentive ROI — last seven days of quest spend versus incremental rides. Two quests are flagged cut: Queens Sunday afternoon at twenty-seven dollars per incremental ride against a ten-dollar target, and the Staten Island weekday baseline at twenty-seven against fourteen. The recap row at the bottom says I can reclaim about thirty-six thousand dollars a week by cutting those."

*[Briefly hover one "cut" badge.]*

> "Weather playbook — real Open-Meteo forecast for the day after the dataset ends, pinned as if today is October first. Storm window shaded blue, post-storm bounce shaded green. The bottom row of recommendations is the playbook: pre-stage Brooklyn driver bonus, suspend the Coney Island rider promo, surge for the ninety-minute pent-up window."

*[Click "apply" on the Brooklyn pre-stage recommendation.]*

> "Apply queues the action — that's it. One click, one decision."

---

## 2:30 – 2:55 · Innovation — outside data

> "The strongest panel for innovation is rain elasticity by zone. This is the one place I'm leaning hardest on outside data."

*[Move cursor to the Rain Elasticity panel on the right.]*

> "Six months of daily zone-level ride counts joined to Open-Meteo daily precipitation, OLS with day-of-week dummies, coefficient of precipitation per ten-millimeter increment. Three buckets: rain-positive zones — raise prices in rain. Weather-immune — ignore. Rain-negative — suspend rain promos. The recommendations come straight from the sign and magnitude of the coefficient. So the panel isn't a chart, it's a list of things to do."

*[Hover Upper East — tooltip shows +11.9% per +10mm and the recommendation.]*

---

## 2:55 – 3:00 · Close

> "Three reading zones, eleven panels, one decision per panel."

*[Brief pan back to the top of the page.]*

> "Thanks."

*[End.]*
