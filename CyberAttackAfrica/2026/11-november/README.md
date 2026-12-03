# AFRINTEL - CTI report: cyber incidents in Africa, November 2026

**Period:** 1–30 November 2026 · **Monitoring cutoff:** 2 December 2026.  
**Scope:** publications and events monitored by AFRINTEL; [English victim records](./victims.md) · [Rapport français](./README_FR.md).

![November in numbers](assets/cover_EN.png)

## 1. Executive summary

In November, AFRINTEL documented **50 distinct records across 15 countries**: 25 ransomware listings, 13 data leaks, 7 system intrusions and 5 defacement cases. These records point to a concrete risk: data held by a platform or supplier can be reused to deceive customers and partners long after exposure.

South Africa accounts for 14 records, Egypt for 7, and Morocco and Nigeria for 6 each. This distribution depends on accessible sources and does not directly measure national risk. Several financial and travel organisations reported unauthorised access or exposure involving suppliers. Booking and payment information can support targeted fraud.

**Leadership priorities:** protect data accessible to suppliers, verify payment-detail changes through an independent channel and test recovery capacity. CTI teams should track group listings, deadlines and actual disclosure separately.

## 2. Scope and method

Each record represents a monitored case, including an organisation’s statement, criminal publication, sample or reported attempt. Publication dates do not establish initial access dates. Multiple publications grouped in one case are counted once, including EKwiiK and Bob Group. Actor-reported quantities remain claims; a ransomware listing does not necessarily establish encryption.

## 3. Overview

| Type | Records | Share |
|---|---:|---:|
| Ransomware | 25 | 50% |
| Data Leak | 13 | 26% |
| System Intrusion | 7 | 14% |
| Defacement | 5 | 10% |
| **Total** | **50** | **100%** |

| Country | Records | Country | Records |
|---|---:|---|---:|
| South Africa | 14 | Egypt | 7 |
| Morocco | 6 | Nigeria | 6 |
| Kenya | 4 | Ethiopia | 3 |
| Botswana | 2 | Cameroon | 1 |
| Libya | 1 | Mauritius | 1 |
| Tanzania | 1 | Mozambique | 1 |
| Tunisia | 1 | Benin | 1 |
| Ghana | 1 | **Total** | **50** |

Record statuses comprise 32 `Claim - Unverified`, 5 `Claim - Data Sample Published`, 9 `Victim Confirmed`, 2 `Corroborated`, 1 `Attempted - Blocked` and 1 victim notification with scope under assessment. These categories describe documentary maturity and are not equivalent proof of compromise.

The Gentlemen appears in six records; 14 records list an `Unknown` actor. Names are publishing accounts or groups reported in the records, without automatic technical attribution.

![Types](assets/type_EN.png)

![Type shares](assets/type_pie_EN.png)

![Countries](assets/geo_EN.png)

![Geographic concentration](assets/geo_pie_EN.png)

![Regions](assets/region_pie_EN.png)

Each record has one primary sector for this chart. STATISTIQUES_VALIDEES.json preserves the original sector alongside each grouping.

![Sectors](assets/sector_EN.png)

![Sector shares](assets/sector_pie_EN.png)

![Statuses](assets/evidence_EN.png)

![Status shares](assets/evidence_pie_EN.png)

![Accounts and groups](assets/actor_EN.png)

### Monthly composition by incident type

| Record type | October | November | Change |
|---|---:|---:|---:|
| Ransomware | 17 | 25 | +8 |
| Data leak | 23 | 13 | −10 |
| System intrusion | 5 | 7 | +2 |
| Access sale | 3 | 0 | −3 |
| Defacement | 0 | 5 | +5 |

This comparison describes the composition of the records documented in each monthly corpus. It does not measure the number of attacks that actually occurred or confirmed compromises. A publication or monitoring date does not establish the date of initial access.

![Monthly comparison](assets/comparison_EN.png)

## 4. Ransomware: track deadlines and disclosure

The 25 ransomware records cover public, industrial, financial, educational and service organisations. They identify the organisations named and the groups listing them. A listing, its deadline and the availability of files are distinct stages of extortion.

**HYFLOCK: Cameroon and Morocco.** The group listed Cameroon’s Ministry of Defence and Africapital Management, a Moroccan asset manager. For Cameroon, it claims more than 6 million records including personnel and audit information: this is a claimed row count, not a count of people. Material supplied on 2 December shows five directories and ZIP buttons; a monitoring note reports a 110 GB release. For Africapital, the monitoring note mentions a claimed 180 GB and no accessible data after the deadline; the page displays both “DATA RELEASED” and “PENDING”. Neither volume is visible in the supplied materials, and AFRINTEL has not verified actual file access. The exact Moroccan deadline remains unknown.

Negotiation or payment can explain a lack of publication after a deadline. Delay, unavailability, transfer or resale, and an exaggerated claim are other hypotheses. The outcome and payment cannot be established from a download button alone. Monitoring should record the time of each observation and follow any later reappearance of data, without automatically equating reappearance with a sale.

## 5. Priority cases

