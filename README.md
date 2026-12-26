<p align="center"><img src="assets/banner.svg" width="100%" alt="Kuwait: 156 API endpoints for AI agents. agentpopulation.com."></p>

# Kuwait API endpoints

**156 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 5 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Kuwait_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 156 rows; the `part` files hold all 156.

Selection rule: rows where `country` is `KW` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-17 and 2026-12-25 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Kuwait_API_Endpoints_AgentPopulation_part01.csv.gz` | 156 |
| `data/Kuwait_API_Endpoints_AgentPopulation_Sample.csv` | 156 |
| `data/Kuwait_API_Services_AgentPopulation.csv` | 5 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| JV/C of Al-Ghanim International & Bauer Resources (ArcGIS Online) | services-eu1.arcgis.com | 120 |
| Alrabeea (ArcGIS Online) | services3.arcgis.com | 13 |
| Alhisba (ArcGIS Online) | services-eu1.arcgis.com | 11 |
| Enshaat Alsayer General Trading and Contracting (ArcGIS Online) | services-eu1.arcgis.com | 8 |
| The Public Authority for Civil Information (ArcGIS Online) | services.arcgis.com | 4 |

## Examples

- [UXOP1 DOL WOL SK](https://services-eu1.arcgis.com/vsrZeXxDrWfng36p/arcgis/rest/services/4ASheet2ComplaiceDOL/FeatureServer/6/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Enshaat Alsayer General Trading and Contracting (ArcGIS Online) · 2026-12-17
- [Excavated Stock Pile](https://services-eu1.arcgis.com/UjUJIs0mHvHmVYaX/arcgis/rest/services/Excavated_Stock_Pile/FeatureServer/49/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · JV/C of Al-Ghanim International & Bauer Resources (ArcGIS Online) · 2026-12-19
- [Grid Corner Points](https://services-eu1.arcgis.com/UjUJIs0mHvHmVYaX/arcgis/rest/services/Training_WFL1/FeatureServer/3/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · JV/C of Al-Ghanim International & Bauer Resources (ArcGIS Online) · 2026-12-19
- [Well Pad](https://services-eu1.arcgis.com/UjUJIs0mHvHmVYaX/arcgis/rest/services/Well_Pad/FeatureServer/45/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · JV/C of Al-Ghanim International & Bauer Resources (ArcGIS Online) · 2026-12-19
- [Polygon](https://services-eu1.arcgis.com/UjUJIs0mHvHmVYaX/arcgis/rest/services/GT_Topo_Utility_WFL1/FeatureServer/269/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · JV/C of Al-Ghanim International & Bauer Resources (ArcGIS Online) · 2026-12-19

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 156.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
