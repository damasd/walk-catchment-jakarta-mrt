# Which buildings can you walk to from each Jakarta MRT station?

> **Finding (preliminary):** Of the 38,055 buildings within 800 m of the 13 stations on Jakarta's North–South MRT line, about **64%** can be reached within an 800 m walk along the mapped streets. The share ranges from **39% at Fatmawati** to **74% at Setiabudi**.

![Share of buildings reached at each station](outputs/mrt13_buildings.png)

## Why this matters

Jakarta's detailed spatial plan (RDTR, Pergub 31/2022) directs higher building intensity to land within 800 m of transit stations, and national guidance links this distance to about a ten-minute walk (Permen ATR/BPN 16/2017). The plan treats this area as a circle, but people walk along streets. If a station serves fewer buildings than the circle suggests, density and investment may go to places that riders cannot easily reach on foot.

An earlier study measured how much *area* can be reached from the same 13 stations (Prayogi et al., 2022). This project asks about *buildings*, because people walk to buildings, not to land. The two give different answers: Bendungan Hilir ranks 2nd by land but 10th by buildings, because many of its buildings are near the edge of the circle.

It is a pilot for my master's research plan, *The Effective Catchment: How Streetscape Quality Shapes the Land Use That Transit Stations Actually Serve in Jakarta*. It covers the street network only, not street quality.

## Question

Of the buildings within 800 m of each station, how many can be reached within an 800 m walk, and why are the rest missed?

## Results

Every building within 800 m goes into one group:

| Group | Rule |
|---|---|
| **Reached** | Within 50 m of a street that can be reached in an 800 m walk |
| **Too far** | Within 50 m of a mapped street, but not one that can be reached in 800 m |
| **Unknown** | No mapped street within 50 m: a large plot, or an alley missing from the map |

100% is impossible, because people follow streets and cannot walk in a straight line. Each station is therefore compared with a perfect street grid that has the same exits. The **shortfall** is what the grid reaches minus what the real streets reach.

| Station | Reached (%) | Too far (%) | Unknown (%) | Perfect grid (%) | Shortfall (points) |
|---|---|---|---|---|---|
| Blok A | 72.5 | 24.5 | 3.1 | 77.7 | 5.2 |
| Setiabudi | 74.0 | 25.5 | 0.5 | 82.4 | 8.4 |
| Haji Nawi | 67.2 | 31.5 | 1.3 | 77.1 | 10.0 |
| Cipete Raya | 73.1 | 23.0 | 3.9 | 85.3 | 12.2 |
| Istora | 46.5 | 39.8 | 13.7 | 66.0 | 19.5 |
| Bendungan Hilir | 55.3 | 44.3 | 0.4 | 75.4 | 20.1 |
| ASEAN | 56.1 | 30.6 | 13.3 | 76.1 | 20.1 |
| Senayan | 60.0 | 32.6 | 7.4 | 81.4 | 21.4 |
| Bundaran HI | 60.8 | 37.4 | 1.8 | 87.6 | 26.8 |
| Blok M | 56.4 | 24.2 | 19.4 | 86.8 | 30.4 |
| Dukuh Atas | 57.2 | 39.7 | 3.1 | 87.7 | 30.5 |
| Lebak Bulus | 42.0 | 39.3 | 18.7 | 82.8 | 40.8 |
| Fatmawati | 39.3 | 50.2 | 10.5 | 87.9 | 48.6 |
| **All 13, each building once** | **64.3** | **30.1** | **5.7** | | |

Neighbouring circles overlap, so the stations cannot be added together. The last row counts each building once, in its best group.

![Maps of the 13 stations](outputs/mrt13_maps.png)

**A toll road can matter more than distance.** Fatmawati is low because most of its buildings (62%) are north of the station, where a toll road separates them from the exits. Buildings on both sides are about equally far in a straight line, but those in the south are much easier to reach:

| Straight line to the nearest exit | Reached, north (%) | Reached, south (%) |
|---|---|---|
| 0–200 m | 33 | 98 |
| 200–400 m | 22 | 94 |
| 400–600 m | 37 | 71 |
| 600–800 m | 12 | 13 |

**Other stations need other explanations.** Lebak Bulus also falls far short, but the map shows that most of its missed buildings are on the station's own side of the toll road. At Blok M and Lebak Bulus, about one building in five has no mapped street nearby, so missing alleys may explain part of the gap.

**Small buildings are missed more often.** At every station, the share reached is higher by footprint area than by number of buildings. At Istora it is 72% by footprint and 46% by number.

## Data

| Data | Source | Date | Licence |
|---|---|---|---|
| Streets and station exits | OpenStreetMap, via OSMnx | 24–25 December 2026 | ODbL |
| Buildings | Overture Maps, release 2026-12-16.0 (81% OpenStreetMap, 14% Google, 5% Microsoft) | 25 December 2026 | ODbL |
| Station points | Keputusan Gubernur DKI Jakarta 266/2022 | 21 March 2022 | |

## Method

