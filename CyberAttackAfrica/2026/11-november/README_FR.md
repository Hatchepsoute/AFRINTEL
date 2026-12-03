# AFRINTEL - Rapport CTI : cyberincidents en Afrique, novembre 2026

**Période :** 1er au 30 novembre 2026 · **Arrêt de la veille :** 3 décembre 2026.
**Périmètre :** publications et événements suivis par AFRINTEL ; [fiches victimes en français](./victims_FR.md) · [English report](./README.md).

![Novembre en chiffres](assets/cover_FR.png)

## 1. Synthèse exécutive

En novembre, AFRINTEL documente **51 dossiers distincts dans 15 pays** : 25 publications classées ransomware, 14 fuites de données, 7 intrusions système et 5 cas de défacement. Derrière ces chiffres se dessine un risque concret : les données détenues par une plateforme ou un prestataire peuvent être réutilisées pour tromper ses clients et partenaires longtemps après leur exposition.

L’Afrique du Sud concentre 14 dossiers, l’Égypte 7, le Nigeria 7 et le Maroc 6. Cette répartition dépend des sources accessibles et ne mesure pas directement le risque national. Dans les services financiers et le voyage, plusieurs organisations ont communiqué sur des accès non autorisés ou des expositions impliquant des prestataires. Les informations de réservation ou de paiement peuvent alimenter des fraudes ciblées.

**Priorités de direction :** protéger les données accessibles aux fournisseurs, vérifier les changements de coordonnées de paiement par un canal indépendant et tester la capacité de restauration. Les équipes CTI doivent suivre séparément les publications des groupes, leurs échéances et l’état réel de diffusion.

## 2. Périmètre et méthode

Les 51 dossiers résultent de la veille AFRINTEL sur les sites de publication de groupes ransomware, les forums underground et du deep web, ainsi que les sources publiques d’organisations et d’autorités. Chaque fiche conserve la cible, le compte ou groupe affiché, les dates observées et les éléments publiés. Les publications multiples portant sur un même cas sont regroupées et comptées une fois, notamment pour EKwiiK et Bob Group. Le statut `Claim - Unverified` indique que l’allégation d’incident n’a pas reçu de corroboration indépendante ; il ne remet pas en cause l’observation du signalement dans les sources suivies.

## 3. Panorama chiffré

| Type | Dossiers | Part |
|---|---:|---:|
| Ransomware | 25 | 49,0 % |
| Data Leak | 14 | 27,5 % |
| System Intrusion | 7 | 13,7 % |
| Defacement | 5 | 9,8 % |
| **Total** | **51** | **100 %** |

| Pays | Dossiers | Pays | Dossiers |
|---|---:|---|---:|
| Afrique du Sud | 14 | Égypte | 7 |
| Maroc | 6 | Nigeria | 7 |
| Kenya | 4 | Éthiopie | 3 |
| Botswana | 2 | Cameroun | 1 |
| Libye | 1 | Maurice | 1 |
| Tanzanie | 1 | Mozambique | 1 |
| Tunisie | 1 | Bénin | 1 |
| Ghana | 1 | **Total** | **51** |

Les statuts reflètent les éléments disponibles à l’arrêt de veille : 32 fiches documentent une publication ou une allégation sans corroboration indépendante de l’incident, 6 comportent un échantillon publié, 9 correspondent à des incidents confirmés par les victimes, 2 sont corroborées, 1 tentative a été bloquée et 1 notification fait encore l’objet d’une évaluation de périmètre. La présence d’une publication dans les sources suivies est consignée séparément de la confirmation de l’accès, de l’exfiltration ou du chiffrement allégués.

The Gentlemen est le libellé d’acteur le plus fréquent, avec six fiches. Pour 14 dossiers, la publication ne fournit pas de nom d’acteur exploitable. Les libellés reprennent les comptes et groupes affichés par les sources ; ils ne constituent pas, à eux seuls, une attribution technique.

![Typologie](assets/type_FR.png)

![Parts par type](assets/type_pie_FR.png)

![Pays](assets/geo_FR.png)