**Travel and suppliers.** NightsBridge reported access to booking information from several accommodation providers. LekkeSlaap said it contained access linked to calendar synchronisation. Travelstart notified customers after access to booking information; fraudulent messages using flight details were reported. Technical links between these cases have not been established. [NightsBridge](https://mybroadband.co.za/news/security/676082-ai-agent-believed-to-have-breached-south-african-platform-that-handles-bookings-for-10000-hotels-guesthouses-lodges-and-bbs.html) · [LekkeSlaap](https://www.itweb.co.za/article/accommodation-booking-platform-lekkeslaap-suffers-cyber-attack/KBpdgvpmwV47LEew) · [Travelstart](https://www.itweb.co.za/article/online-travel-agency-travelstart-hacked/RgeVDqPR2nV7KJN3).

**Financial services.** Bob Shop said encrypted card data was copied alongside its encryption key; Bob Pay said it did not store full card numbers or security codes. Lesaka placed its incident in a former external file-sharing system and estimated the potential scope at less than 3% of its merchant base. Purple Group described unauthorised access to its cloud environment and a phased restoration. [Bob Pay](https://www.bobpay.co.za/post/notice-of-a-security-incident) · [Lesaka](https://www.mybroadband.co.za/news/security/679079-major-south-african-financial-technology-company-suffers-data-breach-that-involved-personal-information.html) · [Purple Group](https://www.moneyweb.co.za/mny_sens/purple-group-limited-cybersecurity-incident-at-easyequities/).

**KDE, Morocco.** MedusaLocker listed an entity associated with `icn.ma`. A personnel CSV examined in full contains 99 rows and 12 columns, including HR, salary and identity fields. The inventoried document corpus contains 5,583 files; 1,521 of 1,658 PDFs have an exploitable text layer. Other formats were not read in full and 137 PDFs without a text layer were not exhaustively OCR processed. The precise legal entity, technical provenance and overall scope remain unestablished. The local material was supplied on 1 December, after the reporting period.

**eCitizen, Kenya.** ByteToBreach claimed approximately 740 GB; the government said it was investigating. Daily Nation reported examining files and referred to more than 32 million records. Neither figure represents a volume validated by AFRINTEL or an established count of unique individuals. [Reported investigation](https://citizen.digital/article/probe-after-hackers-allegedly-breach-ecitizen-steal-millions-of-personal-data-n394464) · [Daily Nation](https://beta.nation.co.ke/kenya/news/ecitizen-hackers-begin-leaking-data-of-32-million-kenyans-on-dark-web-5687214).

**Attempts and continuity.** Lendsqr said it blocked attempts against its platform on 2 and 3 November, with no identified data or financial loss. Air Botswana confirmed access to internal systems holding employee information and suspects ransomware; it said flight and booking systems were outside the affected scope. [Lendsqr](https://dejiolowe.com/2026/11/04/lendsqr-is-battling-a-wave-of-cyberattacks-and-im-done-keeping-quiet-about-it/) · [Air Botswana](https://itweb.africa/article/air-botswana-probes-suspected-cyberattack/GxwQDq1DLy8MlPVo).

**Education and public services.** In Salé, five examined images include school certificates and an extract relating to Ard Essalam 2 staff. Their headers link them to the school context; the source system remains to be established. In Ethiopia, an N0n listing claims student and employee records for Ardi Youth Academy; the quantities are those asserted by the actor. In Tunisia, a publication naming Sidi El Hani municipality refers to a database and encryption. Effects on services remain to be established.

**Defacement.** Five records concern sites in Morocco, Nigeria and Ethiopia. Two Moroccan publications share a pseudonym; this does not establish a common access route or a single campaign. A modified page can support fraud or damage trust, without by itself establishing exposure of application databases.

**Signals tracked outside the count.** A Bank of Ghana alert concerns the financial sector without identifying individual affected organisations. Notifications in Namibia extend monitoring around CiMSO; linking Gondwana to the same incident remains a hypothesis. These observations do not create an additional record within the 50 cases. [Bank of Ghana](https://www.bog.gov.gh/wp-content/uploads/2026/11/PRESS-RELEASE-RECENT-CYBER-ATTACKS-AND-SERVICE-DISRUPTIONS-MEASURES-TO-SAFEGUARD-THE-FINANCIAL-SYSTEM-AND-PROTECT-CUSTOMERS-FUNDS-29112026-1.pdf).

## 6. Risks and SOC priorities

Contact and booking information supports impersonation of a business relationship. HR and financial documents increase fraud and employee-targeting risks. Payment, hosting and booking suppliers may amplify exposure; organisations should establish actual scope rather than assume access to every client.

The following detection hypotheses are preventive and do not describe an observed attack chain for every case: unusual use of valid accounts (MITRE ATT&CK T1078), data collection from a local system (T1005), unusual transfer to an external service (T1567), and encryption of files for impact (T1486). Test their relevance against available logs.

**Within 7 days:** review third-party access, privileged sessions and supplier notices; warn staff about payment requests based on real bookings. **Within 30 days:** test export alerts, secret rotation and backup restoration. **Within 90 days:** measure logging coverage, review notification agreements and exercise supplier-related incident response.

| Owner | Action | Expected outcome |
|---|---|---|
| SOC, fraud and support | Verify payment-detail changes through an independent channel. | Sample of verified requests and an impersonation response procedure. |
| IAM and cloud teams | Review privileged sessions and supplier access. | Reviewed-access inventory, revocations and logging coverage. |
| CISO, procurement and privacy | Map suppliers holding identity, payment or booking data. | Inventory of copies, emergency contacts and notification timelines. |
| Infrastructure and incident response | Restore an isolated backup and exercise a supplier incident. | Measured recovery time and assigned corrective actions. |

![SOC timeline](assets/workflow_EN.png)

## 7. Monitoring and follow-up

Parity of dates, domains, narrative figures, normalised sectors and ransomware lifecycle metadata has not been fully audited. Deadlines and data availability can change. Ransom payment, resale and access methods cannot be inferred from an absence of publication. Case details and sources are available in the [victim records](./victims.md).

The SA Home Loans and Travelstart records distinguish the earliest reports found, on 25 and 20 November respectively, from their detection dates. The 50 records describe the documented scope; sector alerts without named victims are not converted into individual incidents.

**AFRINTEL** · Cyber threat monitoring and analysis across Africa.
