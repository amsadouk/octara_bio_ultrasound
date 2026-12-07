# Composants réels — données de boîtier vérifiées sur les plans constructeur (02/12/2026)

Ce tableau donne les cotes lues sur les plans des fabricants. Le projet `OCTARA_echographe_poche_v2.oeng` les applique : voir la section suivante.

**Abréviations :**
- H : hauteur maximale.
- EP : pastille exposée (exposed pad).
- c‑c : entraxe des rangées de pastilles.

**Mirroir :** le PDF du fabricant n'a pu être lu que via une copie tierce. Ces lignes sont à re‑vérifier sur la révision courante avant de figer les empreintes.

## État réel de la CAO (projet v2, 02/12/2026)

**Conforme, vérifié automatiquement à chaque construction (`scripts/pcb/boards.py`) :** nombre de broches et de pastilles de chaque composant des 4 cartes, billes BGA complètes, écart minimal de 0,10 mm entre pastilles, aucun recouvrement, aucun composant hors carte.

**Contrôle 3D (`scripts/pcb/check3d.py`) :** 0 collision entre les cartes et la mécanique de la sonde et du boîtier. Les composants ordinaires sont testés par leur enveloppe, les connecteurs par leurs solides réels. Il ne couvre pas les pièces mécaniques entre elles.

