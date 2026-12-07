# Note de calcul acoustique et physique - échographe de poche OCTARA

*Générée automatiquement par `calc/calc_physics.py` le 06/12/2026 à partir de `calc/params.json` (source unique). Toutes les valeurs numériques ci-dessous sont calculées par le script ; les constantes extérieures à params.json sont listées en section 0. Unités SI sauf mention.*

**Objet** : vérifier la cohérence physique de la sonde double tête (linéaire 128 éléments 7,5 MHz ; convexe 128 éléments 3,5 MHz, R = 40 mm), de son électronique embarquée et du boîtier de poche ; donner les valeurs à reporter dans la CAO.

**Conventions** : c_t = vitesse dans le tissu, λ = c_t/f, F# = focale/ouverture, « deux-voies » = émission × réception. Les largeurs de résolution sont des largeurs à −6 dB de l'enveloppe.

## Résumé

1. **Lentilles d'élévation conformes** : les rayons de params.json (corrigés en rév. B avec R = F(c_t/c_l − 1)) donnent les focales visées, 20 et 60 mm : **10,8 mm** (linéaire) et **32,4 mm** (convexe).
2. **Empilement validé** : épaisseurs PZT, lames λ/4 et backing cohérentes ; réponse pulse-echo (Mason) centrée à 7,62 / 3,53 MHz avec 85 % / 85 % de bande à −6 dB. Les constantes du PZT de params.json sont celles de la plaque, pas du barreau (documentation à corriger, sans effet CAO).
3. **Imagerie** : résolution axiale 0,15 / 0,33 mm, latérale au foyer 0,32 / 1,62 mm, pénétration utile ≈ 75 / 162 mm à f0, 94 / 30 img/s ; la formation de voies doit être faite dans le FPGA (débit brut 12 × l'USB 3.0 utile).
4. **Sortie acoustique** : c'est le MI qui limite ; à ±30 V le linéaire dépasserait MI = 1,9 dans le cas haut (MI 3,5), d'où un plafond de tension logiciel (±12 à ±25 V selon la mesure hydrophone). I_SPTA.3 reste ≪ 720 mW/cm².
5. **Énergie et thermique** : 4,4 W (sonde) + 4,5 W (boîtier) en balayage → 2,3 h d'autonomie ; la sonde tenue en main dépasse 43 °C en continu (48,7 °C) : plafonner sa puissance à 3,0 W (cadence ≤ 63 / 20 img/s avec mise en veille AFE/TX entre images, gel automatique). Charge 15 W : 2,3 h.

## 0. Données d'entrée et hypothèses

Milieu : c_t = 1 540 m/s, ρ = 1 000 kg/m³, Z_t = ρ·c_t = 1,54 MRayl, α = 0,50 dB/(cm·MHz) (params.json).

Constantes PZT-5H de la littérature (Berlincourt/Morgan, reprises par Kino 1987 et Szabo 2014) : s11E = 1,65·10⁻¹¹ m²/N, s13E = -8,45·10⁻¹² m²/N, s33E = 2,07·10⁻¹¹ m²/N, d31 = -2,74·10⁻¹⁰ C/N, d33 = 5,93·10⁻¹⁰ C/N, ε33T/ε0 = 3 400, c33D = 1,57·10¹¹ N/m², kt = 0,505, Qm = 65, tan δ = 0,020.

Hypothèses de calcul (modifiables en tête du script) :

- Électrique : source d'émission R_s = 50 Ω (sortie TX7332 + HV2701 + pistes), charge de réception R_L = 200 Ω (terminaison active de l'AFE5832LP), capacité parasite 20 pF/voie, rendement HT 85 %.
- Impulsion d'imagerie : 1 cycle bipolaire (pulseur 3 niveaux) ; sortie acoustique évaluée avec 2 cycles (cas conservateur).
- Sous-découpe : trait de scie de sous-découpe = kerf (0,025 mm) ; lames d'adaptation et lentille supposées sans perte sauf la lentille (params).
- Bilan de pénétration : dynamique système 100 dB, échos de parenchyme 35 dB sous la pleine échelle, RSB minimal 6 dB.
- Thermique : h = 10 W/(m²·K) global (convection naturelle + rayonnement), ambiante 25 °C, 30 % de la sonde (et le dos du boîtier) couverts par la main, traitée comme un puits à 34 °C avec le même h ; face avant au contact du patient adiabatique ; facteur de point chaud 1,25 sur l'échauffement moyen.

## 1. Contrôle de cohérence de params.json

Vérifications Z = ρ·c et λ/4 :

| Matériau | ρ (kg/m³) | c (m/s) | ρ·c (MRayl) | Z params (MRayl) | Verdict |
|---|---|---|---|---|---|
| PZT5H (plaque) | 7 500 | 3 995 | 29,96 | 30,00 | OK |
| ML1 alumine-époxy | 3 200 | 2 650 | 8,48 | 8,50 | OK |
| ML2 époxy 301 | 1 150 | 2 650 | 3,05 | 3,05 | OK |
| Lentille RTV | 1 300 | 1 000 | 1,30 | 1,30 | OK |
| Backing W-époxy | 3 200 | 1 900 | 6,08 | 6,00 | OK |

| Tête | Couche | λ/4 = c/(4 f0) (mm) | params (mm) | Verdict |
|---|---|---|---|---|
| Linéaire 7,5 MHz | ML1 | 0,0883 | 0,088 | OK |
| Linéaire 7,5 MHz | ML2 | 0,0883 | 0,088 | OK |
| Convexe 3,5 MHz R40 | ML1 | 0,1893 | 0,189 | OK |
| Convexe 3,5 MHz R40 | ML2 | 0,1893 | 0,189 | OK |

Écarts physiques relevés (détaillés dans les sections suivantes) :

| Clé params.json | Valeur | Constat | Valeur corrigée / recommandée |
|---|---|---|---|
| materials.PZT5H.Z_MRayl / c_long | 30,0 MRayl / 3 995 m/s | valeurs de PLAQUE (mode épaisseur bloqué, c33D) ; un élément de réseau (largeur/épaisseur < 0,6) vibre en mode barreau k33' | v' = 3 995 m/s, Z' = 30,0 MRayl, k33' = 0,70 |
| materials.PZT5H.N_bar_Hz_m | 1 600 Hz.m | n'est ni c_long/2 = 1 998 Hz·m (plaque) ni v'/2 = 1 998 Hz·m (barreau, antirésonance) ; c'est une constante EFFECTIVE (chargée par les lames, ports basse impédance), validée par le modèle de Mason (sect. 3) | garder 1 600 Hz·m en la documentant comme « N effectif pulse-echo » ; N'_r = 1 496, N'_a = 1 998 Hz·m |
| linear.band_MHz / frac_bw_-6dB | [4,3 ; 10,7] MHz / 0,85 | incohérents entre eux : la bande donnée correspond à une BF de 0,85 et n'est pas centrée sur f0 ; le modèle de Mason donne la bande −6 dB pulse-echo | bande −6 dB = [4,38 ; 10,87] MHz, BF = 0,85 ; bande −20 dB = [3,25 ; 12,01] MHz |
| convex.band_MHz / frac_bw_-6dB | [2,0 ; 5,0] MHz / 0,85 | incohérents entre eux : la bande donnée correspond à une BF de 0,86 et n'est pas centrée sur f0 ; le modèle de Mason donne la bande −6 dB pulse-echo | bande −6 dB = [2,03 ; 5,03] MHz, BF = 0,85 ; bande −20 dB = [1,48 ; 5,59] MHz |
| convex.depth_max_mm | 200 mm | au-delà de la pénétration utile à f0 (162 mm) ; atteignable seulement grâce au glissement de fréquence vers le bas de bande (226 mm en large bande) | garder comme profondeur d'affichage maximale ; preset abdominal par défaut 160 mm |
| electronics_probe.power_W_estimate.TX7332_x2_and_HV | 1,19 W | sous-estimé : la fiche TI donne 16,4 mW/voie en émission-réception, soit 1,05 W pour 64 voies, plus 0,14 W de charge capacitive à ±30 V | 1,19 W |
| pocket_unit.power_W_estimate.SoC_DDR_eMMC | 3,0 W | optimiste : un module i.MX 8M Plus mesure 2,56 W au repos écran actif et 3,77 W en charge GPU (Toradex) | 3,0 W en balayage (affichage + conversion de balayage par le GPU) |

