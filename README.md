<p align="center"><img src="assets/banner.svg" width="100%" alt="Rivers and streams: 50,782 API endpoints for AI agents. agentpopulation.com."></p>

# Rivers and streams API endpoints

**50,782 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 6,176 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Rivers_and_streams_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 50,782.

Selection rule: rows whose title contains one of these words: `river, rivers, stream, streams, creek, creeks`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Rivers_and_streams_API_Endpoints_AgentPopulation_part01.csv.gz` | 50,782 |
| `data/Rivers_and_streams_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Rivers_and_streams_API_Services_AgentPopulation.csv` | 6,176 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| ArcGIS organization HmwnYiJTBZ4UkySc | services1.arcgis.com | 1,360 |
| dwr.state.co.us | dwr.state.co.us | 1,139 |
| ArcGIS organization PUlaSm4kMYdvsVw9 | services3.arcgis.com | 719 |
| wcc.sc.egov.usda.gov | wcc.sc.egov.usda.gov | 640 |
| arcserver2.mccormicktaylor.com | arcserver2.mccormicktaylor.com | 496 |
| ArcGIS organization YiULsZbgRKmBtdZN | services1.arcgis.com | 417 |
| ArcGIS organization UIDEa9S9iqq5orpE | services3.arcgis.com | 381 |
| hydroserver.waterrights.utah.gov | hydroserver.waterrights.utah.gov | 379 |
| ArcGIS organization bB9Y1bGKerz1PTl5 | services2.arcgis.com | 357 |
| maps.cityofdubuque.org | maps.cityofdubuque.org | 284 |

## Examples

- [BMC 17.08 Creeks](https://data.cityofberkeley.info/resource/57qj-fgva.json?$limit=5) · data.cityofberkeley.info · 2026-12-16
- [JaCo Streams](https://services8.arcgis.com/tTnPnfrm4tbv649q/arcgis/rest/services/JaCo_Streams/FeatureServer/5/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Lomakatsi Restoration Project (ArcGIS Online) · 2026-12-19
- [Mariposa Creek Parkway Survey - CLOSED](https://services2.arcgis.com/wEula7SYiezXcdRv/arcgis/rest/services/service_5e64e27a44be4520a9f98ef82879fd6b/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Mariposa County, California, USA. (ArcGIS Online) · 2026-12-19
- [GCY Colorado River Expeditions](https://services1.arcgis.com/QweyPk0HoFrLzJR6/arcgis/rest/services/All_Colorado_Shapefile/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization QweyPk0HoFrLzJR6 · 2026-12-20
- [ParksAndRec/TriadPark\_Amenities / Streams - Forsyth](https://terraweb.co.forsyth.nc.us/arcgis/rest/services/ParksAndRec/TriadPark_Amenities/MapServer/8/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · terraweb.co.forsyth.nc.us · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 48,889, geojson 964, csv 603, xml 326.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
