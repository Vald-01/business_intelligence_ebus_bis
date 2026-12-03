# Q04 — La marge finale est 197 266,73 €, soit 24,91 % du CA net

**Source** — `[base]` et `[CSV]`, avec rapprochement intégré : conformément à la consigne, il n'y a **pas de fichier `q04-comparaison-csv-base.md` séparé** ; la section `### Comparaison base / CSV` contient CMP01–CMP04 dans ce fichier unique. Commandes réellement utilisées : base `duckdb -readonly donnees/pixelshope_ia.duckdb -c "<SQL>"` ; CSV `duckdb -c "<SQL>"` ; rapprochements CMP `duckdb -readonly donnees/pixelshope_ia.duckdb -c "<SQL>"` (une seule requête lit tables base + fichiers CSV). Aucune écriture, aucune erreur SQL, aucun chiffre recalculé ici.

Traçabilité d'exécution : `BM01`–`BM12`, `CV01`, `CV03`, `CV04`, `CV05` exécutés en première passe ; `CV02`, `CV06`–`CV12`, `CMP01`–`CMP04` exécutés en seconde passe. Les résidus `DOUBLE` diffèrent légèrement entre les deux passes mais sont nuls au centime : les résultats d'annexe reprennent les valeurs **brutes de la passe où le bloc a réellement été exécuté**, pas les résumés de la première passe.

Conventions : écart marge = **marge recalculée − marge enregistrée** ; écart base/CSV = **CSV − base**. Montants en €, taux en % à 2 décimales dans les tableaux de lecture ; décimales brutes conservées dans les résultats d'annexe.

**La question** — Quelle marge reste-t-il après remboursements et frais de traitement sur les ventes retenues, et ce résultat est-il fiable et identique en base et en CSV ?

**La requête** — Bloc principal BM06 (total, base). Les **33 blocs d'annexe** sont reproduits en annexe (soit **34 blocs au total dans le fichier avec BM06 dans `La requête`**) ; l'annexe contient en réalité **33 blocs SQL intégraux**, car BM03, BM04, BM10 et CV03 fournissent chacun deux requêtes (suffixées `a`/`b`) et CV10 est scindé en `CV10a`/`CV10b`. Aucun « même SQL que » ni renvoi en annexe.

```sql
-- BM06 [base] : total
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes
),
d AS (SELECT DISTINCT * FROM raw),
f AS (
  SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt
  FROM d
),
ret AS (
  SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout
  FROM retours GROUP BY vente_id
),
v AS (
  SELECT * FROM f
  WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'
),
a AS (
  SELECT
    count(*) AS n,
    sum(v.mv) AS ca_avant,
    sum(v.cout_total) AS cout_total,
    sum(v.mv) - sum(v.cout_total) AS marge_avant,
    sum(COALESCE(ret.remb,0)) AS remboursements,
    sum(v.mv) - sum(COALESCE(ret.remb,0)) AS ca_net,
    (sum(v.mv) - sum(v.cout_total)) - sum(COALESCE(ret.remb,0)) AS marge_apres_remb,
    sum(COALESCE(ret.cout,0)) AS cout_traitement,
    ((sum(v.mv) - sum(v.cout_total)) - sum(COALESCE(ret.remb,0))) - sum(COALESCE(ret.cout,0)) AS marge_apres_tous,
    sum(v.marge) AS marge_enregistree
  FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id
)
SELECT n, ca_avant, cout_total, marge_avant,
  marge_avant / ca_avant AS taux_avant,
  remboursements, ca_net, marge_apres_remb,
  marge_apres_remb / ca_net AS taux_apres_remb,
  cout_traitement, marge_apres_tous,
  marge_apres_tous / ca_net AS taux_apres_tous,
  marge_enregistree,
  marge_avant - marge_enregistree AS ecart_marge_recalculee_moins_enregistree,
  abs(marge_avant - marge_enregistree) AS ecart_absolu
FROM a;
```

**Le résultat**

### BM06 — total (base)

| Indicateur | Valeur |
|---|---:|
| Ventes retenues | 7 998 |
| CA avant retours | 874 240,16 € |
| Coût des ventes retenues | 589 067,69 € |
| Marge avant retours (niveau 1) | 285 172,47 € — 32,62 % du CA avant |
| Remboursements liés | 82 380,18 € |
| CA net | 791 859,98 € |
| Marge après remboursements (niveau 2) | 202 792,29 € — 25,61 % du CA net |
| Frais de traitement liés | 5 525,56 € |
| Marge après tous effets des retours (niveau 3) | **197 266,73 € — 24,91 % du CA net** |
| Marge enregistrée | 285 172,44 € |
| Écart marge = recalculée − enregistrée | **+0,03 €** (écart absolu 0,03 €) |

Décimales brutes BM06 : `ca_avant=874240.1600`, `cout_total=589067.6900`, `marge_avant=285172.4700`, `taux_avant=0.32619465799877784`, `remboursements=82380.1800`, `ca_net=791859.9800`, `marge_apres_remb=202792.2900`, `taux_apres_remb=0.25609614720016133`, `cout_traitement=5525.5600`, `marge_apres_tous=197266.7300`, `taux_apres_tous=0.2491181963760775`, `marge_enregistree=285172.4400`, `ecart=0.0300`.

### BM07/CV07 — par année

| Année | Ventes | CA avant | Marge avant | Taux avant | Remb. | Marge ap. remb. | Taux ap. remb. | Frais trait. | Marge finale | Taux final | Écart marge |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 2024 | 3 672 | 395 588,50 € | 130 812,69 € | 33,07 % | 36 366,15 € | 94 446,54 € | 26,29 % | 2 455,94 € | 91 990,60 € | 25,61 % | 2,33e−10 € |
| 2025 | 4 326 | 478 651,66 € | 154 359,78 € | 32,25 % | 46 014,03 € | 108 345,75 € | 25,04 % | 3 069,62 € | 105 276,13 € | 24,33 % | +0,03 € |

Décimales brutes BM07 : 2024 `taux_avant=0.33067869768711733`, `taux_apres_remb=0.2629194425124167`, `taux_apres_tous=0.2560826184673649`, `ecart=2.33e-10` ; 2025 `taux_avant=0.3224887593620799`, `taux_apres_remb=0.2504307126497528`, `taux_apres_tous=0.2433355831761562`, `ecart=0.0300`. Décimales brutes CV07 (seconde passe) : 2024 `ecart=-4.511093720793724e-10`, 2025 `ecart=0.029999999678693712`.

### BM08/CV08 — par mois (base, montants en €, taux en %)

| Mois | n | CA avant | Coût | Marge avant | Taux av. | Remb. | Marge ap. remb. | Taux ap. remb. | Frais trait. | Marge finale | Taux final | Marge enreg. | Écart marge |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 2024-01 | 215 | 23 380,39 | 15 691,23 | 7 689,16 | 32,89 % | 2 432,93 | 5 256,23 | 25,09 % | 190,88 | 5 065,35 | 24,18 % | 7 689,16 | 9,09e−13 |
| 2024-02 | 192 | 20 106,34 | 13 985,38 | 6 120,96 | 30,44 % | 1 230,90 | 4 890,06 | 25,91 % | 135,05 | 4 755,01 | 25,19 % | 6 120,96 | −9,09e−13 |
| 2024-03 | 297 | 32 138,37 | 23 025,80 | 9 112,57 | 28,35 % | 2 362,61 | 6 749,96 | 22,67 % | 169,04 | 6 580,92 | 22,10 % | 9 112,57 | 0 |
| 2024-04 | 273 | 26 533,33 | 17 146,78 | 9 386,55 | 35,38 % | 2 125,78 | 7 260,77 | 29,75 % | 116,21 | 7 144,56 | 29,27 % | 9 386,55 | 3,64e−12 |
| 2024-05 | 304 | 31 959,65 | 21 193,48 | 10 766,17 | 33,69 % | 2 024,61 | 8 741,56 | 29,20 % | 140,71 | 8 600,85 | 28,73 % | 10 766,17 | 5,46e−12 |
| 2024-06 | 270 | 29 101,84 | 19 540,57 | 9 561,27 | 32,85 % | 3 809,26 | 5 752,01 | 22,74 % | 156,25 | 5 595,76 | 22,12 % | 9 561,27 | −5,46e−12 |
| 2024-07 | 296 | 32 502,10 | 21 022,32 | 11 479,78 | 35,32 % | 1 639,02 | 9 840,76 | 31,89 % | 171,66 | 9 669,10 | 31,33 % | 11 479,78 | −1,82e−12 |
| 2024-08 | 204 | 21 452,88 | 13 850,35 | 7 602,53 | 35,44 % | 2 096,32 | 5 506,21 | 28,45 % | 142,93 | 5 363,28 | 27,71 % | 7 602,53 | 0 |
| 2024-09 | 277 | 29 422,88 | 19 733,98 | 9 688,90 | 32,93 % | 2 503,09 | 7 185,81 | 26,69 % | 202,01 | 6 983,80 | 25,94 % | 9 688,90 | 1,82e−12 |
| 2024-10 | 351 | 42 374,30 | 28 335,31 | 14 038,99 | 33,13 % | 2 986,31 | 11 052,68 | 28,06 % | 221,69 | 10 830,99 | 27,50 % | 14 038,99 | −5,46e−12 |
| 2024-11 | 462 | 48 052,33 | 32 741,14 | 15 311,19 | 31,86 % | 5 012,55 | 10 298,64 | 23,93 % | 380,21 | 9 918,43 | 23,04 % | 15 311,19 | 5,46e−12 |
| 2024-12 | 531 | 58 564,09 | 38 509,47 | 20 054,62 | 34,24 % | 8 142,77 | 11 911,85 | 23,62 % | 429,30 | 11 482,55 | 22,77 % | 20 054,62 | 1,82e−11 |
| 2025-01 | 248 | 23 205,87 | 15 210,42 | 7 995,45 | 34,45 % | 2 492,60 | 5 502,85 | 26,57 % | 183,12 | 5 319,73 | 25,68 % | 7 995,45 | −1,82e−12 |
| 2025-02 | 275 | 34 883,39 | 23 285,90 | 11 597,49 | 33,25 % | 2 498,37 | 9 099,12 | 28,10 % | 136,73 | 8 962,39 | 27,67 % | 11 597,49 | −1,82e−12 |
| 2025-03 | 292 | 34 090,41 | 23 000,46 | 11 089,95 | 32,53 % | 4 023,09 | 7 066,86 | 23,50 % | 238,90 | 6 827,96 | 22,71 % | 11 089,95 | −3,64e−12 |
| 2025-04 | 336 | 32 973,63 | 22 255,39 | 10 718,24 | 32,51 % | 2 645,59 | 8 072,65 | 26,62 % | 203,64 | 7 869,01 | 25,95 % | 10 718,24 | −3,64e−12 |
| 2025-05 | 341 | 36 339,54 | 23 777,49 | 12 562,05 | 34,57 % | 2 676,78 | 9 885,27 | 29,37 % | 225,46 | 9 659,81 | 28,70 % | 12 562,05 | 9,09e−12 |
| 2025-06 | 362 | 36 167,89 | 24 520,10 | 11 647,79 | 32,20 % | 3 126,46 | 8 521,33 | 25,79 % | 263,15 | 8 258,18 | 24,99 % | 11 647,79 | −1,27e−11 |
| 2025-07 | 317 | 31 558,94 | 21 163,52 | 10 395,42 | 32,94 % | 4 814,62 | 5 580,80 | 20,87 % | 230,97 | 5 349,83 | 20,00 % | 10 395,42 | 0 |
| 2025-08 | 192 | 25 741,23 | 18 336,62 | 7 404,61 | 28,77 % | 4 649,58 | 2 755,03 | 13,06 % | 192,07 | 2 562,96 | 12,15 % | 7 404,61 | −2,73e−12 |
| 2025-09 | 369 | 40 567,16 | 27 665,96 | 12 901,20 | 31,80 % | 3 071,74 | 9 829,46 | 26,22 % | 268,86 | 9 560,60 | 25,50 % | 12 901,20 | 7,28e−12 |
| 2025-10 | 398 | 51 970,10 | 36 977,29 | 14 992,81 | 28,85 % | 3 661,64 | 11 331,17 | 23,46 % | 277,90 | 11 053,27 | 22,88 % | 14 992,81 | −1,82e−12 |
| **2025-11** | 577 | 65 287,13 | 44 679,38 | 20 607,75 | 31,56 % | 6 541,02 | 14 066,73 | 23,94 % | 375,06 | 13 691,67 | 23,31 % | 20 607,72 | **+0,03 €** |
| 2025-12 | 619 | 65 866,37 | 43 419,35 | 22 447,02 | 34,08 % | 5 812,54 | 16 634,48 | 27,70 % | 473,76 | 16 160,72 | 26,91 % | 22 447,02 | 3,64e−12 |

