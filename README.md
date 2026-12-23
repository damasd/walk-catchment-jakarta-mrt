# walk-catchment-blokm



README
 · MD
# How much of the 800 m circle can you actually walk to? A pilot at Blok M MRT, Jakarta
 
> **Finding (preliminary):** On the mapped street network, about **[60]%** of the 800 m circle around Blok M MRT station lies within 50 m of a street that can be reached in a 10-minute walk from the station exits. An ideal street grid reaches about **70–74%** on the same measure.
 
![Blok M walking catchment](outputs/maps/blokm_catchment_map.png)
 
<!-- TODO: replace with your QGIS map export. -->
 
## Why this matters
 
Jakarta's detailed spatial plan (RDTR, Pergub 31/2022) directs higher building intensity to land within 800 m of transit stations, and national guidance links this distance to about a ten-minute walk (Permen ATR/BPN 16/2017). The plan treats this area as a circle. People, however, walk along streets, and around Blok M many routes are long, blocked or unmapped. If the land a station actually serves is smaller than the circle, density and investment may be directed to places riders cannot easily reach on foot.
 
This repository is a pilot for my master's research plan, *The Effective Catchment: How Streetscape Quality Shapes the Land Use That Transit Stations Actually Serve in Jakarta*. It covers the first stage only: the street network, without street quality.
 
## Question
 
How much of the 800 m circle around Blok M MRT station is within reach of a 10-minute walk along the street network?
 
## Data
 
| Data | Source | Date | Licence |
|---|---|---|---|
| Walking network and building footprints | OpenStreetMap, via OSMnx | Downloaded [2026-12-16] | ODbL, © OpenStreetMap contributors |
| Station exits | OpenStreetMap, checked against Google Maps and satellite imagery | Checked [DATE] | ODbL |
 
## Method
 