## 2. (a) Géométrie de réseau

### Linéaire 7,5 MHz

- Longueur d'onde dans le tissu : λ = c_t / f0 = 1 540 / 7,50·10⁶ = **0,2053 mm**
- Pas relatif : p / λ = 0,200 / 0,2053 = **0,974**
- Ouverture totale (champ de vue) : N·p = 128 × 0,200 = **25,6 mm**

Lobes de réseau : sin θ_g = sin θ_s − λ/p ; niveau deux-voies = 40·log10(D(θ_g)/D(θ_s)) avec la directivité d'élément D(θ) = |sinc(w·sin θ/λ)|·cos θ, w = p − kerf = 0,175 mm (onde entretenue, sans l'effet d'étalement large bande).

| Fréquence | f (MHz) | Dépointage θ_s (°) | Lobe de réseau θ_g (°) | Niveau deux-voies (dB) |
|---|---|---|---|---|
| f_bas(-6 dB) | 4,38 | 0,0 | hors espace réel | - |
| f_bas(-6 dB) | 4,38 | 12,0 | hors espace réel | - |
| f_bas(-6 dB) | 4,38 | 20,0 | hors espace réel | - |
| f0 | 7,50 | 0,0 | hors espace réel | - |
| f0 | 7,50 | 12,0 | -55,0 | -25,6 |
| f0 | 7,50 | 20,0 | -43,2 | -13,0 |
| f_haut(-6 dB) | 10,87 | 0,0 | -45,1 | -40,3 |
| f_haut(-6 dB) | 10,87 | 12,0 | -30,0 | -12,9 |
| f_haut(-6 dB) | 10,87 | 20,0 | -21,5 | -1,0 |

- Dépointage max. sans lobe de réseau dans l'espace réel à f0 : θ_s = arcsin(λ/p − 1) = **1,5°**
- Idem à la fréquence haute −6 dB : **aucun (λ_h/p − 1 < 0) : lobe de réseau présent dès 0° de dépointage**

Rapport largeur/épaisseur (mode latéral) : un élément de réseau doit avoir w/t < 0,6 pour vibrer en mode barreau pur ; la première résonance latérale est estimée par f_lat ≈ v_lat/(2w) avec v_lat = 1/√(ρ·s11E) = 2 843 m/s.

- Élément non sous-découpé : w/t = 0,175 / 0,210 = **0,833**
- Résonance latérale élément entier : v_lat / (2w) = 2 843 / (2 × 0,175 mm) = **8,12 MHz**
- Sous-élément (sous-découpe en 2) : w_s = (p − kerf − (n−1)·kerf)/n ; w_s/t = 0,075 / 0,210 = **0,357**
- Résonance latérale sous-élément : v_lat / (2 w_s) = **18,95 MHz**

**Justification de la sous-découpe (linéaire)** : sans sous-découpe w/t = 0,83 > 0,6 et le mode latéral (8,1 MHz) tombe DANS la bande −6 dB [4,4 ; 10,9] MHz : couplage parasite, bande réduite et queue d'impulsion. Avec la sous-découpe en 2, w_s/t = 0,36 et f_lat = 19,0 MHz > f_haut(−20 dB) = 12,0 MHz : mode barreau pur. **Sous-découpe indispensable et correctement dimensionnée.**

**Bilan linéaire** : p/λ = 0,97 ≈ 1 ; pour θ_s = 20° (aiguille) le lobe de réseau est dans l'espace réel dès f0 et jusqu'au haut de bande (voir tableau et figure). Il reste atténué par la directivité d'élément et par l'étalement temporel des impulsions courtes, ce qui est la pratique courante des sondes linéaires de pas ≈ λ. Recommandation : limiter le dépointage à ±12° pour la composition spatiale (comme simulé), et pour le dépointage aiguille à ±20° émettre en bas de bande (≤ f0) ; un pas de λ/(1+sin 20°) = 0,153 mm supprimerait le lobe à f0 mais réduirait le champ de vue à 19,6 mm (non retenu).

![Diagramme deux-voies de la sous-ouverture linéaire (64 éléments) dépointée à 20° : lobe de réseau vers −43° à f0, plus proche et plus fort en haut de bande.](fig/lobes_reseau_lineaire.png)
*Figure - Diagramme deux-voies de la sous-ouverture linéaire (64 éléments) dépointée à 20° : lobe de réseau vers −43° à f0, plus proche et plus fort en haut de bande.*

### Convexe 3,5 MHz R40

