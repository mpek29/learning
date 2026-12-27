---
layout: page
title: Reverse engineering PCB
category: R&D
importance: 11
---

## Introduction

Cette fiche décrit la procédure pour **reproduire un circuit imprimé (PCB)** à partir d’une carte existante. Elle détaille les étapes pour **caractériser la carte d’origine**, **identifier les composants**, **relever les couches de cuivre**, **reconstruire le schéma électronique**, **reproduire le routage** sur un logiciel de conception tel que **KiCad**, puis **valider la copie**.

> ⚠️ Cette méthode s’applique à des fins de documentation et d’apprentissage. Le respect des droits intellectuels est nécessaire pour les circuits commerciaux.

Les étapes sont classées de la moins destructive à la plus destructive : tout ce qui se relève sur la carte entière doit être fait avant de dessouder ou de fraiser.

**Acheter deux exemplaires de la carte** : une **carte de référence**, qui reste intacte et fonctionnelle pour la caractérisation et les comparaisons, et une **carte de travail**, qui sera démontée et poncée.

<br>

## Sécurité

| **Règle** | **Détail** |
| ---------- | ----------- |
| Poussière de FR4 | Elle contient des fibres de verre et des retardateurs de flamme bromés. Aspirer pendant le fraisage, porter un masque **FFP3** et des lunettes, jamais dans une pièce fermée sans aspiration. |
| Cartes de batterie | Ne jamais tester une copie de BMS sur des cellules sans surveillance : charge sur surface non inflammable, en présence d’une personne. |

<br>

## Caractérisation de la carte d’origine

Sur la **carte de référence**, en fonctionnement. Ce qui n’est pas mesuré ici ne pourra plus l’être une fois la carte de travail démontée.

| **Étape** | **Action** |
| ---------- | ----------- |
| 1 | Mesurer le comportement électrique : pour une BMS, seuils de surcharge, de décharge profonde et de surintensité, courant d’équilibrage, consommation au repos. |
| 2 | Enregistrer à l’**analyseur logique** et à l’**oscilloscope** les échanges avec les équipements externes (pour une batterie d’outil : broches de température et d’identification avec le chargeur et l’outil). |
| 3 | Repérer le connecteur ou les pastilles de programmation du microcontrôleur (SWD, ICSP, UART) et tenter de **lire le firmware**. Noter s’il est protégé en lecture. |

<br>

## Relevés sur la carte entière

Sur la **carte de travail**, avant tout démontage.

| **Étape** | **Action** |
| ---------- | ----------- |
| 4 | Prendre une photo du dessus et du dessous de la carte avec tous les composants. |
| 5 | Photographier au **microscope** les marquages des circuits intégrés, transistors et diodes. |
| 6 | Identifier et nommer tous les composants si ce n’est pas déjà fait sur le **layer mark**. Pour les petits boîtiers CMS (SOT-23…) marqués d’un code à 2 ou 3 caractères, chercher le code dans une base de **codes de marquage CMS**, puis confirmer avec le brochage. |
| 7 | Relever à l’**ohmmètre** (mode continuité) les liaisons entre broches et noter cette **netlist** de référence. Elle servira à vérifier le schéma reconstruit, et ne pourra plus être relevée une fois la carte poncée. En cas de désaccord entre une image et une mesure, **la mesure électrique prime**. |
| 8 | Relever la **mécanique** au pied à coulisse : contour, épaisseur, trous de fixation, position des connecteurs. Dessiner le contour (DXF) pour que la copie entre dans le même boîtier. |

<br>

## Nomenclature – Identification et conservation des composants

| **Étape** | **Action** |
| ---------- | ----------- |
| 9 | Noter la **polarité** des composants qui en ont une (diodes, condensateurs électrolytiques, circuits intégrés) avant de les retirer. |
| 10 | Placer la photo du dessus dans **KiCad** et positionner les bonnes empreintes aux emplacements approximatifs. |
| 11 | Imprimer ce placement en **1:1** sur une feuille. |
| 12 | Dessouder les composants un par un, en préchauffant la carte et en dosant l’air chaud (les condensateurs céramiques CMS peuvent se fissurer), et les **coller à leur emplacement** sur la feuille imprimée, dans le bon sens. Ces composants d’origine seront **ressoudés sur la copie** pour la valider (voir *Validation*). |
| 13 | Mesurer à la **pince de test CMS** (pince-brucelles LCR) les composants sans marquage (condensateurs CMS en particulier) et noter la valeur à côté du composant. |