**Pistes et vias** (contrôle exact : écart minimal 0,10 mm, chaque broche de chaque réseau reliée, plans internes d'un seul tenant) :

| Carte | Couches | Réseaux | Broches | Vias | Pistes | Défauts |
|---|---|---|---|---|---|---|
| Port de charge | 4 | 18 | 79 | 75 | 0,4 m | 0 |
| Numérique (rév. E) | 10 (6 de signaux, 4 de plans) | 209 | 910 | 888 | 6,9 m | 0 |
| Commande 3D/4D (`scripts/pcb/vol.py`) | 4 | 23 | 77 | 62 | 0,3 m | 0 |
| Carte mère | à faire | | | | | |
| TX/RX | à faire (brochage du TX7332 non public) | | | | | |

Schéma de la carte numérique : `scripts/pcb/dig.py`. Il suit les circuits conseillés par les datasheets (TPS62130, FX3, Artix‑7, BMI270, TMP117) ; les broches libres du FPGA et du connecteur sont choisies pour croiser le moins de lignes possible.

**Limites du routage :** circuits non simulés et non testés. Les 36 paires LVDS et les paires USB 3 sont reliées mais ni appariées en longueur ni calculées en impédance. Une revue par un concepteur de cartes est nécessaire avant fabrication. Les fichiers Gerber des trois cartes routées sont dans `fab/gerber_<carte>/` (`scripts/pcb/gerber.py`). `gerber_check.py` les relit avec un analyseur séparé et compare les liaisons à la liste des réseaux. Cette relecture a révélé un court-circuit VBUS–masse autour des pattes ovales du connecteur USB-C de la carte du port de charge ; il est corrigé.

**Approximatif :** contours fins des connecteurs Hirose BM28 et DF36 mesurés sur le plan (non cotés). Pastille du W25Q128 selon IPC‑7351 (le fabricant n'en publie pas). Pastille de 0,40 mm choisie sous l'AFE5832LP (TI n'en publie pas).

**Marquages :** seule la partie fixe est gravée. Celui de l'eMMC est déduit de modèles voisins. Ceux du i.MX 8M Plus et du MAX98357A viennent de photos d'exemplaires réels.

## Cotes constructeur

| Réf. | Pièce commandable | Boîtier | L × l × H (mm) | Pas | Empreinte / remarque | Source |
|---|---|---|---|---|---|---|
| U17-U18 | TI AFE5832LPZAV | NFBGA‑289 (ZAV), 17×17 | 15,0 × 15,0 × 1,40 | 0,8 | billes Ø0,45–0,55 ; empreinte non publiée | ti.com/lit/pdf/MPBG777 |
| U19-U20 | TI TX7332ZBX | NFBGA‑260 (ZBX0260A), 20×13 | 17,0 × 11,0 × 1,65 | 0,8 | pastille Ø0,40 NSMD | ti.com/lit/pdf/MPBGAO3 |
| U1-U8, U21-U28 | Microchip HV2701TQ‑G | TQFP‑48 (Y8X), sans EP | corps 7×7, 9,00 pointe à pointe, H 1,20 | 0,5 | pastilles 0,30 × 1,50, rangées 8,40 c‑c | DS20005391E p18‑20 |
| U1 (num.) | AMD XC7A100T‑1CSG324C | CSBGA‑324, 18×18 | 15 × 15 × 1,50 (1,36 nom.) | 0,8 | Ø0,40 NSMD, vernis 0,50 | AMD UG475 |
| U2 (num.) | Infineon CYUSB3014‑BZXC (FX3) | FBGA‑121, 11×11 | 10 × 10 × 1,20 | 0,8 | bille Ø0,30, pastille 0,279 | DS 001‑52136 ; AN70707 |
| U3 (num.) | Winbond W25Q128JVEIQ | WSON‑8 (E) | 8 × 6 × 0,80 | 1,27 | EP 3,40 × 4,30 | Winbond DS rév. I §10.4 |
| U29-U30 | ADI LT8365EMSE#PBF | MSOP‑16 (MSE16(12)), broches 2/4/13/15 absentes | 4,039 × 3,00, envergure 4,90, H 1,10 | 0,5 | 0,305 × 0,889 ; EP 2,845 × 1,651 | ADI DS p27 (miroir) |
| U4-U6 (num.) | TI TPS62130RGTR | VQFN‑16 (RGT) | 3 × 3 × 1,0 | 0,5 | 0,24 × 0,6, 2,8 c‑c ; EP 1,68 | tps62130.pdf p40‑41 |
| U7-U8 (num.) | TI TPS7A2033PDBVR | SOT‑23‑5 (DBV) | 2,9 × 1,6, envergure 2,8, H 1,45 | 0,95 | 0,6 × 1,1, 2,6 c‑c | tps7a20.pdf p56‑57 |
| U9 (num.) | Bosch BMI270 | LGA‑14 | 3,0 × 2,5 × 0,87 (0,83 nom.) | 0,5 | pastilles 0,25 × 0,475 | BST‑BMI270‑DS000 §8 |
| U10 (num.) | TI TMP117AIDRVR | WSON‑6 (DRV) | 2 × 2 × 0,8 | 0,65 | 0,3 × 0,45, 1,95 c‑c | tmp117.pdf p40‑41 |
| U11 (num.) | TI TPD4E05U06DQAR | USON‑10 (DQA) | 2,5 × 1,0 × 0,55 | 0,5 | 0,2 × 0,565, 0,835 c‑c | tpd4e05u06.pdf p28‑32 |
| U1 (mère) | NXP MIMX8ML8DVNLZAB | FCBGA‑548 (SOT2047‑1), puce nue 8,12 × 5,79 | 15 × 15 × 1,481 (1,331 nom.) | 0,5 | Cu Ø0,25 NSMD, vernis Ø0,35 | nxp.com SOT2047‑1 |
| U2 (mère) | Micron MT53E1G32D2FW‑046 WT:B | TFBGA‑200 (FW), 12×22 | 10 × 14,5 × 1,1 (1,0 nom.) | 0,8 × 0,65 | bille Ø0,436 | Micron z42m rév. I |
| U3 (mère) | Kioxia THGAMVG9T23BAIL (64 Go, possiblement en fin de vie ; THGAMSG9T15BAIL au catalogue) | BGA‑153 dépeuplé | 11,5 × 13 × 0,8 | 0,5 | bille Ø0,30 | Kioxia e‑MMC brief |
| U4 (mère) | NXP PCA9450CHNY | HVQFN‑56 (SOT949‑6) | 7 × 7 × 1,0 | 0,4 | 0,2 × 0,9, 6,9 c‑c ; EP 4,7 | PCA9450.pdf fig. 26‑30 |
| U5 (mère) | TI BQ25895RTWR | WQFN‑24 (RTW) | 4 × 4 × 0,80 | 0,5 | EP 2,70 | ti.com qfnd125 |
| U9 (mère) | TI BQ27441DRZR‑G1A | VSON‑12 (DRZ) | 4,0 × 2,5 × 1,0 | 0,4 | 0,2 × 0,6, 3,8 c‑c | bq27441‑g1.pdf p25‑27 |
| U6 (mère) | TI TPS25751DREFR (le TPS25750 est NRND) | WQFN‑38 (REF) | 6 × 4 × 0,8 | 0,4 | 0,2 × 0,55, 3,85 c‑c | tps25751.pdf p80‑82 |
| U7 (mère) | ADI/Maxim MAX98357AETE+ | TQFN‑16 (T1633+4) | 3 × 3 × 0,80 | 0,5 | EP 1,10 | 19‑6779 p34 (miroir) |
| U10 (mère) | TI TUSB1002AIRGER | VQFN‑24 (RGE) | 4 × 4 × 1,0 | 0,5 | 0,24 × 0,58, 3,825 c‑c | tusb1002a.pdf p35‑37 |
| U1 (sous‑carte) | TI TPD8S300ARUKR | WQFN‑20 (RUK) | 3 × 3 × 0,8 | 0,4 | 0,2 × 0,6, 2,8 c‑c | tpd8s300a.pdf p33‑35 |
| U8 (mère) | Murata Type 1MW LBEE5HY1MW (NRND ; successeur Type 2AE) | LGA‑72 | 7,9 × 7,3 × 1,1 | 0,5 | pastilles 1:1 | Murata 1MW DS rév. R |
| J3 / J2 | Samtec QSH‑060‑01‑L‑D‑A / QTH‑060 | 2 × 60, 0,5 mm | QSH 41,31 × 7,24 × 3,25 ; QTH 40,01 × 5,97 | 0,5 | empilage choisi : 11 mm (5/8/11/14/16/19/25 mm possibles) | samtec.com |
| J6 / J1 | GCT USB4525‑03‑A | USB‑C 24 contacts mi‑épaisseur | 8,94 × 7,9 × 3,16 (2,36 au‑dessus, 0,80 sous la face sup.) | 0,5 | découpe carte 9,34 × 4,85 | gct.co usb4525.pdf |
| L1-L2 (AFE) | Coilcraft XAL4030 | inductance blindée | 4,0 × 4,0 × 3,1 | — | 0,98 × 3,4, 2,37 c‑c | xal4000.pdf |
| L1-L3 (num.) | Murata DFE252012F | inductance blindée | 2,5 × 2,0 × 1,2 | — | 0,8 × 2,0, 2,0 c‑c | Murata JTE243A‑0017 |
| Y1 (num.) | Abracon ASTX‑H11‑40.000MHZ‑T | TCXO 4 pastilles | 3,2 × 2,5 × 1,0 | — | 1,3 × 1,1, centres 2,3 × 1,9 | abracon.com |

## Choix d'architecture imposés par les pièces réelles

**Liaison tête → carte.**
- Aucun connecteur FPC de 0,3 mm à 64 contacts n'existe ; le maximum est 61 (Hirose FH35C).
- Les queues de flex des deux têtes sont donc **soudées par thermode (hot‑bar) / ACF** sur 4 × 64 doigts dorés de 0,15 × 1,5 mm au pas de 0,3 mm.
- C'est la pratique des sondes industrielles.

**Mezzanine.** Le Samtec 2 × 50 n'existe pas. Le QSH/QTH‑060 réel mesure 41 mm. L'empilage réel le plus proche de l'architecture est 11 mm : la carte numérique est donc montée 1 mm plus haut.

**Implantation de la carte TX/RX.** Avec les vrais boîtiers (TQFP‑48 de 9 mm, TX7332 de 17 × 11 mm), l'implantation a été refaite :
- 8 HV2701 de la tête linéaire, 4 dessus et 4 dessous ;
- 8 HV2701 de la tête convexe au dessous, en 2 × 4 ;
- la génération ±60 V au dessous, sous les AFE.

**Contrôle.** Voir « État réel de la CAO ».

## Ce qui n'est PAS représenté (pour rester exact)
- **Le routage de deux cartes sur cinq** (carte mère, TX/RX). Aucune piste n'y est encore dessinée. Une vraie carte avec des BGA de 260 à 548 billes route presque tout en couches internes (8 à 10 couches, HDI) ; dessiner des pistes de surface aurait été inventer. Le routage réel demande une vraie conception de circuit imprimé (schéma + placement‑routage dans un outil EDA).
- **Les pièces non vérifiées.** Les connecteurs carte‑à‑carte de 0,35 mm du boîtier et le connecteur micro‑coax du faisceau sont modélisés comme des génériques. Ils restent à choisir et à vérifier.
- **Disponibilité.**
  - TX7332 : actif mais limité aux échantillons.
  - BQ25895 : absent de la liste des chargeurs pilotables par le TPS25751.
  - Murata 1MW : en fin de vie (NRND).

## Brochages : où ils ont été trouvés (02/12/2026)

| Puce | Brochage | Source |
|---|---|---|
| AFE5832LP | 289 billes sur 289, `scripts/pcb/afe5832lp_balls.json` | Schéma d'un utilisateur publié sur le forum TI E2E (`fab/datasheets/AFE5832LP_schema_forum_TI.pdf`). À recouper avec la fiche complète avant fabrication. |
| XC7A100T CSG324 | 324 billes sur 324 | Fichier officiel AMD (`fab/datasheets/xc7a100tcsg324pkg.txt`) |
| eMMC 153 billes | Norme JEDEC | Fiches d'autres fabricants (Kimtigo, Flexxon) |
| TX7332 | **Non public** | Fiche complète sur demande : https://www.ti.com/drr/opn/TX7332-DESIGN |
| Autres puces | Dans leur datasheet publique | Voir le tableau ci‑dessus |
