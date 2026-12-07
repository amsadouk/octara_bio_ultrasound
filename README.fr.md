# Octara Bio : échographe de poche

Conception matérielle ouverte d'un échographe portable, en trois parties :
- une **sonde double tête** (linéaire 7,5 MHz + convexe 3,5 MHz) ;
- un **boîtier d'affichage de poche**, relié par un câble USB 3 de 1,5 m ;
- un **coffret de transport** avec quatre sondes de plus.

Chaque pièce est modélisée en 3D à sa taille réelle. Chaque puce reprend le plan de son fabricant (document et page cités dans la liste des pièces). L'acoustique, l'imagerie, l'énergie et la thermique sont calculées, et l'image est simulée.

> **Lire d'abord [SAFETY.md](SAFETY.md).** C'est une conception, pas un dispositif médical : rien n'a été fabriqué, testé ni certifié.

## État

| Élément | État |
|---|---|
| Mécanique (90 pièces) | **Terminée** : STEP + STL de chaque pièce, contrôles de collision |
| Carte numérique de la sonde (10 couches) | **Routée**, 0 erreur, Gerber prêts |
| Carte port de charge, carte moteur 3D/4D (4 couches) | **Routées**, 0 erreur, Gerber prêts |
| Carte émission/réception de la sonde | **Placée, non routée.** TI ne donne le brochage du TX7332 que sur demande. La carte des billes de l'AFE5832LP vient d'un schéma de forum et doit être vérifiée |
| Carte mère du boîtier | **Placée, non routée.** Le routage de la LPDDR4 demande un concepteur de cartes |
| Logiciel (FPGA, FX3, application) | **Non écrit** |
| Calculs et simulation B-mode | **Faits** : `calc/note_de_calcul.md`, `sim/` |

## Acheter les pièces

La liste complète, avec les références fabricant, est dans **[docs/PARTS.md](docs/PARTS.md)**. Les nomenclatures complètes sont dans [hardware/bom](hardware/bom).

## Licences

Copyright © 2026 Sadouk et al. Voir [LICENSE.md](LICENSE.md) :
- matériel : CERN-OHL-S-2.0 ;
- code : GPL-3.0 ;
- documents et images : CC BY-SA 4.0.