CV08 (seconde passe) donne `24 rows, hash 6c7e67d53feace6a` ; tous les montants sont identiques au centime à BM08. Écarts bruts CV08 : `2024-01 0.0`, `2024-02 2.7284841053187847e-12`, `2024-03 0.0`, `2024-04 7.275957614183426e-12`, `2024-05 7.275957614183426e-12`, `2024-06 -1.8189894035458565e-12`, `2024-07 1.8189894035458565e-12`, `2024-08 1.8189894035458565e-12`, `2024-09 -5.4569682106375694e-12`, `2024-10 0.0`, `2024-11 -9.094947017729282e-12`, `2024-12 1.4551915228366852e-11`, `2025-01 -1.8189894035458565e-12`, `2025-02 -3.637978807091713e-12`, `2025-03 -3.637978807091713e-12`, `2025-04 -1.8189894035458565e-12`, `2025-05 3.637978807091713e-12`, `2025-06 -7.275957614183426e-12`, `2025-07 1.0913936421275139e-11`, `2025-08 0.0`, `2025-09 -7.275957614183426e-12`, `2025-10 -1.8189894035458565e-12`, `2025-11 0.029999999998835847`, `2025-12 7.275957614183426e-12`.

### BM10/CV10 — deux lignes incohérentes, sans correctif ni exclusion

Dans ce tableau d'annexe, l'écart est calculé par le SQL comme `marge enregistrée − marge recalculée` : `-0,01 €` par ligne. Ramené à la convention globale `recalculée − enregistrée`, il vaut `+0,01 €` par ligne, soit `+0,02 €` au total, cohérent avec BM11/CV11.

| `vente_id` | `commande_id` | `date_key` | statut | `mv` | `cout_total` | marge enreg. | marge recalculée | écart SQL = enregistrée − recalculée | écart absolu |
|---:|---:|---:|---|---:|---:|---:|---:|---:|---:|
| 2815 | 1454 | 20251106 | livree | 148,44 € | 154,32 € | −5,89 € | −5,88 € | −0,01 € | 0,01 € |
| 5313 | 2756 | 20251130 | livree | 87,26 € | 112,56 € | −25,31 € | −25,30 € | −0,01 € | 0,01 € |

Les deux sont dans le périmètre retenu. Décimales brutes CV10b : `−0.010000000000004228` et `−0.010000000000001563`.

### BM11/CV11 — décomposition de l'écart de 0,03 €

`285172.43999999994` enregistrée ; `285172.4699999999` recalculée ; écart total `0.029999999969732016` ; **0,02 €** sur les 2 lignes incohérentes (`0.02000000000000579`) + **0,01 €** d'arrondis individuels (`0.00999999999799962`) ≈ **0,03 €** — résidus `DOUBLE` de l'ordre de 3e−11 €. CV11 (seconde passe) : `0.030000000027939677` ≈ `0.02000000000000579` + `0.00999999999799962`.

### Comparaison base / CSV

Tous les écarts de cette section sont **CSV − base**. Les rapprochements CMP sont exécutés en une seule requête `-readonly` lisant tables base + fichiers CSV.

#### CMP01 — total (écart = CSV − base)

| Indicateur | Écart brut |
|---|---:|
| `ecart_n` | 0 |
| `ecart_ca_avant` | 5.820766091346741e−10 € |
| `ecart_cout_total` | 1.0477378964424133e−09 € |
| `ecart_marge_avant` | −4.656612873077393e−10 € |
| `ecart_taux_avant` | −7.216449660063518e−16 |
| `ecart_remboursements` | 0.0 € |
| `ecart_ca_net` | 5.820766091346741e−10 € |
| `ecart_marge_apres_remb` | −4.656612873077393e−10 € |
| `ecart_taux_apres_remb` | −7.771561172376096e−16 |
| `ecart_cout_traitement` | −1.8189894035458565e−12 € |
| `ecart_marge_apres_tous` | −4.656612873077393e−10 € |
| `ecart_taux_apres_tous` | −7.771561172376096e−16 |
| `ecart_marge_enregistree` | −1.7462298274040222e−10 € |
| `ecart_marge_recalculee` | −2.9103830456733704e−10 € |
| `ecart_ecart_absolu` | −2.9103830456733704e−10 € |

**Tout est nul au centime près.**

#### CMP02 — par année (écart = CSV − base)

| Année | ecart_n | ecart_ca_avant | ecart_marge_avant | ecart_remboursements | ecart_ca_net | ecart_cout_traitement | ecart_marge_apres_tous | ecart_marge_recalculee |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 2024 | 0 | −1.1641532182693481e−10 | −3.4924596548080444e−10 | 1.4551915228366852e−11 | −1.1641532182693481e−10 | 0.0 | −3.637978807091713e−10 | −3.055902197957039e−10 |
| 2025 | 0 | −5.820766091346741e−11 | −2.9103830456733704e−10 | −7.275957614183426e−12 | −5.820766091346741e−11 | 0.0 | −2.9103830456733704e−10 | −2.6193447411060333e−10 |

Écarts de taux bruts : 2024 `ecart_taux_avant=-7.771561172376096e-16`, `ecart_taux_apres_remb=-8.881784197001252e-16`, `ecart_taux_apres_tous=-8.881784197001252e-16` ; 2025 `-5.551115123125783e-16`, `-6.661338147750939e-16`, `-6.38378239159465e-16`.

#### CMP03 — par mois (écart = CSV − base)

`24 rows, hash 097fee057e3e15c2` : tous les écarts sont < `1,7e−11 €` et nuls au centime. Max absolu : `ecart_marge_apres_remb = −1.6370904631912708e−11` en `2024-10`. Aucun écart mensuel significatif.

#### CMP04 — périmètre (écart = CSV − base)

`0 | 3.4924596548080444e−10 | −7.275957614183426e−11 | 4.656612873077393e−10 | 0 | 0` pour `ecart_n`, `ecart_ca_avant`, `ecart_remboursements`, `ecart_ca_net`, `ecart_count_vente_id`, `ecart_count_distinct_vente_id`. Périmètre identique.

**La lecture**

- Périmètre = **7 998 ventes**, CA avant **874 240,16 €**, remboursements **82 380,18 €**, CA net **791 859,98 €** : mêmes témoins que q02 (BM01/CV01/CMP04, écarts 0 au centime).
- Coût des ventes retenues : **589 067,69 €**.
- Niveau 1 : marge avant retours **285 172,47 €**, **32,62 %** du CA avant retours.
- Niveau 2 : après remboursements **202 792,29 €**, **25,61 %** du CA net ; baisse de **82 380,18 €**.
- Niveau 3 : après tous effets des retours **197 266,73 €**, **24,91 %** du CA net ; baisse supplémentaire de **5 525,56 €** de frais de traitement.
- Frais de traitement liés **5 525,56 €** ; total fichier **5 604,94 €** ; **79,38 €** hors périmètre, non déduits.
- Marge enregistrée **285 172,44 €** vs recalculée **285 172,47 €** : écart **+0,03 €** = **0,02 €** (2 lignes incohérentes) + **0,01 €** (arrondis individuels). Porté par `2025-11`, année 2025, total.
- Années : 2024 marge finale **91 990,60 €** (**25,61 %**) ; 2025 **105 276,13 €** (**24,33 %**).
- Base vs CSV : mêmes chiffres au centime ; écarts < `1e−8 €` (total < `1,1e−9 €`), périmètre et absence de multiplication confirmés des deux côtés.
- Années et 24 mois recombiennent le total à 0 au centime ; dénominateurs vérifiés (`ca_avant` niveau 1, `ca_net` niveaux 2 et 3).