- Longueur d'onde dans le tissu : λ = c_t / f0 = 1 540 / 3,50·10⁶ = **0,4400 mm**
- Pas relatif : p / λ = 0,300 / 0,4400 = **0,682**
- Secteur angulaire (champ de vue) : N·p / R = 128 × 0,300 / 40 = **55,0°**
- Demi-angle de la sous-ouverture active (centre de l'élément de bord) : ((N_act − 1)/2)·p / R = 31,5 × 0,300 / 40 = **13,54°**
- Angle local max. élément de bord → foyer (dépointage équivalent) : angle(normale, élément→foyer à F_tx) = F_tx = 70 mm = **21,0°**

Lobes de réseau : sin θ_g = sin θ_s − λ/p ; niveau deux-voies = 40·log10(D(θ_g)/D(θ_s)) avec la directivité d'élément D(θ) = |sinc(w·sin θ/λ)|·cos θ, w = p − kerf = 0,270 mm (onde entretenue, sans l'effet d'étalement large bande).

| Fréquence | f (MHz) | Dépointage θ_s (°) | Lobe de réseau θ_g (°) | Niveau deux-voies (dB) |
|---|---|---|---|---|
| f_bas(-6 dB) | 2,03 | 0,0 | hors espace réel | - |
| f_bas(-6 dB) | 2,03 | 21,0 | hors espace réel | - |
| f0 | 3,50 | 0,0 | hors espace réel | - |
| f0 | 3,50 | 21,0 | hors espace réel | - |
| f_haut(-6 dB) | 5,03 | 0,0 | hors espace réel | - |
| f_haut(-6 dB) | 5,03 | 21,0 | -41,4 | -12,0 |

- Dépointage max. sans lobe de réseau dans l'espace réel à f0 : θ_s = arcsin(λ/p − 1) = **27,8°**
- Idem à la fréquence haute −6 dB : θ_s = arcsin(λ_h/p − 1) = **1,2°**

Rapport largeur/épaisseur (mode latéral) : un élément de réseau doit avoir w/t < 0,6 pour vibrer en mode barreau pur ; la première résonance latérale est estimée par f_lat ≈ v_lat/(2w) avec v_lat = 1/√(ρ·s11E) = 2 843 m/s.

- Élément non sous-découpé : w/t = 0,270 / 0,460 = **0,587**
- Résonance latérale élément entier : v_lat / (2w) = 2 843 / (2 × 0,270 mm) = **5,26 MHz**

**Convexe** : w/t = 0,587 (conforme mais en limite de la règle w/t < 0,6) ; f_lat ≈ 5,26 MHz contre f_haut(−20 dB) = 5,59 MHz. Recommandation (non bloquante, pas de changement d'épaisseur) : sous-découper en 2 (w_s = 0,120 mm, w_s/t = 0,26, f_lat ≈ 11,8 MHz).

**Bilan convexe** : p/λ = 0,68 < 1 et pas de dépointage électronique : aucun lobe de réseau à f0 même pour l'angle local de bord (21,0°) ; un lobe apparaît seulement en haut de bande pour les éléments de bord (voir tableau), atténué par leur directivité.

## 3. (b) Empilement acoustique

### 3.1 Constantes du PZT-5H en mode barreau (éléments de réseau)

Un élément étroit (w/t < 0,6) et long en élévation est libre en largeur et bloqué en élévation : constantes « primées » (mode k33').

- Vitesse de plaque : v_D = √(c33D/ρ) = √(1,57·10¹¹/7 500) = **4 575 m/s (params c_long = 3 995 m/s : cohérent)**
- Souplesse barreau : s33' = s33E − s13E²/s11E = **1,637·10⁻¹¹ m²/N**
- Constante piézo barreau : d33' = d33 − d31·s13E/s11E = **4,527·10⁻¹⁰ C/N**
- Permittivité barreau : ε33'T = ε33T − d31²/s11E = **2 886·ε0**
- Couplage barreau : k33' = d33'/√(s33'·ε33'T) = **0,700**
- Vitesse barreau : v' = 1/√(ρ·s33'(1−k33'²)) = **3 995 m/s**
- Impédance barreau : Z' = ρ·v' = 7 500 × 3 995 = **29,96 MRayl (params : 30,0 MRayl = valeur de plaque)**
- Permittivité bloquée : ε33'S = ε33'T(1−k33'²) = **1 473·ε0**
- Constante de fréquence (antirésonance) : N'_a = v'/2 = **1 998 Hz·m**
- Constante de fréquence (résonance) : N'_r = N'_a·(f_r/f_a), k33'² = (π/2)(f_r/f_a)·tan((π/2)(1−f_r/f_a)) = f_r/f_a = 0,749 = **1 496 Hz·m**

### 3.2 Épaisseur de PZT

- Linéaire 7,5 MHz - épaisseur par la constante de params : t = N_bar / f0 = 1 600 / 7,50·10⁶ = **0,213 mm (params : 0,210 mm)**
- Linéaire 7,5 MHz - épaisseur qui centre la réponse pulse-echo de Mason sur f0 : f_c(t) = f0 (balayage ±15 %) = **0,219 mm, soit N_eff = 1 646 Hz·m**
  Écart params / optimum Mason : -4,3 % ; centre pulse-echo obtenu avec l'épaisseur params : 7,62 MHz.
- Convexe 3,5 MHz R40 - épaisseur par la constante de params : t = N_bar / f0 = 1 600 / 3,50·10⁶ = **0,457 mm (params : 0,460 mm)**
- Convexe 3,5 MHz R40 - épaisseur qui centre la réponse pulse-echo de Mason sur f0 : f_c(t) = f0 (balayage ±15 %) = **0,470 mm, soit N_eff = 1 644 Hz·m**
  Écart params / optimum Mason : -2,1 % ; centre pulse-echo obtenu avec l'épaisseur params : 3,53 MHz.

**Conclusion** : avec des ports électriques basse impédance (R_s = 50 Ω, R_L = 200 Ω) la réponse pulse-echo se centre près de la résonance série (N'_r ≈ 1 496 Hz·m) abaissée par la masse des lames : la constante effective 1600 Hz·m de params est donc **physiquement justifiée**. Avec les épaisseurs 0,21 / 0,46 mm le centre pulse-echo tombe à 1,7 % / 0,9 % de f0, bien moins que la sensibilité du centre à la seule charge de réception (tableaux de sensibilité ci-dessous) : **pas de modification d'épaisseur**. Seule la documentation de la clé doit préciser qu'il s'agit d'une constante effective.

### 3.3 Lames d'adaptation (Desilets)

- Couche 1 idéale (Z_p = Z' barreau) : Z1 = Zp^(4/7)·Zt^(3/7) = 29,96^(4/7) × 1,54^(3/7) = **8,40 MRayl**
- Couche 2 idéale (Z_p = Z' barreau) : Z2 = Zp^(1/7)·Zt^(6/7) = 29,96^(1/7) × 1,54^(6/7) = **2,35 MRayl**
- Idem avec Z_p de params (plaque) : Z1 ; Z2 = Zp = 30,0 MRayl = **8,40 ; 2,35 MRayl**
- Couche unique idéale (référence) : Z = Zp^(1/3)·Zt^(2/3) = **4,14 MRayl**

Matériaux choisis : ML1 = 8,48 MRayl (écart 1 % : très bon), ML2 = 3,05 MRayl (écart 29 % : un peu haut, effet quantifié ci-dessous). Épaisseurs λ/4 conformes (section 1). La lentille RTV (Z = 1,30 MRayl, coefficient de réflexion avec le tissu 0,085, soit -21,5 dB) est prise en compte comme couche dissipative d'épaisseur centrale.

- Linéaire 7,5 MHz - atténuation aller-retour du backing à f_bas(−20 dB) : 2·t_b·α_b·f = 2 × 5,0 mm × 2,0 dB/(mm·MHz) × 3,25 MHz = **65 dB (> 40 dB : backing semi-infini, OK)**
- Convexe 3,5 MHz R40 - atténuation aller-retour du backing à f_bas(−20 dB) : 2·t_b·α_b·f = 2 × 7,5 mm × 2,0 dB/(mm·MHz) × 1,48 MHz = **44 dB (> 40 dB : backing semi-infini, OK)**

### 3.4 Modèle 1-D de Mason (matrice d'impédance 3 ports) et matrices de transfert des couches

Le transducteur est modélisé par la matrice de Mason : [F1;F2;V] = [[Z0/(j tan kd), Z0/(j sin kd), h/(jω)];[Z0/(j sin kd), Z0/(j tan kd), h/(jω)];[h/(jω), h/(jω), 1/(jωC0)]]·[u1;u2;I], avec Z0 = ρ v' A, k = ω/v' (pertes mécaniques par v'√(1+j/Qm)), C0 = ε33'S A/t (pertes diélectriques tan δ), h = k33'√(c'/ε'S). La face arrière voit le backing (semi-infini), la face avant l'impédance ramenée par les matrices ABCD [[cos kd, jZ sin kd];[j sin kd/Z, cos kd]] de ML1, ML2 et de la lentille (k complexe avec l'atténuation), puis le tissu. Émission : f.é.m. derrière R_s ; réception : onde plane incidente (source de Thévenin 2pA) et tension sur R_L. Réponse pulse-echo H = T(f)·R(f) (réflecteur plan parfait).

Aire d'élément : linéaire A = 2 × 0,075 × 4,0 mm² = 0,600 mm² ; convexe A = 0,270 × 13,0 mm² = 3,510 mm².

#### Linéaire 7,5 MHz

| Configuration | f_c (MHz) | Bande −6 dB (MHz) | BF −6 dB (%) | Bande −20 dB (MHz) | Perte d'insertion deux-voies (dB) | Enveloppe −6 dB (µs) |
|---|---|---|---|---|---|---|
| 2 couches choisies (8,5 / 3,05 MRayl) | 7,62 | 4,38 - 10,87 | 85 | 3,25 - 12,01 | -12,5 | 0,200 |
| 2 couches Desilets idéales | 7,60 | 4,50 - 10,70 | 82 | 3,32 - 11,91 | -12,6 | 0,203 |
| 1 couche λ/4 idéale | 7,39 | 5,29 - 9,49 | 57 | 3,89 - 11,19 | -12,5 | 0,254 |
| sans couche d'adaptation | 7,24 | 5,91 - 8,58 | 37 | 3,32 - 11,29 | -20,7 | 0,262 |

Gain des deux lames sur la sensibilité deux-voies : 8,1 dB ; élargissement de bande : 85 % contre 37 % sans adaptation. Capacité bloquée C0 = 37,3 pF (|Z| = 570 Ω à f0).

Sensibilité du centre et de la bande à la charge de réception :

| R_L (Ω) | f_c (MHz) | BF −6 dB (%) |
|---|---|---|
| 50 | 7,61 | 84 |
| 200 | 7,62 | 85 |
| 1 000 | 7,72 | 87 |

#### Convexe 3,5 MHz R40

| Configuration | f_c (MHz) | Bande −6 dB (MHz) | BF −6 dB (%) | Bande −20 dB (MHz) | Perte d'insertion deux-voies (dB) | Enveloppe −6 dB (µs) |
|---|---|---|---|---|---|---|
| 2 couches choisies (8,5 / 3,05 MRayl) | 3,53 | 2,03 - 5,03 | 85 | 1,48 - 5,59 | -11,2 | 0,426 |
| 2 couches Desilets idéales | 3,52 | 2,11 - 4,94 | 80 | 1,54 - 5,53 | -11,1 | 0,436 |
| 1 couche λ/4 idéale | 3,48 | 2,51 - 4,46 | 56 | 1,80 - 5,19 | -11,1 | 0,541 |
| sans couche d'adaptation | 3,33 | 2,62 - 4,03 | 42 | 1,48 - 5,26 | -19,8 | 0,539 |

Gain des deux lames sur la sensibilité deux-voies : 8,6 dB ; élargissement de bande : 85 % contre 42 % sans adaptation. Capacité bloquée C0 = 99,5 pF (|Z| = 457 Ω à f0).

Sensibilité du centre et de la bande à la charge de réception :

| R_L (Ω) | f_c (MHz) | BF −6 dB (%) |
|---|---|---|
| 50 | 3,52 | 83 |
| 200 | 3,53 | 85 |
| 1 000 | 3,59 | 86 |

Résultat : la bande fractionnaire pulse-echo calculée (85 % / 85 %) dépasse la valeur 0,70 de params (marge) ; c'est cette valeur calculée qui est utilisée pour la résolution axiale et la simulation B-mode. Les lames Desilets idéales n'apportent qu'un gain marginal par rapport aux matériaux choisis : **ML2 en époxy 301 est conservée**.

![Réponse pulse-echo du modèle de Mason (gauche) et écho d'un réflecteur plan pour une excitation 1 cycle (droite), avec et sans lames d'adaptation.](fig/empilement_reponse.png)
*Figure - Réponse pulse-echo du modèle de Mason (gauche) et écho d'un réflecteur plan pour une excitation 1 cycle (droite), avec et sans lames d'adaptation.*

## 4. (c) Lentille d'élévation

Lentille convexe en RTV (c_l < c_t). Une onde plane traversant l'épaisseur d(y) = t_c − (R − √(R²−y²)) prend le retard d(y)(1/c_l − 1/c_t) ; l'égaliser au retard de focalisation y²/(2F c_t) donne, au premier ordre, **R = F·(c_t/c_l − 1)** (équivalent à la formule de l'optique f = R/(n−1) avec n = c_t/c_l). La formule R = F(1 − c_l/c_t) utilisée pour params.json inverse le rapport des vitesses ; elle n'est valable que pour une lentille rapide (c_l > c_t) écrite avec c_t/c_l. Vérification indépendante par tracé de rayons (loi de Snell) ci-dessous.

### Linéaire 7,5 MHz

- Rayon corrigé : R = F·(c_t/c_l − 1) = 20 × (1 540/1 000 − 1) = **10,80 mm**
- Focale réelle avec le rayon de params : F = R·c_l/(c_t − c_l) = 10,8 × 1 000/540 = **20,0 mm (visée : 20 mm)**
- Tracé de rayons, R corrigé (paraxial ; rayon marginal y = D/2) : Snell sin θ_t = (c_t/c_l) sin θ_i = **20,00 mm ; 19,17 mm**
- Tracé de rayons, R params (paraxial) : **20,00 mm**
- Flèche sur la largeur de lentille : s = R − √(R² − (W/2)²) = W = 6,0 mm = **0,425 mm (params : 0,425 mm)**
- Épaisseur centrale : t_c = t_min + s = 0,30 + 0,425 = **0,725 mm (params : 0,725 mm)**
- Épaisseur au bord de l'ouverture active (y = D/2) : t_c − (R − √(R² − (D/2)²)) = **0,538 mm**
- Atténuation aller-retour de la lentille à f0 (centre) : 2·t_c·α_l·f0 = 2 × 0,725 × 0,25 × 7,5 = **2,72 dB (avec R params : 2,72 dB)**
  L'amincissement vers les bords donne une apodisation naturelle de 0,70 dB (aller-retour) entre centre et bord d'ouverture. Sensibilité : si l'atténuation réelle du RTV chargé est 0,5 ou 1 dB/(mm·MHz), la perte aller-retour devient 5,4 ou 10,9 dB.

### Convexe 3,5 MHz R40

- Rayon corrigé : R = F·(c_t/c_l − 1) = 60 × (1 540/1 000 − 1) = **32,40 mm**
- Focale réelle avec le rayon de params : F = R·c_l/(c_t − c_l) = 32,4 × 1 000/540 = **60,0 mm (visée : 60 mm)**
- Tracé de rayons, R corrigé (paraxial ; rayon marginal y = D/2) : Snell sin θ_t = (c_t/c_l) sin θ_i = **60,00 mm ; 57,08 mm**
- Tracé de rayons, R params (paraxial) : **60,00 mm**
- Flèche sur la largeur de lentille : s = R − √(R² − (W/2)²) = W = 15,0 mm = **0,880 mm (params : 0,880 mm)**
- Épaisseur centrale : t_c = t_min + s = 0,40 + 0,880 = **1,280 mm (params : 1,280 mm)**
- Épaisseur au bord de l'ouverture active (y = D/2) : t_c − (R − √(R² − (D/2)²)) = **0,621 mm**
- Atténuation aller-retour de la lentille à f0 (centre) : 2·t_c·α_l·f0 = 2 × 1,280 × 0,25 × 3,5 = **2,24 dB (avec R params : 2,24 dB)**
  L'amincissement vers les bords donne une apodisation naturelle de 1,15 dB (aller-retour) entre centre et bord d'ouverture. Sensibilité : si l'atténuation réelle du RTV chargé est 0,5 ou 1 dB/(mm·MHz), la perte aller-retour devient 4,5 ou 9,0 dB.

![Épaisseur de coupe (étendue totale au-dessus de −6 dB, deux-voies, onde entretenue à f0) en fonction de la profondeur : rayon de params.json (focalisation trop courte) et rayon corrigé. Les sauts correspondent à l'apparition de lobes secondaires au-dessus de −6 dB.](fig/lentille_elevation.png)
*Figure - Épaisseur de coupe (étendue totale au-dessus de −6 dB, deux-voies, onde entretenue à f0) en fonction de la profondeur : rayon de params.json (focalisation trop courte) et rayon corrigé. Les sauts correspondent à l'apparition de lobes secondaires au-dessus de −6 dB.*

## 5. (d) Résolutions

### Linéaire 7,5 MHz

- Résolution axiale (Mason, écho 1 cycle) : Δz = c_t·τ(−6 dB)/2 = 1 540 × 0,200 µs / 2 = **0,154 mm**
- Contrôle impulsion gaussienne de même bande : Δz = (c_t/2)·4 ln2/(π Δf−6dB) = Δf = 6,49 MHz = **0,105 mm**
- Ouverture active en azimut : D = N_act·p = 64 éléments = **12,80 mm**
- F# d'émission : F_tx / D = 20 / 12,80 = **1,56**
- Résolution latérale au foyer (formule) : λ·F# = 0,2053 × 1,56 = **0,321 mm**
- Résolution latérale au foyer (calcul numérique CW, deux-voies, uniforme ; réception Hann) : −6 dB de |p_tx·p_rx| = **0,301 mm ; 0,356 mm**
- Profondeur de champ latérale au foyer d'émission : 7,08·λ·F#² = **3,5 mm**
- Longueur de champ proche, azimut (ouverture active) : N = D²/(4λ) = 12,80² / (4 × 0,2053) = **199 mm**
- Longueur de champ proche, élévation : N_el = H²/(4λ) = 4,0² / (4 × 0,2053) = **19,5 mm**
- Gain focal en élévation : N_el / F_el = **0,97 (focalisation faible : F ≈ N)**
- Épaisseur de coupe au foyer d'élévation (formule) : 0,886·λ·F_el/H = **0,91 mm**
- Épaisseur de coupe calculée (R corrigé) : à F_el ; minimum (profondeur) : −6 dB deux-voies = **0,90 mm ; 0,60 mm à 11,6 mm**
- Profondeur de champ en élévation (largeur ≤ √2 × minimum) : **10,4 à 18,8 mm**
- Idem avec R de params : minimum (profondeur) ; à F_el : **0,60 mm à 11,6 mm ; 0,90 mm**

Remarque (linéaire) : avec H = 4,0 mm le gain focal N_el/F_el ≈ 1 ; même avec le rayon corrigé, le col du faisceau d'élévation se forme vers 12 mm et non à 20 mm (la coupe reste ≤ 0,90 mm de 10 à 20 mm, ce qui convient aux examens superficiels). Le décalage focal (col en deçà de la focale géométrique) est intrinsèque à une ouverture de gain focal ≈ 1 : aucun rayon de lentille ne place le col à 20 mm avec H = 4 mm. Option non bloquante pour affiner la coupe à F_el (même R, lentille élargie à H + 2 mm) :

| Hauteur H (mm) | N_el/F_el | Col à (mm) | Coupe au col (mm) | Coupe à F_el (mm) |
|---|---|---|---|---|
| 4,0 | 0,97 | 11,6 | 0,60 | 0,90 |
| 5,0 | 1,52 | 14,1 | 0,56 | 0,72 |
| 6,0 | 2,19 | 15,4 | 0,51 | 0,60 |
| 7,0 | 2,98 | 16,6 | 0,45 | 0,52 |


### Convexe 3,5 MHz R40

- Résolution axiale (Mason, écho 1 cycle) : Δz = c_t·τ(−6 dB)/2 = 1 540 × 0,426 µs / 2 = **0,328 mm**
- Contrôle impulsion gaussienne de même bande : Δz = (c_t/2)·4 ln2/(π Δf−6dB) = Δf = 3,00 MHz = **0,227 mm**
- Ouverture active en azimut : D = corde 2R sin(N_act·p/2R) = 64 éléments = **19,02 mm**
- F# d'émission : F_tx / D = 70 / 19,02 = **3,68**
- Résolution latérale au foyer (formule) : λ·F# = 0,4400 × 3,68 = **1,620 mm**
- Résolution latérale au foyer (calcul numérique CW, deux-voies, uniforme ; réception Hann) : −6 dB de |p_tx·p_rx| = **1,487 mm ; 1,758 mm**
- Profondeur de champ latérale au foyer d'émission : 7,08·λ·F#² = **42,2 mm**
- Longueur de champ proche, azimut (ouverture active) : N = D²/(4λ) = 19,02² / (4 × 0,4400) = **205 mm**
- Longueur de champ proche, élévation : N_el = H²/(4λ) = 13,0² / (4 × 0,4400) = **96,0 mm**
- Gain focal en élévation : N_el / F_el = **1,60**
- Épaisseur de coupe au foyer d'élévation (formule) : 0,886·λ·F_el/H = **1,80 mm**
- Épaisseur de coupe calculée (R corrigé) : à F_el ; minimum (profondeur) : −6 dB deux-voies = **1,78 mm ; 1,41 mm à 42,9 mm**
- Profondeur de champ en élévation (largeur ≤ √2 × minimum) : **37,7 à 66,2 mm**
- Idem avec R de params : minimum (profondeur) ; à F_el : **1,41 mm à 42,9 mm ; 1,78 mm**

Prédictions pour la configuration **simulée** (section 12 et `sim/bmode_sim.py`) : composition cohérente d'ondes planes (linéaire) ou divergentes (convexe), réception dynamique Hann F# = 1,5, impulsion gaussienne de la bande de Mason limitée à sa bande −20 dB, atténuation 0,5 dB/(cm·MHz) avec glissement de fréquence. La coupe latérale large bande est calculée par sommation cohérente des diagrammes CW (phase incluse) pondérés par le spectre atténué.

| Tête | Fil (x ; z) mm | f_c reçue (MHz) | Axiale prédite (mm) | Latérale prédite (mm) |
|---|---|---|---|---|
| Linéaire 7,5 MHz | (0 ; 10) | 6,99 | 0,128 | 0,468 |
| Linéaire 7,5 MHz | (0 ; 20) | 6,47 | 0,135 | 0,510 |
| Linéaire 7,5 MHz | (0 ; 30) | 6,00 | 0,146 | 0,554 |
| Linéaire 7,5 MHz | (0 ; 40) | 5,58 | 0,161 | 0,596 |
| Linéaire 7,5 MHz | (-9 ; 20) | 6,47 | 0,135 | 0,599 |
| Linéaire 7,5 MHz | (8 ; 46) | 5,36 | 0,173 | 0,843 |
| Convexe 3,5 MHz R40 | (0 ; 30) | 3,15 | 0,277 | 1,278 |
| Convexe 3,5 MHz R40 | (0 ; 70) | 2,73 | 0,318 | 2,368 |
| Convexe 3,5 MHz R40 | (0 ; 110) | 2,40 | 0,389 | 3,720 |
| Convexe 3,5 MHz R40 | (0 ; 150) | 2,16 | 0,488 | 5,284 |
| Convexe 3,5 MHz R40 | (-25 ; 70) | 2,73 | 0,318 | 2,621 |
| Convexe 3,5 MHz R40 | (25 ; 70) | 2,73 | 0,318 | 2,621 |

## 6. (e) Pénétration

Dynamique système (estimation) : bruit d'entrée AFE5832LP 4 nV/√Hz (TI, mode basse consommation), bande de bruit = bande −6 dB de Mason, dynamique d'entrée linéaire supposée 0,5 Vcc ; gain de formation de voies 10·log10(64) (signal cohérent, bruit incohérent).

| Tête | Bande de bruit (MHz) | Bruit rms (µV) | DR par voie (dB) | Gain FV (dB) | DR système (dB) |
|---|---|---|---|---|---|
| Linéaire 7,5 MHz | 6,49 | 10,19 | 84,8 | 18,1 | 102,8 |
| Convexe 3,5 MHz R40 | 3,00 | 6,93 | 88,1 | 18,1 | 106,2 |

Le calcul donne 103-106 dB ; on retient **100 dB** (arrondi prudent). Bilan : atténuation aller-retour admissible A = DR − L_parenchyme − RSB_min − L_lentille = 100 − 35 − 6 − L_lentille = 59 dB − L_lentille. Profondeur utile d = A/(2·α·f). Pour des cibles diffusantes réparties (parenchyme) la divergence est compensée par la croissance du volume de résolution et n'entre pas dans le bilan (focalisation et TGC).

| Tête | Fréquence | f (MHz) | Lentille A/R (dB) | Profondeur utile (mm) |
|---|---|---|---|---|
| Linéaire 7,5 MHz | f_bas(-6 dB) | 4,38 | 1,59 | 131 |
| Linéaire 7,5 MHz | f0 | 7,50 | 2,72 | 75 |
| Linéaire 7,5 MHz | f_haut(-6 dB) | 10,87 | 3,94 | 51 |
| Linéaire 7,5 MHz | large bande (Mason, glissement inclus) | f_c à la profondeur max. : 3,64 | 2,72 | 103 |
| Convexe 3,5 MHz R40 | f_bas(-6 dB) | 2,03 | 1,30 | 284 |
| Convexe 3,5 MHz R40 | f0 | 3,50 | 2,24 | 162 |
| Convexe 3,5 MHz R40 | f_haut(-6 dB) | 5,03 | 3,22 | 111 |
| Convexe 3,5 MHz R40 | large bande (Mason, glissement inclus) | f_c à la profondeur max. : 1,65 | 2,24 | 226 |

**Profondeur utile** : linéaire ≈ 75 mm à f0 (params depth_max = 60 mm : OK) ; convexe ≈ 162 mm à f0, 226 mm en large bande (params depth_max = 200 mm : atteignable seulement en bas de bande ; voir section 1). Sensibilité : chaque 5 dB de bilan en plus ou en moins déplace la limite de 7 mm (linéaire) et 14 mm (convexe).

![Atténuation aller-retour (tissu + lentille) en fonction de la profondeur, aux bords et au centre de la bande −6 dB et en large bande, comparée au budget.](fig/penetration.png)
*Figure - Atténuation aller-retour (tissu + lentille) en fonction de la profondeur, aux bords et au centre de la bande −6 dB et en large bande, comparée au budget.*

## 7. (f) Cadence d'image et débits

| Tête | Profondeur (mm) | T_ligne = 2d/c + t_garde (µs) | PRF max (kHz) | Lignes/image | Cadence (img/s) | Composition 3 angles (img/s) | Mode simulé avec 64 voies (img/s) |
|---|---|---|---|---|---|---|---|
| Linéaire 7,5 MHz | 60 | 82,9 | 12,06 | 128 | 94,2 | - | 232 |
| Convexe 3,5 MHz R40 | 200 | 264,7 | 3,78 | 128 | 29,5 | 9,8 | 63 |

t_garde = 5 µs. Le mode simulé (composition de 13 ondes planes / 15 ondes divergentes en ouverture complète) demande avec 64 voies 4 tirs par angle (2 moitiés en émission × 2 moitiés en réception, équivalent par linéarité à l'ouverture complète).

- Débit brut des CAN : N_voies·f_s·n_bits = 64 × 40 MS/s × 12 bits = **30,72 Gbit/s = 3,84 Go/s**
- USB 3.0 : débit ligne ; après codage 8b/10b ; utile pratique (FX3, bulk) : **5,0 ; 4,0 ; 2,56 Gbit/s**
- Rapport débit brut / débit USB utile : **12,0 ×**
- Linéaire 7,5 MHz - IQ formés (f_IQ = 9 MS/s complexe ≥ bande −20 dB, 2×16 bits) : lignes × échantillons × 32 bits × cadence = 128 × 701 × 32 × 94,2 = **33,8 Mo/s (10,6 % de l'USB utile)**
- Convexe 3,5 MHz R40 - IQ formés (f_IQ = 5 MS/s complexe ≥ bande −20 dB, 2×16 bits) : lignes × échantillons × 32 bits × cadence = 128 × 1 299 × 32 × 29,5 = **19,6 Mo/s (6,1 % de l'USB utile)**

**Conclusion** : les données brutes (3,84 Go/s) dépassent d'un facteur 12 le débit USB 3.0 utile ; après formation de voies le flux IQ ne représente que quelques Mo/s. **La formation de voies (DAS) doit donc être faite dans le FPGA de la sonde.** Faisabilité XC7A100T : 1 ligne en temps réel = 2,56 GMAC/s ; capacité 240 DSP × 250 MHz = 60 GMAC/s, soit ≈ 12 lignes parallèles (2 DSP/échantillon : interpolation + apodisation). Les FIFO de retard (64 voies × 512 échantillons × 12 bits = 393 kbit, retard différentiel max. 247 échantillons) tiennent dans 4 860 kbit de BRAM. La composition d'ondes planes temps réel à 128 lignes par tir exigerait 328 GMAC/s : hors de portée de l'A100T, elle reste un mode à cadence réduite (ou à 8-16 lignes parallèles).

## 8. (g) Puissance acoustique émise (ordre de grandeur)

Méthode : (1) pression de surface par volt T(f) du modèle de Mason (lentille incluse) × spectre de l'excitation (créneau bipolaire), × facteur de remplissage (largeur active/pas) ; (2) gain sur l'axe G(z) = G_az(z)·G_el(z) par intégrales de Fresnel 1-D (azimut : sous-ouverture de 64 éléments focalisée à F_tx ; élévation : lentille corrigée) ; (3) derating 0,3 dB/(cm·MHz) ; (4) MI = p_r,0.3,max/√f_awf ; (5) I_SPTA.3 = PII.3 × n_eff × cadence, n_eff = largeur équivalente du profil d'intensité au foyer / pas entre lignes. **Hypothèses honnêtes** : propagation linéaire (la non-linéarité réduit p_r au foyer), source idéale 50 Ω, 2 cycles, mode B seul à la PRF maximale. Le modèle de Mason idéal donne une **borne haute** ; la valeur **probable** retranche 6 dB de pertes non modélisées (joints de colle, diaphonie, apodisation d'émission éventuelle, propagation non linéaire, temps de montée du pulseur ; plage plausible 3 à 9 dB). Ordre de grandeur seulement : à remplacer par une mesure hydrophone IEC 62127-1.

Linéaire 7,5 MHz : sensibilité d'émission en surface 42,0 kPa/V (crête raréfactionnelle, 2 cycles) ; f_awf = 7,04 MHz ; gain focal calculé max. 12,0 (formule D·H/(λF) = 12,5) ; maximum de p_r,0.3 à z = 19,7 mm (derating -4,2 dB) ; n_eff = 1,66 lignes ; cadence 94,2 img/s.

Convexe 3,5 MHz R40 : sensibilité d'émission en surface 24,9 kPa/V (crête raréfactionnelle, 2 cycles) ; f_awf = 3,23 MHz ; gain focal calculé max. 8,3 (formule D·H/(λF) = 8,0) ; maximum de p_r,0.3 à z = 58,9 mm (derating -5,7 dB) ; n_eff = 1,98 lignes ; cadence 29,5 img/s.

| Tête | Tension (V) | p_r surface (MPa) | p_r,0.3 max (MPa) | MI borne haute | I_SPTA.3 borne haute (mW/cm²) | MI probable | I_SPTA.3 probable (mW/cm²) | FDA Track 3 (probable) |
|---|---|---|---|---|---|---|---|---|
| Linéaire 7,5 MHz | ±30 | 1,26 | 9,37 | 3,53 | 106 | 1,77 | 27 | OK / OK |
| Linéaire 7,5 MHz | ±60 | 2,52 | 18,74 | 7,06 | 424 | 3,54 | 106 | MI DÉPASSE / OK |
| Convexe 3,5 MHz R40 | ±30 | 0,75 | 3,19 | 1,77 | 9 | 0,89 | 2 | OK / OK |
| Convexe 3,5 MHz R40 | ±60 | 1,50 | 6,37 | 3,54 | 34 | 1,78 | 9 | OK / OK |

Tension maximale pour MI ≤ 1,9 : linéaire ±16 V (borne haute) à ±32 V (probable), convexe ±32 V à ±64 V ; pour I_SPTA.3 ≤ 720 mW/cm² : linéaire ±78 V, convexe ±276 V (borne haute) : **c'est le MI, pas l'I_SPTA, qui limite en mode B**. **Recommandation** : tension d'émission par défaut ±12 V en linéaire (foyer 20 mm) et ±25 V en convexe (borne haute avec 2 dB de marge), relevable jusqu'à ±25 V / ±50 V si la mesure hydrophone confirme la valeur probable ; table de plafonnement par preset et profondeur de foyer, affichage MI/TI temps réel (IEC 60601-2-37) ; ±60 V n'est admissible qu'avec un foyer profond ou en mode à faible PRF.

![Pression raréfactionnelle deratée sur l'axe à ±30 V et ±60 V et seuil MI = 1,9.](fig/sortie_acoustique.png)
*Figure - Pression raréfactionnelle deratée sur l'axe à ±30 V et ±60 V et seuil MI = 1,9.*

## 9. (h) Bilan de puissance et autonomie

Sources : AFE5832LP 24,4 mW/voie à 12 bits 40 MS/s en mode basse consommation (TI, fiche SBAS959 / page produit) ; TX7332 16,4 mW/voie en émission-réception, 0,1 mW/voie en power-down global, interrupteur T/R 24 Ω (TI, SBOS975 ; conditions d'essai du 16,4 mW non précisées dans l'extrait consulté) ; FX3 : max. ≈ 200 mA cœur + 60 mA PHY (forum Infineon) ; i.MX 8M Plus : module Toradex Verdin 1,47 W au repos sans écran, 2,56 W au repos avec écran, 3,77 W sous charge GPU (mesures Toradex). Les autres postes sont des **estimations**.

| Poste sonde en balayage | W |
|---|---|
| AFE5832LP ×2 (TI : 24,4 mW/voie, 12 bits 40 MS/s, mode basse consommation) | 1,56 |
| TX7332 ×2 (TI : 16,4 mW/voie en émission-réception) | 1,05 |
| Charge capacitive des pulseurs à ±30 V (calcul C·V²·f / rendement HT) | 0,14 |
| Artix-7 XC7A100T (estimation, à confirmer par XPE) | 0,90 |
| FX3 CYUSB3014 (estimation ; max. cœur ≈ 200 mA + PHY ≈ 60 mA, Infineon) | 0,35 |
| Divers LDO, IMU, horloges (estimation) | 0,25 |
| Pertes câble USB 1,5 m (VBUS 2×24 AWG + GND 24 AWG, 189 mΩ, 0,85 A) | 0,137 |
| **Total sonde (sources)** | **4,39** |
| Total sonde (params.json) | 4,29 |

Charge des pulseurs : E = (4n−1)·C·V² par élément et par tir (n = 1 cycle), C = C0 + C_par = 57,3 pF (linéaire) / 119,5 pF (convexe) ; P = 64·E·PRF/η_HT = 0,140 W (linéaire, ±30 V), 0,092 W (convexe) ; à ±60 V : 0,56 / 0,37 W. Courant VBUS 0,85 A pour 0,9 A autorisés par un port USB 3.0 standard (marge 6 %) : le boîtier, qui est l'hôte, doit annoncer 1,5 A (USB-C) sur ce port.

| Poste boîtier en balayage | W |
|---|---|
| SoC i.MX 8M Plus + LPDDR4 + eMMC (Toradex Verdin : 2,56 W au repos avec écran, 3,77 W en charge GPU ; retenu) | 3,00 |
| Écran 5,5 pouces + rétroéclairage (estimation) | 1,00 |
| Wi-Fi (estimation) | 0,30 |
| Audio / divers (estimation) | 0,20 |
| **Total boîtier (sources)** | **4,50** |
| Total boîtier (params.json) | 4,50 |

| Poste en gel (image figée) | W |
|---|---|
| AFE en power-down (estimation 2 mW/voie) | 0,128 |
| TX7332 power-down global (TI : 0,1 mW/voie) | 0,006 |
| FPGA au repos, horloges coupées (estimation) | 0,250 |
| FX3 lien actif faible trafic (estimation) | 0,150 |
| Divers (estimation) | 0,100 |
| **Total sonde en gel** | **0,63** |
| Boîtier en gel (SoC au repos 1,47 W + écran + Wi-Fi 0,1 W + divers) | 2,77 |

| Mode | Sonde (W) | Boîtier (W) | Total (W) | Tiré batterie = P/0,9 (W) | Autonomie = 23,1 Wh × 0,9 / P (h) |
|---|---|---|---|---|---|
| Balayage (params.json) | 4,29 | 4,50 | 8,79 | 9,77 | 2,37 |
| Balayage (valeurs sourcées) | 4,39 | 4,50 | 8,89 | 9,88 | 2,34 |
| Gel | 0,63 | 2,77 | 3,40 | 3,78 | 6,11 |

## 10. (i) Thermique

- Surface de la sonde : 2(ab + bc + ca) = [151,6, 52,0, 30,0] mm = **279,8 cm²**
- Coefficient de rayonnement (vérification) : h_rad = 4εσT_m³ (ε = 0,9, T_m = 35 °C) = **6,0 W/(m²·K)**
- Convection naturelle (vérification, ΔT = 15 K) : cylindre h ≈ 1,32(ΔT/D)^0,25 ; plaque verticale h ≈ 1,42(ΔT/L)^0,25 = **6,2 ; 4,5 W/(m²·K)**
  h_conv + h_rad ≈ 11 W/(m²·K) : la valeur globale h = 10 W/(m²·K) est cohérente (légèrement prudente).
- Surface libre sonde tenue : A·(1 − f_main) − A_face = 279,8 × 0,70 − 15,6 = **180,3 cm²**
- Surface sous la main (puits à 34 °C) : f_main·A = **83,9 cm²**
- Température moyenne puis maximale : P = h·A_air·(T_moy − T_amb) + h·A_main·(T_moy − 34) ; T_max = T_amb + k_pc·(T_moy − T_amb) = **voir tableau**

| Sonde | P (W) | T dans l'air (°C) | ≤ 50 °C (air calme) | T tenue en main (°C) | ≤ 43 °C (partie appliquée) | Pire cas main adiabatique (°C) |
|---|---|---|---|---|---|---|
| params.json | 4,29 | 44,2 | OK | 48,9 | DÉPASSE | 54,7 |
| valeurs sourcées | 4,25 | 44,0 | OK | 48,7 | DÉPASSE | 54,5 |

**Verdict** : dans l'air la sonde respecte 50 °C ; tenue en main elle dépasse 43 °C en régime permanent. Puissance continue admissible sonde tenue (T_max ≤ 43 °C) : **P_adm = 3,05 W** (2,60 W si la main est adiabatique ; 5,60 W dans l'air pour 50 °C). Constante de temps thermique (masse 0,20 kg estimée) τ = m·c_p/(h·(A_air + A_main)) = 13 min : à 4,25 W la surface atteint 43 °C après ≈ 18 min de balayage continu.

**Mesures d'atténuation dimensionnées** (P(D) = P_gel + D·(P_balayage − P_gel), D = fraction du temps en acquisition) :

1. Mise en veille de l'AFE et des TX7332 entre images (power-down rapide) avec cadence plafonnée : cycle de service admissible D ≤ 0,67 → cadence max. 63 img/s (linéaire, 60 mm) et 20 img/s (convexe, 200 mm ; 25 img/s à 160 mm). La valeur de 25-30 img/s suffit en imagerie B générale.
2. Gel automatique après 60 s sans mouvement (IMU BMI270) : sonde à 0,63 W.
3. Plafond de puissance : régulation de la cadence sur la NTC de lentille avec consigne 40 °C, coupure TX à 41 °C (déjà prévue) ; puissance continue admissible **3,0 W**.

- Surface du boîtier : 2(ab + bc + ca) = [78, 148, 18] mm = **312,2 cm² (dos couvert par la main : 115,4 cm²)**
- Chaleur dans le boîtier : P_boîtier + pertes de conversion (P_batt − P_charges) = 4,50 + 0,99 = **5,49 W (params : 5,48 W)**

| Boîtier | T posé (°C) | T tenu en main (°C) | ≤ 48 °C (surface tenue) |
|---|---|---|---|
| valeurs sourcées | 47,0 | 51,1 | DÉPASSE |
| params.json | 46,9 | 51,1 | DÉPASSE |

Puissance admissible boîtier tenu : 4,71 W pour 48 °C, 3,46 W pour un confort de 43 °C. Mesures : diffuseur graphite + cadre aluminium vers la face avant (k_pc → 1,0), baisse de la luminosité en balayage, et charge rapide interdite pendant le balayage (la charge ajoute 1,5 W de pertes).

![Température de surface en régime permanent en fonction de la puissance dissipée, sonde (gauche) et boîtier (droite).](fig/thermique.png)
*Figure - Température de surface en régime permanent en fonction de la puissance dissipée, sonde (gauche) et boîtier (droite).*

## 11. (j) Temps de charge (USB-C PD 15 W)

- Puissance entrant dans la batterie : P_PD·η_chargeur = 15 × 0,90 = **13,5 W**
- Courant de charge CC : P / V_nom = 13,5 / 3,85 = **3,51 A = 0,58 C (BQ25895 ≤ 5 A : non limitant)**
- Phase CC jusqu'à 80 % : 0,8·Q / I_cc = 0,8 × 6,0 Ah / 3,51 A = **1,37 h**
- Phase CV (décroissance exponentielle jusqu'à C/20) : τ·ln(I_cc/I_term), τ = 0,2·Q/(I_cc − I_term) = τ = 0,37 h = **0,92 h**
- **Temps de charge total** : t_CC + t_CV = **2,29 h ≈ 2 h 17 min**
  Pendant un balayage (9,9 W tirés), il ne reste que 3,6 W pour la charge (voir aussi la limite thermique du boîtier).

## 12. Validation par simulation B-mode

Résultats de `sim/bmode_sim.py` (simulation pulse-echo écrite en numpy : éléments ponctuels avec directivité et focalisation d'élévation, champ d'émission bande étroite par superposition des éléments, réception exacte élément par élément, atténuation dépendant de la fréquence par banc de filtres, bruit d'entrée, TGC, CAN 12 bits 40 MS/s, Hilbert, DAS Hann F# 1,5, compression log 60 dB).

| Tête | Fil (mm) | Axiale mesurée (mm) | Axiale prédite (mm) | Latérale mesurée (mm) | Latérale prédite (mm) |
|---|---|---|---|---|---|
| Linéaire 7,5 MHz | (0 ; 10) | 0,130 | 0,128 | 0,464 | 0,468 |
| Linéaire 7,5 MHz | (0 ; 20) | 0,137 | 0,135 | 0,506 | 0,510 |
| Linéaire 7,5 MHz | (0 ; 30) | 0,147 | 0,146 | 0,547 | 0,554 |
| Linéaire 7,5 MHz | (0 ; 40) | 0,163 | 0,161 | 0,586 | 0,596 |
| Linéaire 7,5 MHz | (-9 ; 20) | 0,136 | 0,135 | 0,606 | 0,599 |
| Linéaire 7,5 MHz | (8 ; 46) | 0,174 | 0,173 | 0,849 | 0,843 |
| Convexe 3,5 MHz R40 | (0 ; 30) | 0,279 | 0,277 | 1,247 | 1,278 |
| Convexe 3,5 MHz R40 | (0 ; 70) | 0,318 | 0,318 | 2,325 | 2,368 |
| Convexe 3,5 MHz R40 | (0 ; 110) | 0,388 | 0,389 | 3,626 | 3,720 |
| Convexe 3,5 MHz R40 | (0 ; 150) | 0,486 | 0,488 | 5,108 | 5,284 |
| Convexe 3,5 MHz R40 | (-25 ; 70) | 0,322 | 0,318 | 2,610 | 2,621 |
| Convexe 3,5 MHz R40 | (25 ; 70) | 0,322 | 0,318 | 2,610 | 2,621 |

| Tête | Région | Contraste (dB) | CNR | gCNR |
|---|---|---|---|---|
| Linéaire 7,5 MHz | vaisseau anéchogène (r = 3 mm) | -30,5 | 1,65 | 0,96 |
| Linéaire 7,5 MHz | kyste anéchogène (r = 2 mm) | -26,2 | 1,62 | 0,94 |
| Linéaire 7,5 MHz | inclusion hyperéchogène +10 dB (r = 2,5 mm) | 9,5 | 1,08 | 0,63 |
| Linéaire 7,5 MHz | speckle de fond : μ/σ de l'enveloppe (Rayleigh 1,91) | 1,76 |  |  |
| Convexe 3,5 MHz R40 | vésicule anéchogène (ellipse 28 × 17 mm) | -36,4 | 1,80 | 1,00 |
| Convexe 3,5 MHz R40 | kyste anéchogène (r = 5 mm) | -12,1 | 1,47 | 0,77 |
| Convexe 3,5 MHz R40 | veine anéchogène (r = 3,5 mm) | -23,1 | 1,89 | 0,97 |
| Convexe 3,5 MHz R40 | lésion hyperéchogène +9 dB (r = 7 mm) | 8,7 | 1,21 | 0,66 |
| Convexe 3,5 MHz R40 | speckle de fond : μ/σ de l'enveloppe (Rayleigh 1,91) | 1,93 |  |  |

Temps de calcul : linéaire 217 s, convexe 437 s.

Écart maximal mesure/prédiction sur les 12 fils : 3,3 % (médiane 1,1 %). Les prédictions de la section 5 (glissement de fréquence, ouverture F# 1,5, composition, pondération d'émission) sont donc validées par la simulation indépendante ; la dégradation de la résolution latérale avec la profondeur vient surtout du glissement de la fréquence centrale (f_c reçue, section 5) et, pour le convexe, de l'ouverture de réception limitée par la directivité des éléments de l'arc.

![B-mode Linéaire 7,5 MHz](../sim/bmode_linear.png)

![PSF Linéaire 7,5 MHz](../sim/psf_linear.png)

![B-mode Convexe 3,5 MHz R40](../sim/bmode_convex.png)

![PSF Convexe 3,5 MHz R40](../sim/psf_convex.png)

## 13. Tableau de synthèse

| Grandeur | Linéaire | Convexe | Unité |
|---|---|---|---|
| λ dans le tissu à f0 | 0,205 | 0,440 | mm |
| Pas / λ | 0,97 | 0,68 | - |
| w/t (élément ou sous-élément) | 0,36 | 0,59 | - |
| Épaisseur PZT (params ; optimum Mason) | 0,210 ; 0,219 | 0,460 ; 0,470 | mm |
| Desilets Z1 / Z2 (Z' barreau) | 8,40 / 2,35 | idem | MRayl |
| Lames λ/4 ML1 = ML2 | 0,0883 | 0,1893 | mm |
| f_c pulse-echo / BF −6 dB | 7,62 / 85 % | 3,53 / 85 % | MHz / % |
| Rayon de lentille corrigé (params) | 10,8 (10,8) | 32,4 (32,4) | mm |
| Épaisseur centrale de lentille | 0,725 | 1,280 | mm |
| Perte lentille aller-retour à f0 | 2,72 | 2,24 | dB |
| Résolution axiale | 0,154 | 0,328 | mm |
| Résolution latérale au foyer λF# (calcul CW) | 0,32 (0,30) | 1,62 (1,49) | mm |
| Épaisseur de coupe au foyer d'élévation | 0,90 | 1,78 | mm |
| Profondeur de champ latérale (7,08λF#²) | 3,5 | 42,2 | mm |
| Champ proche azimut / élévation | 199 / 19,5 | 205 / 96,0 | mm |
| Pénétration utile à f0 (large bande) | 75 (103) | 162 (226) | mm |
| PRF max à depth_max | 12,06 | 3,78 | kHz |
| Cadence 128 lignes (composition 3 angles) | 94 | 30 (10) | img/s |
| Débit brut CAN / IQ formés | 3,84 Go/s / 33,8 Mo/s | idem / 19,6 Mo/s | - |
| MI à ±30 V / ±60 V (borne haute ; probable) | 3,53 / 7,06 ; 1,77 / 3,54 | 1,77 / 3,54 ; 0,89 / 1,78 | - |
| I_SPTA.3 à ±30 V / ±60 V (borne haute) | 106 / 424 | 9 / 34 | mW/cm² |
| Tension max. pour MI ≤ 1,9 (borne haute ; probable) | 16 ; 32 | 32 ; 64 | ±V |
| Simulation : PSF axiale / latérale au fil de référence (20 / 70 mm) | 0,137 / 0,506 (préd. 0,135 / 0,510) | 0,318 / 2,325 (préd. 0,318 / 2,368) | mm |
| Simulation : contraste du kyste principal / speckle μ/σ | -30,5 dB / 1,76 | -36,4 dB / 1,93 | - |

| Grandeur système | Valeur | Unité |
|---|---|---|
| Puissance sonde en balayage (params ; sources) | 4,29 ; 4,39 | W |
| Puissance boîtier en balayage (params ; sources) | 4,50 ; 4,50 | W |
| Autonomie balayage (params ; sources) / gel | 2,37 ; 2,34 / 6,11 | h |
| T surface sonde dans l'air / tenue (sources) | 44,0 / 48,7 | °C |
| Puissance continue admissible sonde tenue (43 °C) | 3,05 | W |
| Cadence plafonnée (linéaire / convexe 200 mm) | 63 / 20 | img/s |
| T surface boîtier posé / tenu (sources) | 47,0 / 51,1 | °C |
| Temps de charge 15 W PD | 2,29 | h |

## 14. Corrections à appliquer à la CAO

Seules les cotes géométriques (épaisseurs, rayons) qui doivent changer sont listées :

| Tête | Cote | Valeur params / CAO | Nouvelle valeur |
|---|---|---|---|

Inchangées (vérifiées) : épaisseurs PZT 0,21 / 0,46 mm, lames 0,088 / 0,189 mm, backing 5,0 / 7,5 mm, t_min de lentille, largeurs de lentille. Mise à jour documentaire de params.json (sans effet CAO) : Z' barreau du PZT, bandes −6 dB / −20 dB calculées, puissances TX7332 et SoC. Recommandation non bloquante : sous-découpe en 2 du convexe (w/t = 0,59 en limite).

## Sources

- TI, AFE5832LP, page produit et fiche SBAS959 (24,4 mW/voie à 12 bits 40 MS/s, 4 nV/√Hz) : https://www.ti.com/product/AFE5832LP
- TI, TX7332, page produit et fiche SBOS975 (16,4 mW/voie émission-réception, 0,1 mW/voie power-down, T/R 24 Ω) : https://www.ti.com/product/TX7332
- Infineon, FX3 : consommation cœur/PHY (forum communautaire et KBA90951) : https://community.infineon.com/t5/USB-superspeed-peripherals/USB-3-0-FX3/m-p/132090
- Toradex, Verdin iMX8M Plus power consumption : https://developer.toradex.com/hardware/hardware-resources/power-consumption/verdin-imx8m-plus-power-consumption
- IEC 60601-2-37 (éd. 2.1) : 43 °C en usage simulé, 50 °C dans l'air calme ; IEC 60601-1 tableaux 23/24 (valeur 48 °C à vérifier sur le texte en vigueur).
- Desilets, Fraser, Kino, IEEE Trans. Sonics Ultrason. 25 (1978) 115 ; Kino, *Acoustic Waves* (1987) ; Szabo, *Diagnostic Ultrasound Imaging* (2014).