<br>

## Relevé des faces externes

| **Étape** | **Action** |
| ---------- | ----------- |
| 14 | Nettoyer la carte : retirer l’étain des pastilles à la tresse à dessouder. |
| 15 | Retirer le **vernis épargne** des deux faces à la **CNC** (carte fixée à plat, passe de surfaçage d’environ 20 µm) pour rendre les pistes lisibles et faire apparaître les vias cachés dessous. S’arrêter dès que le cuivre apparaît. |
| 16 | Scanner la face avant et la face arrière au **scanner à plat**, à **1 200 ppp** minimum, avec une **règle dans le cadre**. Un scanner ne déforme pas l’image, contrairement à une photo (perspective, objectif). |
| 17 | **Retourner en miroir** le scan de la face arrière pour qu’il se superpose à la face avant. |
| 18 | Importer chaque scan dans KiCad (**Placer > Image de référence**), puis **étalonner l’échelle** : mesurer un écart connu (règle, pas de 2,54 mm, cote relevée au pied à coulisse) avec l’outil de mesure et corriger le facteur d’échelle dans les propriétés de l’image. |
| 19 | Choisir des **repères d’alignement** communs à toutes les couches (trous traversants, vias) pour superposer les scans. |

<br>

## Nombre de couches et empilement

| **Étape** | **Action** |
| ---------- | ----------- |
| 20 | Vérifier s’il existe des couches internes : observer la tranche à la loupe, placer la carte devant une lampe puissante (en 2 couches, les pistes des deux faces apparaissent en ombre), et mesurer l’épaisseur totale au pied à coulisse. |
| 21 | Si la carte est en **2 couches**, passer directement à la reconstruction du schéma : les scans des deux faces suffisent. |
| 22 | Sinon, mesurer l’**empilement** pendant le retrait des couches à la CNC (étapes 24 et 25) : relever la profondeur Z à chaque apparition et disparition de cuivre. On en déduit les épaisseurs de cuivre (environ 18 à 70 µm, soit 1/2 à 2 oz) et de préimprégné (environ 0,1 à 0,2 mm). |

<br>

## Relevé des couches internes

Uniquement pour une carte de plus de 2 couches.

| **Étape** | **Action** |
| ---------- | ----------- |
| 23 | Fixer la carte **parfaitement à plat** (martyr surfacé, adhésif double face ou aspiration). |
| 24 | Retirer la couche externe à la **CNC** par passes très fines (fraise plate, passes de 10 à 20 µm). Une carte n’étant jamais parfaitement plane, s’arrêter dès que la couche suivante apparaît. |
| 25 | Retirer le préimprégné de la même façon jusqu’à faire apparaître la première couche interne. |
| 26 | Scanner la couche interne à 1 200 ppp, l’étalonner et l’aligner sur les repères de l’étape 19. |
| 27 | Recommencer les étapes 24 à 26 pour chaque couche interne. |

<br>

## Schéma et routage – Reconstruction simultanée

Le schéma se reconstruit **à partir du routage** : chaque piste suivie sur l’image révèle une liaison, reportée dans le schéma avant de terminer la piste.

| **Étape** | **Action** |
| ---------- | ----------- |
| 28 | Dans l’éditeur de PCB de **KiCad**, afficher les scans en **images de référence** (étape 18), un par couche de cuivre, avec une opacité réduite, et ajuster les empreintes placées à l’étape 10 sur leurs pastilles. |
| 29 | Partir d’une pastille et tracer la piste en suivant l’image en arrière-plan, sur la bonne couche, avec des vias aux mêmes emplacements que sur l’image. S’arrêter **au plus près de la pastille d’arrivée** : le routeur refuse de relier deux pastilles tant que le schéma ne contient pas la liaison. |
| 30 | Identifier la broche d’arrivée, puis, dans l’éditeur de **schéma**, relier les deux broches. |
| 31 | Mettre à jour le PCB depuis le schéma (**F8**) : une **ligne fine** (ratsnest) relie maintenant le bout de la piste à la pastille d’arrivée, terminer la piste jusqu’à elle. |
| 32 | Répéter les étapes 29 à 31 pour chaque piste, couche par couche. |
| 33 | Dessiner le contour mécanique de l’étape 8 sur la couche **Edge.Cuts**. |
| 34 | Lancer le **DRC**, puis comparer la netlist du schéma à la **netlist** relevée à l’étape 7 et corriger les écarts. |

