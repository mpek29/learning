---
layout: page
title: Electronics Lab Inventory
category: R&D
importance: 12
---

## Introduction

This sheet lists the equipment of my electronics lab. Like the [tool inventory](/lifestyle/tool_inventory), it is not tied to a year: the list is updated as I buy or retire equipment.

An empty **Leboncoin** cell means I already own the item; a filled one gives second-hand searches for an item I still plan to buy.

The first list comes from the [PCB reverse engineering method](/innovation/reverse_engineering): the remarks give the steps of that method that need each item. Where the method offers several options, only the chosen one is listed (all copper and solder mask removal is done with the CNC, no sanding). Prices of items still to buy are indicative orders of magnitude, to be refined when a model is chosen.

<br>

## Measurement

| **Image** | **Name** | **Contents / Remarks** | **Price** | **Link** | **Leboncoin** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| | Multimètre avec continuité | Liaisons entre broches, mesures de tension et de courant. Étapes 1, 7, 34. | ≈ 30 à 80 € | | [Recherche](https://www.leboncoin.fr/recherche?text=multimetre) |
| | Pointes de touche fines | Pointes aiguilles pour piquer les broches CMS et les pistes. Étape 7. | ≈ 10 € | | [Recherche](https://www.leboncoin.fr/recherche?text=pointes%20de%20touche) |
| | Oscilloscope 4 voies | Échanges entre la carte, le chargeur et l'outil, signaux analogiques. Étapes 2, 42 à 45. | ≈ 350 à 450 € | | [Recherche](https://www.leboncoin.fr/recherche?text=oscilloscope) |
| | Analyseur logique 8 voies | Décodage des échanges numériques (UART, I2C, une broche d'identification). Étapes 2, 42 à 45. | ≈ 10 à 20 € | | [Recherche](https://www.leboncoin.fr/recherche?text=analyseur%20logique) |
| | Pince de test CMS (pince-brucelles LCR) | Valeur des composants sans marquage, condensateurs CMS en particulier. Étape 13. | ≈ 30 à 60 € | | [Recherche](https://www.leboncoin.fr/recherche?text=pince%20lcr%20cms) |
| | Pied à coulisse numérique | Contour, épaisseur, trous de fixation, étalonnage de l'échelle. Étapes 8, 18, 20. | ≈ 20 € | | [Recherche](https://www.leboncoin.fr/recherche?text=pied%20a%20coulisse%20numerique) |
| | Thermomètre infrarouge ou caméra thermique | Échauffement de la copie pendant les essais. Étape 45. | ≈ 20 € (IR) à 250 € (caméra) | | [Recherche](https://www.leboncoin.fr/recherche?text=camera%20thermique) |

<br>

## Imaging & documentation

| **Image** | **Name** | **Contents / Remarks** | **Price** | **Link** | **Leboncoin** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| <img src="../assets/img/innovation/electronics_lab_inventory/microscope-usb.jpg" style="width: 76px;"> | Microscope numérique USB 3 en 1 | 640 × 480, 8 LED, pied métallique et règle fournis, connexion USB, USB-C ou micro-USB (PC et Android). Marquages des circuits intégrés. Étape 5. | 23,79 € | [AliExpress](https://fr.aliexpress.com/item/1005012922335794.html) | |
| | Scanner à plat 1 200 ppp | Scan des faces et des couches internes sans déformation. Étapes 16, 26. | ≈ 80 à 100 € | | [Recherche](https://www.leboncoin.fr/recherche?text=scanner%20a%20plat) |
| | Règle métallique | Référence d'échelle dans le cadre des scans. Étapes 16, 18. | ≈ 10 € | | |
| | Imprimante | Placement des empreintes imprimé en 1:1. Étape 11. | ≈ 60 € | | [Recherche](https://www.leboncoin.fr/recherche?text=imprimante%20laser) |

<br>

## Power supplies & loads

| **Image** | **Name** | **Contents / Remarks** | **Price** | **Link** | **Leboncoin** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| | Alimentation de laboratoire 0 à 60 V | Alimenter la carte et simuler les tensions de cellules pour relever les seuils (une batterie 10S monte à 42 V). Étapes 1, 42 à 45. | ≈ 80 à 150 € | | [Recherche](https://www.leboncoin.fr/recherche?text=alimentation%20de%20laboratoire) |
| | Charge électronique DC | Décharge à courant connu, seuil de surintensité, capacité. Étapes 1, 45. | ≈ 50 à 150 € | | [Recherche](https://www.leboncoin.fr/recherche?text=charge%20electronique) |

<br>

## Soldering & assembly

| **Image** | **Name** | **Contents / Remarks** | **Price** | **Link** | **Leboncoin** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| <img src="../assets/img/innovation/electronics_lab_inventory/station-soudure-8586d.jpg" style="width: 76px;"> | Station de soudage JCD 8586D (KIT3) | 2 en 1, 750 W : fer à souder et pistolet à air chaud, 3 buses, 5 pannes, nettoyeur de panne, pompe à dessouder, brucelles ESD-15, bobine d'étain. **Version 110V US PLUG : ne pas brancher directement sur le 230 V** (transformateur abaisseur 230 → 110 V d'au moins 1 000 W, ou échange contre la version 220V EU). Étapes 12, 14, 42 à 44. | 44,99 € | [AliExpress](https://fr.aliexpress.com/item/1005007209825975.html) | |
| <img src="../assets/img/innovation/electronics_lab_inventory/pinces.jpg" style="width: 76px;"> | Jeu de 10 brucelles antistatiques | Brucelles ESD-10 à ESD-17 et ESD-34A, outil d'ouverture double, trousse. Manipuler et coller les composants sur la feuille 1:1. Étapes 12, 42 à 44. | | | |
| | Plaque de préchauffage | Préchauffer la carte pour ne pas fissurer les condensateurs CMS au dessoudage. Étape 12. | ≈ 40 à 60 € | | [Recherche](https://www.leboncoin.fr/recherche?text=plaque%20prechauffage%20pcb) |
| | Fabrication des PCB | Prototypes de la copie (JLCPCB ou équivalent). Étapes 42 à 44. | ≈ 10 à 30 € le lot | [JLCPCB](https://jlcpcb.com/) | |

<br>

## Prototyping & development boards

| **Image** | **Name** | **Contents / Remarks** | **Price** | **Link** | **Leboncoin** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| | Programmeur / débogueur (ST-Link, J-Link EDU Mini ou selon le microcontrôleur) | Lire le firmware et programmer le microcontrôleur neuf. Étapes 3, 40, 41, 44. | ≈ 5 à 60 € | | |
| | Adaptateur USB-UART | Console série si le microcontrôleur en expose une. Étapes 2, 3. | ≈ 5 € | | |
| | Pince de test SOIC-8 | Lire une mémoire externe sans la dessouder. Étape 3. | ≈ 10 € | | |

<br>

## Machining & delayering

| **Image** | **Name** | **Contents / Remarks** | **Price** | **Link** | **Leboncoin** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| | Fraiseuse CNC (type 3018) | Retrait du vernis épargne, mesure de l'empilement (profondeur relevée à chaque apparition de cuivre) et retrait des couches internes, par passes de 10 à 20 µm. Étapes 15, 22, 23 à 27. | ≈ 150 à 250 € | | [Recherche](https://www.leboncoin.fr/recherche?text=cnc%203018) |
| | Fraises plates | Surfaçage du martyr et retrait des couches. Étapes 15, 23, 24. | ≈ 10 à 20 € | | |
| | Adhésif double face | Fixer la carte à plat sur le martyr. Étape 23. | ≈ 5 € | | |

<br>

## Hand tools

| **Image** | **Name** | **Contents / Remarks** | **Price** | **Link** | **Leboncoin** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| <img src="../assets/img/innovation/electronics_lab_inventory/pince-a-denuder.jpg" style="width: 76px;"> | Pince à dénuder automatique (orange) | Dénudage automatique, coupe-fil et sertissage de cosses intégrés. | ≈ 10 € | [AliExpress](https://fr.aliexpress.com/item/1005005178109195.html) | |
| <img src="../assets/img/innovation/electronics_lab_inventory/pince-a-sertir-sn48bs.jpg" style="width: 76px;"> | Pince à sertir à cliquet SN-48BS, 8 mâchoires et sacoche | Mâchoire SN-48BS (0,25 à 1,5 mm², DuPont 2,54, cosses 2,8 / 4,8 / 6,3) et 8 mâchoires interchangeables : embouts de câblage, cosses isolées et non isolées, cosses tubulaires jusqu'à 16 mm², BNC. | 45,99 € | [AliExpress](https://fr.aliexpress.com/item/1005005614121560.html) | |

<br>

## Components & consumables

| **Image** | **Name** | **Contents / Remarks** | **Price** | **Link** | **Leboncoin** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| | Tresse à dessouder | Nettoyer l'étain des pastilles. Étape 14. | ≈ 5 € | | |
| | Flux | Dessoudage et soudage propres. Étapes 12, 14, 42 à 44. | ≈ 10 € | | |
| | Étain | Soudage sur la copie, en complément de la bobine du kit 8586D. Étapes 42 à 44. | ≈ 10 € | | |
| | Alcool isopropylique | Nettoyer la carte et les résidus de flux. Étapes 14, 15. | ≈ 10 € | | |
| | Composants neufs selon la nomenclature | Deuxième palier de validation. Étape 43. | selon la carte | | |

<br>

## Safety & workspace

| **Image** | **Name** | **Contents / Remarks** | **Price** | **Link** | **Leboncoin** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| | Masques FFP3 | Poussière de FR4 au fraisage. Étapes 15, 22, 24, 25. | ≈ 10 € les 5 | | |
| | Lunettes de protection | Copeaux au fraisage. Étapes 15, 22, 24, 25. | ≈ 10 € | | |
| | Extracteur de fumées de soudure | Fumées de flux au dessoudage et au soudage. Étapes 12, 42 à 44. | ≈ 40 à 80 € | | [Recherche](https://www.leboncoin.fr/recherche?text=extracteur%20fumee%20soudure) |
| | Tapis antistatique et bracelet | Protéger le microcontrôleur et les composants récupérés. Étapes 12, 42 à 44. | ≈ 20 à 30 € | | |
| | Sac ou boîte ignifuge pour batteries | Essais de la BMS copiée sous surveillance. Étape 45. | ≈ 15 € | | |

<br>
