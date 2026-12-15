# Where Washington's EV Fast-Charging Network Falls Short

![Map of Washington's EV Alternative Fuel Corridors colored by distance to the nearest NEVI-capable fast-charging station](map.png)

**719 of Washington's 2,282 EV corridor miles (32%) are more than 25 miles from a fast-charging station that meets federal NEVI standards.** The interstates are nearly complete; the gaps are on rural US highways: US 101, US 2, US 12 and US 97.

## The question

The federal National Electric Vehicle Infrastructure (NEVI) program funds fast charging along designated Alternative Fuel Corridors. WSDOT's rules call for stations no more than 50 miles apart, within 1 mile of the corridor, each with at least four 150 kW CCS fast-charging ports. I wanted to know how much of Washington's corridor network already meets that standard, and where the gaps are.

## Results by corridor

| Corridor | Corridor miles | Miles more than 25 mi from a station | % uncovered |
|---|---:|---:|---:|
| US 101 | 359 | 177 | 49% |
| US 2 | 321 | 161 | 50% |
| US 12 | 322 | 138 | 43% |
| US 97 | 237 | 120 | 51% |
| US 395 | 186 | 59 | 31% |
| I-90 | 297 | 31 | 11% |
| I-82 | 132 | 27 | 20% |
| US 195 | 93 | 6 | 7% |
| I-5, I-405, I-205, I-182, I-705 | 334 | 0 | 0% |

- Washington has 3,264 open public charging stations; 566 have DC fast chargers.
- Only 130 meet NEVI's hardware standard (4+ CCS ports at 150 kW or more), and 76 of those are within 1 mile of a corridor.
- Many fast stations fall short because they have only 1 or 2 fast ports, chargers rated at 50 kW, or Tesla-only plugs.

## How I did it

1. **Stations:** pulled every open public EV station in Washington from the Alternative Fuels Data Center API, then read each station's charging-unit details to count CCS ports rated 150 kW or more.
2. **Corridors:** pulled FHWA's designated EV Alternative Fuel Corridors from the National Transportation Atlas Database ArcGIS REST service. The Washington total, 2,293 miles, matches WSDOT's published figure exactly.
3. **Network analysis:** split the corridors into quarter-mile pieces, connected them at junctions into one road network with NetworkX, attached the NEVI-capable stations, and measured the distance along the corridors from every quarter mile to the nearest station. Under 50-mile spacing, no point should be more than 25 miles from a station.

### What I fixed along the way

- My first version measured gaps route by route and reported 1,428 uncovered miles. The map showed why that was wrong: corridors that meet at junctions, like US 97 joining US 2, were treated as dead ends. Rebuilding the corridors as one connected network gave the more accurate 719 miles.
- I-705 first showed as 100% uncovered even though it meets I-5 in downtown Tacoma. The two lines touched, but between my network points, so I added a rule connecting the end of each corridor piece to the nearest point on another piece within 300 meters.

## Limits

- **Straight-line, not travel, distance** to the corridor: NEVI measures 1 travel mile from the exit, so this is a first screen.
- **Hardware only:** this checks ports, plug type and power ratings, not other NEVI requirements such as 24/7 public access, uptime, or whether all four ports can deliver 150 kW at the same time.
- **State line edges:** stations just across the Oregon, Idaho and Canadian borders aren't counted, so corridor ends near borders may look worse than they are.
- **A snapshot:** station data as of December 2026. WSDOT's NEVI funding rounds are adding stations along these corridors.

## Part 2: Trucks and hydrogen

![Map of medium- and heavy-duty capable charging stations and hydrogen stations on Washington's corridors](truck_hydrogen_map.png)

**Washington has no public hydrogen stations and no public fast charging for heavy-duty trucks, and most station records can't tell us whether trucks can use them.**

I extended the analysis above to medium- and heavy-duty trucks and hydrogen, using the same station API and corridors.

- **Hydrogen:** FHWA's corridor standard calls for public retail hydrogen stations no more than 100 miles apart. Washington has none. Its only two hydrogen stations are private: one at Joint Base Lewis-McChord and one at the Ridgefield National Wildlife Refuge. Oregon and Idaho have none either, so the nearest public hydrogen is in California.
- **Truck charging:** only 12 public stations are listed as able to serve medium- or heavy-duty vehicles. Only 4 have fast charging (Lacey, Wenatchee, Yakima and Edmonds), and all 4 are medium-duty only. None of Washington's fast chargers are at truck stops.
- **Reporting gap:** 92% of Washington's public EV stations don't record what vehicle class they can serve, and 71% of fast-charging stations don't record what kind of site they are. That makes truck charging close to invisible in the data.

| State | Public EV stations | Heavy-duty capable | Megawatt (MCS) truck plugs | Public hydrogen |
|---|---:|---:|---:|---:|
| Washington | 3,259 | 3 | 0 | 0 |
| Oregon | 1,691 | 1 | 0 | 0 |
| Idaho | 261 | 0 | 0 | 0 |
| California | 20,722 | 27 | 2 | 42 |

**What this suggests for programs:** truck charging can't be planned or tracked from data that doesn't record it. Incentive and grant programs could require recipients to report each site's vehicle class, connector types and site type, so progress on medium- and heavy-duty charging becomes measurable.

Notebook: `trucks_hydrogen.ipynb`. Station data as of December 13, 2026.

## Related work

- **[EV Ownership and Environmental Health Disparities](https://github.com/shaerlimtiaco/wa-ev-equity)** ([StoryMap](https://arcg.is/y8vjH2)): reuses this project's station data to show that public chargers aren't why Washington's most burdened communities own fewer EVs.

## What's next in this series

- **Where the next station should go:** rank the gaps by nearby substations, flood risk and highly impacted communities, using methods from my [data center site screening](https://github.com/shaerlimtiaco/data-center-site-screening), and state each gap as WSDOT mileposts using my [highway linear referencing project](https://github.com/shaerlimtiaco/wa-highway-lrs).
- **Gaps in WSDOT's terms:** state each gap's start and end as state route mileposts, using the linear referencing from my [fish passage project](https://github.com/shaerlimtiaco/fish-passage).

## Data

- [Alternative Fuel Stations API](https://developer.nlr.gov/docs/transportation/alt-fuel-stations-v1/all/) (Alternative Fuels Data Center)
- [Alternative Fuel Corridors](https://services.arcgis.com/xOi1kZaI0eWDREZv/ArcGIS/rest/services/NTAD_Alternative_Fuel_Corridors/FeatureServer) (FHWA, via the National Transportation Atlas Database)
- [WSDOT NEVI program](https://wsdot.wa.gov/business-wsdot/grants/zero-emission-vehicle-grants/national-electric-vehicle-infrastructure-nevi-grant)

## Tools

Python (pandas, GeoPandas, Shapely, NetworkX, folium), ArcGIS REST services, Jupyter

## Run it yourself

The station API needs a free key from [developer.nlr.gov/signup](https://developer.nlr.gov/signup). Save it as a Windows environment variable named `NLR_API_KEY` (the key is never stored in the code), then run `ev_charging_gaps.ipynb`.

## Files

- `ev_charging_gaps.ipynb`: full analysis
- `outputs/ev_corridor_coverage_map.html`: interactive map
- `outputs/coverage_by_route.csv`: results by corridor
- `outputs/corridor_coverage.geojson`: corridor coverage lines
- `outputs/nevi_capable_stations.geojson`: NEVI-capable stations near corridors