**Règles manquantes / interprétations appliquées, à valider**

1. **Doute bloquant** — `contexte.md:82` : le traitement des 2 lignes à marge incohérente « reste à décider avant de calculer la marge ». Aucun correctif ni exclusion appliqué ; règle explicite `marge_recalculee = montant_vente converti − cout_total` appliquée. Impact : `vente_id` 2815 et 5313, −0,01 € chacun sur la marge enregistrée, soit 0,02 € des 0,03 € d'écart total. Validation métier requise.

   **Suite donnée :** Tranché : la marge est recalculée sur toutes les ventes retenues, sans utiliser la colonne marge enregistrée, contexte.md, « Les règles du métier », règle « Marge ». Les 2 lignes ne sont ni corrigées ni exclues : leur écart (0,02 €) n'entre pas dans le calcul.
2. **`cout_traitement`** : le contexte dit « additionnés par vente_id avant la jointure » et « rattachés au mois et à l'année de la vente », mais n'écrit pas « quelle que soit la date du retour » comme pour les remboursements. Interprétation appliquée : tous les frais liés aux ventes retenues, sans filtre de date. À valider.

   **Suite donnée :** Tranché : « Les frais de traitement des ventes retenues sont tous déduits, quelle que soit la date du retour », contexte.md, « Les règles du métier », règle « Coût des articles retournés ».
3. **Bornes incluses** `2024-01-01` → `2025-12-31`, identique à q02 ; non explicité. À valider.

   **Suite donnée :** Tranché : contexte.md, « Les règles du métier », règle « Période d'analyse ».
4. **Copie exacte** : `DISTINCT` sur `raw` = colonnes source + `mv` déterministe ; vérifié équivalent à un `DISTINCT` sur colonnes source dans q02 B03b.

   **Suite donnée :** Tranché : contexte.md, « Les règles du métier », règle « Doublons » ; contexte.md, « Ce que nous avons appris », point « les doublons de vente_id sont des copies exactes ».
5. **Dates impossibles** exclues via `TRY_STRPTIME(...) IS NULL`, sans imputation.

   **Suite donnée :** Tranché : contexte.md, « Les règles du métier », règle « Dates de vente impossibles ou hors période ».
6. **Hors périmètre** : 1 077,43 € de remboursements et **79,38 €** de frais de traitement sur ventes exclues, signalés et non déduits.

   **Suite donnée :** Tranché : seuls les remboursements et frais des ventes retenues sont déduits, contexte.md, « Les règles du métier », règles « Retours » et « Coût des articles retournés ».
7. **Clients orphelins** conservés dans le total ; aucune analyse par client demandée.

   **Suite donnée :** Tranché : contexte.md, « Les règles du métier », règle « Clients introuvables ».
8. **Coût des articles retournés non récupéré** : règle explicite du contexte, rappelée comme hypothèse prudente, pas comme doute.

   **Suite donnée :** Déjà écrit : contexte.md, « Les règles du métier », règle « Coût des articles retournés » ; la limite correspondante figure dans contexte.md, « Ce que nous ne savons pas », point « articles retournés remis en stock ou revendus ? ».
9. **Contradiction interne de `contexte.md` non modifié** : `contexte.md:39-40` dit encore « (règle pas encore écrite à ce moment-là) » alors que les règles sont écrites juste dessous. À corriger avant toute analyse future.

   **Suite donnée :** Résolu : l'introduction de la section « Les règles du métier » de contexte.md dit désormais « La définition du chiffre d'affaires retenue par le groupe est écrite ci-dessous » ; aucun champ de règle n'y est plus laissé vide.
10. **Précision numérique** : résidus `DOUBLE` de l'ordre de 1e−10 à 1e−8 € ; nuls au centime. Les écarts base/CSV ne doivent pas être présentés comme des écarts métier.

**La vérification**

- BM01/CV01/CMP04 : 7 998 lignes, 874 240,16 € / 82 380,18 € / 791 859,98 € ; écarts 0 au centime vs q02. BM01 bruts : `874240.1599999993`, `82380.17999999996`, `791859.9799999994`, `ecart_ca=2.33e-10`, `ecart_remb=-1.46e-11`, `ecart_net=3.49e-10`. CV01 bruts : `874240.1599999991`, `82380.17999999998`, `791859.9799999992`, `ecart_ca=-9.31e-10`, `ecart_remb=-1.46e-11`, `ecart_net=-8.15e-10`.
- CV06 (brut, seconde passe) : `n=7998 | ca_avant=874240.1599999999 | cout_total=589067.6900000026 | marge_avant=285172.4699999973 | taux_avant=0.3261946579987784 | remboursements=82380.17999999996 | ca_net=791859.98 | marge_apres_remb=202792.28999999733 | taux_apres_remb=0.256096147200162 | cout_traitement=5525.559999999999 | marge_apres_tous=197266.72999999733 | taux_apres_tous=0.24911819637607818 | marge_enregistree=285172.4399999997 | ecart=0.02999999758321792 | ecart_absolu=0.02999999758321792` — 0 au centime près.
- BM02/CV02 : `7998 | 7998 | 7998 | 0 | 0` des deux côtés : aucune multiplication par la jointure.
- BM03/CV03 : `montant_vente VARCHAR`, `cout_total DOUBLE`, `marge DOUBLE` ; `8779 | 8779 | 8779 | 8779 | 0 | 0 | 0 | 0 | 0`. Aucune conversion supplémentaire pour coût et marge.
- BM04/CV04 : agrégat retours `863 | 863 | 863` et `83 457,61 € / 5 604,94 €` ; bruts respectifs `83457.61000000013 / 5604.939999999998` et `83457.61000000003 / 5604.939999999999`.
- BM05/CV05 : liés **82 380,18 € / 5 525,56 €**, totaux **83 457,61 € / 5 604,94 €**, hors périmètre **1 077,43 € / 79,38 €**.
- BM09 bruts : `annee_vs_total` et `mois_vs_total` donnent des écarts de `4,07e−10` à `4,22e−09 €`, nuls au centime. CV09 bruts (seconde passe) : `4.889443516731262e-09` sur `marge_avant`, `4.976755008101463e-09` sur `marge_apres_tous`, tous nuls au centime.
- BM10/CV10 : 2 lignes incohérentes, toutes deux `livree` et dans le périmètre ; aucun correctif, aucune exclusion.
- BM11/CV11 : 0,03 € = 0,02 € + 0,01 € des deux côtés.
- BM12 : 27 lignes (total + 2 années + 24 mois), extraits `total | denom_n1=874240.159999999 | denom_n2n3=791859.979999999`, `2024 | 395588.50000000023 | 359222.35000000027`, `2025 | 478651.66000000085 | 432637.6300000008` ; taux cohérents. CV12 : `27 rows, hash bf8cae48e7da3395`, extraits `total | 0.32619465799877684 | 0.2560961472001601 | 0.24911819637607627 | 874240.1599999992 | 791859.9799999992` ; les 24 mois sont cohérents avec BM12 à < 1e−12.
- CMP01–CMP04 : total, année, mois et périmètre identiques au centime ; écart = CSV − base appliqué partout.

**L'impact**

Aucune correction n'est appliquée à la source et aucune marge n'est « corrigée » : l'écart de 0,03 € est mesuré, pas imputé.

- Périmètre : **7 998 ventes**, CA avant **874 240,16 €**, remboursements **82 380,18 €**, CA net **791 859,98 €** ; coût des ventes retenues **589 067,69 €**.
- Niveau 1 : **285 172,47 €**, **32,62 %** du CA avant retours.
- Niveau 2 : **202 792,29 €**, **25,61 %** du CA net après **82 380,18 €** de remboursements.
- Niveau 3 : **197 266,73 €**, **24,91 %** du CA net après **5 525,56 €** de frais de traitement liés.
- Frais de traitement : liés **5 525,56 €**, total fichier **5 604,94 €**, **79,38 €** sur ventes exclues non déduits.
- Écart marge = recalculée − enregistrée : **+0,03 €** = **0,02 €** (2815 et 5313) + **0,01 €** d'arrondis ; porté par `2025-11`, année 2025, total. Doute bloquant : validation métier requise avant toute correction.

  **Suite donnée :** Tranché : marge recalculée sans la colonne enregistrée, contexte.md, « Les règles du métier », règle « Marge » ; aucune correction de la colonne enregistrée n'est nécessaire.
- Par année : 2024 **91 990,60 €** (**25,61 %**) ; 2025 **105 276,13 €** (**24,33 %**).
- Base vs CSV : écarts < `1e−8 €` (total < `1,1e−9 €`), nuls au centime ; aucun impact financier.
- Contrôles d'addition et dénominateurs : années et 24 mois recombiennent le total à 0 au centime ; `ca_avant` au niveau 1, `ca_net` aux niveaux 2 et 3, aucune inversion.

---

## Annexe — les identifiants et leur SQL intégral

Commandes : `[base]` = `duckdb -readonly donnees/pixelshope_ia.duckdb -c "<SQL>"` ; `[CSV]` = `duckdb -c "<SQL>"` ; `[base]+[CSV]` = `duckdb -readonly donnees/pixelshope_ia.duckdb -c "<SQL>"`. Aucune écriture dans `donnees/`. Les blocs ci-dessous sont reproduits intégralement ; les suffixes `a`/`b` distinguent les requêtes multiples d'un même identifiant de passe.

### BM01 — `[base]` Contrôle périmètre

```sql
-- BM01 [base]
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes
),
d AS (SELECT DISTINCT * FROM raw),
f AS (
  SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt
  FROM d
),
ret AS (
  SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout
  FROM retours GROUP BY vente_id
),
v AS (
  SELECT * FROM f
  WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'
)
SELECT
  count(*) AS n,
  sum(v.mv) AS ca_avant,
  sum(COALESCE(ret.remb,0)) AS remboursements,
  sum(v.mv) - sum(COALESCE(ret.remb,0)) AS ca_net,
  count(*) - 7998 AS ecart_n,
  sum(v.mv) - 874240.16 AS ecart_ca,
  sum(COALESCE(ret.remb,0)) - 82380.18 AS ecart_remb,
  (sum(v.mv) - sum(COALESCE(ret.remb,0))) - 791859.98 AS ecart_net
FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id;
```

