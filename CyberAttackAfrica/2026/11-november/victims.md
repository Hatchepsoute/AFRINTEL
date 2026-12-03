![AFRINTEL](https://img.shields.io/badge/AFRINTEL-Cyber%20Threat%20Intelligence-blue)
![Scope](https://img.shields.io/badge/Scope-Africa-orange)
![Data Source](https://img.shields.io/badge/Data%20Source-OSINT-darkgreen)
![Intel Type](https://img.shields.io/badge/Intel-CTI-purple)

# List of African cyberattack victims in November 2026 (51 records)

👉🏾 [**French version available here**](./victims_FR.md)

## November 2026

**Monthly tracking status: Draft** - corpus of 51 records published or observed in November 2026. Monthly statistics are available in the [illustrated report](./README.md).

### 2 November 2026

#### 🇿🇦 South Africa - MegChem

- **Incident date :** Undetermined
- **Initial publication date :** 2 November 2026
- **Actor / Group :** The Gentlemen
- **Sector :** Industrial engineering
- **Associated website :** `megchem.com`
- **Incident type :** Ransomware
- **Status :** Claim - Unverified
- **Confidence level :** Low
- **Impact level :** Level 2 (potential)
- **Victim description :** South African engineering services company.
- **Analysis :** The Gentlemen listed MegChem on its victim site. The scope of the alleged access, the data involved and the disclosure status remain undetermined.
- **Public sources :** [ATLAS • Afrique du Sud](https://atlas.brandefense.io/ransomware-intelligence/countries/south-africa) · [Cyber Palava](https://cyberpalava.com/tracker)

<!-- afrintel:ransomware-lifecycle
listing_status: observed
listing_first_observed_at:
listing_last_observed_at:
sample_status: unknown
deadline_at:
deadline_status: unknown
disclosure_status: unknown
victim_confirmation: none-observed
negotiation_status: unknown
ransom_payment_status: unknown
resale_status: unknown
last_checked_at: 2026-11-30
-->

#### 🇿🇦 South Africa - NightsBridge

- **Incident date :** 2 November 2026, detection
- **Initial publication date :** 5 November 2026
- **Actor / Group :** Unknown
- **Sector :** Hospitality / booking software
- **Associated website :** `nightsbridge.com`
- **Incident type :** Data Leak
- **Status :** Victim Confirmed
- **Confidence level :** Very High
- **Impact level :** Level 4 (potential)
- **Victim description :** South African accommodation booking software provider.
- **Analysis :** Management reported unusual activity on 2 November and access to booking data from several client properties. Contact details and booking references were involved. The company’s suggestion that an AI agent was used remains a hypothesis.
- **Public sources :** [MyBroadband • déclaration de NightsBridge](https://mybroadband.co.za/news/security/676082-ai-agent-believed-to-have-breached-south-african-platform-that-handles-bookings-for-10000-hotels-guesthouses-lodges-and-bbs.html) · [ITWeb • déclaration de LekkeSlaap](https://www.itweb.co.za/article/accommodation-booking-platform-lekkeslaap-suffers-cyber-attack/KBpdgvpmwV47LEew)

### 2–3 November 2026

#### 🇳🇬 Nigeria - Lendsqr

- **Incident date:** 2–3 November 2026, the window reported by Lendsqr for the wave directly targeting its platform.
- **Initial publication date:** 4 November 2026, statement from company management.
- **Actor / Group:** Unknown
- **Sector:** Financial services / lending technology
- **Associated website:** [lendsqr.com](https://lendsqr.com/)
- **Incident type:** System Intrusion
- **Status:** Attempted - Blocked
- **Confidence level:** High
- **Impact level:** Level 1 (reported impact)
- **Victim description:** Lendsqr provides a lending management platform to financial institutions and lenders.
- **Observed evidence:** Management described a wave of direct access attempts on 2 and 3 November, said the attempts were blocked and reported no financial loss, data loss or customer account compromise.
- **Analysis:** An earlier wave involving code repositories began on 30 October. The actor’s identity and any link to other attacks on Nigerian fintechs remain undetermined.
- **Public sources:** [Statement from Lendsqr management, 4 November 2026](https://dejiolowe.com/2026/11/04/lendsqr-is-battling-a-wave-of-cyberattacks-and-im-done-keeping-quiet-about-it/) · [Lendsqr security advisory, 6 November 2026](https://blog.lendsqr.com/nigerian-financial-institutions-are-under-attack/)

### 3 November 2026

#### 🇧🇼 Botswana - Air Botswana

- **Incident date :** 3 November 2026, date reported by the airline
- **Initial publication date :** 5 November 2026
- **Actor / Group :** Unknown
- **Sector :** Civil aviation
- **Associated website :** `airbotswana.co.bw`
- **Incident type :** System Intrusion
- **Status :** Victim Confirmed
- **Confidence level :** Very High
- **Impact level :** Level 3 (CTI assessment)
- **Victim description :** Botswana’s national airline.
- **Analysis :** The airline confirmed unauthorised access to internal systems holding employee information. It suspects ransomware. According to its notice, reservations, flight operations and flight safety systems were outside the affected scope.
- **Public sources :** [African Pilot • communiqué d’Air Botswana](https://africanpilot.africa/air-botswana-cybersecurity-incident-suspected-ransomware-attack/) · [ITWeb Africa • Air Botswana](https://itweb.africa/article/air-botswana-probes-suspected-cyberattack/GxwQDq1DLy8MlPVo)

### 4 November 2026

#### 🇲🇦 Morocco - KDE

- **Incident date :** Undetermined
- **Initial publication date :** 4 November 2026
- **Actor / Group :** MedusaLocker
- **Sector :** Industrial / automotive, as described in the listing
- **Associated website :** `icn.ma`
- **Incident type :** Ransomware
- **Status :** Claim - Data Sample Published
- **Confidence level :** Medium
- **Impact level :** Level 4 (potential)
- **Victim description :** Moroccan industrial entity named KDE in the listing.
- **In-depth analysis of accessible content :** The supplied local sample contains a personnel CSV with **99 data rows and 12 columns**, with no exact duplicate row. It contains fields for salary information, employment, family status, number of children, residence/work permits, birth dates, employment start and seniority dates, social security numbers and employee units. Four birth dates are missing; the other table fields are populated. The document corpus contains **5,583 files** totalling approximately **2.46 GB** excluding the CSV: **1,658 PDFs, 1,185 XLSX, 313 CSV, 137 DOCX, 75 XLS, 54 XLSB, 2,016 XML files and 28 SQLite databases**, including Reports (3,118 files), Marketing (1,434), Financial (522), Clients (144), Legal (139) and HR (18). Text extraction covered all **1,658 PDFs**: **1,521** contain an exploitable text layer and **137** do not; the analysis covered **15,514,271 characters and 2,313,226 words**. Lexical occurrences in extracted text include **62,681 HR markers**, **1,606 identity markers**, **177,371 financial markers**, **7,346 commercial markers**, **3,711 legal/administrative markers** and **1,463 technical markers**. These occurrences are not counts of unique people or records. The supplied personnel CSV was inspected in full; the other CSV files, office formats, XML and databases were inventoried, but their content was not read cell-by-cell or record-by-record. The 137 PDFs without text, embedded images and undecoded binary formats were not extrapolated or subjected to exhaustive OCR.
- **Qualification :** The observed elements corroborate the existence of a structured corpus associated with the `icn.ma` directory and containing sensitive HR and financial data. They do not prove the acquisition method, corpus completeness, number of people affected, encryption or official victim confirmation. The exact legal entity behind the KDE label remains to be confirmed.
- **Public sources and local evidence :** [SOCRadar • KDE](https://ransomware.socradar.io/victims/kde-medusalocker-8a0edfe6) · [ATLAS • Morocco](https://atlas.brandefense.io/ransomware-intelligence/countries/morocco) · local sample supplied on 1 December 2026; CSV SHA-256: `1ce127fed65666f301791ad5a2b0f72cef476226205d593b9524e027f2bc5e56`

<!-- afrintel:ransomware-lifecycle
listing_status: observed
listing_first_observed_at:
listing_last_observed_at:
sample_status: sample-reviewed
deadline_at:
deadline_status: unknown
disclosure_status: release-reviewed
victim_confirmation: none-observed
negotiation_status: unknown
ransom_payment_status: unknown
resale_status: unknown
last_checked_at: 2026-12-01
-->

#### 🇪🇬 Egypt - PetroShahd (ENAP Sipetrol International, branche Égypte)

- **Incident date :** Undetermined
- **Initial publication date :** 4 November 2026
- **Actor / Group :** Aoqin
- **Sector :** Energy / oil and gas
- **Associated website :** Undisclosed
- **Incident type :** Ransomware
- **Status :** Claim - Unverified
- **Confidence level :** Medium
- **Impact level :** Level 3 (potential)
- **Victim description :** Egyptian operations of a Chilean oil operator.
- **Analysis :** The claim names ENAP Sipetrol’s Egyptian operations. ISSA Egypt and Cybersecurity Tracker date the first listing to 4 November, while Cyber Palava reflects a 10 November observation. CyberMonit reports a stated deadline of 10 November at 17:00 UTC and claims concerning customer and banking data. Actual disclosure remains undetermined.
- **Public sources :** [ISSA Egypt • PetroShahd](https://issa-eg.org/ransomware-group-claims-to-have-targeted-petroshahd-in-egypt/) · [Cybersecurity Tracker • PetroShahd](https://cybersecuritytracker.ai/breaches/?record=67629) · [CyberMonit • Aoqin](https://cybermonit.com/en/ransomware/groups/aoqin) · [Cyber Palava](https://cyberpalava.com/tracker)

<!-- afrintel:ransomware-lifecycle
listing_status: observed
listing_first_observed_at:
listing_last_observed_at:
sample_status: unknown
deadline_at: 2026-11-10T17:00:00Z
deadline_status: expired
disclosure_status: unknown
victim_confirmation: none-observed
negotiation_status: unknown
ransom_payment_status: unknown
resale_status: unknown
last_checked_at: 2026-11-30
-->

### 5 November 2026

#### 🇿🇦 South Africa - LekkeSlaap

- **Incident date :** Around 5 November 2026, detection and notification reported
- **Initial publication date :** Around 5 November 2026, reported notice.
- **Actor / Group :** Unknown
- **Sector :** Travel / accommodation booking
- **Associated website :** `lekkeslaap.co.za`
- **Incident type :** Data Leak
- **Status :** Victim Confirmed
- **Confidence level :** Very High
- **Impact level :** Level 3 (potential)
- **Victim description :** South African accommodation booking platform.
- **Analysis :** The platform said it detected and contained unauthorised access involving calendar synchronisation. Reported data included travellers’ contact details and booking references, which could be used in fraudulent payment requests.
- **Public sources :** [ITWeb • déclaration de LekkeSlaap](https://www.itweb.co.za/article/accommodation-booking-platform-lekkeslaap-suffers-cyber-attack/KBpdgvpmwV47LEew) · [The Detail](https://thedetail.co.za/articles/bob-shop-lekkeslaap-south-africa-breach-methods/)

### 7 November 2026

#### 🇳🇬 Nigeria - Living Word Schools

- **Incident date :** Undetermined
- **Initial publication date :** 7 November 2026
- **Actor / Group :** Vexy Ransomware
- **Sector :** Education
- **Associated website :** `livingwordschools.org`
- **Incident type :** Ransomware
- **Status :** Claim - Unverified
- **Confidence level :** Low
- **Impact level :** Level 3 (potential)
- **Victim description :** Nigerian education institution associated with the cited domain.
- **Analysis :** ATLAS dates the Vexy Ransomware listing for the school to 7 November. The actor is recorded as the claimant. The source does not establish exposure of student records.
- **Public sources :** [ATLAS • Nigeria](https://atlas.brandefense.io/ransomware-intelligence/countries/nigeria)

<!-- afrintel:ransomware-lifecycle
listing_status: observed
listing_first_observed_at:
listing_last_observed_at:
sample_status: unknown
deadline_at:
deadline_status: unknown
disclosure_status: unknown
victim_confirmation: none-observed
negotiation_status: unknown
ransom_payment_status: unknown
resale_status: unknown
last_checked_at: 2026-11-30
-->

### 8 November 2026

#### 🇳🇬 Nigeria - Kadick

- **Incident date :** Undetermined
- **Initial publication date :** 8 November 2026
- **Actor / Group :** DeadLock
- **Sector :** Telecommunications / distribution
- **Associated website :** `kadickintegrated.com`
- **Incident type :** Ransomware
- **Status :** Claim - Unverified
- **Confidence level :** Low
- **Impact level :** Level 2 (potential)
- **Victim description :** Nigerian provider associated with telecommunications distribution.
- **Analysis :** ATLAS records a DeadLock listing for Kadick. Service impact and the nature of any extracted data remain unknown.
- **Public sources :** [ATLAS • Nigeria](https://atlas.brandefense.io/ransomware-intelligence/countries/nigeria)

<!-- afrintel:ransomware-lifecycle
listing_status: observed
listing_first_observed_at:
listing_last_observed_at:
sample_status: unknown
deadline_at:
deadline_status: unknown
disclosure_status: unknown
victim_confirmation: none-observed
negotiation_status: unknown
ransom_payment_status: unknown
resale_status: unknown
last_checked_at: 2026-11-30
-->

### 9 November 2026

#### 🇿🇦 South Africa - Bloomreach / Bash (The Foschini Group)

- **Incident date :** Undetermined
- **Initial publication date :** 9 November 2026
- **Actor / Group :** N0n
- **Sector :** E-commerce / technology supplier
- **Associated website :** `bash.com`
- **Incident type :** Data Leak
- **Status :** Corroborated
- **Confidence level :** High
- **Impact level :** Level 3 (potential)
- **Victim description :** Bash is the South African TFG group’s e-commerce platform. Bloomreach provides technology services.
- **Analysis :** The first N0n listing is linked to the label Company #171 on 9 November. The named Bash listing is dated 16 November. TFG says Bloomreach notified it about Bash-related data and places the access at that supplier. The 151,825 chat sessions claimed by N0n remain an actor-reported figure. This record is separate from AZOZA.
- **Public sources :** [MyBroadband • réponse de TFG](https://mybroadband.co.za/news/security/678969-hackers-steal-id-numbers-and-personal-information-of-south-african-retail-giants-customers.html) · [Breaches.Africa](https://breaches.africa/breaches/the-foschini-group-bash-com-2026-11-16-a3aad070) · [ATLAS • Afrique du Sud](https://atlas.brandefense.io/ransomware-intelligence/countries/south-africa)

#### 🇨🇲 Cameroon - Cameroon Ministry of Defence

- **Incident date :** Undetermined
- **Initial publication date :** 9 November 2026
- **Actor / Group :** HYFLOCK
- **Sector :** Defence / public sector
- **Associated website :** `mindef.gov.cm`
- **Incident type :** Ransomware
- **Status :** Claim - Unverified
- **Confidence level :** Medium
- **Impact level :** Level 4 (potential)
- **Victim description :** Cameroon’s defence administration.
- **Analysis :** HYFLOCK published a listing naming Cameroon’s Ministry of Defence. AFRINTEL’s monitoring record for 2 December 2026 lists a volume of **110 GB** for this disclosure. The HYFLOCK page displayed five directories with a ZIP download option. The total archive volume was not independently measured. HYFLOCK also claims more than 6 million records relating to military personnel and audit logs. This is the group’s reported row count, not a count of people. The archive contents and completeness have not been examined; the data categories are those described in the HYFLOCK publication.
- **Public sources :** [Breaches.Africa](https://breaches.africa/breaches/cameroon-ministry-of-defence-2026-11-09-d8495b74) · [Cyber Palava](https://cyberpalava.com/tracker)

<!-- afrintel:ransomware-lifecycle
listing_status: observed
listing_first_observed_at:
listing_last_observed_at: 2026-12-02
sample_status: unknown
deadline_at:
deadline_status: unknown
disclosure_status: full-claimed
victim_confirmation: none-observed
negotiation_status: unknown
ransom_payment_status: unknown
resale_status: unknown
last_checked_at: 2026-12-02
-->

#### 🇱🇾 Libya - National Investment Holding Company

- **Incident date :** Undetermined
- **Initial publication date :** 9 November 2026
- **Actor / Group :** Krybit
- **Sector :** Investment / holding company
- **Associated website :** `niclibya.com`
- **Incident type :** Ransomware
- **Status :** Claim - Unverified
- **Confidence level :** Medium
- **Impact level :** Level 2 (potential)
- **Victim description :** Libyan holding company based in Tripoli.
- **Analysis :** The group named the Libyan holding company and its domain. Sources provide no detail on the volume or content of the alleged data.
- **Public sources :** [Breaches.Africa](https://breaches.africa/breaches/national-investment-holding-company-2026-11-09-8d717094) · [Cyber Palava](https://cyberpalava.com/tracker)

<!-- afrintel:ransomware-lifecycle
listing_status: observed
listing_first_observed_at:
listing_last_observed_at:
sample_status: unknown
deadline_at:
deadline_status: unknown
disclosure_status: unknown
victim_confirmation: none-observed
negotiation_status: unknown
ransom_payment_status: unknown
resale_status: unknown
last_checked_at: 2026-11-30
-->

#### 🇿🇦 South Africa - Ornico

- **Incident date :** Undetermined
- **Initial publication date :** 9 November 2026
- **Actor / Group :** Global Secret Group
- **Sector :** Media monitoring / professional services
- **Associated website :** `ornico.co`
- **Incident type :** Ransomware
- **Status :** Claim - Unverified
- **Confidence level :** Medium
- **Impact level :** Level 3 (potential)
- **Victim description :** South African media information and monitoring company.
- **Analysis :** The listing claims 216 GB and 583,507 files. These are actor-supplied figures. The types of files and possible personal information remain undetermined.
- **Public sources :** [Breaches.Africa](https://breaches.africa/breaches/ornico-2026-11-09-f8b4164e) · [ATLAS • Afrique du Sud](https://atlas.brandefense.io/ransomware-intelligence/countries/south-africa)

<!-- afrintel:ransomware-lifecycle
listing_status: observed
listing_first_observed_at:
listing_last_observed_at:
sample_status: unknown
deadline_at:
deadline_status: unknown
disclosure_status: unknown
victim_confirmation: none-observed
negotiation_status: unknown
ransom_payment_status: unknown
resale_status: unknown
last_checked_at: 2026-11-30
-->

#### 🇰🇪 Kenya - Roodito

- **Incident date :** Undetermined
- **Initial publication date :** 9 November 2026
- **Actor / Group :** Sophia01
- **Sector :** Education / e-learning
- **Associated website :** `roodito.com`
- **Incident type :** Data Leak
- **Status :** Claim - Data Sample Published
- **Confidence level :** Medium
- **Impact level :** Level 3 (potential)
- **Victim description :** E-learning platform associated with Kenya.
- **Analysis :** Breaches.Africa reports a sample containing contact details and password hashes. The account creation dates cited are from July–August 2020. November dates the reported offer for sale. The age of the accounts, the date of initial access and total volume are separate questions.
- **Public sources :** [Breaches.Africa](https://breaches.africa/breaches/roodito-2026-11-09-0456b39c)

### 11 November 2026

#### 🇪🇹 Ethiopia - Ardi Youth Academy

- **Incident date :** Undetermined
- **Initial publication date :** 11 November 2026
- **Actor / Group :** N0n
- **Sector :** Education
- **Associated website :** Undisclosed
- **Incident type :** Ransomware
- **Status :** Claim - Unverified
- **Confidence level :** Medium
- **Impact level :** Level 4 (potential)
- **Victim description :** School in Ethiopia.
- **Analysis :** Breaches.Africa links the school to the anonymous Company #212 listing dated 11 November. The group claims records for 2,210 pupils and 279 employees, including education and payroll data. The technical source, the volumes and dataset availability remain to be confirmed.
- **Public sources :** [Breaches.Africa](https://breaches.africa/breaches/ardi-youth-academy-2026-11-11-3d9b5b95) · [Cyber Palava](https://cyberpalava.com/tracker)

<!-- afrintel:ransomware-lifecycle
listing_status: observed
listing_first_observed_at:
listing_last_observed_at:
sample_status: unknown
deadline_at:
deadline_status: unknown
disclosure_status: unknown
victim_confirmation: none-observed
negotiation_status: unknown
ransom_payment_status: unknown
resale_status: unknown
last_checked_at: 2026-11-30
-->

#### 🇿🇦 South Africa - Esri South Africa

- **Incident date :** Undetermined
- **Initial publication date :** 11 November 2026
- **Actor / Group :** The Gentlemen
- **Sector :** Geospatial technology
- **Associated website :** `esri-southafrica.com`
- **Incident type :** Ransomware
- **Status :** Claim - Unverified
- **Confidence level :** Medium
- **Impact level :** Level 3 (potential)
- **Victim description :** Distributor of the ArcGIS platform in southern Africa.
- **Analysis :** The South African ArcGIS distributor was named in a The Gentlemen listing. Sources document the name and domain. Exposure of geospatial data or customer environments has not been established.
- **Public sources :** [Breaches.Africa](https://breaches.africa/breaches/esri-south-africa-2026-11-11-7437be02) · [ATLAS • Afrique du Sud](https://atlas.brandefense.io/ransomware-intelligence/countries/south-africa)

<!-- afrintel:ransomware-lifecycle
listing_status: observed
listing_first_observed_at:
listing_last_observed_at:
sample_status: unknown
deadline_at:
deadline_status: unknown
disclosure_status: unknown
victim_confirmation: none-observed
negotiation_status: unknown
ransom_payment_status: unknown
resale_status: unknown
last_checked_at: 2026-11-30
-->

#### 🇰🇪 Kenya - Triad Architects

- **Incident date :** Undetermined
- **Initial publication date :** 11 November 2026
- **Actor / Group :** The Gentlemen
- **Sector :** Architecture / professional services
- **Associated website :** `triad.co.ke`
- **Incident type :** Ransomware
- **Status :** Claim - Unverified
- **Confidence level :** Medium
- **Impact level :** Level 2 (potential)
- **Victim description :** Architecture firm based in Nairobi.
- **Analysis :** The group posted a listing for a Nairobi firm using the domain `triad.co.ke`. The data and systems involved remain undetermined.
- **Public sources :** [Breaches.Africa](https://breaches.africa/breaches/triad-architects-2026-11-11-42e0fff1) · [Cyber Palava](https://cyberpalava.com/tracker)

<!-- afrintel:ransomware-lifecycle
listing_status: observed
listing_first_observed_at:
listing_last_observed_at:
sample_status: unknown
deadline_at:
deadline_status: unknown
disclosure_status: unknown
victim_confirmation: none-observed
negotiation_status: unknown
ransom_payment_status: unknown
resale_status: unknown
last_checked_at: 2026-11-30
-->

### 12 November 2026

#### 🇳🇬 Nigeria - Franc-Oil

- **Incident date :** Undetermined
- **Initial publication date :** 12 November 2026
- **Actor / Group :** Vexy Ransomware
- **Sector :** Energy / offshore marine services
- **Associated website :** `franc-oiloffshore.com.ng`
- **Incident type :** Ransomware
- **Status :** Claim - Unverified
- **Confidence level :** Medium
- **Impact level :** Level 3 (potential)
- **Victim description :** Nigerian maritime and offshore support services provider.
- **Analysis :** Vexy Ransomware named this Nigerian offshore services provider. The listing identifies the domain. Any exfiltration volume and effects on operations remain unknown.
- **Public sources :** [Breaches.Africa](https://breaches.africa/breaches/franc-oil-2026-11-12-c0c9399b) · [ATLAS • Nigeria](https://atlas.brandefense.io/ransomware-intelligence/countries/nigeria) · [Cyber Palava](https://cyberpalava.com/tracker)

<!-- afrintel:ransomware-lifecycle
listing_status: observed
listing_first_observed_at:
listing_last_observed_at:
sample_status: unknown
deadline_at:
deadline_status: unknown
disclosure_status: unknown
victim_confirmation: none-observed
negotiation_status: unknown
ransom_payment_status: unknown
resale_status: unknown
last_checked_at: 2026-11-30
-->

#### 🇿🇦 South Africa - Bob Group / Bob Shop and Bob Pay

- **Incident date :** 20 October to 1 November 2026, reported window
- **Initial publication date :** 12 November 2026 (Bob Shop), then 13 November 2026 (Bob Pay)
- **Actor / Group :** Unknown
- **Sector :** E-commerce / payment services
- **Associated website :** `bobshop.co.za` / `bobpay.co.za`
- **Incident type :** Data Leak
- **Status :** Victim Confirmed
- **Confidence level :** High
- **Impact level :** Level 3 (potential)
- **Victim description :** South African group operating an online marketplace and a payment service.
- **Analysis :** Bob Shop said encrypted card data was copied together with its encryption key. Bob Pay said it did not store full card numbers or security codes. The two notices address different scopes of a single incident reported by Bob Group.
- **Public sources :** [Bob Pay](https://www.bobpay.co.za/post/notice-of-a-security-incident) · [TechCentral](https://techcentral.co.za/bob-shop-data-breach-card-numbers-encryption-key/288371/)

### 13 November 2026

#### 🇲🇺 Mauritius - BAE Exchange

- **Incident date :** Undetermined
- **Initial publication date :** 13 November 2026
- **Actor / Group :** The Gentlemen
- **Sector :** Financial services / money transfers
- **Associated website :** `baexchange.mu`
- **Incident type :** Ransomware
- **Status :** Claim - Unverified
- **Confidence level :** Medium
- **Impact level :** Level 3 (potential)
- **Victim description :** Financial services platform identified in Port Louis.
- **Analysis :** The listing cites the Mauritian domain `baexchange.mu` and makes a broad data claim. The customer base cited by the actor does not establish how many individuals were affected. A separate index’s reference to Kenya is unsupported for the targeted system.
- **Public sources :** [Breaches.Africa](https://breaches.africa/breaches/bae-exchange-2026-11-13-3974ebef) · [Cyber Palava](https://cyberpalava.com/tracker)

<!-- afrintel:ransomware-lifecycle
listing_status: observed
listing_first_observed_at:
listing_last_observed_at:
sample_status: unknown
deadline_at:
deadline_status: unknown
disclosure_status: unknown
victim_confirmation: none-observed
negotiation_status: unknown
ransom_payment_status: unknown
resale_status: unknown
last_checked_at: 2026-11-30
-->

#### 🇧🇼 Botswana - EKwiiK / Ideal Prepaid Botswana (EazyPay)

- **Incident date :** Undetermined
- **Initial publication date :** 13 November 2026
- **Actor / Group :** N0n / PixelLeaks
- **Sector :** Payments / prepaid services
- **Associated website :** `ekwiik.com`
- **Incident type :** Ransomware
- **Status :** Claim - Unverified
- **Confidence level :** Medium
- **Impact level :** Level 4 (potential)
- **Victim description :** Payments and prepaid services platform operating in Botswana.
- **Analysis :** N0n first listed Company #216 on 13 November. PixelLeaks then named EKwiiK/EazyPay on 18 November with a stated 22 November deadline. Its claim includes 818,849 wallet transactions and technical data. The report’s text places the platform in Botswana despite a Kenya label in one index. Both listings are retained under one record pending evidence of separate intrusions. The number of individuals and actual disclosure remain undetermined.
- **Public sources :** [Breaches.Africa](https://breaches.africa/breaches/ekwiik-ideal-prepaid-botswana-2026-11-13-d6cac3c8) · [Breaches.Africa](https://breaches.africa/breaches/ekwiik-eazypay-2026-11-18-93b708bd) · [Cybersecurity Tracker • EKwiiK](https://cybersecuritytracker.ai/breaches/?record=68914) · [Cyber Palava](https://cyberpalava.com/tracker)

<!-- afrintel:ransomware-lifecycle
listing_status: observed
listing_first_observed_at:
listing_last_observed_at:
sample_status: unknown
deadline_at: 2026-11-22
deadline_status: expired
disclosure_status: unknown
victim_confirmation: none-observed
negotiation_status: unknown
ransom_payment_status: unknown
resale_status: unknown
last_checked_at: 2026-11-30
-->

#### 🇿🇦 South Africa - SA Home Loans

- **Incident date :** 13 November 2026, detection reported by the victim
- **Initial publication date :** 25 November 2026, earliest dated reporting found; the official notice date is unspecified.
- **Actor / Group :** Unknown
- **Sector :** Finance / mortgage lending
- **Associated website :** `sahomeloans.com`
- **Incident type :** System Intrusion
- **Status :** Victim Confirmed
- **Confidence level :** Very High
- **Impact level :** Level 3 (CTI assessment)
- **Victim description :** South African mortgage lender.
- **Analysis :** The lender detected unauthorised access to certain systems, including its collections system. Bank account details and payment information may have been viewed. The company says it contained the access and identified no financial loss. The notice concerns its own systems and is separate from the September RelyComply case.
- **Public sources :** [SA Home Loans • notification](https://www.sahomeloans.com/legal/security-notice-nov-2026) · [ITWeb](https://www.itweb.co.za/article/sa-home-loans-hit-by-second-data-breach/j5alrvQAXBzvpYQk) · [TechMedia Africa, 25 November](https://www.techmedia.africa/africa/south-africa/sa-home-loans-suffers-second-data-breach-in-two-months)

### 16 November 2026

#### 🇪🇬 Egypt - Chemipharm

- **Incident date :** Undetermined
- **Initial publication date :** 16 November 2026
- **Actor / Group :** RansomHouse
- **Sector :** Pharmaceutical manufacturing
- **Associated website :** `chemipharm.com.eg`
- **Incident type :** Ransomware
- **Status :** Claim - Unverified
- **Confidence level :** Low
- **Impact level :** Level 3 (potential)
- **Victim description :** Egyptian pharmaceutical company identified by its domain.
- **Analysis :** ATLAS recorded a RansomHouse listing for Chemipharm. Access scope, the presence of health data and operational availability remain unknown.
- **Public sources :** [ATLAS • Égypte](https://atlas.brandefense.io/ransomware-intelligence/countries/egypt)

<!-- afrintel:ransomware-lifecycle
listing_status: observed
listing_first_observed_at:
listing_last_observed_at:
sample_status: unknown
deadline_at:
deadline_status: unknown
disclosure_status: unknown
victim_confirmation: none-observed
negotiation_status: unknown
ransom_payment_status: unknown
resale_status: unknown
last_checked_at: 2026-11-30
-->

#### 🇹🇿 Tanzania - Comprehensive Community Based Rehabilitation in Tanzania (CCBRT)

- **Incident date :** Undetermined
- **Initial publication date :** 16 November 2026
- **Actor / Group :** The Gentlemen
- **Sector :** Healthcare / rehabilitation
- **Associated website :** `ccbrt.org`
- **Incident type :** Ransomware
- **Status :** Claim - Unverified
- **Confidence level :** Medium
- **Impact level :** Level 3 (potential)
- **Victim description :** Tanzanian healthcare and rehabilitation organisation.
- **Analysis :** The group named the healthcare and rehabilitation organisation. Two indexes date the listing to 16 November. The sources reviewed do not establish patient record exposure or disruption to care.
- **Public sources :** [Breaches.Africa • CCBRT](https://breaches.africa/breaches/ccbrt-2026-11-16-eae55deb) · [ATLAS • Tanzanie](https://atlas.brandefense.io/ransomware-intelligence/countries/tanzania) · [Cyber Palava](https://cyberpalava.com/tracker)

<!-- afrintel:ransomware-lifecycle
listing_status: observed
listing_first_observed_at:
listing_last_observed_at:
sample_status: unknown
deadline_at:
deadline_status: unknown
disclosure_status: unknown
victim_confirmation: none-observed
negotiation_status: unknown
ransom_payment_status: unknown
resale_status: unknown
last_checked_at: 2026-11-30
-->

#### 🇪🇬 Egypt - Egyptian Drug Store

- **Incident date :** Undetermined
- **Initial publication date :** 16 November 2026 at 11:30, time zone unspecified in the record.
- **Actor / Group :** Sophia
- **Sector :** Pharmacy / e-commerce
- **Associated website :** `egyptiandrugstore.com`
- **Incident type :** Data Leak
- **Status :** Claim - Data Sample Published
- **Confidence level :** Medium
- **Impact level :** Level 4 (potential)
- **Victim description :** Website associated with online sales of pharmaceutical products.
- **Analysis :** The AFRINTEL case documents a database offered for sale with a visible sample of customer, address and order tables. The actor claims 10,000 records. The schema includes account and session fields. The technical source, actual volume and validity of the values remain unknown.
- **Public sources :** [AFRINTEL • victimes FR](https://github.com/Hatchepsoute/AFRINTEL/blob/main/CyberAttackAfrica/2026/11-november/victims_FR.md) · [AFRINTEL • victims EN](https://github.com/Hatchepsoute/AFRINTEL/blob/main/CyberAttackAfrica/2026/11-november/victims.md)

### 17 November 2026

#### 🇲🇦 Morocco - Ard Essalam 2 School, Salé

- **Incident date :** Undetermined
- **Initial publication date :** 17 November 2026
- **Actor / Group :** Blacknet00
- **Sector :** Education / private schooling
- **Associated website :** Undisclosed
- **Incident type :** Data Leak
- **Status :** Claim - Data Sample Published
- **Confidence level :** Medium
- **Impact level :** Level 4 (potential)
- **Victim description :** Private school in Salé.
- **Analysis :** The AFRINTEL record analyses five JPEG samples, including school certificates and a staff-related extract. The documents are linked to Ard Essalam 2 in Salé. The administrative headers provide educational context. The source system and any compromise of the school or regional education authority remain to be established.
- **Public sources :** [AFRINTEL • victimes FR](https://github.com/Hatchepsoute/AFRINTEL/blob/main/CyberAttackAfrica/2026/11-november/victims_FR.md) · [AFRINTEL • victims EN](https://github.com/Hatchepsoute/AFRINTEL/blob/main/CyberAttackAfrica/2026/11-november/victims.md)

### 18 November 2026

#### 🇲🇦 Morocco - Africapital Management

- **Incident date :** Undetermined
- **Initial publication date :** 18 November 2026
- **Actor / Group :** HYFLOCK
- **Sector :** Finance / asset management
- **Associated website :** `acmanagement.ma`
- **Incident type :** Ransomware
- **Status :** Claim - Unverified
- **Confidence level :** Medium
- **Impact level :** Level 3 (potential)
- **Victim description :** Independent asset manager based in Casablanca.
- **Analysis :** HYFLOCK published a listing naming Africapital Management, an asset manager in Casablanca, and claims a volume of **180 GB**. At AFRINTEL’s 2 December 2026 check, the deadline had passed; the listing displayed both “DATA RELEASED” and “PENDING”, without a dated deadline or file inventory, and no data was accessible. Disclosure is therefore classified as `not-observed` at that date. The listing does not establish why the data was unavailable; negotiation, payment or resale has not been established.
- **Public sources :** [Breaches.Africa](https://breaches.africa/breaches/africapital-management-2026-11-18-04787c4a) · [SOCRadar • signalement HYFLOCK](https://ransomware.socradar.io/victims/an-independent-asset-management-firm-in-casablanca-hyflock-c9e5ad24) · [Africapital Management • présentation](https://www.acmanagement.ma/societe)

<!-- afrintel:ransomware-lifecycle
listing_status: observed
listing_first_observed_at:
listing_last_observed_at: 2026-12-02
sample_status: unknown
deadline_at:
deadline_status: expired
disclosure_status: not-observed
victim_confirmation: none-observed
negotiation_status: unknown
ransom_payment_status: unknown
resale_status: unknown
last_checked_at: 2026-12-02
-->

#### 🇪🇹 Ethiopia - Ethiopian Airlines / ShebaMiles

- **Incident date :** Exact date undisclosed. Described as recent in the 18 November 2026 notice.
- **Initial publication date :** 18 November 2026
- **Actor / Group :** Unknown
- **Sector :** Civil aviation / loyalty programme
- **Associated website :** `shebamiles.ethiopianairlines.com`
- **Incident type :** System Intrusion
- **Status :** Victim Confirmed
- **Confidence level :** Very High
- **Impact level :** Level 3 (CTI assessment)
- **Victim description :** ShebaMiles is the Ethiopian Airlines loyalty programme.
- **Analysis :** The airline notified customers of a limited incident involving its loyalty programme systems. Some customer information may have been affected. Its statement reported no established access to financial information and said the investigation was ongoing.
- **Public sources :** [Capital Ethiopia • notification ShebaMiles](https://capitalethiopia.com/2026/11/18/ethiopian-airlines-shebamiles-reports-data-breach/) · [Reuters • réponse d’Ethiopian Airlines](https://www.reuters.com/world/africa/ethiopian-airlines-investigates-data-breach-affecting-its-loyalty-programme-2026-11-19/) · [CyberDelegate](https://www.cyberdelegate.com/ethiopian-airlines-says-shebamiles-intrusion-was-contained/)

#### 🇿🇦 South Africa - KDBS Solutions

- **Incident date :** Undetermined
- **Initial publication date :** 18 November 2026
- **Actor / Group :** PixelLeaks
- **Sector :** IT services / hosting
- **Associated website :** `kdbssolutions.co.za`
- **Incident type :** Ransomware
- **Status :** Claim - Unverified
- **Confidence level :** Medium
- **Impact level :** Level 3 (potential)
- **Victim description :** South African hosting services provider.
- **Analysis :** PixelLeaks named a South African hosting and IT services provider. Hosted environments may be at risk. The customer scope and actual exposure remain unknown.
- **Public sources :** [SOCRadar • KDBS Solutions](https://socradar.io/data-breach/kdbs-solutions-pixelleaks/) · [ATLAS • Afrique du Sud](https://atlas.brandefense.io/ransomware-intelligence/countries/south-africa) · [Cyber Palava](https://cyberpalava.com/tracker)

<!-- afrintel:ransomware-lifecycle
listing_status: observed
listing_first_observed_at:
listing_last_observed_at:
sample_status: unknown
deadline_at:
deadline_status: unknown
disclosure_status: unknown
victim_confirmation: none-observed
negotiation_status: unknown
ransom_payment_status: unknown
resale_status: unknown
last_checked_at: 2026-11-30
-->

#### 🇲🇿 Mozambique - Terminais

- **Incident date :** Undetermined
- **Initial publication date :** 18 November 2026
- **Actor / Group :** MedusaLocker
- **Sector :** Transport / logistics
- **Associated website :** `terminais.co.mz`
- **Incident type :** Ransomware
- **Status :** Claim - Unverified
- **Confidence level :** Medium
- **Impact level :** Level 3 (potential)
- **Victim description :** Transport and logistics organisation identified in Mozambique.
- **Analysis :** MedusaLocker listed the Mozambican organisation and claims to have extracted 1,856 items described as emails in the source. It remains unclear whether the items are addresses, messages or attachments.
- **Public sources :** [Breaches.Africa](https://breaches.africa/breaches/terminais-2026-11-18-1b825f57) · [ATLAS • Mozambique](https://atlas.brandefense.io/ransomware-intelligence/countries/mozambique)

<!-- afrintel:ransomware-lifecycle
listing_status: observed
listing_first_observed_at:
listing_last_observed_at:
sample_status: unknown
deadline_at:
deadline_status: unknown
disclosure_status: unknown
victim_confirmation: none-observed
negotiation_status: unknown
ransom_payment_status: unknown
resale_status: unknown
last_checked_at: 2026-11-30
-->

#### 🇿🇦 South Africa - Travelstart

- **Incident date :** 18 November 2026, date reported by the victim
- **Initial publication date :** 20 November 2026, earliest reporting found; ITWeb published its article on 24 November.
- **Actor / Group :** Unknown
- **Sector :** Travel / ticketing and reservations
- **Associated website :** `travelstart.co.za`
- **Incident type :** Data Leak
- **Status :** Victim Confirmed
- **Confidence level :** Very High
- **Impact level :** Level 3 (potential)
- **Victim description :** Online travel and ticketing agency based in South Africa.
- **Analysis :** Travelstart confirmed unauthorised access to passenger and booking information and notified potentially affected customers. The company said cards and passwords were outside the known scope. Fraudulent messages using flight details were reported.
- **Public sources :** [ITWeb • déclaration de Travelstart](https://www.itweb.co.za/article/online-travel-agency-travelstart-hacked/RgeVDqPR2nV7KJN3) · [MyBroadband • Travelstart](https://mybroadband.co.za/news/security/678985-travelstart-data-breach-exposes-customer-details-and-flight-ticket-information.html) · [IT-Online, 20 November](https://it-online.co.za/2026/11/20/travelstart-hack-exposes-customers/)

### 18 November 2026 — public reporting

#### 🇹🇳 Tunisia - Sidi El Hani Municipality

- **Incident date:** Undetermined.
- **Initial publication date:** 18 November 2026, earliest public reporting located.
- **Actor / Group:** Unknown
- **Sector:** Public administration / local government
- **Associated website:** Not specified in the claim.
- **Incident type:** System Intrusion
- **Subtype:** Claimed exfiltration and encryption
- **Status:** Claim - Unverified
- **Confidence level:** Low
- **Impact level:** Level 3 (potential)
- **Victim description:** Sidi El Hani is a municipality in Tunisia’s Sousse Governorate.
- **Observed evidence:** Monitoring sources reported a forum post in which an actor claimed to have obtained a municipal database and encrypted systems or data. ThreatCluster reported the claim on 21 November.
- **Analysis:** No sample, volume or public confirmation from the municipality was located. The access vector, data scope and service effects remain unknown; encryption and exfiltration remain claimed effects.
- **Public sources:** [Undercode News](https://undercodenews.com/tunisia-sidi-el-hani-municipality-allegedly-breached-as-threat-actor-claims-database-theft-and-encryption-video/) · [ThreatCluster](https://threatcluster.io/cluster/morocco-denies-breach-after-alleged-70k-security-agent-recor-ce1aac87) · [HAICOP](https://www.marchespublics.gov.tn/fr/appels-doffres/Tender-100612)

### 19 November 2026

#### 🇪🇬 Egypt - Egyptian Steel Company (listing name)

- **Incident date :** Undetermined
- **Initial publication date :** 19 November 2026
- **Actor / Group :** SoulGroup
- **Sector :** Steel / manufacturing
- **Associated website :** `egyptiansteel.com`
- **Incident type :** Ransomware
- **Status :** Claim - Unverified
- **Confidence level :** Medium
- **Impact level :** Level 3 (potential)
- **Victim description :** Egyptian steel company, as described in the listing.
- **Analysis :** SoulGroup listed a metal fabrication and construction company, with a 20 November deadline according to Breaches.Africa. Data volume and availability remain unknown. This listing uses a name and domain distinct from the 27 November Ferrometalco entry.
- **Public sources :** [Breaches.Africa](https://breaches.africa/breaches/egyptian-steel-company-2026-11-19-cd0bc911) · [ATLAS • Égypte](https://atlas.brandefense.io/ransomware-intelligence/countries/egypt) · [Cyber Palava](https://cyberpalava.com/tracker)

<!-- afrintel:ransomware-lifecycle
listing_status: observed
listing_first_observed_at:
listing_last_observed_at:
sample_status: unknown
deadline_at: 2026-11-20
deadline_status: expired
disclosure_status: unknown
victim_confirmation: none-observed
negotiation_status: unknown
ransom_payment_status: unknown
resale_status: unknown
last_checked_at: 2026-11-30
-->

#### 🇿🇦 South Africa - Nedbank / Avo SuperShop

- **Incident date :** 28 to 30 October 2026, reported window
- **Initial publication date :** 19 November 2026, reported customer notice
- **Actor / Group :** Unknown
- **Sector :** Banking / e-commerce
- **Associated website :** `avo.africa`
- **Incident type :** Data Leak
- **Status :** Victim Confirmed
- **Confidence level :** High
- **Impact level :** Level 3 (potential)
- **Victim description :** South African e-commerce platform operated by Nedbank.
- **Analysis :** The customer notice reports unauthorised access to identity, contact and card data. It does not establish that Nedbank bank accounts were compromised.
- **Public sources :** [Business Tech Africa](https://www.businesstechafrica.co.za/article/nedbank-s-avo-platform-exposes-customer-credit-card-details-in-data-breach) · [Threat Intelligence ZA](https://www.threatintelligence.co.za/reports/threat-intel-w48-26.html)

### 20 November 2026

#### 🇪🇬 Egypt - Arab Software Computer (ASCON)

- **Incident date :** Undetermined
- **Initial publication date :** 20 November 2026
- **Actor / Group :** PixelLeaks
- **Sector :** Technology / ERP services
- **Associated website :** Undisclosed
- **Incident type :** Ransomware
- **Status :** Claim - Unverified
- **Confidence level :** Medium
- **Impact level :** Level 3 (potential)
- **Victim description :** ERP services provider identified in Alexandria.
- **Analysis :** PixelLeaks named an ERP provider in Alexandria and announced business records including customer, finance and personnel data. The stated disclosure deadline was 24 November. Customer environment scope and publication status remain undetermined.
- **Public sources :** [Breaches.Africa](https://breaches.africa/breaches/arab-software-computer-ascon-2026-11-20-2d993bd7) · [Cyber Palava](https://cyberpalava.com/tracker)

<!-- afrintel:ransomware-lifecycle
listing_status: observed
listing_first_observed_at:
listing_last_observed_at:
sample_status: unknown
deadline_at: 2026-11-24
deadline_status: expired
disclosure_status: unknown
victim_confirmation: none-observed
negotiation_status: unknown
ransom_payment_status: unknown
resale_status: unknown
last_checked_at: 2026-11-30
-->

#### 🇿🇦 South Africa - Lesaka Technologies - Merchant Division

- **Incident date :** Undisclosed
- **Initial publication date :** 20 November 2026, reporting on the notice
- **Actor / Group :** Unknown
- **Sector :** Fintech / payment services
- **Associated website :** Undisclosed
- **Incident type :** Data Leak
- **Status :** Victim Notified - Scope Under Assessment
- **Confidence level :** High
- **Impact level :** Level 3 (potential)
- **Victim description :** Merchant services division of a South African fintech company.
- **Analysis :** Lesaka reported an incident affecting an external system formerly used for file sharing. According to the company, the potential scope covers less than 3% of its merchant base and some staff data. Lesaka did not report a compromise of its internal systems.
- **Public sources :** [MyBroadband](https://www.mybroadband.co.za/news/security/679079-major-south-african-financial-technology-company-suffers-data-breach-that-involved-personal-information.html) · [Tzaneen Voice](https://tzaneenvoice.co.za/lesaka-merchant-division-data-breach-exposes-personal-information-of-some-mercha/) · [Threat Intelligence ZA](https://www.threatintelligence.co.za/reports/threat-intel-w48-26.html)

### 22 November 2026

#### 🇰🇪 Kenya - eCitizen

- **Incident date :** 15 November 2026, initial access reported by Daily Nation based on material attributed to the actor. Date not officially confirmed.
- **Initial publication date :** 22 November 2026
- **Actor / Group :** ByteToBreach
- **Sector :** Government / digital public services
- **Associated website :** `ecitizen.go.ke`
- **Incident type :** Data Leak
- **Status :** Claim - Data Sample Published
- **Confidence level :** High
- **Impact level :** Level 4 (potential)
- **Victim description :** Kenya’s national portal for public services and related payments.
- **Analysis :** ByteToBreach claimed about 740 GB on 22 November. On 24 November, the government said it had opened an investigation and the portal remained available. On 28 November, Daily Nation said it had examined files containing identity, biometric and health data and reported a scale exceeding 32 million records. Technical origin, unique people affected, the 740 GB claim and any reach into partner systems remain to be established.
- **Public sources :** [ITWeb Africa • date de revendication](https://itweb.africa/article/kenya-investigates-740gb-breach-claim/KA3WwqdzbEw7rydZ) · [Citizen Digital • enquête gouvernementale](https://citizen.digital/article/probe-after-hackers-allegedly-breach-ecitizen-steal-millions-of-personal-data-n394464) · [Daily Nation • fichiers rapportés](https://beta.nation.co.ke/kenya/news/ecitizen-hackers-begin-leaking-data-of-32-million-kenyans-on-dark-web-5687214)

#### 🇳🇬 Nigeria - Flashpredict

- **Incident date :** Undetermined
- **Initial publication date :** 22 November 2026
- **Actor / Group :** Unknown
- **Sector :** Online sports predictions
- **Associated website :** `flashpredict.com`
- **Incident type :** Data Leak
- **Status :** Claim - Unverified
- **Confidence level :** Low
- **Impact level :** Level 2 (potential)
- **Victim description :** Nigerian sports prediction platform.
- **Analysis :** A forum post offers for sale a database attributed to the Nigerian platform. The source reviewed gives neither a record count nor the dataset fields.
- **Public sources :** [Breaches.Africa](https://breaches.africa/breaches/flashpredict-2026-11-22-b31093b6)

### 25 November 2026

#### 🇿🇦 South Africa - CiMSO Business Solutions Africa / Grootbos

- **Incident date :** 25 November 2026, date reported in the notification
- **Initial publication date :** 27 November 2026
- **Actor / Group :** Unknown
- **Sector :** Hospitality management software / tourism
- **Associated website :** Undisclosed
- **Incident type :** System Intrusion
- **Status :** Corroborated
- **Confidence level :** High
- **Impact level :** Level 3 (CTI assessment)
- **Victim description :** CiMSO provides reservation software to Grootbos, a South African tourism property.
- **Analysis :** Grootbos notified customers after its South African supplier CiMSO reported unauthorised access. Travellers reported messages impersonating the property. The number of customers, data accessed and exposure of other CiMSO users remain to be established.
- **Public sources :** [MyBroadband • notification de Grootbos](https://mybroadband.co.za/news/security/680707-ultra-luxury-south-african-resort-hit-by-data-breach.html)

#### 🇧🇯 Benin - Company #275 (identity not disclosed)

- **Incident date :** Undetermined
- **Initial publication date :** 25 November 2026
- **Actor / Group :** N0n
- **Sector :** Internet service provider, as described in the listing
- **Associated website :** Undisclosed
- **Incident type :** Ransomware
- **Status :** Claim - Unverified
- **Confidence level :** Low
- **Impact level :** Level 3 (potential)
- **Victim description :** Beninese internet provider described without a company name in the listing.
- **Analysis :** The anonymous listing describes an internet provider in Benin. Country and sector come from the listing reproduced by trackers. The operator’s identity and the nature of the data remain unknown.
- **Public sources :** [CTIWatch • Company #275](https://ctiwatch.com/victims/company-275-15d5fff6) · [Cyber Palava](https://cyberpalava.com/tracker)

<!-- afrintel:ransomware-lifecycle
listing_status: observed
listing_first_observed_at:
listing_last_observed_at:
sample_status: unknown
deadline_at:
deadline_status: unknown
disclosure_status: unknown
victim_confirmation: none-observed
negotiation_status: unknown
ransom_payment_status: unknown
resale_status: unknown
last_checked_at: 2026-11-30
-->

#### 🇿🇦 South Africa - Purple Group / EasyEquities and EasyCrypto

- **Incident date :** 25 November 2026, detection date
- **Initial publication date :** 26 November 2026
- **Actor / Group :** Unknown
- **Sector :** Brokerage / digital financial services
- **Associated website :** `easyequities.co.za`
- **Incident type :** System Intrusion
- **Status :** Victim Confirmed
- **Confidence level :** Very High
- **Impact level :** Level 3 (CTI assessment)
- **Victim description :** EasyEquities and EasyCrypto are investment services operated by South Africa’s Purple Group.
- **Analysis :** Purple Group identified unauthorised access to its cloud environment. EasyEquities and EasyCrypto restricted customer login. In its 30 November update, the group described a staged restoration and said customer assets and funds were accounted for. The scope of any data exposure remains under assessment.
- **Public sources :** [EasyEquities • notification officielle](https://www.easyequities.co.za/support/crucial-easyequities-documents/security-incident-november-2026) · [Purple Group • avis boursier](https://www.moneyweb.co.za/mny_sens/purple-group-limited-cybersecurity-incident-at-easyequities/)

#### 🇪🇬 Egypt - Xlab Group

- **Incident date :** Undetermined
- **Initial publication date :** 25 November 2026
- **Actor / Group :** The Gentlemen
- **Sector :** Digital agency / technology
- **Associated website :** `xlab-group.com`
- **Incident type :** Ransomware
- **Status :** Claim - Unverified
- **Confidence level :** Low
- **Impact level :** Level 2 (potential)
- **Victim description :** Egyptian digital agency named in the claim.
- **Analysis :** A The Gentlemen listing names the Egyptian group. Sources report its domain and listing date. They give no details on the types or volume of data claimed.
- **Public sources :** [ATLAS • Égypte](https://atlas.brandefense.io/ransomware-intelligence/countries/egypt) · [What Was Hacked • index novembre](https://whatwashacked.com/data-breaches/2026-11)

<!-- afrintel:ransomware-lifecycle
listing_status: observed
listing_first_observed_at:
listing_last_observed_at:
sample_status: unknown
deadline_at:
deadline_status: unknown
disclosure_status: unknown
victim_confirmation: none-observed
negotiation_status: unknown
ransom_payment_status: unknown
resale_status: unknown
last_checked_at: 2026-11-30
-->

### 26 November 2026

#### 🇰🇪 Kenya - Jomo Kenyatta University of Agriculture and Technology (JKUAT)

- **Incident date :** Undetermined
- **Initial publication date :** 26 November 2026
- **Actor / Group :** NOFORN
- **Sector :** Higher education
- **Associated website :** `jkuat.ac.ke`
- **Incident type :** Data Leak
- **Status :** Claim - Unverified
- **Confidence level :** Low
- **Impact level :** Level 3 (potential)
- **Victim description :** Kenyan public university specialising in agriculture and technology, among other subjects.
- **Analysis :** The poster attributes 18,193 helpdesk accounts to the university. Breaches.Africa says the thread had been removed by the time it checked. The indexed metadata available for review did not document account samples or password details.
- **Public sources :** [Breaches.Africa](https://breaches.africa/breaches/jkuat-jomo-kenyatta-university-of-agriculture-and-technology-2026-11-26-ceafd34b)

### 27 November 2026

#### 🇪🇬 Egypt - Ferrometalco (FMC)

- **Incident date :** Undetermined
- **Initial publication date :** 27 November 2026
- **Actor / Group :** SoulGroup
- **Sector :** Steel construction
- **Associated website :** `ferrometalco.com`
- **Incident type :** Ransomware
- **Status :** Claim - Unverified
- **Confidence level :** Medium
- **Impact level :** Level 3 (potential)
- **Victim description :** Egyptian steel construction company.
- **Analysis :** SoulGroup listed Ferrometalco under `ferrometalco.com`. This entry is tracked separately from the 19 November Egyptian Steel Company listing. The claimed contents and any overlap between the datasets remain unknown.
- **Public sources :** [ATLAS • Égypte](https://atlas.brandefense.io/ransomware-intelligence/countries/egypt) · [Cyber Palava](https://cyberpalava.com/tracker) · [What Was Hacked • index novembre](https://whatwashacked.com/data-breaches/2026-11)

<!-- afrintel:ransomware-lifecycle
listing_status: observed
listing_first_observed_at:
listing_last_observed_at:
sample_status: unknown
deadline_at:
deadline_status: unknown
disclosure_status: unknown
victim_confirmation: none-observed
negotiation_status: unknown
ransom_payment_status: unknown
resale_status: unknown
last_checked_at: 2026-11-30
-->

### 28 November 2026

#### 🇲🇦 Morocco - Maroc Film Services

- **Incident date:** Undetermined.
- **Initial publication date:** 28 November 2026 — 20:15 UTC, according to the supplied bulletin.
- **Actor / Group:** jue vs everybody
- **Sector:** Film production services
- **Associated domain:** `marocfilmservices.com`
- **Incident type:** Defacement
- **Status:** Claim - Unverified
- **Confidence level:** Medium
- **Impact level:** Level 1 (potential)
- **Analysis:** The public index links the alias to the domain and a page other than the homepage. The mirror contents and the reason for the page addition remain to be verified.
- **Public sources:** [DefacerID](https://defacer.id/archive/2) · [Maroc Film Services](https://marocfilmservices.com/about-us/)

#### 🇲🇦 Morocco - Maroc Fixers

- **Incident date:** Undetermined.
- **Initial publication date:** 28 November 2026 — 20:22:33 UTC.
- **Actor / Group:** jue vs everybody
- **Sector:** Film production support services
- **Associated domain:** `marocfixers.com`
- **Incident type:** Defacement
- **Status:** Claim - Unverified
- **Confidence level:** Medium
- **Impact level:** Level 1 (potential)
- **Analysis:** The public report names the domain and alias. The same alias appears on the Maroc Film Services entry; a shared origin remains a hypothesis.
- **Public sources:** [DefacerID](https://defacer.id/cyber-attack-report/8819645f-65b8-4080-914d-eef210359a8e) · [Maroc Fixers](https://marocfixers.com/terms-and-conditions/)

### 29 November 2026

#### 🇬🇭 Ghana - Ghana Civil Aviation Authority (GCAA)

- **Incident date :** Undetermined
- **Initial publication date :** 29 November 2026
- **Actor / Group :** Eclipse
- **Sector :** Civil aviation / regulator
- **Associated website :** `gcaa.com.gh`
- **Incident type :** Ransomware
- **Status :** Claim - Unverified
- **Confidence level :** Medium
- **Impact level :** Level 4 (potential)
- **Victim description :** Ghana’s civil aviation regulator.
- **Analysis :** Eclipse named Ghana’s civil aviation regulator. Public monitoring corroborates the existence of the claim. System scope, data exposure and any aviation impact remain undetermined.
- **Public sources :** [3News • Ghana Civil Aviation Authority](https://3news.com/news/eclipse-ransomware-claims-gcaa-attack) · [ATLAS • Ghana](https://atlas.brandefense.io/ransomware-intelligence/countries/ghana) · [Dark Radar • Ghana](https://investigation.darkradar.com/ransomware/countries/gh) · [Cyber Palava](https://cyberpalava.com/tracker)

<!-- afrintel:ransomware-lifecycle
listing_status: observed
listing_first_observed_at:
listing_last_observed_at:
sample_status: unknown
deadline_at:
deadline_status: unknown
disclosure_status: unknown
victim_confirmation: none-observed
negotiation_status: unknown
ransom_payment_status: unknown
resale_status: unknown
last_checked_at: 2026-11-30
-->

#### 🇳🇬 Nigeria - Digital Learning & CBT Solutions Ltd

- **Incident date:** Undetermined.
- **Initial publication date:** 29 November 2026 — 12:22 and 12:32 UTC, according to the supplied bulletin.
- **Actor / Group:** DimasHxR
- **Sector:** Digital training / exam preparation
- **Associated domains:** `digitallearning.ng`, `mail.digitallearning.ng`
- **Incident type:** Defacement
- **Status:** Claim - Unverified
- **Confidence level:** Medium
- **Impact level:** Level 1 (potential)
- **Analysis:** Two pages were reported on the same day under the organisation’s domain and the same alias; they are grouped as one record. Mailbox access or a leak of candidate data remains unestablished.
- **Public sources:** [DefacerID](https://defacer.id/archive/2) · [Digital Learning & CBT Solutions Ltd](https://digitallearning.ng/about/dl-cbt-solutions)

#### 🇪🇹 Ethiopia - Ethiopian Chamber of Commerce and Sectoral Associations (ECCSA)

- **Incident date:** Undetermined.
- **Initial publication date:** 29 November 2026 — 16:13 UTC, according to the supplied bulletin.
- **Actor / Group:** Global Cyber Black
- **Sector:** Business representation / event portal
- **Associated domain:** `event.ethiopianchamber.com`
- **Incident type:** Defacement
- **Status:** Claim - Unverified
- **Confidence level:** Medium
- **Impact level:** Level 2 (potential)
- **Analysis:** The index links the alias to the official ECCSA portal and reports a homepage defacement. Access to the registration platform and its data remains undetermined.
- **Public sources:** [DefacerID](https://defacer.id/archive) · [ECCSA](https://ethiopianchamber.com/ethiopian-chamber-of-commerce-and-sectoral-associations-eccsa/) · [ECCSA event portal](https://event.ethiopianchamber.com/pages/about.php?lang=en)

### 30 November 2026

#### 🇲🇦 Morocco - Menara Tours (menaratours.com)

- **Incident date:** Undetermined.
- **Initial publication date:** 30 November 2026 — 05:53:03 UTC.
- **Actor / Group:** xizx64
- **Sector:** Tourism / travel
- **Associated domain:** `menaratours.com`
- **Incident type:** Defacement
- **Status:** Claim - Unverified
- **Confidence level:** Medium
- **Impact level:** Level 1 (potential)
- **Analysis:** DefacerID associates the domain with xizx64. The site describes a travel business based in Marrakech. Access to bookings or customer data remains unknown.
- **Public sources:** [DefacerID](https://defacer.id/cyber-attack-report/542beedb-53c7-4325-bae3-5b3c99ecdff4) · [MenaraTours](https://menaratours.com/about-us/)

#### 🇳🇬 Nigeria - Summit University, Offa

- **Incident date :** Not established. The actor dates the data to November 2026.
- **Initial publication date :** 30 November 2026 at 21:02, timezone unspecified.
- **Actor / Group :** Rhoxi
- **Sector :** Education / higher education
- **Associated website :** `summituniversity.edu.ng`
- **Incident type :** Data Leak
- **Status :** Claim - Data Sample Published
- **Confidence level :** Medium
- **Impact level :** Level 3 (potential)
- **Victim description :** Private university in Offa, Kwara State, Nigeria.
- **Publication :** Rhoxi offers a claimed 433,000 CSV rows concerning approximately 2,000 users for USD 350. Seven databases are named, apps, main_db, moodle, my_port, suno_hostel, suno_jupeb and suno_topup. Requested payments are in XMR or BTC.
- **Data analysis :** The supplied excerpts contain applicant profiles and payment transactions. The profile schema has 25 fields including identity, contact details, birth date, JAMB application identifiers, academic session, photograph path and authentication. Several password values have a bcrypt hash structure, while others are readable in plaintext. The function of the activaion field values is not established. The payment schema has 7 fields including fee type, amount, status and reference. The categories application, acceptance and tuition are present. The currency of payment amounts is unspecified in the excerpt.
- **Timeline and quality :** Profiles include August 2022 registrations, creation dates of 27 May 2024 and 4–9 November 2026. Payment excerpts cover September and October 2022 and 8–9 November 2026. Some rows are reordered or contain email-protection HTML. One birth date is inconsistent with a university application. Similar profiles and repeated payments with several statuses prevent treating row counts as counts of people or completed payments.
- **Attribution and scope :** The publication title names Summit University. The suno_jupeb and suno_topup databases and visible courses are consistent with the JUPEB and Top Up programmes on the official website. This consistency supports attribution of the sample. Analysis covers the supplied excerpts, whose original CSV file was unavailable. The 433,000-row total, approximately 2,000 users, staff data and wider accounting data remain actor claims. The acquisition method, initial access and official confirmation of the incident are not established.
- **Risks and response :** Combining application records, contact details, authentication material and financial references enables impersonation, fraudulent fee notices and account takeover. Priorities following scope verification are to reset exposed credentials, revoke affected sessions, review portal access and confirm payment requests through an independent institutional channel.
- **Provenance :** DarkForums publication by Rhoxi dated 30 November 2026, titled “Summit University, Nigeria. 433k lines (FRESH)”, and text excerpts supplied to AFRINTEL on 3 December 2026. The publication URL was not supplied.
- **Institutional source :** [Summit University, introduction and programmes](https://www.summituniversity.edu.ng/). This source documents the institution and its programmes.
