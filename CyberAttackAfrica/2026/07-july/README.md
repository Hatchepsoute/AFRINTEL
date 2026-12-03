# AFRINTEL CTI report - cyber incidents in Africa (July 2026)

The validated corpus contains **35 victim records** first published or first observed by AFRINTEL in July 2026. This number exactly matches the `####` records in `victims_FR.md` and `victims.md`.

## Validated monthly breakdown

| Incident type | Count | Share |
|---|---:|---:|
| Ransomware | 18 | 52.9% |
| Data Leak | 12 | 34.3% |
| Access Sale | 3 | 8.6% |
| Defacement | 2 | 5.7% |
| **Total victims** | **35** | **100.0%** |

## Geographic distribution

| Country | Records |
|---|---:|
| South Africa | 7 |
| Morocco | 5 |
| Côte d'Ivoire | 4 |
| Tunisia | 4 |
| Egypt | 3 |
| Nigeria | 3 |
| Kenya | 2 |
| Cameroon | 2 |
| Algeria | 1 |
| Ghana | 1 |
| Botswana | 1 |
| Democratic Republic of the Congo | 1 |
| South Sudan | 1 |
| **Total** | **35** |

## Most represented actor labels

| Actor label | Records |
|---|---:|
| arcusmedia | 4 |
| dragonforce | 3 |
| krybit | 2 |
| TheGentlemen | 2 |
| anisanas2 | 2 |
| GreYyM3terr | 2 |

All other labels occur once. A displayed publishing pseudonym is not automatically a technical attribution.

## Methodology

Figures are derived from `victims_FR.md`, checked against `victims.md`, and reused in reports, comparisons and STIX bundles. The table above assigns one primary country per record and totals 35; geographic views use the same rule. Detailed sectors are grouped into families for charts, with one primary family per record. The corpus measures documented AFRINTEL visibility, not the actual prevalence of cyberattacks.

## Incident analysis: Keccel (DRC)

A forum post dated July 8 claims access to Keccel's billing database and SMS/WhatsApp gateway. AFRINTEL analysed the supplied tabular excerpt, which contains business billing fields, SMS traffic metadata and phone numbers; no personal values are reproduced. Claimed volumes (3.4 million numbers and more than 35,698,321 SMS events) are unverified. Displayed operator totals sum to 3,397,319 numbers, 26,839 below the claimed total, and 23,706,978 messages, at least 11,991,343 below the stated event threshold. Listed sender brands span gaming/betting, technology, finance and utilities. At the December 2 check, the forum's download links were inaccessible, so the claimed full database could not be retrieved or examined. Keccel is counted as one Data Leak record with an analysed sample among July's 35 incidents.

[French victim records](./victims_FR.md) · [English victim records](./victims.md)

### Visualisations

![Types](assets/type_EN.png)
![Type distribution](assets/type_pie_EN.png)
![Countries](assets/geo_EN.png)
![Country distribution](assets/geo_pie_EN.png)
![Sectors](assets/sector_EN.png)
![Sector distribution](assets/sector_pie_EN.png)
![Actors](assets/actor_top10_EN.png)
![Top 5 countries](assets/country_top5_EN.png)