### BM02 — `[base]` Jointure sans multiplication

```sql
-- BM02 [base]
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes
),
d AS (SELECT DISTINCT * FROM raw),
f AS (
  SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt
  FROM d
),
ret AS (
  SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout
  FROM retours GROUP BY vente_id
),
v AS (
  SELECT * FROM f
  WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'
)
SELECT
  count(*) AS lignes_apres_jointure,
  count(v.vente_id) AS count_vente_id,
  count(DISTINCT v.vente_id) AS count_distinct_vente_id,
  count(*) - 7998 AS ecart_lignes,
  count(DISTINCT v.vente_id) - 7998 AS ecart_distinct
FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id;
```

### BM03a — `[base]` Types

```sql
-- BM03a [base]
SELECT column_name, data_type
FROM information_schema.columns
WHERE table_name='ventes'
ORDER BY ordinal_position;
```

### BM03b — `[base]` Conversions

```sql
-- BM03b [base]
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes
)
SELECT
  count(*) AS n,
  count(mv) AS n_mv,
  count(cout_total) AS n_cout_total,
  count(marge) AS n_marge,
  sum(CASE WHEN cout_total IS NOT NULL AND TRY_CAST(cout_total AS DOUBLE) IS NULL THEN 1 ELSE 0 END) AS echecs_cast_cout_total,
  sum(CASE WHEN marge IS NOT NULL AND TRY_CAST(marge AS DOUBLE) IS NULL THEN 1 ELSE 0 END) AS echecs_cast_marge,
  count(*)-count(mv) AS ecart_mv,
  count(*)-count(cout_total) AS ecart_cout_total,
  count(*)-count(marge) AS ecart_marge
FROM raw;
```

### BM04a — `[base]` Agrégats retours

```sql
-- BM04a [base]
WITH agg AS (
  SELECT vente_id, count(*) AS n_retours, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout
  FROM retours GROUP BY vente_id
)
SELECT
  count(*) AS n_lignes_agregat,
  count(DISTINCT vente_id) AS n_distinct_vente_id,
  sum(n_retours) AS total_retours,
  sum(remb) AS total_remboursements,
  sum(cout) AS total_cout_traitement
FROM agg;
```

### BM04b — `[base]` Contrôle brut retours

```sql
-- BM04b [base]
SELECT count(*) AS n_retours,
       count(DISTINCT vente_id) AS n_distinct_vente_id,
       sum(montant_rembourse) AS total_remboursements,
       sum(cout_traitement) AS total_cout_traitement
FROM retours;
```

### BM05 — `[base]` Liés vs totaux

```sql
-- BM05 [base]
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes
),
d AS (SELECT DISTINCT * FROM raw),
f AS (
  SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt
  FROM d
),
ret AS (
  SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout
  FROM retours GROUP BY vente_id
),
v AS (
  SELECT * FROM f
  WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'
)
SELECT
  sum(COALESCE(ret.remb,0)) AS remb_lies,
  (SELECT sum(montant_rembourse) FROM retours) AS remb_total,
  (SELECT sum(montant_rembourse) FROM retours) - sum(COALESCE(ret.remb,0)) AS ecart_remb,
  sum(COALESCE(ret.cout,0)) AS cout_lies,
  (SELECT sum(cout_traitement) FROM retours) AS cout_total_fichier,
  (SELECT sum(cout_traitement) FROM retours) - sum(COALESCE(ret.cout,0)) AS ecart_cout
FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id;
```

### BM06 — `[base]` Total

```sql
-- BM06 [base]
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes
),
d AS (SELECT DISTINCT * FROM raw),
f AS (
  SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt
  FROM d
),
ret AS (
  SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout
  FROM retours GROUP BY vente_id
),
v AS (
  SELECT * FROM f
  WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'
),
a AS (
  SELECT
    count(*) AS n,
    sum(v.mv) AS ca_avant,
    sum(v.cout_total) AS cout_total,
    sum(v.mv) - sum(v.cout_total) AS marge_avant,
    sum(COALESCE(ret.remb,0)) AS remboursements,
    sum(v.mv) - sum(COALESCE(ret.remb,0)) AS ca_net,
    (sum(v.mv) - sum(v.cout_total)) - sum(COALESCE(ret.remb,0)) AS marge_apres_remb,
    sum(COALESCE(ret.cout,0)) AS cout_traitement,
    ((sum(v.mv) - sum(v.cout_total)) - sum(COALESCE(ret.remb,0))) - sum(COALESCE(ret.cout,0)) AS marge_apres_tous,
    sum(v.marge) AS marge_enregistree
  FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id
)
SELECT n, ca_avant, cout_total, marge_avant,
  marge_avant / ca_avant AS taux_avant,
  remboursements, ca_net, marge_apres_remb,
  marge_apres_remb / ca_net AS taux_apres_remb,
  cout_traitement, marge_apres_tous,
  marge_apres_tous / ca_net AS taux_apres_tous,
  marge_enregistree,
  marge_avant - marge_enregistree AS ecart_marge_recalculee_moins_enregistree,
  abs(marge_avant - marge_enregistree) AS ecart_absolu
FROM a;
```

### BM07 — `[base]` Par année

```sql
-- BM07 [base]
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes
),
d AS (SELECT DISTINCT * FROM raw),
f AS (
  SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt
  FROM d
),
ret AS (
  SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout
  FROM retours GROUP BY vente_id
),
v AS (
  SELECT * FROM f
  WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'
),
a AS (
  SELECT
    year(v.dt) AS annee,
    count(*) AS n,
    sum(v.mv) AS ca_avant,
    sum(v.cout_total) AS cout_total,
    sum(v.mv) - sum(v.cout_total) AS marge_avant,
    sum(COALESCE(ret.remb,0)) AS remboursements,
    sum(v.mv) - sum(COALESCE(ret.remb,0)) AS ca_net,
    (sum(v.mv) - sum(v.cout_total)) - sum(COALESCE(ret.remb,0)) AS marge_apres_remb,
    sum(COALESCE(ret.cout,0)) AS cout_traitement,
    ((sum(v.mv) - sum(v.cout_total)) - sum(COALESCE(ret.remb,0))) - sum(COALESCE(ret.cout,0)) AS marge_apres_tous,
    sum(v.marge) AS marge_enregistree
  FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id
  GROUP BY 1
)
SELECT annee, n, ca_avant, cout_total, marge_avant,
  marge_avant / ca_avant AS taux_avant,
  remboursements, ca_net, marge_apres_remb,
  marge_apres_remb / ca_net AS taux_apres_remb,
  cout_traitement, marge_apres_tous,
  marge_apres_tous / ca_net AS taux_apres_tous,
  marge_enregistree,
  marge_avant - marge_enregistree AS ecart_marge_recalculee_moins_enregistree,
  abs(marge_avant - marge_enregistree) AS ecart_absolu
FROM a ORDER BY annee;
```

### BM08 — `[base]` Par mois

```sql
-- BM08 [base]
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes
),
d AS (SELECT DISTINCT * FROM raw),
f AS (
  SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt
  FROM d
),
ret AS (
  SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout
  FROM retours GROUP BY vente_id
),
v AS (
  SELECT * FROM f
  WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'
),
a AS (
  SELECT
    strftime(v.dt,'%Y-%m') AS mois,
    count(*) AS n,
    sum(v.mv) AS ca_avant,
    sum(v.cout_total) AS cout_total,
    sum(v.mv) - sum(v.cout_total) AS marge_avant,
    sum(COALESCE(ret.remb,0)) AS remboursements,
    sum(v.mv) - sum(COALESCE(ret.remb,0)) AS ca_net,
    (sum(v.mv) - sum(v.cout_total)) - sum(COALESCE(ret.remb,0)) AS marge_apres_remb,
    sum(COALESCE(ret.cout,0)) AS cout_traitement,
    ((sum(v.mv) - sum(v.cout_total)) - sum(COALESCE(ret.remb,0))) - sum(COALESCE(ret.cout,0)) AS marge_apres_tous,
    sum(v.marge) AS marge_enregistree
  FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id
  GROUP BY 1
)
SELECT mois, n, ca_avant, cout_total, marge_avant,
  marge_avant / ca_avant AS taux_avant,
  remboursements, ca_net, marge_apres_remb,
  marge_apres_remb / ca_net AS taux_apres_remb,
  cout_traitement, marge_apres_tous,
  marge_apres_tous / ca_net AS taux_apres_tous,
  marge_enregistree,
  marge_avant - marge_enregistree AS ecart_marge_recalculee_moins_enregistree,
  abs(marge_avant - marge_enregistree) AS ecart_absolu
FROM a ORDER BY mois;
```

### BM09 — `[base]` Contrôle d'addition

