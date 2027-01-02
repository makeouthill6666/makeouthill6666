# Daeyeong Kim

Logistics student at Inha University, Korea, with a double major in Fashion Design & Textiles.
I test supply chain ideas with data and build small web tools, using AI coding tools such as Claude Code.

**Interests:** inventory and demand planning · model evaluation · Three.js · developer tools

## Projects

### Supply chain and data

**[strawberry-ca-quality](https://github.com/makeouthill6666/strawberry-ca-quality)** · Python, pandas, scikit-learn, LightGBM, XGBoost

Predicts how strawberries keep in controlled-atmosphere sea freight.
It started as an award-winning contest project that reported R² of about 0.99. I later re-tested it and found that the score came from randomly splitting synthetic rows.
Leaving out one published measurement at a time gives about 0.90 for firmness, and gas mixes the model has never seen reach 0.55 to 0.70 at best. The repo documents what the data can and cannot support.

**[sea-route-risk](https://github.com/makeouthill6666/sea-route-risk)** · Python, NumPy, A* search · [Demo](https://makeouthill6666.github.io/sea-route-risk/)

Compares the Suez and Cape of Good Hope routes from Busan to London by distance, fuel, ship hire, canal dues and war risk premium.
You can change the departure date, speed, weather and premium. For a 24,000 TEU ship, the Cape becomes cheaper for the carrier once the premium passes about 0.15% of hull value, or 0.3% when the port time of whole round trips counts.
It started as an award-winning contest project. Rebuilding it, I found an error in the original cost table that reversed the conclusion.

**S&OP simulation (The Fresh Connection)** · team leader, supply chain role · 2025.10 ~ 2025.11

Set safety stock for 5 raw materials and 6 finished products, and checked each team proposal against the KPI reports.
Raw material stock fell from 4.4 to 3.4 weeks while availability rose from 96.0% to 99.5%. Cutting finished goods too far lowered service level from 97.1% to 92.1%, so we rebuilt part of the stock.

### Tools

**[subtitle-notes](https://github.com/makeouthill6666/subtitle-notes)** · Python CLI

Turns public YouTube subtitles into readable Markdown notes. Cleans caption noise, skips finished videos on a re-run, and logs why each failure happened.

### Web 3D

| Project | What it does | |
| --- | --- | --- |
| [three-anime-sky-water](https://github.com/makeouthill6666/three-anime-sky-water) | Anime-style sky, cloud and water shaders for three.js, importable one at a time | [Demo](https://makeouthill6666.github.io/three-anime-sky-water/) |
| [neon-rain-alley](https://github.com/makeouthill6666/neon-rain-alley) | A rainy neon alley with wet reflections and GPU rain that lowers its quality on slow devices | [Demo](https://makeouthill6666.github.io/neon-rain-alley/) |
| [tiny-planet-town](https://github.com/makeouthill6666/tiny-planet-town) | A walkable toon-shaded planet with a town generated from a seed | [Demo](https://makeouthill6666.github.io/tiny-planet-town/) |

All six repos above have automated tests that run on GitHub Actions.

## Open source

Pull requests to [toss/es-toolkit](https://github.com/toss/es-toolkit), in review:

- [#2327](https://github.com/toss/es-toolkit/pull/2327) skip an own `__proto__` key in `sortKeys`, `zipObject` and `flattenObject`
- [#2329](https://github.com/toss/es-toolkit/pull/2329) treat sparse array holes as `undefined`, like lodash, in the compat array functions

## Skills

- **Data:** Python (pandas, scikit-learn, LightGBM), SQL (SELECT, JOIN, GROUP BY), Excel
- **Web:** JavaScript, Three.js, Vite, GitHub Actions, built with AI coding tools
- **Supply chain:** safety stock, S&OP, SCOR, QGIS
- **Languages:** Korean, English (OPIc IH)

## Awards

- Top Excellence Award, The Korean Society of Management Consulting, 2025 Fall Conference Student Competition: supply chain risk study using generative AI · 2025.11
- Excellence Award, Sejung Group, 2nd Logistics Technology Contest: strawberry quality in sea freight · 2025.08
- Encouragement Award, The Korean Society of Supply Chain Management (KSCM), 15th Industrial Application Project Competition: ship routes with geopolitical risk · 2025.05
- Grand Prize, Logistics 4.0 Academic Festival, Inha University: returns collection network · 2025.01

## Background

- Inha University, Asia-Pacific Logistics and Fashion Design & Textiles · 2021.03 ~ now, on leave until 2027.09
- K-Software Empowerment Bootcamp, 640 hours of Python, data structures and databases · 2023.12 ~ 2024.08
- E-LOG, Inha logistics society · 2024.09 ~ 2025.12

Happy to talk about supply chain data, Three.js or building with AI. Open an issue on any repo.