1. **Streets.** I used the mapped walking network, without bus lanes. Roads without sidewalks are included.
2. **Start points.** Each walk starts at the station exits, joined to the nearest street.
3. **Reachable streets.** I kept every street, or part of a street, within 800 m of an exit along the network (Dijkstra's algorithm). 800 m is 10 minutes at 80 m per minute.
4. **Buildings.** Each building goes into one of the three groups above.
5. **Perfect grid.** The same steps are repeated on a grid with 20 m blocks and the same exits.

The method was first tested on Blok M. The tests are in [docs/blokm_test.md](docs/blokm_test.md).

## Checks

- **Known answer.** On a fine grid, 2/π ≈ 63.7% of the circle can be reached. The code gives 63.8% of the street length.
- **The 50 m rule.** Changing it changes the percentages, but less the order of the stations. With 25 m and 75 m, Fatmawati moves between 29% and 48%, and Blok A between 62% and 80%. The rank correlation with the 50 m order is 0.91 and 0.96.
- **Walking routes.** I compared two Fatmawati routes with Google Maps: 941 m in this project against 800 m, and 1,063 m against 1.0 km.
- **Exits.** For five stations, the number of exits is consistent with news reports. I did not check their positions on site.

## Limitations

- **The map may be incomplete.** The data cannot show roads or alleys that are missing from the public map. A missing alley makes a result too low, and a path that is closed in reality makes it too high.
- **Distance only.** The result says nothing about how people perceive the street, who they are, or the weather. A building counted as reached may still be unpleasant or unsafe to walk to.
- **Footprints, not people.** The data does not show floors, residents or how a building is used, so towers are understated.
- **A perfect grid is a yardstick, not a target.** It ignores toll roads, rivers and large plots, and the result depends on its block size and direction.
- **A planning assumption.** 800 m and 80 m per minute come from planning guidance. A survey of Jakarta MRT users suggests that many accept shorter walks (Afkara & Kusuma, 2020).

## Next steps: how this fits my research plan

This pilot is the first stage of research question 2: how much smaller each station's effective catchment is than the fixed radius. The plan adds:

1. **Street quality in minutes (RQ1):** a survey that values sidewalks, greenery, vendors and parked motorcycles in minutes of walking.
2. **Catchments weighted by street quality (RQ2):** this analysis repeated with each street's walking time adjusted.
3. **Accessibility lost (RQ3):** how many destinations riders can no longer reach on foot.
4. **Where to invest (RQ4):** which street improvements would recover the most accessibility.

## How to reproduce

Tested with Python 3.14.

```bash
git clone https://github.com/damasd/walk-catchment-jakarta-mrt.git
cd walk-catchment-jakarta-mrt
python -m venv .venv
# Windows: .venv\Scripts\activate    Mac/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Open `02_mrt13_catchment.ipynb` and choose **Run All**. The first run downloads the data from public servers, which can be slow or busy. Results may differ slightly if the maps have been edited since.

```
├── 01_blokm_test.ipynb         method test at one station
├── 02_mrt13_catchment.ipynb    main analysis, 13 stations
├── docs/blokm_test.md          write-up of the Blok M test
├── outputs/                    results (blokm_ and mrt13_ files)
├── qgis/                       map design for Blok M
├── CHANGELOG.md
└── requirements.txt
```

## Use of AI tools

I used Claude to help write and test the code, draft this README and review my reasoning. I decided the research question and assumptions, and interpreted the results.

## References

Afkara, A. V., & Kusuma, A. (2020). Walking distance perception in Jakarta MRT station area. *Proceedings of the 2nd International Symposium on Transportation Studies in Developing Countries (ISTSDC 2019)*. Atlantis Press. https://doi.org/10.2991/aer.k.200220.025

Boeing, G. (2025). Modeling and analyzing urban networks and amenities with OSMnx. *Geographical Analysis, 57*(4), 567–577. https://doi.org/10.1111/gean.70009

Kementerian ATR/BPN. (2017). *Peraturan Menteri ATR/BPN Nomor 16 Tahun 2017 tentang Pedoman Pengembangan Kawasan Berorientasi Transit*.

Overture Maps Foundation. (2026). *Overture Maps, buildings theme* (release 2026-12-16.0). https://overturemaps.org

Pemerintah Provinsi DKI Jakarta. (2022). *Keputusan Gubernur Nomor 266 Tahun 2022* (MRT alignment). https://jdih.jakarta.go.id/link/download-fulltext/5120

Pemerintah Provinsi DKI Jakarta. (2022). *Peraturan Gubernur Nomor 31 Tahun 2022 tentang Rencana Detail Tata Ruang Wilayah Perencanaan Provinsi DKI Jakarta*.

Prayogi, L., Purwantiasning, A. W., Hantono, D., & Sari, Y. (2022). Openrouteservice pedestrian reach analysis on road networks around metro stations. *ICECREAM 2022*, Universitas Muhammadiyah Jakarta. https://jurnal.umj.ac.id/index.php/icecream/article/view/14720/7723

## Licence

Code: MIT. Map data: © OpenStreetMap contributors and Overture Maps Foundation, available under the Open Database Licence (ODbL).

## Author

Damas Dwinito Pradipta, damasdwinito@gmail.com, linkedin.com/in/damasdwinito/