```sql
-- BM09 [base]
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes
),
d AS (SELECT DISTINCT * FROM raw),
f AS (
  SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt
  FROM d
),
ret AS (
  SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout
  FROM retours GROUP BY vente_id
),
v AS (
  SELECT * FROM f
  WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'
),
agg AS (
  SELECT
    year(v.dt) AS annee, strftime(v.dt,'%Y-%m') AS mois,
    count(*) AS n, sum(v.mv) AS ca_avant, sum(v.cout_total) AS cout_total,
    sum(v.mv)-sum(v.cout_total) AS marge_avant,
    sum(COALESCE(ret.remb,0)) AS remboursements,
    sum(v.mv)-sum(COALESCE(ret.remb,0)) AS ca_net,
    (sum(v.mv)-sum(v.cout_total))-sum(COALESCE(ret.remb,0)) AS marge_apres_remb,
    sum(COALESCE(ret.cout,0)) AS cout_traitement,
    ((sum(v.mv)-sum(v.cout_total))-sum(COALESCE(ret.remb,0)))-sum(COALESCE(ret.cout,0)) AS marge_apres_tous,
    sum(v.marge) AS marge_enregistree
  FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id
  GROUP BY 1,2
),
tot AS (
  SELECT count(*) AS n, sum(v.mv) AS ca_avant, sum(v.cout_total) AS cout_total,
    sum(v.mv)-sum(v.cout_total) AS marge_avant,
    sum(COALESCE(ret.remb,0)) AS remboursements,
    sum(v.mv)-sum(COALESCE(ret.remb,0)) AS ca_net,
    (sum(v.mv)-sum(v.cout_total))-sum(COALESCE(ret.remb,0)) AS marge_apres_remb,
    sum(COALESCE(ret.cout,0)) AS cout_traitement,
    ((sum(v.mv)-sum(v.cout_total))-sum(COALESCE(ret.remb,0)))-sum(COALESCE(ret.cout,0)) AS marge_apres_tous,
    sum(v.marge) AS marge_enregistree
  FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id
),
by_year AS (
  SELECT sum(n) n, sum(ca_avant) ca_avant, sum(cout_total) cout_total, sum(marge_avant) marge_avant,
    sum(remboursements) remboursements, sum(ca_net) ca_net, sum(marge_apres_remb) marge_apres_remb,
    sum(cout_traitement) cout_traitement, sum(marge_apres_tous) marge_apres_tous, sum(marge_enregistree) marge_enregistree
  FROM (SELECT annee, sum(n) n, sum(ca_avant) ca_avant, sum(cout_total) cout_total, sum(marge_avant) marge_avant,
    sum(remboursements) remboursements, sum(ca_net) ca_net, sum(marge_apres_remb) marge_apres_remb,
    sum(cout_traitement) cout_traitement, sum(marge_apres_tous) marge_apres_tous, sum(marge_enregistree) marge_enregistree
  FROM agg GROUP BY annee)
),
by_month AS (
  SELECT sum(n) n, sum(ca_avant) ca_avant, sum(cout_total) cout_total, sum(marge_avant) marge_avant,
    sum(remboursements) remboursements, sum(ca_net) ca_net, sum(marge_apres_remb) marge_apres_remb,
    sum(cout_traitement) cout_traitement, sum(marge_apres_tous) marge_apres_tous, sum(marge_enregistree) marge_enregistree
  FROM agg
)
SELECT 'annee_vs_total' AS controle,
  by_year.n-tot.n AS ecart_n, by_year.ca_avant-tot.ca_avant AS ecart_ca_avant,
  by_year.cout_total-tot.cout_total AS ecart_cout_total, by_year.marge_avant-tot.marge_avant AS ecart_marge_avant,
  by_year.remboursements-tot.remboursements AS ecart_remb, by_year.ca_net-tot.ca_net AS ecart_ca_net,
  by_year.marge_apres_remb-tot.marge_apres_remb AS ecart_marge_apres_remb, by_year.cout_traitement-tot.cout_traitement AS ecart_cout_traitement,
  by_year.marge_apres_tous-tot.marge_apres_tous AS ecart_marge_apres_tous, by_year.marge_enregistree-tot.marge_enregistree AS ecart_marge_enregistree
FROM by_year, tot
UNION ALL
SELECT 'mois_vs_total',
  by_month.n-tot.n, by_month.ca_avant-tot.ca_avant,
  by_month.cout_total-tot.cout_total, by_month.marge_avant-tot.marge_avant,
  by_month.remboursements-tot.remboursements, by_month.ca_net-tot.ca_net,
  by_month.marge_apres_remb-tot.marge_apres_remb, by_month.cout_traitement-tot.cout_traitement,
  by_month.marge_apres_tous-tot.marge_apres_tous, by_month.marge_enregistree-tot.marge_enregistree
FROM by_month, tot;
```

### BM10a — `[base]` Comptage lignes incohérentes

```sql
-- BM10a [base]
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes
)
SELECT count(*) AS n_incoherentes
FROM raw
WHERE abs(marge - (mv - cout_total)) > 0.01;
```

### BM10b — `[base]` Détail lignes incohérentes

```sql
-- BM10b [base]
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes
)
SELECT vente_id, commande_id, date_key, statut, mv, cout_total, marge,
  mv - cout_total AS marge_recalculee,
  marge - (mv - cout_total) AS ecart,
  abs(marge - (mv - cout_total)) AS ecart_absolu
FROM raw
WHERE abs(marge - (mv - cout_total)) > 0.01
ORDER BY vente_id;
```

### BM11 — `[base]` Décomposition de l'écart

```sql
-- BM11 [base]
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes
),
d AS (SELECT DISTINCT * FROM raw),
f AS (
  SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt
  FROM d
),
v AS (
  SELECT * FROM f
  WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'
)
SELECT
  sum(marge) AS marge_enregistree,
  sum(mv - cout_total) AS marge_recalculee,
  sum(mv - cout_total) - sum(marge) AS ecart_total,
  sum(CASE WHEN abs(marge - (mv - cout_total)) > 0.01 THEN (mv - cout_total) - marge ELSE 0 END) AS part_lignes_incoherentes,
  sum(CASE WHEN abs(marge - (mv - cout_total)) <= 0.01 THEN (mv - cout_total) - marge ELSE 0 END) AS part_reste
FROM v;
```

### BM12 — `[base]` Dénominateurs

```sql
-- BM12 [base]
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes
),
d AS (SELECT DISTINCT * FROM raw),
f AS (
  SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt
  FROM d
),
ret AS (
  SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout
  FROM retours GROUP BY vente_id
),
v AS (
  SELECT * FROM f
  WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'
),
tot AS (
  SELECT 'total' AS niveau,
    sum(v.mv) AS ca_avant, sum(v.mv)-sum(COALESCE(ret.remb,0)) AS ca_net,
    sum(v.mv)-sum(v.cout_total) AS marge_avant,
    (sum(v.mv)-sum(v.cout_total))-sum(COALESCE(ret.remb,0)) AS marge_apres_remb,
    ((sum(v.mv)-sum(v.cout_total))-sum(COALESCE(ret.remb,0)))-sum(COALESCE(ret.cout,0)) AS marge_apres_tous
  FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id
),
yr AS (
  SELECT CAST(year(v.dt) AS VARCHAR) AS niveau,
    sum(v.mv) AS ca_avant, sum(v.mv)-sum(COALESCE(ret.remb,0)) AS ca_net,
    sum(v.mv)-sum(v.cout_total) AS marge_avant,
    (sum(v.mv)-sum(v.cout_total))-sum(COALESCE(ret.remb,0)) AS marge_apres_remb,
    ((sum(v.mv)-sum(v.cout_total))-sum(COALESCE(ret.remb,0)))-sum(COALESCE(ret.cout,0)) AS marge_apres_tous
  FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id GROUP BY 1
),
mo AS (
  SELECT strftime(v.dt,'%Y-%m') AS niveau,
    sum(v.mv) AS ca_avant, sum(v.mv)-sum(COALESCE(ret.remb,0)) AS ca_net,
    sum(v.mv)-sum(v.cout_total) AS marge_avant,
    (sum(v.mv)-sum(v.cout_total))-sum(COALESCE(ret.remb,0)) AS marge_apres_remb,
    ((sum(v.mv)-sum(v.cout_total))-sum(COALESCE(ret.remb,0)))-sum(COALESCE(ret.cout,0)) AS marge_apres_tous
  FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id GROUP BY 1
),
alll AS (SELECT * FROM tot UNION ALL SELECT * FROM yr UNION ALL SELECT * FROM mo)
SELECT niveau,
  marge_avant/ca_avant AS taux_avant_calc,
  marge_apres_remb/ca_net AS taux_apres_remb_calc,
  marge_apres_tous/ca_net AS taux_apres_tous_calc,
  ca_avant AS denom_n1,
  ca_net AS denom_n2n3
FROM alll ORDER BY niveau;
```

### CV01 — `[CSV]` Périmètre

```sql
-- CV01 [CSV]
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'
),
d AS (SELECT DISTINCT * FROM raw),
f AS (
  SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt
  FROM d
),
ret AS (
  SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout
  FROM 'donnees/retours.csv' GROUP BY vente_id
),
v AS (
  SELECT * FROM f
  WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'
)
SELECT count(*) AS n, sum(v.mv) AS ca_avant, sum(COALESCE(ret.remb,0)) AS remboursements,
  sum(v.mv) - sum(COALESCE(ret.remb,0)) AS ca_net,
  count(*) - 7998 AS ecart_n, sum(v.mv) - 874240.16 AS ecart_ca,
  sum(COALESCE(ret.remb,0)) - 82380.18 AS ecart_remb,
  (sum(v.mv) - sum(COALESCE(ret.remb,0))) - 791859.98 AS ecart_net
FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id;
```

### CV02 — `[CSV]` Jointure (seconde passe)

```sql
-- CV02 [CSV]
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'
),
d AS (SELECT DISTINCT * FROM raw),
f AS (
  SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt
  FROM d
),
ret AS (
  SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout
  FROM 'donnees/retours.csv' GROUP BY vente_id
),
v AS (
  SELECT * FROM f
  WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'
)
SELECT
  count(*) AS lignes_apres_jointure,
  count(v.vente_id) AS count_vente_id,
  count(DISTINCT v.vente_id) AS count_distinct_vente_id,
  count(*) - 7998 AS ecart_lignes,
  count(DISTINCT v.vente_id) - 7998 AS ecart_distinct
FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id;
```

### CV03a — `[CSV]` Types

```sql
-- CV03a [CSV]
DESCRIBE SELECT * FROM 'donnees/ventes.csv';
```

### CV03b — `[CSV]` Conversions

```sql
-- CV03b [CSV]
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'
)
SELECT count(*) AS n, count(mv) AS n_mv, count(cout_total) AS n_cout_total, count(marge) AS n_marge,
  sum(CASE WHEN cout_total IS NOT NULL AND TRY_CAST(cout_total AS DOUBLE) IS NULL THEN 1 ELSE 0 END) AS echecs_cast_cout_total,
  sum(CASE WHEN marge IS NOT NULL AND TRY_CAST(marge AS DOUBLE) IS NULL THEN 1 ELSE 0 END) AS echecs_cast_marge,
  count(*)-count(mv) AS ecart_mv, count(*)-count(cout_total) AS ecart_cout_total, count(*)-count(marge) AS ecart_marge
FROM raw;
```

### CV04 — `[CSV]` Agrégats retours