<br>

## Mise au propre du schéma

Construit liaison par liaison depuis le PCB, le schéma est illisible : fils dans tous les sens, composants placés n’importe où. Cette étape le réorganise **sans changer aucune liaison**.

| **Étape** | **Action** |
| ---------- | ----------- |
| 35 | Regrouper chaque composant **au plus près** de ce à quoi il se rattache : autour de son **circuit intégré** (condensateurs de découplage, résistances de pull-up et de pull-down, quartz…) ou de son **connecteur** (filtres d’entrée et de sortie, protections…). Chaque circuit intégré ou connecteur forme ainsi un **bloc**. |
| 36 | Entre deux blocs, remplacer les fils par des **labels** portant le même nom de chaque côté. |
| 37 | Diviser la page en sections par des **lignes en pointillés**, une section par bloc. |
| 38 | Écrire le **titre** de chaque section **en bas à gauche** de la section. |
| 39 | Lancer l’**ERC**, puis mettre à jour le PCB depuis le schéma (**F8**) : aucune modification ne doit apparaître, preuve que la mise au propre n’a changé aucune liaison. |

<br>

## Firmware

| **Étape** | **Action** |
| ---------- | ----------- |
| 40 | Si le firmware a pu être lu à l’étape 3, le conserver pour le programmer sur un microcontrôleur neuf. |
| 41 | S’il est protégé en lecture, **réécrire un firmware** à partir du schéma reconstruit et des mesures de caractérisation (étapes 1 et 2). Le contournement de la protection (injection de fautes) demande des dizaines à des centaines d’heures. |

<br>

## Validation de la copie

Le principe : **ne changer qu’une variable à la fois**, pour isoler l’origine d’un éventuel défaut. À chaque palier, comparer la copie à la **carte de référence** (mesures des étapes 1 et 2).

| **Étape** | **Copie testée** | **Si un défaut apparaît, il vient de** |
| ---------- | ----------- | ----------- |
| 42 | Nouveau PCB + **composants d’origine** conservés sur la feuille 1:1, y compris le **microcontrôleur d’origine avec son firmware**. | Le **PCB** : routage, empreinte, liaison oubliée. |
| 43 | Nouveau PCB + **composants neufs** achetés selon la nomenclature, microcontrôleur d’origine. | La **nomenclature** : mauvaise référence ou mauvaise valeur. |
| 44 | Nouveau PCB + composants neufs + **microcontrôleur neuf** programmé avec le firmware relu ou réécrit. | Le **firmware**. |
| 45 | Essais en conditions réelles, sous surveillance (pour une BMS : charge, décharge sous charge réelle, dialogue avec le chargeur et l’outil). | L’intégration. |

Si un composant d’origine ne survit pas au dessoudage, le prélever sur la carte de référence plutôt que de mélanger les paliers.

<br>

## Source
* [KiCad Documentation](https://docs.kicad.org/)
* [JLCPCB, PCB Reverse Engineering: From Board to Gerber](https://jlcpcb.com/blog/pcb-reverse-engineering-guide)
* [KES Systems, reverse engineering multi-layer PCBs](https://www.kessystemsinc.com/resources/the-definitive-guide-to-reverse-engineering-multi-layer-pcbs/)
* [Flux, PCB Reverse Engineering Explained](https://www.flux.ai/p/blog/pcb-reverse-engineering)
* [Forum KiCad, reproducing a PCB from a scanned image](https://forum.kicad.info/t/reproducing-a-pcb-from-scanned-image-bmp-jpg-etc/12106)
* [Univ. of Florida, non-destructive PCB RE with X-ray micro CT](https://dforte.ece.ufl.edu/wp-content/uploads/sites/65/2020/08/ISTFA_2015_PCB-RE-final.pdf)
