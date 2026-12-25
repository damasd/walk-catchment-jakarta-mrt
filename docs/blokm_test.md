# Method test at Blok M: how much of the 800 m circle can you walk to?

This page describes the first stage of the project, which tested the method at one station. The main analysis of all 13 stations is in the [README](../README.md).

> **Finding (preliminary):** On the mapped street network, about **60.2%** of the 800 m circle around Blok M MRT station lies within 50 m of a street that can be reached in a 10-minute walk from the station exits. An ideal street grid with the same exits reaches about 83–86% on the same measure.

![Blok M walking catchment](../outputs/blokm_part1_map.png)

## Why this matters

Jakarta's detailed spatial plan (RDTR, Pergub 31/2022) directs higher building intensity to land within 800 m of transit stations, and national guidance links this distance to about a ten-minute walk (Permen ATR/BPN 16/2017). The plan treats this area as a circle. People, however, walk along streets, and around Blok M many routes may be indirect, and some may be missing from the map. If the land a station actually serves is smaller than the circle, density and investment may be directed to places riders cannot easily reach on foot.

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

## Results

| | Share of the 800 m circle within 50 m of a reachable street |
|---|---|
| Ideal grid, same exits (20–100 m blocks) | about 83–86% |
| Blok M, OpenStreetMap | 60.2% |

Breakdown of the 800 m circle:
- reachable: 60.2%
- mapped street nearby, but too far to walk: 24.6%
- no mapped street within 50 m: 15.2%

## Limitations

- **Connectivity, not quality.** The network includes roads without sidewalks and ignores vendors, parked motorcycles, crossings and heat. A street counted as reachable may be unpleasant or unsafe to walk.
- **Map completeness, not verified on site.** OpenStreetMap may miss alleys (*gang*) and private passages, and may include paths that are closed at some hours. Missing alleys would make the result too low; closed paths would make it too high. I have not checked either on site, so the result describes the mapped network, not the streets as they are.
- **Assumed speed and distance.** 80 m/min and 800 m follow the planning guidance, not observed behaviour. A survey of Jakarta MRT users suggests that many accept shorter walks (Afkara & Kusuma, 2020).
- **One station.** Blok M has a bus terminal, a mall and large blocks, so it may not represent other stations. The [README](../README.md) covers all 13 stations of the North–South line.
- **The yardstick depends on block size.** I report a range for the ideal grid, not a single number.

## How to reproduce

Set up the project as described in the [README](../README.md), then open `01_blokm_test.ipynb` and choose **Restart** and **Run All**. The network may differ slightly if the map has been edited since 2026-12-16. The QGIS project in `qgis/` reads `outputs/blokm_part1.gpkg`.

## References

Afkara, A. V., & Kusuma, A. (2020). Walking distance perception in Jakarta MRT station area. *ISTSDC 2019*. Atlantis Press. https://doi.org/10.2991/aer.k.200220.025

Forsyth, A., Van Riper, D., Larson, N., Wall, M., & Neumark-Sztainer, D. (2012). Creating a replicable, valid cross-platform buffering technique: The sausage network buffer for measuring food and physical activity built environments. *International Journal of Health Geographics, 11*, 14. https://doi.org/10.1186/1476-072X-11-14

Boeing, G. (2025). Modeling and analyzing urban networks and amenities with OSMnx. *Geographical Analysis, 57*(4), 567–577. https://doi.org/10.1111/gean.70009

Kementerian ATR/BPN. (2017). *Peraturan Menteri ATR/BPN Nomor 16 Tahun 2017 tentang Pedoman Pengembangan Kawasan Berorientasi Transit*.

Pemerintah Provinsi DKI Jakarta. (2022). *Peraturan Gubernur Nomor 31 Tahun 2022 tentang Rencana Detail Tata Ruang Wilayah Perencanaan Provinsi DKI Jakarta*.
