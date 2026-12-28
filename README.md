# ASTER — Crise de la reproductibilité | CASE 2 — Groupe 17 (2026–2027)

**Établissement :** USTHB — Faculté des sciences biologiques  
**Formation :** Master 1 — Sciences pharmacologiques (**année universitaire 2026–2027**)  
**Module :** Open Science & Free Software (évaluation finale pratique)  
**Sujet attribué :** **CASE 2** (dépôt identifié **2027** pour éviter toute collision avec un dépôt homonyme)  
**Audit final & procédure post-publication (5ᵉ membre — exception) :** `Benotmane Mahdi`  
**Dépôt GitHub (édition 2027) :** https://github.com/benotmahdi/ASTER-CASE2-Groupe17-2027

---

## 1. Objectif scientifique et avertissement

Dans le cadre du programme pédagogique **ASTER**, *Northbridge Institute for Experimental Pharmacology* et *Westhaven Centre for Scientific Reproducibility* ont analysé les mêmes images simulées de cancer colorectal (CCR, marqueur **EpCAM**) et publié des conclusions divergentes ([`NORTHBRIDGE_REPORT.md`](NORTHBRIDGE_REPORT.md), [`WESTHAVEN_MEMO.md`](WESTHAVEN_MEMO.md)). L’objectif de cette expertise indépendante est de :

1. reproduire et documenter des mesures indépendantes avec **Fiji/ImageJ** (IHC, IF, comptage vivant/mort) ;
2. évaluer la qualité des données partagées et la conformité **FAIR** du dossier initial `CASE 2` ;
3. tester l’impact des choix méthodologiques divergents et déterminer quelles affirmations sont soutenues par les données.

> **Portée pédagogique :** Les 14 images sont des simulations ; les champs IHC et IF traités sont des dérivés numériques de champs positifs et ne constituent pas des réplicats biologiques indépendants. Toutes les conclusions sont strictement **descriptives** et n’établissent aucun effet pharmacologique causal.

---

## 2. Équipe et contributions (pseudonymes)

Conformément aux directives de confidentialité, **aucun numéro d’inscription** ni nom des autres membres ne figure dans ce dépôt public (ils sont transmis exclusivement via le formulaire de soumission). À sa demande explicite en tant que membre en exception chargé de l’audit final et de la publication, `Benotmane Mahdi` figure ci-dessous.

| Pseudonyme | Contribution |
|---|---|
| `FijiMaster` | Analyse d’images sous Fiji/ImageJ (IHC, IF, comptages vivant/mort) et exports initiaux |
| `ImageSupport` | Appui à l’analyse d’images Fiji/ImageJ et collecte des preuves visuelles |
| `DataScientist` | Analyse Python, interprétation, rédaction initiale et structuration |
| `BioAnalyst` | Analyse Python, contrôle des résultats et rédaction scientifique |
| `DataProcessor` | Nettoyage et traitement tabulaire des données |
| `Benotmane Mahdi` *(5ᵉ membre — exception)* | Audit final indépendant (vérification numérique, test méthodologique, assainissement de la confidentialité, conformité aux directives), préparation Git/GitHub et procédure post-publication *(validation SHA / formulaire)* |

*(Note : le dossier initial prévoyant des groupes de quatre étudiants, l’intégration d’un cinquième membre responsable de l’audit final et de la publication fait l’objet d’une exception à préciser lors de la soumission officielle.)*

---

## 3. Méthodes d’analyse et preuves Fiji/ImageJ

Logiciel identifié sur les captures originales (ex. [`02_IHC_NEG_02.jpg`](results/evidence/02_IHC_NEG_02.jpg), [`12_IF_TRT_01.jpg`](results/evidence/12_IF_TRT_01.jpg)) : **Fiji / ImageJ 2.16.0/1.54p — Java 1.8.0_452 [64-bit]**. Les 17 photos d’écran ont été **recadrées/masquées** sur les seules fenêtres Fiji afin de supprimer tout fichier personnel visible sur le bureau Windows ; le PDF compilé se trouve dans [`results/evidence/preuves_fiji_sanitisees_17p.pdf`](results/evidence/preuves_fiji_sanitisees_17p.pdf).