![Concentration géographique](assets/geo_pie_FR.png)

![Régions](assets/region_pie_FR.png)

Chaque fiche reçoit un secteur principal pour ce graphique. Le tableau de correspondance conserve le secteur original de chaque organisation dans STATISTIQUES_VALIDEES.json.

![Secteurs](assets/sector_FR.png)

![Parts par secteur](assets/sector_pie_FR.png)

![Statuts](assets/evidence_FR.png)

![Parts par statut](assets/evidence_pie_FR.png)

![Comptes et groupes](assets/actor_FR.png)

### Comparaison de la composition par type

| Type de dossier | Octobre | Novembre | Variation |
|---|---:|---:|---:|
| Ransomware | 17 | 25 | +8 |
| Fuite de données | 23 | 14 | −9 |
| Intrusion système | 5 | 7 | +2 |
| Vente d’accès | 3 | 0 | −3 |
| Défacement | 0 | 5 | +5 |

Cette comparaison présente la composition des dossiers documentés dans les corpus d’octobre et de novembre, selon la même taxonomie AFRINTEL. Les dates de publication et de détection restent distinctes des dates d’accès initial lorsqu’elles sont disponibles.

![Comparaison mensuelle](assets/comparison_FR.png)

## 4. Ransomware : suivre l’échéance et la divulgation

Les 25 fiches ransomware couvrent des organisations publiques, industrielles, financières, éducatives et de services. Elles permettent d’identifier les victimes nommées et les groupes qui les publient. L’inscription d’une organisation, l’échéance et la mise à disposition des fichiers sont des étapes distinctes de l’extorsion.

**HYFLOCK : Cameroun et Maroc.** HYFLOCK a inscrit le ministère camerounais de la Défense et Africapital Management, société de gestion d’actifs à Casablanca. Pour le Cameroun, le groupe annonce plus de 6 millions d’enregistrements liés notamment au personnel et aux journaux d’audit. Le relevé de veille AFRINTEL du 2 décembre 2026 indique un volume de **110 Go** pour cette divulgation. La page HYFLOCK présentait cinq répertoires avec une option de téléchargement ZIP. Le volume total des archives n’a pas fait l’objet d’une mesure indépendante. Le volume annoncé par le groupe correspond à des enregistrements, pas à un nombre de personnes. Pour Africapital, HYFLOCK annonce **180 Go**. Au contrôle du 2 décembre, l’échéance était passée et aucun fichier n’était accessible depuis la publication ; la page associait les états « DATA RELEASED » et « PENDING », sans date d’échéance ni inventaire de fichiers. La divulgation marocaine est donc classée `not-observed` à cette date. Les raisons de cette indisponibilité ne sont pas établies par la publication.

Une négociation ou un paiement peut expliquer l’absence de publication après une échéance. Un report, une indisponibilité, un transfert ou une revente, ou encore une revendication exagérée constituent d’autres hypothèses. Le résultat et le paiement ne peuvent pas être établis à partir du seul état du bouton de téléchargement. La veille doit conserver l’horodatage de chaque observation et suivre les éventuelles réapparitions de données, sans assimiler automatiquement une réapparition à une vente.

## 5. Dossiers prioritaires

