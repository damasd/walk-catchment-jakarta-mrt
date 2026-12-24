# walk-catchment-jakarta-mrt
# How much of the 800 m circle can you actually walk to? A pilot at Blok M MRT Station, Jakarta
 
> **Finding (preliminary):** On the mapped street network, about **60.2%** of the 800 m circle around Blok M MRT station lies within 50 m of a street that can be reached in a 10-minute walk from the station exits. An ideal street grid with the same exits reaches about 83–86% on the same measure..
 
![Blok M walking catchment](outputs/blokm_part1_map.png)
 
<!-- TODO: replace with your QGIS map export. -->
 
## Why this matters
 
Jakarta's detailed spatial plan (RDTR, Pergub 31/2022) directs higher building intensity to land within 800 m of transit stations, and national guidance links this distance to about a ten-minute walk (Permen ATR/BPN 16/2017). The plan treats this area as a circle. People, however, walk along streets, and around Blok M many routes are long, blocked or unmapped. If the land a station actually serves is smaller than the circle, density and investment may be directed to places riders cannot easily reach on foot.
 
This repository is a pilot for my master's research plan, *The Effective Catchment: How Streetscape Quality Shapes the Land Use That Transit Stations Actually Serve in Jakarta*. It covers the first stage only: the street network, without street quality.
 
## Question
 
How much of the 800 m circle around Blok M MRT station is within reach of a 10-minute walk along the street network?
 
## Data
 
| Data | Source | Date | Licence |
|---|---|---|---|
| Walking network and building footprints | OpenStreetMap, via OSMnx | Downloaded 2026-12-16 | ODbL, © OpenStreetMap contributors |
| Station exits | OpenStreetMap, checked against Google Maps and satellite imagery | Checked 2026-12-16 | ODbL |
 
## Method
 