### 3.1 Immunohistochimie (IHC — `dab_area_pct`)

- **Images :** 9 champs entiers (`1 448 × 1 024 px`, soit `1 482 752 px`) : 3 contrôles négatifs (`IHC_NEG_01` à `03`, sans anticorps primaire), 3 positifs non traités (`IHC_POS_01` à `03`) et 3 traités (`IHC_TRT_01` à `03`).
- **Méthode retenue :** déconvolution couleur **H-DAB**, canal **DAB (`Colour_2`)**, seuil manuel **`0–150`** (`Default`, *Limit to threshold*), mesure `%Area` sur l’image entière. Les 9 valeurs figurent dans [`fiji_results.csv`](fiji_results.csv) et sont prouvées par les captures [`01_IHC_NEG_01.jpg`](results/evidence/01_IHC_NEG_01.jpg) à [`09_IHC_TRT_03.jpg`](results/evidence/09_IHC_TRT_03.jpg).
- **Rôle des contrôles et signification de `%Area` :** les contrôles négatifs sans anticorps primaire vérifient l’absence de marquage non spécifique/bruit de fond (`0,0013 %` moyen, validant la spécificité du seuil). Les champs positifs servent de référence d’expression EpCAM avant traitement. `%Area` mesure la fraction de surface totale présentant une intensité compatible avec le chromogène DAB ; il ne reflète ni la densité cellulaire exacte ni l’intensité optique graduée.
- **Conditions de comparabilité :** mêmes vecteurs H-DAB, même composante (`Colour_2`), même seuil, exposition/balance des blancs comparables et analyse sur champ entier identique.

### 3.2 Immunofluorescence (IF — `mean_red`)

- **Images :** 3 champs entiers (`1 448 × 1 024 px`), EpCAM en **rouge**, noyaux en **bleu**.
- **Méthode retenue :** intensité moyenne du **canal rouge** sans binarisation (`0–255`), vérifiée sur [`10_IF_NEG_01.jpg`](results/evidence/10_IF_NEG_01.jpg), [`11_IF_POS_01.jpg`](results/evidence/11_IF_POS_01.jpg) et [`12_IF_TRT_01.jpg`](results/evidence/12_IF_TRT_01.jpg) (affichage Fiji à 3 décimales : `1,578`, `64,045`, `28,813` ; valeurs à 8 décimales dans [`fiji_results.csv`](fiji_results.csv) conformes à la moyenne exacte des pixels RVB rouges, voir [`if_channel_audit.csv`](results/if_channel_audit.csv)).

### 3.3 Comptage vivant/mort (`live_count`, `dead_count`)

- **Images :** `VIAB_BEFORE.tif` et `VIAB_AFTER.tif` (`710 × 1 086 px`, **aucune calibration physique µm/pixel** : surfaces en **pixels²** uniquement).
- **Paramètres Fiji (`Analyze Particles`) :** séparation des canaux (vert = vivantes, rouge = mortes), seuil **`80–255`**, taille **`200–Infinity px²`**, circularité **`0,00–1,00`**, *Exclude on edges* activé, sans *Watershed* ([`13_VIAB_BEFORE_analyze_particles_settings.jpg`](results/evidence/13_VIAB_BEFORE_analyze_particles_settings.jpg) à [`17_VIAB_AFTER_red_count.jpg`](results/evidence/17_VIAB_AFTER_red_count.jpg)).
- **Exports préservés :** [`viab_before_green.csv`](results/viab_before_green.csv) (`52`), [`viab_before_red.csv`](results/viab_before_red.csv) (`5`), [`viab_after_green.csv`](results/viab_after_green.csv) (`28`) et [`viab_after_red.csv`](results/viab_after_red.csv) (`27`).
- **Indicateur de viabilité apparente :** `live_count / (live_count + dead_count) × 100`.
- **Fiabilité :** le filtre `200 px²` élimine les micro-débris/bruit (1 à 195 px², majoritairement ≤ 46 px² pour le canal rouge). Cependant, l’absence de *Watershed* laisse fusionner des cellules jointives (`Area` jusqu’à `7 930 px²`, circularité minimale `0,33` avant traitement).

