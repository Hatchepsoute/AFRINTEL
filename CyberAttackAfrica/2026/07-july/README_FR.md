# Rapport CTI AFRINTEL - cyberincidents en Afrique (juillet 2026)

Le corpus validé contient **35 fiches victimes** publiées ou observées pour la première fois par AFRINTEL en juillet 2026. Le nombre correspond exactement aux fiches `####` présentes dans `victims_FR.md` et `victims.md`.

## Ventilation mensuelle validée

| Type d'incident | Nombre | Part |
|---|---:|---:|
| Ransomware | 18 | 52,9 % |
| Fuite de données | 12 | 34,3 % |
| Vente d'accès | 3 | 8,6 % |
| Défacement | 2 | 5,7 % |
| **Total victimes** | **35** | **100,0 %** |

## Répartition géographique

| Pays | Fiches |
|---|---:|
| Afrique du Sud | 7 |
| Maroc | 5 |
| Côte d'Ivoire | 4 |
| Tunisie | 4 |
| Égypte | 3 |
| Nigeria | 3 |
| Kenya | 2 |
| Cameroun | 2 |
| Algérie | 1 |
| Ghana | 1 |
| Botswana | 1 |
| République démocratique du Congo | 1 |
| Soudan du Sud | 1 |
| **Total** | **35** |

## Acteurs les plus représentés

| Libellé acteur | Fiches |
|---|---:|
| arcusmedia | 4 |
| dragonforce | 3 |
| krybit | 2 |
| TheGentlemen | 2 |
| anisanas2 | 2 |
| GreYyM3terr | 2 |

Les autres libellés apparaissent une fois chacun. Un pseudonyme de publication ne constitue pas automatiquement une attribution technique.

## Méthodologie

Les chiffres sont calculés depuis `victims_FR.md`, contrôlés contre `victims.md`, puis réutilisés dans les rapports, comparaisons et bundles STIX. Le tableau ci-dessus attribue un pays principal par fiche et totalise 35 ; les vues géographiques utilisent la même règle. Les secteurs détaillés sont regroupés en familles pour les graphiques, avec une famille principale par fiche. Le corpus mesure la visibilité documentée par AFRINTEL, pas la prévalence réelle des cyberattaques.

## Analyse de l'incident : Keccel (RDC)

Une publication de forum datée du 8 juillet revendique l'accès à la base de facturation et à la passerelle de messagerie SMS/WhatsApp de Keccel. AFRINTEL a analysé l'extrait tabulaire fourni : il contient des champs de facturation d'entreprise, des métadonnées de trafic SMS et des numéros de téléphone ; aucune valeur personnelle n'est reproduite. Les volumes annoncés (3,4 millions de numéros et plus de 35 698 321 événements SMS) ne sont pas vérifiés. Les effectifs par opérateur totalisent 3 397 319 numéros, soit 26 839 de moins que le total revendiqué, et 23 706 978 messages, au moins 11 991 343 de moins que le seuil d'événements annoncé. Les marques expéditrices citées couvrent notamment les jeux/paris, la technologie, la finance et les services collectifs. Au contrôle du 2 décembre, les liens de téléchargement du forum étaient inaccessibles ; la base complète annoncée n'a donc pas pu être récupérée ou examinée. Keccel est comptée comme une fiche de fuite de données avec échantillon analysé parmi les 35 dossiers de juillet.

[Fiches victimes en français](./victims_FR.md) · [Fiches victimes en anglais](./victims.md)

### Visualisations

![Types](assets/type_FR.png)
![Types en secteurs circulaires](assets/type_pie_FR.png)
![Pays](assets/geo_FR.png)
![Pays en secteurs circulaires](assets/geo_pie_FR.png)
![Secteurs](assets/sector_FR.png)
![Secteurs en secteurs circulaires](assets/sector_pie_FR.png)
![Acteurs](assets/actor_top10_FR.png)
![Top 5 pays](assets/country_top5_FR.png)