```sql
-- CV04 [CSV]
WITH agg AS (
  SELECT vente_id, count(*) AS n_retours, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout
  FROM 'donnees/retours.csv' GROUP BY vente_id
)
SELECT count(*) AS n_lignes_agregat, count(DISTINCT vente_id) AS n_distinct_vente_id,
  sum(n_retours) AS total_retours, sum(remb) AS total_remboursements, sum(cout) AS total_cout_traitement
FROM agg;
```

### CV05 — `[CSV]` Liés vs totaux

```sql
-- CV05 [CSV]
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'),
d AS (SELECT DISTINCT * FROM raw),
f AS (
  SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt
  FROM d
),
ret AS (
  SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout
  FROM 'donnees/retours.csv' GROUP BY vente_id
),
v AS (
  SELECT * FROM f
  WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'
)
SELECT sum(COALESCE(ret.remb,0)) AS remb_lies,
  (SELECT sum(montant_rembourse) FROM 'donnees/retours.csv') AS remb_total,
  (SELECT sum(montant_rembourse) FROM 'donnees/retours.csv') - sum(COALESCE(ret.remb,0)) AS ecart_remb,
  sum(COALESCE(ret.cout,0)) AS cout_lies,
  (SELECT sum(cout_traitement) FROM 'donnees/retours.csv') AS cout_total_fichier,
  (SELECT sum(cout_traitement) FROM 'donnees/retours.csv') - sum(COALESCE(ret.cout,0)) AS ecart_cout
FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id;
```

### CV06 — `[CSV]` Total (seconde passe)

```sql
-- CV06 [CSV]
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'
),
d AS (SELECT DISTINCT * FROM raw),
f AS (
  SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt
  FROM d
),
ret AS (
  SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout
  FROM 'donnees/retours.csv' GROUP BY vente_id
),
v AS (
  SELECT * FROM f
  WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'
),
a AS (
  SELECT
    count(*) AS n,
    sum(v.mv) AS ca_avant,
    sum(v.cout_total) AS cout_total,
    sum(v.mv) - sum(v.cout_total) AS marge_avant,
    sum(COALESCE(ret.remb,0)) AS remboursements,
    sum(v.mv) - sum(COALESCE(ret.remb,0)) AS ca_net,
    (sum(v.mv) - sum(v.cout_total)) - sum(COALESCE(ret.remb,0)) AS marge_apres_remb,
    sum(COALESCE(ret.cout,0)) AS cout_traitement,
    ((sum(v.mv) - sum(v.cout_total)) - sum(COALESCE(ret.remb,0))) - sum(COALESCE(ret.cout,0)) AS marge_apres_tous,
    sum(v.marge) AS marge_enregistree
  FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id
)
SELECT n, ca_avant, cout_total, marge_avant,
  marge_avant / ca_avant AS taux_avant,
  remboursements, ca_net, marge_apres_remb,
  marge_apres_remb / ca_net AS taux_apres_remb,
  cout_traitement, marge_apres_tous,
  marge_apres_tous / ca_net AS taux_apres_tous,
  marge_enregistree,
  marge_avant - marge_enregistree AS ecart_marge_recalculee_moins_enregistree,
  abs(marge_avant - marge_enregistree) AS ecart_absolu
FROM a;
```

### CV07 — `[CSV]` Par année (seconde passe)

```sql
-- CV07 [CSV]
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'
),
d AS (SELECT DISTINCT * FROM raw),
f AS (
  SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt
  FROM d
),
ret AS (
  SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout
  FROM 'donnees/retours.csv' GROUP BY vente_id
),
v AS (
  SELECT * FROM f
  WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'
),
a AS (
  SELECT
    year(v.dt) AS annee,
    count(*) AS n,
    sum(v.mv) AS ca_avant,
    sum(v.cout_total) AS cout_total,
    sum(v.mv) - sum(v.cout_total) AS marge_avant,
    sum(COALESCE(ret.remb,0)) AS remboursements,
    sum(v.mv) - sum(COALESCE(ret.remb,0)) AS ca_net,
    (sum(v.mv) - sum(v.cout_total)) - sum(COALESCE(ret.remb,0)) AS marge_apres_remb,
    sum(COALESCE(ret.cout,0)) AS cout_traitement,
    ((sum(v.mv) - sum(v.cout_total)) - sum(COALESCE(ret.remb,0))) - sum(COALESCE(ret.cout,0)) AS marge_apres_tous,
    sum(v.marge) AS marge_enregistree
  FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id
  GROUP BY 1
)
SELECT annee, n, ca_avant, cout_total, marge_avant,
  marge_avant / ca_avant AS taux_avant,
  remboursements, ca_net, marge_apres_remb,
  marge_apres_remb / ca_net AS taux_apres_remb,
  cout_traitement, marge_apres_tous,
  marge_apres_tous / ca_net AS taux_apres_tous,
  marge_enregistree,
  marge_avant - marge_enregistree AS ecart_marge_recalculee_moins_enregistree,
  abs(marge_avant - marge_enregistree) AS ecart_absolu
FROM a ORDER BY annee;
```

### CV08 — `[CSV]` Par mois (seconde passe)

```sql
-- CV08 [CSV]
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'
),
d AS (SELECT DISTINCT * FROM raw),
f AS (
  SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt
  FROM d
),
ret AS (
  SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout
  FROM 'donnees/retours.csv' GROUP BY vente_id
),
v AS (
  SELECT * FROM f
  WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'
),
a AS (
  SELECT
    strftime(v.dt,'%Y-%m') AS mois,
    count(*) AS n,
    sum(v.mv) AS ca_avant,
    sum(v.cout_total) AS cout_total,
    sum(v.mv) - sum(v.cout_total) AS marge_avant,
    sum(COALESCE(ret.remb,0)) AS remboursements,
    sum(v.mv) - sum(COALESCE(ret.remb,0)) AS ca_net,
    (sum(v.mv) - sum(v.cout_total)) - sum(COALESCE(ret.remb,0)) AS marge_apres_remb,
    sum(COALESCE(ret.cout,0)) AS cout_traitement,
    ((sum(v.mv) - sum(v.cout_total)) - sum(COALESCE(ret.remb,0))) - sum(COALESCE(ret.cout,0)) AS marge_apres_tous,
    sum(v.marge) AS marge_enregistree
  FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id
  GROUP BY 1
)
SELECT mois, n, ca_avant, cout_total, marge_avant,
  marge_avant / ca_avant AS taux_avant,
  remboursements, ca_net, marge_apres_remb,
  marge_apres_remb / ca_net AS taux_apres_remb,
  cout_traitement, marge_apres_tous,
  marge_apres_tous / ca_net AS taux_apres_tous,
  marge_enregistree,
  marge_avant - marge_enregistree AS ecart_marge_recalculee_moins_enregistree,
  abs(marge_avant - marge_enregistree) AS ecart_absolu
FROM a ORDER BY mois;
```

### CV09 — `[CSV]` Contrôle d'addition (seconde passe)

```sql
-- CV09 [CSV]
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'
),
d AS (SELECT DISTINCT * FROM raw),
f AS (
  SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt
  FROM d
),
ret AS (
  SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout
  FROM 'donnees/retours.csv' GROUP BY vente_id
),
v AS (
  SELECT * FROM f
  WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'
),
agg AS (
  SELECT
    year(v.dt) AS annee, strftime(v.dt,'%Y-%m') AS mois,
    count(*) AS n, sum(v.mv) AS ca_avant, sum(v.cout_total) AS cout_total,
    sum(v.mv)-sum(v.cout_total) AS marge_avant,
    sum(COALESCE(ret.remb,0)) AS remboursements,
    sum(v.mv)-sum(COALESCE(ret.remb,0)) AS ca_net,
    (sum(v.mv)-sum(v.cout_total))-sum(COALESCE(ret.remb,0)) AS marge_apres_remb,
    sum(COALESCE(ret.cout,0)) AS cout_traitement,
    ((sum(v.mv)-sum(v.cout_total))-sum(COALESCE(ret.remb,0)))-sum(COALESCE(ret.cout,0)) AS marge_apres_tous,
    sum(v.marge) AS marge_enregistree
  FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id
  GROUP BY 1,2
),
tot AS (
  SELECT count(*) AS n, sum(v.mv) AS ca_avant, sum(v.cout_total) AS cout_total,
    sum(v.mv)-sum(v.cout_total) AS marge_avant,
    sum(COALESCE(ret.remb,0)) AS remboursements,
    sum(v.mv)-sum(COALESCE(ret.remb,0)) AS ca_net,
    (sum(v.mv)-sum(v.cout_total))-sum(COALESCE(ret.remb,0)) AS marge_apres_remb,
    sum(COALESCE(ret.cout,0)) AS cout_traitement,
    ((sum(v.mv)-sum(v.cout_total))-sum(COALESCE(ret.remb,0)))-sum(COALESCE(ret.cout,0)) AS marge_apres_tous,
    sum(v.marge) AS marge_enregistree
  FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id
),
by_year AS (
  SELECT sum(n) n, sum(ca_avant) ca_avant, sum(cout_total) cout_total, sum(marge_avant) marge_avant,
    sum(remboursements) remboursements, sum(ca_net) ca_net, sum(marge_apres_remb) marge_apres_remb,
    sum(cout_traitement) cout_traitement, sum(marge_apres_tous) marge_apres_tous, sum(marge_enregistree) marge_enregistree
  FROM (SELECT annee, sum(n) n, sum(ca_avant) ca_avant, sum(cout_total) cout_total, sum(marge_avant) marge_avant,
    sum(remboursements) remboursements, sum(ca_net) ca_net, sum(marge_apres_remb) marge_apres_remb,
    sum(cout_traitement) cout_traitement, sum(marge_apres_tous) marge_apres_tous, sum(marge_enregistree) marge_enregistree
  FROM agg GROUP BY annee)
),
by_month AS (
  SELECT sum(n) n, sum(ca_avant) ca_avant, sum(cout_total) cout_total, sum(marge_avant) marge_avant,
    sum(remboursements) remboursements, sum(ca_net) ca_net, sum(marge_apres_remb) marge_apres_remb,
    sum(cout_traitement) cout_traitement, sum(marge_apres_tous) marge_apres_tous, sum(marge_enregistree) marge_enregistree
  FROM agg
)
SELECT 'annee_vs_total' AS controle,
  by_year.n-tot.n AS ecart_n, by_year.ca_avant-tot.ca_avant AS ecart_ca_avant,
  by_year.cout_total-tot.cout_total AS ecart_cout_total, by_year.marge_avant-tot.marge_avant AS ecart_marge_avant,
  by_year.remboursements-tot.remboursements AS ecart_remb, by_year.ca_net-tot.ca_net AS ecart_ca_net,
  by_year.marge_apres_remb-tot.marge_apres_remb AS ecart_marge_apres_remb, by_year.cout_traitement-tot.cout_traitement AS ecart_cout_traitement,
  by_year.marge_apres_tous-tot.marge_apres_tous AS ecart_marge_apres_tous, by_year.marge_enregistree-tot.marge_enregistree AS ecart_marge_enregistree
FROM by_year, tot
UNION ALL
SELECT 'mois_vs_total',
  by_month.n-tot.n, by_month.ca_avant-tot.ca_avant,
  by_month.cout_total-tot.cout_total, by_month.marge_avant-tot.marge_avant,
  by_month.remboursements-tot.remboursements, by_month.ca_net-tot.ca_net,
  by_month.marge_apres_remb-tot.marge_apres_remb, by_month.cout_traitement-tot.cout_traitement,
  by_month.marge_apres_tous-tot.marge_apres_tous, by_month.marge_enregistree-tot.marge_enregistree
FROM by_month, tot;
```