---

## 4. Évaluation FAIR du dossier initial `CASE 2`

| Principe | Constats sur le dossier source `CASE 2` | Conséquences | Améliorations appliquées / recommandées |
|---|---|---|---|
| **F** (Findable) | Aucun identifiant persistant (DOI), ni métadonnées structurées, ni dictionnaire de données ; intitulés de fichiers explicites mais sans contexte d’expérience. | Traçabilité limitée hors contexte du cours. | Structuration conforme aux directives, `README.md` complet, URL GitHub + SHA figé (DOI Zenodo recommandé hors examen). |
| **A** (Accessible) | Formats ouverts locaux (TIFF, CSV, MD, IPYNB) mais pas de dépôt public initial ; fichier sensible `INTERNAL_NOTE.txt` présent avec un `.gitignore` vide. | Risque de fuite d’informations internes lors du premier commit. | `.gitignore` complété avant commit (excluant `INTERNAL_NOTE.txt`) ; publication publique sans données personnelles. |
| **I** (Interoperable) | CSV et TIFF lisibles, mais aucune calibration spatiale (µm/px), aucune version logicielle/vecteurs H-DAB consignés et **erreur sémantique de métrique** (`mean_red` utilisé pour le canal bleu par Northbridge). | Comparaisons trompeuses entre équipes et interprétation physique impossible. | Vérification directe des canaux RVB, unités explicites (`px²`, `%`, `0–255`), versions Fiji et Python documentées. |
| **R** (Reusable) | Absence de licence explicite ; données brutes entachées de doublons, d’une valeur manquante et d’une valeur impossible (`140 %`) ; pas de macro ImageJ. | Risque de biais de réutilisation et d’impossibilité de reproduction exacte. | Journal de nettoyage, exports Fiji conservés, notebook ré-exécutable (`requirements.txt` figé) ; licence à préciser avec l’enseignante. |

---

## 5. Contrôle qualité des données (`measurements_raw.csv`)

La source [`measurements_raw.csv`](measurements_raw.csv) (**34 lignes**) reste strictement intacte. L’audit ([`quality_audit.csv`](results/quality_audit.csv), [`data_cleaning_log.csv`](results/data_cleaning_log.csv)) exclut **4 lignes** sans imputation, laissant **30 lignes valides** dans [`measurements_clean.csv`](results/measurements_clean.csv) :

| Ligne CSV | Équipe | Image | Métrique | Valeur | Problème | Décision |
|---:|---|---|---|---:|---|---|
| 2 | Westhaven | `IHC_TRT_03.tif` | `dab_area_pct` | `140.0` | Pourcentage impossible (`> 100 %`) | Exclue (`n` TRT Westhaven : 3 → 2) |
| 8 | Northbridge | `IHC_NEG_02.tif` | `dab_area_pct` | *(vide)* | Valeur manquante | Exclue, non imputée (`n` NEG Northbridge : 3 → 2) |
| 17 | Westhaven | `IHC_NEG_02.tif` | `dab_area_pct` | `32.7134` | Doublon exact de la ligne 14 | Exclue (1ʳᵉ occurrence conservée) |
| 35 | Northbridge | `IHC_NEG_01.tif` | `dab_area_pct` | `0.0036` | Doublon exact de la ligne 15 | Exclue (1ʳᵉ occurrence conservée) |

**Conséquence notable :** le mémo de Westhaven rapporte une moyenne traitée de `15,82 %`, qui impliquait une valeur initiale d’environ `23,86 %` pour `IHC_TRT_03.tif` avant corruption à `140 %`. Après exclusion, la moyenne nettoyée de Westhaven chute à `11,80 %` (`n = 2`). En complément, l’audit sémantique révèle une **5ᵉ anomalie non structurelle** : les 3 valeurs IF de Northbridge (`25,9858`) sont étiquetées `mean_red` alors qu’elles correspondent exactement au **canal bleu (noyaux)**.

