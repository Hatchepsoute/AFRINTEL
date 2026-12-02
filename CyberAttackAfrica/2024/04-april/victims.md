# AFRINTEL Cyber Incidents - April 2024 - canonical corpus (9 records)

👉🏾 [Version française](./victims_FR.md)

> This file contains only incidents retained in canonical 2024 statistics. Historical discoveries, republications, duplicates, and unresolved-chronology cases are preserved separately at the 2024 root.


### April 1-3, 2024

#### 🇱🇾 Libya - Central Bank of Libya (CBL)
- **Incident date:** April 1-3, 2024
- **Initial publication / retained source date:** April 8, 2024
- **AFRINTEL discovery date:** August 23, 2026 - retrospective audit
- **Timeline precision:** Campaign covering the April 1 and April 3 events.
- **Actor / Group:** Unknown
- **Sector:** Finance / Banking
- **Website:** [cbl.gov.ly](https://cbl.gov.ly/)
- **Status:** Victim Confirmed
- **Incident type:** DDoS
- **Confidence level:** Very High
- **Impact level:** Level 3
- **Analysis:** On April 1, the foreign-currency booking platform suffered a DDoS attack affecting access. On April 3, the official website was targeted by the same attack type. AFRINTEL counts this sequence as one DDoS campaign rather than a separate incident for each service or domain.
- **Public sources:** [Libya Observer](https://libyaobserver.ly/sites/default/files/issues/172.pdf) | [KonBriefing](https://konbriefing.com/en-topics/cyber-attacks-2024.html)

----------------------------

### April 1-2, 2024

#### 🇿🇦 South Africa - Moneyweb
- **Incident date:** April 1-2, 2024
- **Initial publication / retained source date:** April 3, 2024
- **AFRINTEL discovery date:** August 23, 2026 - retrospective audit
- **Timeline precision:** Two documented waves on April 1 and 2, counted as one campaign.
- **Actor / Group:** Unknown
- **Sector:** Media / Entertainment
- **Website:** [moneyweb.co.za](https://www.moneyweb.co.za/)
- **Status:** Victim Confirmed
- **Incident type:** DDoS
- **Confidence level:** Very High
- **Impact level:** Level 3
- **Analysis:** Moneyweb documented an initial DDoS attack lasting about 12 hours on April 1, followed by a second wave lasting more than 8 hours on April 2. The victim estimated about 1.015 billion requests and received an extortion message. AFRINTEL retains extortion as context and `DDoS` as the single primary incident type.
- **Public sources:** [Moneyweb](https://www.moneyweb.co.za/in-depth/investigations/massive-cyberattack-targets-moneywebs-banxso-articles/) | [KonBriefing](https://konbriefing.com/en-topics/cyber-attacks-2024.html)

----------------------------

### 04 April 2024
#### 🇸🇨 Seychelles - Remitano (Cryptocurrency Exchange)
- **Actor / Group:** incransom
- **Sector:** Finance / Banking
- **Website:** N/A (Mobile App & Exchange Platform)
- **Status:** Claim - Unverified
- **Confidence level:** Low
- **Impact level:** Level 3
- **Incident type:** Ransomware

- **Reliability note:**
  Remitano (Cryptocurrency Exchange) is listed on the incransom ransomware leak site. AFRINTEL did not observe an accessible data sample, screenshot or extract associated with this listing at the time of collection, and the claim has not been independently confirmed by the organization.

- **Description:**
  Remitano App is an Escrowed Peer-to-Peer (P2P) Cryptocurrency Exchange platform designed to Buy, Sell, Store, Invest, Deposit, and Withdraw cryptocurrencies using fiat currencies.

- **Analysis:**
  AFRINTEL recorded Remitano (Cryptocurrency Exchange) (Seychelles) as a claimed ransomware victim published by incransom. No leaked file, database extract or screenshot was accessible for review, so the scope, volume and sensitivity of any exposed data cannot be assessed. Given the organization's activity in the Banking institutions / Crypto assets sector, a compromise of this type would typically expose customer account, payment or financial information, with associated risks of phishing, fraud or business disruption. AFRINTEL does not confirm intrusion, data exfiltration or the existence of a complete dataset based on this listing alone.

- **Recommendations:**
  1. Review external attack surface, remote-access services and backup integrity following this incransom listing, and confirm whether offline or immutable backups are available.
  2. Monitor for any subsequent publication of data samples associated with this claim, and prepare customer and payment-data protection and financial-sector incident-response procedures in case evidence of compromise emerges.

### 13 April 2024
#### 🇿🇦 South Africa - Caxton and CTP Publishers and Printers
- **Actor / Group:** hunters
- **Sector:** Media / Entertainment
- **Website:** https://www.caxton.co.za
- **Status:** Claim - Unverified
- **Confidence level:** Low
- **Impact level:** Level 2
- **Incident type:** Ransomware

- **Reliability note:**
  Caxton and CTP Publishers and Printers is listed on the hunters ransomware leak site. AFRINTEL did not observe an accessible data sample, screenshot or extract associated with this listing at the time of collection, and the claim has not been independently confirmed by the organization.

- **Description:**
  Caxton and CTP Publishers and Printers is one of the largest publishers and printers of books, magazines, newspapers, and commercial packaging in South Africa.

- **Analysis:**
  AFRINTEL recorded Caxton and CTP Publishers and Printers (South Africa) as a claimed ransomware victim published by hunters. No leaked file, database extract or screenshot was accessible for review, so the scope, volume and sensitivity of any exposed data cannot be assessed. Given the organization's activity in the Medias and audiovisual / Publishing sector, a compromise of this type would typically expose employee, customer or operational information, with associated risks of phishing, fraud or business disruption. AFRINTEL does not confirm intrusion, data exfiltration or the existence of a complete dataset based on this listing alone.

- **Recommendations:**
  1. Review external attack surface, remote-access services and backup integrity following this hunters listing, and confirm whether offline or immutable backups are available.
  2. Monitor for any subsequent publication of data samples associated with this claim, and prepare data protection and incident-response procedures in case evidence of compromise emerges.

### April 19, 2024
#### 🇪🇬 Egypt - Vezeeta Pharmacy (vezeeta.com)

- **Initial publication date:** April 19, 2024
- **AFRINTEL detection date:** August 21, 2026
- **Actor / Group:** EgyptLeaks
- **Sector:** Healthcare / Medical
- **Website:** [vezeeta.com](https://www.vezeeta.com)
- **Status:** Claim - Data Sample Published
- **Confidence level:** Medium
- **Impact level:** Level 3
- **Incident type:** Data Leak

- **Description:**

  Vezeeta is an Egyptian healthcare-booking and online-pharmacy platform. The post specifically targets Vezeeta Pharmacy and advertises order data.

- **Analysis:**

  **Observed:** A post attributed to EgyptLeaks, dated April 19, 2024, offers approximately 133,000 Vezeeta Pharmacy order records covering 2021, 2022 and 2023. The displayed sample contains order fields for contact, zone, order status, payment, branch, products and delivery addresses. Personal values visible in the sample are not reproduced by AFRINTEL.

  **Assumption:** The match between the Vezeeta Pharmacy name, vezeeta.com domain, branch names and order-export structure is compatible with a customer-data exposure in Egypt. If authentic, the data could enable targeted phishing, delivery fraud, impersonation of staff or pharmacies and indirect exposure of health information inferred from ordered products.

  **Unknown:** AFRINTEL did not receive the complete archive or independently verify the claimed 133,000 orders, acquisition method, completeness, current validity of contact data, presence of protected medical data or any Vezeeta confirmation. The assessment is limited to the visible screenshot and excerpt; no name, phone number, address, person-linked product or order identifier is reproduced.

### 23 April 2024
#### 🇧🇫 Burkina Faso - ONEF (National Observatory for Employment and Training)
- **Actor / Group:** Pedi
- **Sector:** Government / Administration
- **Website:** [onef.gov.bf](https://onef.gov.bf)
- **Status:** Claim - Data Sample Published
- **Confidence level:** Medium
- **Impact level:** Level 3
- **Incident type:** Data Leak
- **Description:** The Observatoire national de l’emploi et de la formation (ONEF) is a Burkinabè public institution focused on employment and vocational-training information.
- **Analysis:** A forum publication presents a database associated with onef.gov.bf as a free SQL release and shows the structure of an application table named `actualite`, containing fields related to news and publication metadata. The available evidence does not establish the database's authenticity, completeness or initial access method. AFRINTEL records the publication as a claim with a data sample and does not reproduce database values.

### 29 April 2024
#### 🇲🇦 Morocco - SM EMBALLAGE
- **Actor / Group:** spacebears
- **Sector:** Manufacturing / Industry
- **Website:** https://smemballage.com/
- **Status:** Claim - Unverified
- **Confidence level:** Low
- **Impact level:** Level 2
- **Incident type:** Ransomware

- **Reliability note:**
  SM EMBALLAGE is listed on the spacebears ransomware leak site. AFRINTEL did not observe an accessible data sample, screenshot or extract associated with this listing at the time of collection, and the claim has not been independently confirmed by the organization.

- **Description:**
  SM Emballage specializes in customized industrial packaging solutions designed for protecting, preserving, and simplifying the transport and storage of manufactured and agricultural products in Morocco.

- **Analysis:**
  AFRINTEL recorded SM EMBALLAGE (Morocco) as a claimed ransomware victim published by spacebears. No leaked file, database extract or screenshot was accessible for review, so the scope, volume and sensitivity of any exposed data cannot be assessed. Given the organization's activity in the Manufacturing / Industrial Packaging sector, a compromise of this type would typically expose supplier, customer or operational information, with associated risks of phishing, fraud or business disruption. AFRINTEL does not confirm intrusion, data exfiltration or the existence of a complete dataset based on this listing alone.

- **Recommendations:**
  1. Review external attack surface, remote-access services and backup integrity following this spacebears listing, and confirm whether offline or immutable backups are available.
  2. Monitor for any subsequent publication of data samples associated with this claim, and prepare operational-data protection and incident-response procedures in case evidence of compromise emerges.

### 29 April 2024
#### 🇿🇦 South Africa - Thinkadam
- **Actor / Group:** spacebears
- **Sector:** Technology / IT
- **Website:** https://www.thinkadam.co/
- **Status:** Claim - Unverified
- **Confidence level:** Low
- **Impact level:** Level 2
- **Incident type:** Ransomware

- **Reliability note:**
  Thinkadam is listed on the spacebears ransomware leak site. AFRINTEL did not observe an accessible data sample, screenshot or extract associated with this listing at the time of collection, and the claim has not been independently confirmed by the organization.

- **Description:**
  Thinkadam provides advanced remote device-locking solutions tailored for the smartphone-on-credit industry, helping providers mitigate payment defaults.

- **Analysis:**
  AFRINTEL recorded Thinkadam (South Africa) as a claimed ransomware victim published by spacebears. No leaked file, database extract or screenshot was accessible for review, so the scope, volume and sensitivity of any exposed data cannot be assessed. Given the organization's activity in the Technologies sector, a compromise of this type would typically expose customer, partner or internal technical information, with associated risks of phishing, fraud or business disruption. AFRINTEL does not confirm intrusion, data exfiltration or the existence of a complete dataset based on this listing alone.

- **Recommendations:**
  1. Review external attack surface, remote-access services and backup integrity following this spacebears listing, and confirm whether offline or immutable backups are available.
  2. Monitor for any subsequent publication of data samples associated with this claim, and prepare customer-data protection and technology-sector incident-response procedures in case evidence of compromise emerges.

### 30 April 2024
#### 🇱🇾 Libya - Mellitah Oil & Gas (Eni / NOC Joint Venture)
- **Actor / Group:** ransomhub
- **Sector:** Energy / Utilities
- **Website:** N/A
- **Status:** Claim - Unverified
- **Confidence level:** Low
- **Impact level:** Level 3
- **Incident type:** Ransomware

- **Reliability note:**
  Mellitah Oil & Gas (Eni / NOC Joint Venture) is listed on the ransomhub ransomware leak site. AFRINTEL did not observe an accessible data sample, screenshot or extract associated with this listing at the time of collection, and the claim has not been independently confirmed by the organization.

- **Description:**
  Mellitah Oil & Gas is a major operating company and energy consortium in Libya, run as a joint venture between the Libyan National Oil Corporation (NOC) and Eni North Africa.

- **Analysis:**
  AFRINTEL recorded Mellitah Oil & Gas (Eni / NOC Joint Venture) (Libya) as a claimed ransomware victim published by ransomhub. No leaked file, database extract or screenshot was accessible for review, so the scope, volume and sensitivity of any exposed data cannot be assessed. Given the organization's activity in the Oil & Gas / Energy sector, a compromise of this type would typically expose operational, partner or employee information, with associated risks of phishing, fraud or business disruption. AFRINTEL does not confirm intrusion, data exfiltration or the existence of a complete dataset based on this listing alone.

- **Recommendations:**
  1. Review external attack surface, remote-access services and backup integrity following this ransomhub listing, and confirm whether offline or immutable backups are available.
  2. Monitor for any subsequent publication of data samples associated with this claim, and prepare operational-data protection and incident-response procedures for energy-sector operators in case evidence of compromise emerges.