### CV10a — `[CSV]` Comptage lignes incohérentes

```sql
-- CV10a [CSV]
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'
)
SELECT count(*) AS n_incoherentes
FROM raw
WHERE abs(marge - (mv - cout_total)) > 0.01;
```

### CV10b — `[CSV]` Détail lignes incohérentes

```sql
-- CV10b [CSV]
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'
)
SELECT vente_id, commande_id, date_key, statut, mv, cout_total, marge,
  mv - cout_total AS marge_recalculee,
  marge - (mv - cout_total) AS ecart,
  abs(marge - (mv - cout_total)) AS ecart_absolu
FROM raw
WHERE abs(marge - (mv - cout_total)) > 0.01
ORDER BY vente_id;
```

### CV11 — `[CSV]` Décomposition de l'écart (seconde passe)

```sql
-- CV11 [CSV]
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'
),
d AS (SELECT DISTINCT * FROM raw),
f AS (
  SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt
  FROM d
),
v AS (
  SELECT * FROM f
  WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'
)
SELECT
  sum(marge) AS marge_enregistree,
  sum(mv - cout_total) AS marge_recalculee,
  sum(mv - cout_total) - sum(marge) AS ecart_total,
  sum(CASE WHEN abs(marge - (mv - cout_total)) > 0.01 THEN (mv - cout_total) - marge ELSE 0 END) AS part_lignes_incoherentes,
  sum(CASE WHEN abs(marge - (mv - cout_total)) <= 0.01 THEN (mv - cout_total) - marge ELSE 0 END) AS part_reste
FROM v;
```

### CV12 — `[CSV]` Dénominateurs (seconde passe)

```sql
-- CV12 [CSV]
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'
),
d AS (SELECT DISTINCT * FROM raw),
f AS (
  SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt
  FROM d
),
ret AS (
  SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout
  FROM 'donnees/retours.csv' GROUP BY vente_id
),
v AS (
  SELECT * FROM f
  WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'
),
tot AS (
  SELECT 'total' AS niveau,
    sum(v.mv) AS ca_avant, sum(v.mv)-sum(COALESCE(ret.remb,0)) AS ca_net,
    sum(v.mv)-sum(v.cout_total) AS marge_avant,
    (sum(v.mv)-sum(v.cout_total))-sum(COALESCE(ret.remb,0)) AS marge_apres_remb,
    ((sum(v.mv)-sum(v.cout_total))-sum(COALESCE(ret.remb,0)))-sum(COALESCE(ret.cout,0)) AS marge_apres_tous
  FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id
),
yr AS (
  SELECT CAST(year(v.dt) AS VARCHAR) AS niveau,
    sum(v.mv) AS ca_avant, sum(v.mv)-sum(COALESCE(ret.remb,0)) AS ca_net,
    sum(v.mv)-sum(v.cout_total) AS marge_avant,
    (sum(v.mv)-sum(v.cout_total))-sum(COALESCE(ret.remb,0)) AS marge_apres_remb,
    ((sum(v.mv)-sum(v.cout_total))-sum(COALESCE(ret.remb,0)))-sum(COALESCE(ret.cout,0)) AS marge_apres_tous
  FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id GROUP BY 1
),
mo AS (
  SELECT strftime(v.dt,'%Y-%m') AS niveau,
    sum(v.mv) AS ca_avant, sum(v.mv)-sum(COALESCE(ret.remb,0)) AS ca_net,
    sum(v.mv)-sum(v.cout_total) AS marge_avant,
    (sum(v.mv)-sum(v.cout_total))-sum(COALESCE(ret.remb,0)) AS marge_apres_remb,
    ((sum(v.mv)-sum(v.cout_total))-sum(COALESCE(ret.remb,0)))-sum(COALESCE(ret.cout,0)) AS marge_apres_tous
  FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id GROUP BY 1
),
alll AS (SELECT * FROM tot UNION ALL SELECT * FROM yr UNION ALL SELECT * FROM mo)
SELECT niveau,
  marge_avant/ca_avant AS taux_avant_calc,
  marge_apres_remb/ca_net AS taux_apres_remb_calc,
  marge_apres_tous/ca_net AS taux_apres_tous_calc,
  ca_avant AS denom_n1,
  ca_net AS denom_n2n3
FROM alll ORDER BY niveau;
```

### CMP01 — `[base]+[CSV]` Comparaison totale (écart = CSV − base)

```sql
-- CMP01 [base]+[CSV]
WITH b_raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes
),
b_d AS (SELECT DISTINCT * FROM b_raw),
b_f AS (
  SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt
  FROM b_d
),
b_ret AS (
  SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout
  FROM retours GROUP BY vente_id
),
b_v AS (
  SELECT * FROM b_f
  WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'
),
b_agg AS (
  SELECT count(*) AS n, sum(b_v.mv) AS ca_avant, sum(b_v.cout_total) AS cout_total,
    sum(b_v.mv)-sum(b_v.cout_total) AS marge_avant,
    sum(COALESCE(b_ret.remb,0)) AS remboursements,
    sum(b_v.mv)-sum(COALESCE(b_ret.remb,0)) AS ca_net,
    (sum(b_v.mv)-sum(b_v.cout_total))-sum(COALESCE(b_ret.remb,0)) AS marge_apres_remb,
    sum(COALESCE(b_ret.cout,0)) AS cout_traitement,
    ((sum(b_v.mv)-sum(b_v.cout_total))-sum(COALESCE(b_ret.remb,0)))-sum(COALESCE(b_ret.cout,0)) AS marge_apres_tous,
    sum(b_v.marge) AS marge_enregistree
  FROM b_v LEFT JOIN b_ret ON b_v.vente_id = b_ret.vente_id
),
b AS (
  SELECT n, ca_avant, cout_total, marge_avant, marge_avant/ca_avant AS taux_avant,
    remboursements, ca_net, marge_apres_remb, marge_apres_remb/ca_net AS taux_apres_remb,
    cout_traitement, marge_apres_tous, marge_apres_tous/ca_net AS taux_apres_tous,
    marge_enregistree, marge_avant-marge_enregistree AS ecart_marge
  FROM b_agg
),
c_raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'
),
c_d AS (SELECT DISTINCT * FROM c_raw),
c_f AS (
  SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt
  FROM c_d
),
c_ret AS (
  SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout
  FROM 'donnees/retours.csv' GROUP BY vente_id
),
c_v AS (
  SELECT * FROM c_f
  WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'
),
c_agg AS (
  SELECT count(*) AS n, sum(c_v.mv) AS ca_avant, sum(c_v.cout_total) AS cout_total,
    sum(c_v.mv)-sum(c_v.cout_total) AS marge_avant,
    sum(COALESCE(c_ret.remb,0)) AS remboursements,
    sum(c_v.mv)-sum(COALESCE(c_ret.remb,0)) AS ca_net,
    (sum(c_v.mv)-sum(c_v.cout_total))-sum(COALESCE(c_ret.remb,0)) AS marge_apres_remb,
    sum(COALESCE(c_ret.cout,0)) AS cout_traitement,
    ((sum(c_v.mv)-sum(c_v.cout_total))-sum(COALESCE(c_ret.remb,0)))-sum(COALESCE(c_ret.cout,0)) AS marge_apres_tous,
    sum(c_v.marge) AS marge_enregistree
  FROM c_v LEFT JOIN c_ret ON c_v.vente_id = c_ret.vente_id
),
c AS (
  SELECT n, ca_avant, cout_total, marge_avant, marge_avant/ca_avant AS taux_avant,
    remboursements, ca_net, marge_apres_remb, marge_apres_remb/ca_net AS taux_apres_remb,
    cout_traitement, marge_apres_tous, marge_apres_tous/ca_net AS taux_apres_tous,
    marge_enregistree, marge_avant-marge_enregistree AS ecart_marge
  FROM c_agg
)
SELECT
  c.n-b.n AS ecart_n,
  c.ca_avant-b.ca_avant AS ecart_ca_avant,
  c.cout_total-b.cout_total AS ecart_cout_total,
  c.marge_avant-b.marge_avant AS ecart_marge_avant,
  c.taux_avant-b.taux_avant AS ecart_taux_avant,
  c.remboursements-b.remboursements AS ecart_remboursements,
  c.ca_net-b.ca_net AS ecart_ca_net,
  c.marge_apres_remb-b.marge_apres_remb AS ecart_marge_apres_remb,
  c.taux_apres_remb-b.taux_apres_remb AS ecart_taux_apres_remb,
  c.cout_traitement-b.cout_traitement AS ecart_cout_traitement,
  c.marge_apres_tous-b.marge_apres_tous AS ecart_marge_apres_tous,
  c.taux_apres_tous-b.taux_apres_tous AS ecart_taux_apres_tous,
  c.marge_enregistree-b.marge_enregistree AS ecart_marge_enregistree,
  c.ecart_marge-b.ecart_marge AS ecart_marge_recalculee,
  abs(c.ecart_marge)-abs(b.ecart_marge) AS ecart_ecart_absolu
FROM b, c;
```