---

## 6. Comparaison des résultats, test méthodologique et verdict

### 6.1 Immunohistochimie (`%Area` moyen, [ihc_summary.csv](results/ihc_summary.csv))

| Équipe | Négatif (n) | Positif non traité (n) | Traité (n) | Variation POS → TRT |
|---|---:|---:|---:|---:|
| **Groupe 17 (`Independent`)** | **0,0013 % (3)** | **55,3673 % (3)** | **30,4387 % (3)** | **−45,02 %** |
| Northbridge | 0,0018 % (2) | 55,5091 % (3) | 30,6837 % (3) | −44,72 % |
| Westhaven *(nettoyé)* | 35,6076 % (3) | 15,4758 % (3) | 11,7986 % (2) | −23,76 % *(mémo : +2,25 %)* |

Figure : [`results/figures/ihc_comparison.png`](results/figures/ihc_comparison.png).

### 6.2 Immunofluorescence (intensité moyenne `0–255`, [if_summary.csv](results/if_summary.csv))

| Équipe | Négatif (`n=1`) | Positif (`n=1`) | Traité (`n=1`) | Variation POS → TRT (brute / corrigée NEG) |
|---|---:|---:|---:|---:|
| **Groupe 17 (`Independent`)** | **1,5784** | **64,0450** | **28,8132** | **−55,01 % / −56,40 %** |
| Northbridge *(canal bleu !)* | 25,9858 | 25,9858 | 25,9858 | 0,00 % |
| Westhaven *(canal rouge)* | 1,5784 | 64,0450 | 28,8132 | −55,01 % / −56,40 % |

La concordance exacte entre le Groupe 17 et Westhaven est attendue : les deux équipes ont mesuré la moyenne déterministe des pixels du canal rouge (vérification directe dans [`if_channel_audit.csv`](results/if_channel_audit.csv) : `R = 1,578399 / 64,044999 / 28,813156` contre `B = 25,985850` constant).

### 6.3 Viabilité apparente ([viability_summary.csv](results/viability_summary.csv))

| Équipe (aire min.) | Avant (`V / M`) | Après (`V / M`) | Chute (pp) |
|---|---:|---:|---:|
| **Groupe 17 (`200 px²`)** | **91,23 %** (`52 / 5`) | **50,91 %** (`28 / 27`) | **−40,32 pp** |
| Northbridge (`200 px²`) | 91,23 % (`52 / 5`) | 50,91 % (`28 / 27`) | −40,32 pp |
| Westhaven (`0 px²`) | 92,48 % (`123 / 10`) | 64,29 % (`81 / 45`) | −28,20 pp |

Figure : [`results/figures/viability_comparison.png`](results/figures/viability_comparison.png).

### 6.4 Test méthodologique sur champ représentatif

La section 6 de [`analysis_starter.ipynb`](analysis_starter.ipynb) ([`ablation_ihc_hdab.csv`](results/ablation_ihc_hdab.csv), [`ablation_tests.csv`](results/ablation_tests.csv), [`ablation_ihc_viability.png`](results/figures/ablation_ihc_viability.png)) démontre deux effets majeurs :

- **IHC (`IHC_POS_01.tif`, déconvolution H-DAB Landini, seuil `0–150`) :** le canal **DAB (`Colour_2`)** donne `55,65 %` (concordant avec Fiji G17 `55,55 %` et Northbridge `55,69 %`, écart résiduel ≤ `0,15 pp` lié au seuillage/arrondi), tandis que le canal **hématoxyline (`Colour_1`)** donne `13,54 %` (concordant avec Westhaven `13,58 %`). Un glissement de seuil de `0–120` à `0–180` fait varier le DAB de `50,24 %` à `61,82 %` (`48,42 %` à `0–110`), soulignant l’importance d’un seuil fixe et documenté.
- **Viabilité (`VIAB_BEFORE.tif`, `VIAB_AFTER.tif`, seuil `80–255`) :** passer de `200 px²` à `0 px²` ajoute `71` objets verts / `5` rouges avant et `53` verts / `18` rouges après, composés exclusivement de micro-particules de `1` à `195 px²` (bruit/débris). Le seuil de `200 px²` est donc nettement plus pertinent biologiquement.