1. **Network.** I downloaded the walkable street network around the station with OSMnx, using its walking filter and excluding bus lanes (`busway`).
2. **Start points.** The walk starts at the [7] station exits, not at a single station point. Each exit is joined to the nearest street at the point where it meets it.
3. **Reachable streets.** I found the shortest walking distance from the nearest exit to every junction (Dijkstra's algorithm) and kept every street, or part of a street, within 800 m. 800 m equals 10 minutes at 80 m per minute, the speed implied by the national guidance.
4. **Served land.** I counted the land within 50 m of a reachable street (a network buffer, following the "sausage" buffer method of Forsyth et al., 2012) and divided its area inside the circle by the area of the circle.
5. **Possible gaps in the map.** I listed the areas inside the circle with no mapped street within 50 m. Some are large compounds, malls or the bus terminal; others may hide alleys (*gang*) missing from OpenStreetMap. I did not verify them on site in this pilot.
 
### Assumptions
 
| Assumption | Value | Why |
|---|---|---|
| Walking distance | 800 m | Planning radius in the RDTR |
| Walking speed | 80 m/min | 800 m in 10 minutes |
| Strip width | 50 m | My choice, roughly one building plot deep. Forsyth et al. (2012) used 150 m. Tested from 25 to 150 m below |
| Network | Mapped streets that are not private, under construction or bus-only | Roads without sidewalks are included, so the result shows connectivity, not comfort |
 
## Checks
 
**1. Code check on a known answer.** On a very fine square grid, the points within 800 m of walking form a diamond whose area is 2/π ≈ 63.7% of the circle. My code gives 63.4% on a grid with 20 m blocks, and the result approaches 63.7% as blocks get smaller.
 
**2. Yardstick.** Even an ideal grid cannot reach 100%, because walking along streets uses up distance at every turn. On the 50 m strip measure, an ideal grid reaches 74.2% with 20 m blocks and 70.4% with 100 m blocks. I compare Blok M with this range, not with 100%.
 
**3. Sensitivity to the strip width.**
 
| Strip width | Blok M | Ideal grid (20 m blocks) | Difference |
|---|---|---|---|
| 25 m | [ ] | [ ] | [ ] |
| 50 m | [60.2]% | 74.2% | [14.0] points |
| 75 m | [ ] | [ ] | [ ] |
| 100 m | [ ] | [ ] | [ ] |
| 150 m | [ ] | [ ] | [ ] |
 
<!-- TODO: fill from the strip-width cell. Then write one sentence: does Blok M stay below the grid at every width? -->
 
## Results
 
| | Share of the 800 m circle within 50 m of a reachable street |
|---|---|
| Ideal grid (20–100 m blocks) | about 70–74% |
| Blok M, OpenStreetMap | [60.2]% |
 
<!-- TODO: add the breakdown of the missing area:
- reachable: [ ]%
- mapped street nearby, but too far to walk: [ ]%
- no mapped street within 50 m: [ ]% -->
 
[TODO: Two or three sentences in your own words. What does the map show? Where is the land that cannot be reached, and why: large blocks, detours, the bus terminal, the railway, possibly missing alleys?]
 
## Limitations
 
- **Connectivity, not quality.** The network includes roads without sidewalks and ignores vendors, parked motorcycles, crossings and heat. A street counted as reachable may be unpleasant or unsafe to walk.
- **Map completeness, not verified on site.** OpenStreetMap may miss alleys (*gang*) and private passages, and may include paths that are closed at some hours. Missing alleys would make the result too low; closed paths would make it too high. I have not checked either on site, so the result describes the mapped network, not the streets as they are.
- **Assumed speed and distance.** 80 m/min and 800 m follow the planning guidance, not observed behaviour. Studies of Jakarta MRT users suggest that many accept shorter walks.
- **One station.** Blok M has a bus terminal, a mall and large blocks, so it may not represent other stations.
- **The yardstick depends on block size.** I report a range for the ideal grid, not a single number.
 
## Next steps: how this fits my research plan
 
This pilot is the first stage of research question 2 of my plan: how much smaller each station's effective catchment is than the fixed radius. The plan adds:
 
0. **Site verification.** Walking the areas listed above to record missing alleys and closed paths, as part of the feasibility check planned for the first semester.
1. **Street quality in minutes (RQ1).** An image-based stated choice survey that values sidewalk width, greenery, vendors and parked motorcycles in minutes of walking.
2. **Streetscape-weighted catchments (RQ2).** Repeating this analysis with each street's walking time adjusted for its quality, for all stations of the North–South line.
3. **Accessibility lost (RQ3).** How many destinations riders can no longer reach on foot once street quality is counted.
4. **Where to invest (RQ4).** Which street improvements would recover the most accessibility.
 
## How to reproduce
 
Requires Python 3.12 (other recent versions should also work).
 
```bash
git clone https://github.com/[USERNAME]/walk-catchment-blokm.git
cd walk-catchment-blokm
python -m venv .venv
# Windows: .venv\Scripts\activate    Mac/Linux: source .venv/bin/activate
pip install -r requirements.txt
```
 
Open `blokm_part1_catchment.ipynb` and choose **Restart** and **Run All**. The first run downloads OpenStreetMap data, so the network may differ slightly from mine if the map has been edited since [2026-12-16]. Results are saved in `outputs/`.
 
The QGIS project in `qgis/` reads `outputs/blokm_part1.gpkg` and produces the final map.
 
```
├── blokm_part1_catchment.ipynb   analysis
├── outputs/                      results, written by the notebook
├── qgis/                         map design: project, styles, layout
└── requirements.txt
```
 
## Use of AI tools
 
I used an AI assistant (Claude) to help write and test parts of the code and to review my reasoning. I chose the research question and the assumptions, checked the station exits, interpreted the results and wrote this README. I can explain every step of the analysis.
 
<!-- TODO: adjust this to describe exactly how you used AI. Keep it honest and specific. -->
 
## References
 
Forsyth, A., Van Riper, D., Larson, N., Wall, M., & Neumark-Sztainer, D. (2012). Creating a replicable, valid cross-platform buffering technique: The sausage network buffer for measuring food and physical activity built environments. *International Journal of Health Geographics, 11*, 14. https://doi.org/10.1186/1476-072X-11-14
 
Boeing, G. (2017). OSMnx: New methods for acquiring, constructing, analyzing, and visualizing complex street networks. *Computers, Environment and Urban Systems, 65*, 126–139. https://doi.org/10.1016/j.compenvurbsys.2017.05.004
 
<!-- TODO: check the OSMnx documentation for the citation its author currently prefers. -->
 
Kementerian ATR/BPN. (2017). *Peraturan Menteri ATR/BPN Nomor 16 Tahun 2017 tentang Pedoman Pengembangan Kawasan Berorientasi Transit*.
 
Pemerintah Provinsi DKI Jakarta. (2022). *Peraturan Gubernur Nomor 31 Tahun 2022 tentang Rencana Detail Tata Ruang Wilayah Perencanaan Provinsi DKI Jakarta*.
 
## Licence
 
Code: MIT. Map data: © OpenStreetMap contributors, available under the Open Database Licence (ODbL).
 
## Author
 
Damas Dwinito Pradipta, damasdwinito@gmail.com, linkedin.com/in/damasdwinito/