### CMP02 — `[base]+[CSV]` Comparaison par année (écart = CSV − base)

```sql
-- CMP02 [base]+[CSV]
WITH b_raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes
),
b_d AS (SELECT DISTINCT * FROM b_raw),
b_f AS (
  SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt
  FROM b_d
),
b_ret AS (
  SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout
  FROM retours GROUP BY vente_id
),
b_v AS (
  SELECT * FROM b_f
  WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'
),
b_agg AS (
  SELECT year(b_v.dt) AS annee,
    count(*) AS n, sum(b_v.mv) AS ca_avant, sum(b_v.cout_total) AS cout_total,
    sum(b_v.mv)-sum(b_v.cout_total) AS marge_avant,
    sum(COALESCE(b_ret.remb,0)) AS remboursements,
    sum(b_v.mv)-sum(COALESCE(b_ret.remb,0)) AS ca_net,
    (sum(b_v.mv)-sum(b_v.cout_total))-sum(COALESCE(b_ret.remb,0)) AS marge_apres_remb,
    sum(COALESCE(b_ret.cout,0)) AS cout_traitement,
    ((sum(b_v.mv)-sum(b_v.cout_total))-sum(COALESCE(b_ret.remb,0)))-sum(COALESCE(b_ret.cout,0)) AS marge_apres_tous,
    sum(b_v.marge) AS marge_enregistree
  FROM b_v LEFT JOIN b_ret ON b_v.vente_id = b_ret.vente_id GROUP BY 1
),
b AS (
  SELECT annee, n, ca_avant, cout_total, marge_avant, marge_avant/ca_avant AS taux_avant,
    remboursements, ca_net, marge_apres_remb, marge_apres_remb/ca_net AS taux_apres_remb,
    cout_traitement, marge_apres_tous, marge_apres_tous/ca_net AS taux_apres_tous,
    marge_enregistree, marge_avant-marge_enregistree AS ecart_marge
  FROM b_agg
),
c_raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'
),
c_d AS (SELECT DISTINCT * FROM c_raw),
c_f AS (
  SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt
  FROM c_d
),
c_ret AS (
  SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout
  FROM 'donnees/retours.csv' GROUP BY vente_id
),
c_v AS (
  SELECT * FROM c_f
  WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'
),
c_agg AS (
  SELECT year(c_v.dt) AS annee,
    count(*) AS n, sum(c_v.mv) AS ca_avant, sum(c_v.cout_total) AS cout_total,
    sum(c_v.mv)-sum(c_v.cout_total) AS marge_avant,
    sum(COALESCE(c_ret.remb,0)) AS remboursements,
    sum(c_v.mv)-sum(COALESCE(c_ret.remb,0)) AS ca_net,
    (sum(c_v.mv)-sum(c_v.cout_total))-sum(COALESCE(c_ret.remb,0)) AS marge_apres_remb,
    sum(COALESCE(c_ret.cout,0)) AS cout_traitement,
    ((sum(c_v.mv)-sum(c_v.cout_total))-sum(COALESCE(c_ret.remb,0)))-sum(COALESCE(c_ret.cout,0)) AS marge_apres_tous,
    sum(c_v.marge) AS marge_enregistree
  FROM c_v LEFT JOIN c_ret ON c_v.vente_id = c_ret.vente_id GROUP BY 1
),
c AS (
  SELECT annee, n, ca_avant, cout_total, marge_avant, marge_avant/ca_avant AS taux_avant,
    remboursements, ca_net, marge_apres_remb, marge_apres_remb/ca_net AS taux_apres_remb,
    cout_traitement, marge_apres_tous, marge_apres_tous/ca_net AS taux_apres_tous,
    marge_enregistree, marge_avant-marge_enregistree AS ecart_marge
  FROM c_agg
)
SELECT c.annee,
  c.n-b.n AS ecart_n,
  c.ca_avant-b.ca_avant AS ecart_ca_avant,
  c.cout_total-b.cout_total AS ecart_cout_total,
  c.marge_avant-b.marge_avant AS ecart_marge_avant,
  c.taux_avant-b.taux_avant AS ecart_taux_avant,
  c.remboursements-b.remboursements AS ecart_remboursements,
  c.ca_net-b.ca_net AS ecart_ca_net,
  c.marge_apres_remb-b.marge_apres_remb AS ecart_marge_apres_remb,
  c.taux_apres_remb-b.taux_apres_remb AS ecart_taux_apres_remb,
  c.cout_traitement-b.cout_traitement AS ecart_cout_traitement,
  c.marge_apres_tous-b.marge_apres_tous AS ecart_marge_apres_tous,
  c.taux_apres_tous-b.taux_apres_tous AS ecart_taux_apres_tous,
  c.marge_enregistree-b.marge_enregistree AS ecart_marge_enregistree,
  c.ecart_marge-b.ecart_marge AS ecart_marge_recalculee
FROM c JOIN b ON c.annee = b.annee
ORDER BY c.annee;
```

### CMP03 — `[base]+[CSV]` Comparaison par mois (écart = CSV − base)

```sql
-- CMP03 [base]+[CSV]
WITH b_raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes
),
b_d AS (SELECT DISTINCT * FROM b_raw),
b_f AS (
  SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt
  FROM b_d
),
b_ret AS (
  SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout
  FROM retours GROUP BY vente_id
),
b_v AS (
  SELECT * FROM b_f
  WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'
),
b AS (
  SELECT strftime(b_v.dt,'%Y-%m') AS mois,
    sum(b_v.cout_total) AS cout_total,
    sum(b_v.mv)-sum(b_v.cout_total) AS marge_avant,
    (sum(b_v.mv)-sum(b_v.cout_total))-sum(COALESCE(b_ret.remb,0)) AS marge_apres_remb,
    ((sum(b_v.mv)-sum(b_v.cout_total))-sum(COALESCE(b_ret.remb,0)))-sum(COALESCE(b_ret.cout,0)) AS marge_apres_tous,
    sum(COALESCE(b_ret.cout,0)) AS cout_traitement
  FROM b_v LEFT JOIN b_ret ON b_v.vente_id = b_ret.vente_id GROUP BY 1
),
c_raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'
),
c_d AS (SELECT DISTINCT * FROM c_raw),
c_f AS (
  SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt
  FROM c_d
),
c_ret AS (
  SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout
  FROM 'donnees/retours.csv' GROUP BY vente_id
),
c_v AS (
  SELECT * FROM c_f
  WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'
),
c AS (
  SELECT strftime(c_v.dt,'%Y-%m') AS mois,
    sum(c_v.cout_total) AS cout_total,
    sum(c_v.mv)-sum(c_v.cout_total) AS marge_avant,
    (sum(c_v.mv)-sum(c_v.cout_total))-sum(COALESCE(c_ret.remb,0)) AS marge_apres_remb,
    ((sum(c_v.mv)-sum(c_v.cout_total))-sum(COALESCE(c_ret.remb,0)))-sum(COALESCE(c_ret.cout,0)) AS marge_apres_tous,
    sum(COALESCE(c_ret.cout,0)) AS cout_traitement
  FROM c_v LEFT JOIN c_ret ON c_v.vente_id = c_ret.vente_id GROUP BY 1
)
SELECT c.mois,
  c.marge_avant-b.marge_avant AS ecart_marge_avant,
  c.marge_apres_remb-b.marge_apres_remb AS ecart_marge_apres_remb,
  c.marge_apres_tous-b.marge_apres_tous AS ecart_marge_apres_tous,
  c.cout_traitement-b.cout_traitement AS ecart_cout_traitement,
  c.cout_total-b.cout_total AS ecart_cout_total
FROM c JOIN b ON c.mois = b.mois
ORDER BY c.mois;
```

### CMP04 — `[base]+[CSV]` Comparaison du périmètre (écart = CSV − base)

```sql
-- CMP04 [base]+[CSV]
WITH b_raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes
),
b_d AS (SELECT DISTINCT * FROM b_raw),
b_f AS (
  SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt
  FROM b_d
),
b_ret AS (
  SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout
  FROM retours GROUP BY vente_id
),
b_v AS (
  SELECT * FROM b_f
  WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'
),
b AS (
  SELECT count(*) AS n, sum(b_v.mv) AS ca_avant,
    sum(COALESCE(b_ret.remb,0)) AS remboursements,
    sum(b_v.mv)-sum(COALESCE(b_ret.remb,0)) AS ca_net,
    count(b_v.vente_id) AS count_vente_id,
    count(DISTINCT b_v.vente_id) AS count_distinct_vente_id
  FROM b_v LEFT JOIN b_ret ON b_v.vente_id = b_ret.vente_id
),
c_raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'
),
c_d AS (SELECT DISTINCT * FROM c_raw),
c_f AS (
  SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt
  FROM c_d
),
c_ret AS (
  SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout
  FROM 'donnees/retours.csv' GROUP BY vente_id
),
c_v AS (
  SELECT * FROM c_f
  WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'
),
c AS (
  SELECT count(*) AS n, sum(c_v.mv) AS ca_avant,
    sum(COALESCE(c_ret.remb,0)) AS remboursements,
    sum(c_v.mv)-sum(COALESCE(c_ret.remb,0)) AS ca_net,
    count(c_v.vente_id) AS count_vente_id,
    count(DISTINCT c_v.vente_id) AS count_distinct_vente_id
  FROM c_v LEFT JOIN c_ret ON c_v.vente_id = c_ret.vente_id
)
SELECT
  c.n-b.n AS ecart_n,
  c.ca_avant-b.ca_avant AS ecart_ca_avant,
  c.remboursements-b.remboursements AS ecart_remboursements,
  c.ca_net-b.ca_net AS ecart_ca_net,
  c.count_vente_id-b.count_vente_id AS ecart_count_vente_id,
  c.count_distinct_vente_id-b.count_distinct_vente_id AS ecart_count_distinct_vente_id
FROM b, c;
```