1. **Network.** I downloaded the walkable street network around the station with OSMnx, using its walking filter and excluding bus lanes (`busway`).
2. **Start points.** The walk starts at the 7 station exits, not at a single station point. Each exit is joined to the nearest street at the point where it meets it.
3. **Reachable streets.** I found the shortest walking distance from the nearest exit to every junction (Dijkstra's algorithm) and kept every street, or part of a street, within 800 m. 800 m equals 10 minutes at 80 m per minute, the speed implied by the national guidance.
4. **Served land.** I counted the land within 50 m of a reachable street (a network buffer, following the "sausage" buffer method of Forsyth et al., 2012) and divided its area inside the circle by the area of the circle.
5. **Possible gaps in the map.** I listed the areas inside the circle with no mapped street within 50 m. Some are large compounds, malls or the bus terminal; others may hide alleys (*gang*) missing from OpenStreetMap. I did not verify them on site in this pilot.
 
### Assumptions
 
| Assumption | Value | Why |
|---|---|---|
| Walking distance | 800 m | Planning radius in the RDTR |
| Walking speed | 80 m/min | 800 m in 10 minutes |
| Strip width | 50 m | My choice, roughly one building plot deep. Forsyth et al. (2012) used 150 m. Tested from 25 to 100 m below |
| Network | Mapped streets that are not private, under construction or bus-only | Roads without sidewalks are included, so the result shows connectivity, not comfort |
 
## Checks
 
**1. Code check on a known answer.** On a very fine square grid, the points within 800 m of walking form a diamond whose area is 2/π ≈ 63.7% of the circle. My code gives 63.4% on a grid with 20 m blocks, and the result approaches 63.7% as blocks get smaller.
 
**2. Comparison with an ideal grid.** Even an ideal grid cannot reach 100%, because walking along streets is longer than a straight line. I therefore compare Blok M with ideal square grids that have the same seven exits and the same strip width, so that only the street layout differs.

Share of the 800 m circle served (%):

| Street layout | 25 m strip | 50 m strip | 75 m strip | 100 m strip |
|---|---|---|---|---|
| Ideal grid, 20 m blocks | 81.5 | 86.0 | 90.0 | 93.5 |
| Ideal grid, 50 m blocks | 79.3 | 84.5 | 88.7 | 92.5 |
| Ideal grid, 100 m blocks | 58.1 | 82.8 | 87.7 | 91.6 |
| **Blok M** | **42.7** | **60.2** | **70.5** | **79.2** |

Blok M stays below every grid at every strip width, by about 12 to 39 points. At the 50 m strip used in this pilot, the gap is about 23 to 26 points.

**3. Sensitivity to the strip width.**
 
| Strip width | Blok M | Ideal grid (20 m blocks) | Difference |
|---|---|---|---|
| 25 m | 42.7% | 81.5% | 35.8 points |
| 50 m | 60.2% | 86.0% | 25.8 points |
| 75 m | 70.5% | 90.0% | 19.5 points|
| 100 m | 79.2% | 93.5% | 14.3 points |
 
Blok M stays below the grid at every width, by about 14 to 39 points.
 
## Results
 
| | Share of the 800 m circle within 50 m of a reachable street |
|---|---|
| Ideal grid, same exits (20–100 m blocks) | about 83–86% |
| Blok M, OpenStreetMap | 60.2% |
 
Breakdown of the missing area:
- reachable: 60.2%
- mapped street nearby, but too far to walk: 24.6%
- no mapped street within 50 m: 15.2%
 
<!--TODO: Describe What does the map show? Where is the land that cannot be reached, and why: large blocks, detours, the bus terminal, the railway?-->
 
## Limitations
 
- **Connectivity, not quality.** The network includes roads without sidewalks and ignores vendors, parked motorcycles, crossings and heat. A street counted as reachable may be unpleasant or unsafe to walk.
- **Map completeness, not verified on site.** OpenStreetMap may miss alleys (*gang*) and private passages, and may include paths that are closed at some hours. Missing alleys would make the result too low; closed paths would make it too high. I have not checked either on site, so the result describes the mapped network, not the streets as they are.
- **Assumed speed and distance.** 80 m/min and 800 m follow the planning guidance, not observed behaviour. Studies of Jakarta MRT users suggest that many accept shorter walks.
- **One station.** Blok M has a bus terminal, a mall and large blocks, so it may not represent other stations. The analysis is being extended to all 13 North–South line stations.
- **The yardstick depends on block size.** I report a range for the ideal grid, not a single number.
 
## Next steps: how this fits my research plan
 
This pilot is the first stage of research question 2 of my plan: how much smaller each station's effective catchment is than the fixed radius. The plan adds:
 
1. **Street quality in minutes (RQ1).** An image-based stated choice survey that values sidewalk width, greenery, vendors and parked motorcycles in minutes of walking.
2. **Streetscape-weighted catchments (RQ2).** Repeating this analysis with each street's walking time adjusted for its quality, for all stations of the North–South line.
3. **Accessibility lost (RQ3).** How many destinations riders can no longer reach on foot once street quality is counted.
4. **Where to invest (RQ4).** Which street improvements would recover the most accessibility.
 
## How to reproduce
 
Requires Python 3.12 (other recent versions should also work).
 
```bash
git clone https://github.com/damasd/walk-catchment-jakarta-mrt.git
cd walk-catchment-jakarta-mrt
python -m venv .venv
# Windows: .venv\Scripts\activate    Mac/Linux: source .venv/bin/activate
pip install -r requirements.txt
```
 
Open `01_blokm_test.ipynb` and choose **Restart** and **Run All**. The first run downloads OpenStreetMap data, so the network may differ slightly from mine if the map has been edited since 2026-12-16. Results are saved in `outputs/`.
 
The QGIS project in `qgis/` reads `outputs/blokm_part1.gpkg` and produces the final map.
 
```
├── 01_blokm_test.ipynb           analysis
├── 02_mrt13_catchment.ipynb      13 stations, in progress
├── outputs/                      results, written by the notebook
├── qgis/                         map design: project, styles, layout
└── requirements.txt
```
 
## Use of AI tools
 
I used an AI assistant (Claude) to help write and test parts of the code and to review my reasoning. I chose the research question and the assumptions, checked the station exits, interpreted the results and structure this README. I can explain every step of the analysis.
 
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