### 6.5 Verdict scientifique et limites

- **Affirmation soutenue (IHC) :** la diminution d’environ **45 %** du marquage EpCAM rapportée par **Northbridge** est confirmée ; la réanalyse IHC de **Westhaven** est **invalide** (mesure du canal hématoxyline au lieu du DAB).
- **Affirmation soutenue (IF) :** la baisse de **55,0 %** du signal rouge EpCAM rapportée par **Westhaven** est confirmée ; le résultat plat de **Northbridge** (`25,99`) est **invalide** (canal nucléaire bleu mesuré à tort et étiqueté `mean_red`).
- **Viabilité apparente :** les deux équipes observent une chute nette, mais le filtre `200 px²` (**Northbridge / Groupe 17** : `91,23 % → 50,91 %`, `−40,32 pp`) est plus défendable que `0 px²` (**Westhaven** : `92,48 % → 64,29 %`).
- **Limites :** simulation pédagogique sans réplicats biologiques, faibles effectifs (`n = 3` en IHC, `n = 1` en IF et viabilité), absence de *Watershed* (amas cellulaires possibles), absence de calibration physique et absence de macro Fiji enregistrant les vecteurs H-DAB exacts.

---

## 7. Reproduction et structure du dépôt

```text
.
├── .gitignore                        # Exclut INTERNAL_NOTE.txt et fichiers sensibles
├── README.md                         # Présent rapport scientifique unique
├── requirements.txt                  # Versions exactes de l'environnement Python
├── NORTHBRIDGE_REPORT.md             # Rapport source intact
├── WESTHAVEN_MEMO.md                 # Mémo source intact
├── measurements_raw.csv              # Export brut intact (34 lignes)
├── fiji_results.csv                  # 16 mesures indépendantes complétées
├── analysis_starter.ipynb            # Notebook complété, exécuté, sorties visibles
├── images/                           # 14 images TIFF originales intactes
└── results/
    ├── measurements_clean.csv        # 30 lignes nettoyées
    ├── comparison_all.csv            # 46 lignes (labos + Independent)
    ├── ihc_summary.csv               # Synthèse IHC (moyenne, n)
    ├── if_summary.csv                # Synthèse IF
    ├── if_channel_audit.csv          # Vérification RVB directe des TIFF IF
    ├── viability_summary.csv         # Synthèse viabilité apparente (%)
    ├── fiji_viability_counts.csv     # Contrôle croisé avec les exports Fiji
    ├── data_cleaning_log.csv         # Journal des exclusions
    ├── quality_audit.csv             # Audit ligne par ligne
    ├── ablation_ihc_hdab.csv         # Test H-DAB (DAB vs hématoxyline, 9 champs)
    ├── ablation_tests.csv            # Test filtre 0 vs 200 px²
    ├── viab_*.csv                    # 4 exports Analyze Particles originaux Fiji
    ├── evidence/                     # 17 captures Fiji assainies + PDF 17 pages
    └── figures/                      # ihc_comparison.png, viability_comparison.png, ablation_ihc_viability.png
```

```bash
python -m venv .venv
# Windows : .venv\Scripts\activate   |   Linux/macOS : source .venv/bin/activate
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace analysis_starter.ipynb
```

---

## 8. Déclaration d’assistance technique et IA

Des outils d’assistance par IA ont été utilisés uniquement pour la vérification du code Python, la structuration conforme aux directives, le recadrage de confidentialité des captures d’écran et la relecture/mise en forme du rapport en français. Aucune mesure expérimentale n’a été inventée ; l’ensemble des chiffres a été vérifié à partir des images TIFF originales, des exports Fiji et des sorties du notebook exécuté. Le groupe demeure entièrement responsable de ses analyses et conclusions.