**Voyage et fournisseurs.** NightsBridge rapporte un accès à des données de réservation de plusieurs établissements. LekkeSlaap indique avoir contenu un accès lié à la synchronisation des calendriers. Travelstart a notifié des clients après un accès à des informations de réservation ; des messages frauduleux utilisant des détails de vol ont été signalés. Les liens techniques entre ces dossiers ne sont pas établis. [NightsBridge](https://mybroadband.co.za/news/security/676082-ai-agent-believed-to-have-breached-south-african-platform-that-handles-bookings-for-10000-hotels-guesthouses-lodges-and-bbs.html) · [LekkeSlaap](https://www.itweb.co.za/article/accommodation-booking-platform-lekkeslaap-suffers-cyber-attack/KBpdgvpmwV47LEew) · [Travelstart](https://www.itweb.co.za/article/online-travel-agency-travelstart-hacked/RgeVDqPR2nV7KJN3).

**Services financiers.** Bob Shop indique que des données de cartes chiffrées ont été copiées avec leur clé ; Bob Pay précise ne pas avoir stocké de numéros complets ni de codes de sécurité. Lesaka situe son incident dans un ancien système externe de partage de fichiers et estime le périmètre potentiel à moins de 3 % de sa base marchands. Purple Group décrit un accès non autorisé à son environnement cloud et une remise en service progressive. [Bob Pay](https://www.bobpay.co.za/post/notice-of-a-security-incident) · [Lesaka](https://www.mybroadband.co.za/news/security/679079-major-south-african-financial-technology-company-suffers-data-breach-that-involved-personal-information.html) · [Purple Group](https://www.moneyweb.co.za/mny_sens/purple-group-limited-cybersecurity-incident-at-easyequities/).

**KDE, Maroc.** MedusaLocker a publié une fiche associée à `icn.ma`. Un CSV de personnel examiné intégralement contient 99 lignes et 12 colonnes, notamment des champs RH, de rémunération et d’identité. Le corpus documentaire inventorié comprend 5 583 fichiers ; 1 521 des 1 658 PDF présentent une couche texte exploitable. Les autres formats n’ont pas été lus intégralement et 137 PDF sans couche texte n’ont pas fait l’objet d’un OCR exhaustif. L’identité juridique exacte, la provenance technique et le périmètre global restent à établir. Les éléments locaux ont été fournis le 1er décembre, après la période du rapport.

**eCitizen, Kenya.** ByteToBreach revendique environ 740 Go ; le gouvernement a indiqué enquêter. Daily Nation rapporte avoir consulté des fichiers et mentionne plus de 32 millions de dossiers. Ces valeurs ne constituent ni un volume validé par AFRINTEL ni un nombre établi de personnes distinctes. [Enquête rapportée](https://citizen.digital/article/probe-after-hackers-allegedly-breach-ecitizen-steal-millions-of-personal-data-n394464) · [Daily Nation](https://beta.nation.co.ke/kenya/news/ecitizen-hackers-begin-leaking-data-of-32-million-kenyans-on-dark-web-5687214).

**Tentative et continuité.** Lendsqr déclare avoir bloqué des tentatives visant sa plateforme les 2 et 3 novembre, sans perte de données ou financière constatée. Air Botswana confirme un accès à des systèmes internes contenant des informations sur le personnel et suspecte un ransomware ; selon la compagnie, les systèmes de vol et de réservation étaient hors du périmètre affecté. [Lendsqr](https://dejiolowe.com/2026/11/04/lendsqr-is-battling-a-wave-of-cyberattacks-and-im-done-keeping-quiet-about-it/) · [Air Botswana](https://itweb.africa/article/air-botswana-probes-suspected-cyberattack/GxwQDq1DLy8MlPVo).

**Éducation et secteur public.** À Salé, l’analyse de cinq éléments publiés relève des certificats scolaires et un extrait relatif au personnel d’Ard Essalam 2 ; leurs en-têtes les rattachent au contexte de l’établissement. En Éthiopie, une publication attribuée à N0n annonce des dossiers d’élèves et d’employés d’Ardi Youth Academy, avec les volumes indiqués par l’acteur. En Tunisie, une publication visant la municipalité de Sidi El Hani mentionne une base de données et un chiffrement.

**Défacement.** Cinq dossiers concernent des sites au Maroc, au Nigeria et en Éthiopie. Deux publications marocaines portent le même pseudonyme ; ce rapprochement ne démontre pas un accès commun ou une campagne unique. Une page modifiée peut être un point d’entrée de fraude ou d’atteinte à l’image, sans établir à elle seule une fuite des bases applicatives.

**Signaux à suivre hors décompte.** Une alerte de la Banque du Ghana concerne le secteur financier sans identifier individuellement les organismes touchés. Des notifications en Namibie élargissent la veille autour de CiMSO ; le rattachement de Gondwana au même incident reste une hypothèse. Ces observations ne créent pas de fiche supplémentaire dans les 51 dossiers. [Banque du Ghana](https://www.bog.gov.gh/wp-content/uploads/2026/11/PRESS-RELEASE-RECENT-CYBER-ATTACKS-AND-SERVICE-DISRUPTIONS-MEASURES-TO-SAFEGUARD-THE-FINANCIAL-SYSTEM-AND-PROTECT-CUSTOMERS-FUNDS-29112026-1.pdf).

**Summit University, Nigeria.** Le 30 novembre, Rhoxi a proposé une base annoncée de 433 000 lignes pour environ 2 000 utilisateurs, au prix de 350 USD. Les extraits analysés associent des dossiers de candidature, des coordonnées, des éléments d’authentification et des références de paiement. Plusieurs mots de passe sont lisibles en clair. Les données visibles comprennent des opérations de novembre 2026 et des dossiers plus anciens. Cette exposition peut faciliter les faux avis de frais et la prise de contrôle de comptes. Les équipes IT doivent vérifier les comptes concernés, révoquer leurs sessions et sécuriser le canal de paiement. Les volumes globaux restent ceux annoncés par l’acteur. La publication et les extraits ont été intégrés lors de la revue du 3 décembre.

## 6. Risques et priorités SOC

Les données de contact et de réservation facilitent l’usurpation d’une relation commerciale. Les documents RH et financiers augmentent les risques de fraude et de ciblage des employés. Les prestataires de paiement, d’hébergement et de réservation peuvent amplifier l’exposition ; les organisations doivent vérifier les périmètres réels plutôt que supposer un accès à tous leurs clients.

Les hypothèses de détection suivantes sont préventives et ne décrivent pas une chaîne d’attaque observée pour tous les dossiers : connexions inhabituelles à des comptes valides (MITRE ATT&CK T1078), collecte de données sur un système local (T1005), transfert inhabituel vers un service externe (T1567) et chiffrement de fichiers à des fins d’impact (T1486). Leur pertinence doit être testée sur les journaux disponibles.

**Sous 7 jours :** vérifier les accès tiers, sessions privilégiées et notifications de fournisseurs ; sensibiliser aux demandes de paiement fondées sur des réservations réelles. **Sous 30 jours :** tester les alertes d’export, la rotation des secrets et la restauration des sauvegardes. **Sous 90 jours :** mesurer la couverture des journaux, revoir les contrats de notification et exercer la réponse aux incidents impliquant des fournisseurs.

| Responsable | Action | Résultat attendu |
|---|---|---|
| SOC, fraude et support | Contrôler les modifications de coordonnées bancaires par un canal indépendant. | Échantillon de demandes vérifiées et procédure anti-usurpation. |
| IAM et équipes cloud | Examiner les sessions privilégiées et les accès prestataires. | Liste des accès revus, révocations et couverture des journaux. |
| RSSI, achats et protection des données | Cartographier les fournisseurs conservant des données d’identité, de paiement ou de réservation. | Inventaire des copies, contacts d’urgence et délais de notification. |
| Infrastructure et réponse à incident | Restaurer une sauvegarde isolée et exercer un scénario fournisseur. | Temps de restauration mesuré et actions correctives attribuées. |

![Échéances SOC](assets/workflow_FR.png)

## 7. Veille et prochaines vérifications

Les statistiques de ce rapport sont dérivées des 51 fiches victimes synchronisées en français et en anglais ; leurs totaux et classifications concordent. L’arrêt de veille est fixé au 3 décembre 2026. Les changements ultérieurs des publications ransomware seront consignés comme de nouvelles observations, avec leur date et leur état de disponibilité. Les sources propres à chaque dossier figurent dans les [fiches victimes](./victims_FR.md).

Les fiches SA Home Loans et Travelstart distinguent les premières reprises retrouvées, respectivement les 25 et 20 novembre, de leurs dates de détection. Le volume de 51 dossiers décrit le périmètre documenté ; les signaux sectoriels sans victime nommée ne sont pas transformés en incidents individuels.

**AFRINTEL** · Veille et analyse CTI sur l’Afrique.
