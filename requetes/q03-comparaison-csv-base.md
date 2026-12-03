# Q03 — CSV et base donnent le même CA au centime près

**Source** — `[CSV]` et `[base]`. Convention utilisée dans ce fichier : **écart = CSV − base**. Un écart positif signifie que le CSV donne un montant supérieur à la base. Commandes réellement utilisées : base `duckdb -readonly donnees/pixelshope_ia.duckdb -c "<SQL>"` ; CSV `duckdb -c "<SQL>"`. Aucune marge n'est calculée. Aucune écriture dans `donnees/`.

**La question** — Les deux voies de lecture donnent-elles le même chiffre d'affaires, les mêmes exclusions et les mêmes écarts ?

**La requête** — Requête principale X01a total (comparaison base vs CSV). Les autres requêtes (C01, C02a, C02b, C02c, C02d, C03, C04, C05, X01b, X01c et X02a) sont reproduites intégralement en annexe.

```sql
SELECT b.n_raw AS base_n_raw, c.n_raw AS csv_n_raw, c.n_raw - b.n_raw AS diff_n_raw,
  b.n_retained AS base_n_retained, c.n_retained AS csv_n_retained, c.n_retained - b.n_retained AS diff_n_retained,
  b.ca AS base_ca, c.ca AS csv_ca, c.ca - b.ca AS diff_ca,
  b.remb AS base_remb, c.remb AS csv_remb, c.remb - b.remb AS diff_remb,
  b.net AS base_net, c.net AS csv_net, c.net - b.net AS diff_net
FROM (
  WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes),
  d AS (SELECT DISTINCT * FROM raw),
  f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
        TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d),
  ret AS (SELECT vente_id, sum(montant_rembourse) AS remb FROM retours GROUP BY vente_id),
  v AS (SELECT * FROM f WHERE is_livree AND dt IS NOT NULL
        AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31')
  SELECT (SELECT count(*) FROM raw) AS n_raw, count(*) AS n_retained,
    sum(v.mv) AS ca, sum(COALESCE(ret.remb,0)) AS remb,
    sum(v.mv) - sum(COALESCE(ret.remb,0)) AS net
  FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id
) b
CROSS JOIN (
  WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'),
  d AS (SELECT DISTINCT * FROM raw),
  f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
        TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d),
  ret AS (SELECT vente_id, sum(montant_rembourse) AS remb FROM 'donnees/retours.csv' GROUP BY vente_id),
  v AS (SELECT * FROM f WHERE is_livree AND dt IS NOT NULL
        AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31')
  SELECT (SELECT count(*) FROM raw) AS n_raw, count(*) AS n_retained,
    sum(v.mv) AS ca, sum(COALESCE(ret.remb,0)) AS remb,
    sum(v.mv) - sum(COALESCE(ret.remb,0)) AS net
  FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id
) c;
```

**Le résultat**

### C01 — entonnoir CSV

Mêmes cinq étapes que l'entonnoir base : 8 779 / 8 607 / 8 119 / 8 052 / 7 998 lignes restantes ; exclusions 172 / 488 / 67 / 54 ; montants exclus 18 747,58 € / 48 810,82 € / 6 648,50 € / 5 560,18 € ; CA avant retours 874 240,16 €.

Vérification fournie : `8 779 − 781 = 7 998` ; `954 007,24 − 79 767,08 = 874 240,16 €`. Contrôle copies exactes `[CSV]` : `8 779 / 8 607 / 8 607 / 8 607 / 172` et 0 `vente_id` à plusieurs combinaisons distinctes.

### C02a–C02d — contrôles CSV

`count(*)=8 779`, `count(mv)=8 779`, écart 0, NULL / chaîne vide / échec de cast 0 / 0 / 0. Agrégat retours 863 / 863 / 863 / 83 457,61 €. Jointure 7 998 lignes, `count(DISTINCT v.vente_id)=7 998` ; remboursements liés 82 380,18 € ; écart ventes exclues 1 077,43 €.

### C03 — total CSV

7 998 ventes ; CA avant retours 874 240,16 € ; remboursements liés 82 380,18 € ; CA net 791 859,98 €.

### C04 — année CSV

| Année | Ventes retenues | CA avant retours | Remboursements liés | CA net |
|---|---:|---:|---:|---:|
| 2024 | 3 672 | 395 588,50 € | 36 366,15 € | 359 222,35 € |
| 2025 | 4 326 | 478 651,66 € | 46 014,03 € | 432 637,63 € |

### C05 — mois CSV (mois de la vente retenue)

| Mois | Ventes retenues | CA avant retours | Remboursements liés | CA net |
|---|---:|---:|---:|---:|
| 2024-01 | 215 | 23 380,39 € | 2 432,93 € | 20 947,46 € |
| 2024-02 | 192 | 20 106,34 € | 1 230,90 € | 18 875,44 € |
| 2024-03 | 297 | 32 138,37 € | 2 362,61 € | 29 775,76 € |
| 2024-04 | 273 | 26 533,33 € | 2 125,78 € | 24 407,55 € |
| 2024-05 | 304 | 31 959,65 € | 2 024,61 € | 29 935,04 € |
| 2024-06 | 270 | 29 101,84 € | 3 809,26 € | 25 292,58 € |
| 2024-07 | 296 | 32 502,10 € | 1 639,02 € | 30 863,08 € |
| 2024-08 | 204 | 21 452,88 € | 2 096,32 € | 19 356,56 € |
| 2024-09 | 277 | 29 422,88 € | 2 503,09 € | 26 919,79 € |
| 2024-10 | 351 | 42 374,30 € | 2 986,31 € | 39 387,99 € |
| 2024-11 | 462 | 48 052,33 € | 5 012,55 € | 43 039,78 € |
| 2024-12 | 531 | 58 564,09 € | 8 142,77 € | 50 421,32 € |
| 2025-01 | 248 | 23 205,87 € | 2 492,60 € | 20 713,27 € |
| 2025-02 | 275 | 34 883,39 € | 2 498,37 € | 32 385,02 € |
| 2025-03 | 292 | 34 090,41 € | 4 023,09 € | 30 067,32 € |
| 2025-04 | 336 | 32 973,63 € | 2 645,59 € | 30 328,04 € |
| 2025-05 | 341 | 36 339,54 € | 2 676,78 € | 33 662,76 € |
| 2025-06 | 362 | 36 167,89 € | 3 126,46 € | 33 041,43 € |
| 2025-07 | 317 | 31 558,94 € | 4 814,62 € | 26 744,32 € |
| 2025-08 | 192 | 25 741,23 € | 4 649,58 € | 21 091,65 € |
| 2025-09 | 369 | 40 567,16 € | 3 071,74 € | 37 495,42 € |
| 2025-10 | 398 | 51 970,10 € | 3 661,64 € | 48 308,46 € |
| 2025-11 | 577 | 65 287,13 € | 6 541,02 € | 58 746,11 € |
| 2025-12 | 619 | 65 866,37 € | 5 812,54 € | 60 053,83 € |

### X01a — comparaison base vs CSV (écart = CSV − base)

| Indicateur | Base | CSV | Écart CSV − base |
|---|---:|---:|---:|
| Lignes brutes | 8 779 | 8 779 | 0 |
| Lignes retenues | 7 998 | 7 998 | 0 |
| CA avant retours | 874 240,16 € | 874 240,16 € | +2,328e−10 € |
| Remboursements liés | 82 380,18 € | 82 380,18 € | 0 |
| CA net | 791 859,98 € | 791 859,98 € | +2,328e−10 € |

### X01b — comparaison par année (écart = CSV − base)

| Année | Base CA | CSV CA | Écart CA | Base remb. | CSV remb. | Écart remb. | Base net | CSV net | Écart net |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 2024 | 395 588,50 € | 395 588,50 € | −1,164e−10 € | 36 366,15 € | 36 366,15 € | +7,276e−12 € | 359 222,35 € | 359 222,35 € | −1,164e−10 € |
| 2025 | 478 651,66 € | 478 651,66 € | −5,821e−11 € | 46 014,03 € | 46 014,03 € | +7,276e−12 € | 432 637,63 € | 432 637,63 € | −1,164e−10 € |

### X01c — écarts par mois (écart = CSV − base)

| Mois | Diff n | Diff CA | Diff remb. | Diff net |
|---|---:|---:|---:|---:|
| 2024-01 | 0 | −3,638e−12 | 0 | −3,638e−12 |
| 2024-02 | 0 | +3,638e−12 | 0 | +3,638e−12 |
| 2024-03 | 0 | −7,276e−12 | +4,547e−13 | −7,276e−12 |
| 2024-04 | 0 | +7,276e−12 | 0 | +7,276e−12 |
| 2024-05 | 0 | +7,276e−12 | −2,274e−13 | +7,276e−12 |
| 2024-06 | 0 | −3,638e−12 | −4,547e−13 | −3,638e−12 |
| 2024-07 | 0 | +3,638e−12 | 0 | +3,638e−12 |
| 2024-08 | 0 | −3,638e−12 | 0 | −3,638e−12 |
| 2024-09 | 0 | 0 | 0 | 0 |
| 2024-10 | 0 | −7,276e−12 | −4,547e−13 | −7,276e−12 |
| 2024-11 | 0 | −7,276e−12 | +1,819e−12 | −7,276e−12 |
| 2024-12 | 0 | −1,455e−11 | +9,095e−13 | −2,183e−11 |
| 2025-01 | 0 | −7,276e−12 | +4,547e−13 | −7,276e−12 |
| 2025-02 | 0 | 0 | +4,547e−13 | 0 |
| 2025-03 | 0 | 0 | −4,547e−13 | 0 |
| 2025-04 | 0 | 0 | −4,547e−13 | 0 |
| 2025-05 | 0 | −7,276e−12 | 0 | −7,276e−12 |
| 2025-06 | 0 | 0 | 0 | 0 |
| 2025-07 | 0 | +3,638e−12 | −9,095e−13 | +3,638e−12 |
| 2025-08 | 0 | 0 | +9,095e−13 | −3,638e−12 |
| 2025-09 | 0 | 0 | −4,547e−13 | 0 |
| 2025-10 | 0 | +1,455e−11 | 0 | +1,455e−11 |
| 2025-11 | 0 | −7,276e−12 | −9,095e−13 | −7,276e−12 |
| 2025-12 | 0 | 0 | 0 | 0 |

### X02a — comparaison des exclusions (écart = CSV − base)

| Étape | Diff lignes restantes | Diff montant restant | Diff lignes exclues | Diff montant exclu |
|---|---:|---:|---:|---:|
| 0 — brut | 0 | +1,164e−10 € | — | — |
| 1 — dedup | 0 | +3,725e−9 € | 0 | +3,609e−9 € |
| 2 — livrées | 0 | +8,149e−10 € | 0 | −2,910e−9 € |
| 3 — date parsable | 0 | +6,985e−10 € | 0 | −1,164e−10 € |
| 4 — dans période | 0 | +4,657e−10 € | 0 | −2,328e−10 € |

**La lecture**

- Le CA net est **791 859,98 €** des deux côtés : l'écart total est `+2,328e−10 €`, soit nul au centime près.
- Les décomptes sont identiques : 8 779 lignes brutes, 7 998 lignes retenues, 7 998 `vente_id` distincts après jointure, 0 écart de ligne à chaque étape de l'entonnoir.
- Les remboursements liés sont identiques (82 380,18 €) ; l'écart de 1 077,43 € sur les ventes exclues reste signalé et non déduit, comme dans Q02.
- Tous les écarts non nuls sont de l'ordre de `2e−13` à `1e−9` €. Ils viennent de l'ordre d'accumulation des `DOUBLE` entre table DuckDB et lecture CSV, pas d'une différence de données. Ces résidus sont des artefacts d'accumulation en virgule flottante ; les écarts par année et par mois ne doivent pas être additionnés comme un contrôle d'addition. Au centime près, tous les écarts sont nuls.
- Les interprétations de Q02 restent applicables des deux côtés : remboursement rattaché au mois de la vente retenue, copies exactes définies avant normalisation de `montant_vente`, bornes incluses, dates impossibles exclues sans imputation, marge non calculée.

  **Suite donnée :** Toutes tranchées dans contexte.md, « Les règles du métier » : rattachement au mois de la vente (règle « Résultats par mois et par année »), copies exactes (règle « Doublons »), bornes incluses (règle « Période d'analyse »), dates impossibles exclues (règle « Dates de vente impossibles ou hors période »), marge recalculée (règle « Marge », calculée dans q04).

**La vérification**

- C01 reproduit l'entonnoir CSV : 8 779 − 781 = 7 998 et 954 007,24 − 79 767,08 = 874 240,16 €.
- C02a vérifie le cast sans perte (8 779 / 8 779 / 0 / 0 / 0), C02b l'agrégat retours (863 / 863 / 863 / 83 457,61 €), C02c l'absence de multiplication par jointure (7 998 lignes, 7 998 `vente_id` distincts) et C02d l'écart de 1 077,43 € non déduit.
- C03/C04/C05 reproduisent en CSV les totaux de Q02 : 791 859,98 € au total, 359 222,35 € / 432 637,63 € par année, 24 mois au centime près.
- X01a compare le total, X01b l'année et X01c le mois ; X02a compare les cinq étapes d'exclusion ligne par ligne et montant par montant.
- La lecture CSV et la lecture base utilisent le même `TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE)` et les mêmes filtres ; les seules différences observées sont des résidus de virgule flottante.

**L'impact**

Aucune correction n'est appliquée à la source et aucun CA n'est choisi ici : Q03 contrôle que la voie CSV et la voie base produisent le même résultat. Au centime près, l'impact de la comparaison est nul : **791 859,98 €** dans les deux cas, avec un écart brut de `+2,328e−10 €` sur `CA net`.

---

## Annexe — les requêtes exactes

Commandes d'appel réellement utilisées : `[base]` = `duckdb -readonly donnees/pixelshope_ia.duckdb -c "<SQL>"` (`FROM ventes`, `FROM retours`, `FROM dates`) ; `[CSV]` = `duckdb -c "<SQL>"` (`FROM 'donnees/xxx.csv'`). Écart = CSV − base. Aucune écriture dans `donnees/`.

### C01 — `[CSV]` Entonnoir séquentiel

```sql
-- C01 [CSV] : identique à B01 avec FROM 'donnees/ventes.csv'
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'),
d AS (SELECT DISTINCT * FROM raw),
f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
  TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d),
stages AS (
  SELECT 0 ord, '0_brut' step, count(*) n, sum(mv) mv FROM raw
  UNION ALL SELECT 1, '1_dedup_distinct', count(*), sum(mv) FROM d
  UNION ALL SELECT 2, '2_livree', count(*), sum(mv) FROM f WHERE is_livree
  UNION ALL SELECT 3, '3_date_parsable', count(*), sum(mv) FROM f WHERE is_livree AND dt IS NOT NULL
  UNION ALL SELECT 4, '4_dans_periode', count(*), sum(mv) FROM f WHERE is_livree AND dt IS NOT NULL AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'
)
SELECT ord, step, n, mv, n - lag(n) OVER (ORDER BY ord) AS lignes_exclues,
  mv - lag(mv) OVER (ORDER BY ord) AS montant_exclu FROM stages ORDER BY ord;
```

### C02a — `[CSV]` Conversion `montant_vente`

```sql
-- C02a [CSV] : même requête que B08, FROM 'donnees/ventes.csv'
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'
)
SELECT count(*) AS n_total, count(mv) AS n_mv_cast, count(*)-count(mv) AS ecart,
  sum(CASE WHEN montant_vente IS NULL THEN 1 ELSE 0 END) AS mv_null,
  sum(CASE WHEN montant_vente = '' THEN 1 ELSE 0 END) AS mv_chaine_vide,
  sum(CASE WHEN montant_vente IS NOT NULL AND montant_vente <> '' AND mv IS NULL THEN 1 ELSE 0 END) AS echecs_try_cast_non_vides,
  sum(mv) AS somme_mv
FROM raw;
```

### C02b — `[CSV]` Retours agrégés

```sql
-- C02b [CSV] : même requête que B09, FROM 'donnees/retours.csv'
WITH agg AS (
  SELECT vente_id, count(*) AS n_retours, sum(montant_rembourse) AS remb
  FROM 'donnees/retours.csv' GROUP BY vente_id
)
SELECT count(*) AS n_lignes_agregat, count(DISTINCT vente_id) AS n_distinct_vente_id_agregat,
  sum(n_retours) AS total_retours, sum(remb) AS total_rembourse FROM agg;
```

### C02c — `[CSV]` Jointure sans multiplication

```sql
-- C02c [CSV] : même requête que B10, FROM 'donnees/ventes.csv' et 'donnees/retours.csv'
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'
),
d AS (SELECT DISTINCT * FROM raw),
f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d),
ret AS (SELECT vente_id, sum(montant_rembourse) AS remb FROM 'donnees/retours.csv' GROUP BY vente_id),
v AS (SELECT * FROM f WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31')
SELECT count(*) AS n_lignes_apres_jointure, count(v.vente_id) AS n_vente_id_non_null,
  count(DISTINCT v.vente_id) AS n_distinct_vente_id,
  sum(v.mv) AS ca_avant_retours, sum(COALESCE(ret.remb,0)) AS remboursements_lies,
  sum(v.mv) - sum(COALESCE(ret.remb,0)) AS ca_net
FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id;
```

### C02d — `[CSV]` Remboursements liés vs totaux

```sql
-- C02d [CSV] : même requête que B11, FROM 'donnees/ventes.csv' et 'donnees/retours.csv'
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'),
d AS (SELECT DISTINCT * FROM raw),
f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d),
v AS (SELECT * FROM f WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'),
ret AS (SELECT vente_id, sum(montant_rembourse) AS remb FROM 'donnees/retours.csv' GROUP BY vente_id)
SELECT sum(COALESCE(ret.remb,0)) AS remb_lies_ventes_retenues,
  (SELECT sum(montant_rembourse) FROM 'donnees/retours.csv') AS remb_total_fichier,
  (SELECT sum(montant_rembourse) FROM 'donnees/retours.csv') - sum(COALESCE(ret.remb,0)) AS ecart_remb_ventes_exclues
FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id;
```

### C03 — `[CSV]` Total

```sql
-- C03 [CSV] : même requête que B12, FROM 'donnees/ventes.csv' et 'donnees/retours.csv'
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'
),
d AS (SELECT DISTINCT * FROM raw),
f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d),
ret AS (SELECT vente_id, sum(montant_rembourse) AS remb FROM 'donnees/retours.csv' GROUP BY vente_id),
v AS (SELECT * FROM f WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31')
SELECT count(*) AS n_lignes_apres_jointure, count(v.vente_id) AS n_vente_id_non_null,
  count(DISTINCT v.vente_id) AS n_distinct_vente_id,
  sum(v.mv) AS ca_avant_retours, sum(COALESCE(ret.remb,0)) AS remboursements_lies,
  sum(v.mv) - sum(COALESCE(ret.remb,0)) AS ca_net
FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id;
```

### C04 — `[CSV]` Par année

```sql
-- C04 [CSV] : même requête que B13, FROM 'donnees/ventes.csv' et 'donnees/retours.csv'
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'
),
d AS (SELECT DISTINCT * FROM raw),
f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d),
ret AS (SELECT vente_id, sum(montant_rembourse) AS remb FROM 'donnees/retours.csv' GROUP BY vente_id),
v AS (SELECT * FROM f WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31')
SELECT year(v.dt) AS annee, count(*) AS n_ventes_retenues,
  sum(v.mv) AS ca_avant_retours, sum(COALESCE(ret.remb,0)) AS remboursements_lies,
  sum(v.mv) - sum(COALESCE(ret.remb,0)) AS ca_net
FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id
GROUP BY 1 ORDER BY 1;
```

### C05 — `[CSV]` Par mois de la vente retenue

```sql
-- C05 [CSV] : même requête que B14a, FROM 'donnees/ventes.csv' et 'donnees/retours.csv'
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'
),
d AS (SELECT DISTINCT * FROM raw),
f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d),
ret AS (SELECT vente_id, sum(montant_rembourse) AS remb FROM 'donnees/retours.csv' GROUP BY vente_id),
v AS (SELECT * FROM f WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31')
SELECT strftime(v.dt,'%Y-%m') AS mois, count(*) AS n_ventes_retenues,
  sum(v.mv) AS ca_avant_retours, sum(COALESCE(ret.remb,0)) AS remboursements_lies,
  sum(v.mv) - sum(COALESCE(ret.remb,0)) AS ca_net
FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id
GROUP BY 1 ORDER BY 1;
```

### X01a — `[base]+[CSV]` Comparaison totale

```sql
SELECT b.n_raw AS base_n_raw, c.n_raw AS csv_n_raw, c.n_raw - b.n_raw AS diff_n_raw,
  b.n_retained AS base_n_retained, c.n_retained AS csv_n_retained, c.n_retained - b.n_retained AS diff_n_retained,
  b.ca AS base_ca, c.ca AS csv_ca, c.ca - b.ca AS diff_ca,
  b.remb AS base_remb, c.remb AS csv_remb, c.remb - b.remb AS diff_remb,
  b.net AS base_net, c.net AS csv_net, c.net - b.net AS diff_net
FROM (
  WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes),
  d AS (SELECT DISTINCT * FROM raw),
  f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
        TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d),
  ret AS (SELECT vente_id, sum(montant_rembourse) AS remb FROM retours GROUP BY vente_id),
  v AS (SELECT * FROM f WHERE is_livree AND dt IS NOT NULL
        AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31')
  SELECT (SELECT count(*) FROM raw) AS n_raw, count(*) AS n_retained,
    sum(v.mv) AS ca, sum(COALESCE(ret.remb,0)) AS remb,
    sum(v.mv) - sum(COALESCE(ret.remb,0)) AS net
  FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id
) b
CROSS JOIN (
  WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'),
  d AS (SELECT DISTINCT * FROM raw),
  f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
        TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d),
  ret AS (SELECT vente_id, sum(montant_rembourse) AS remb FROM 'donnees/retours.csv' GROUP BY vente_id),
  v AS (SELECT * FROM f WHERE is_livree AND dt IS NOT NULL
        AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31')
  SELECT (SELECT count(*) FROM raw) AS n_raw, count(*) AS n_retained,
    sum(v.mv) AS ca, sum(COALESCE(ret.remb,0)) AS remb,
    sum(v.mv) - sum(COALESCE(ret.remb,0)) AS net
  FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id
) c;
```

### X01b — `[base]+[CSV]` Comparaison par année

```sql
WITH b AS (
  WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes),
  d AS (SELECT DISTINCT * FROM raw),
  f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
        TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d),
  ret AS (SELECT vente_id, sum(montant_rembourse) AS remb FROM retours GROUP BY vente_id),
  v AS (SELECT * FROM f WHERE is_livree AND dt IS NOT NULL
        AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31')
  SELECT year(v.dt) AS annee, count(*) AS n, sum(v.mv) AS ca,
    sum(COALESCE(ret.remb,0)) AS remb, sum(v.mv)-sum(COALESCE(ret.remb,0)) AS net
  FROM v LEFT JOIN ret ON v.vente_id=ret.vente_id GROUP BY 1
),
c AS (
  WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'),
  d AS (SELECT DISTINCT * FROM raw),
  f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
        TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d),
  ret AS (SELECT vente_id, sum(montant_rembourse) AS remb FROM 'donnees/retours.csv' GROUP BY vente_id),
  v AS (SELECT * FROM f WHERE is_livree AND dt IS NOT NULL
        AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31')
  SELECT year(v.dt) AS annee, count(*) AS n, sum(v.mv) AS ca,
    sum(COALESCE(ret.remb,0)) AS remb, sum(v.mv)-sum(COALESCE(ret.remb,0)) AS net
  FROM v LEFT JOIN ret ON v.vente_id=ret.vente_id GROUP BY 1
)
SELECT b.annee, b.n base_n, c.n csv_n, c.n-b.n diff_n,
  b.ca base_ca, c.ca csv_ca, c.ca-b.ca diff_ca,
  b.remb base_remb, c.remb csv_remb, c.remb-b.remb diff_remb,
  b.net base_net, c.net csv_net, c.net-b.net diff_net
FROM b FULL OUTER JOIN c ON b.annee=c.annee ORDER BY b.annee;
```

### X01c — `[base]+[CSV]` Comparaison par mois

```sql
-- X01c mois [base]+[CSV] : même requête qu'X01b année avec strftime(v.dt,'%Y-%m') AS mois et ORDER BY b.mois
WITH b AS (
  WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes),
  d AS (SELECT DISTINCT * FROM raw),
  f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
        TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d),
  ret AS (SELECT vente_id, sum(montant_rembourse) AS remb FROM retours GROUP BY vente_id),
  v AS (SELECT * FROM f WHERE is_livree AND dt IS NOT NULL
        AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31')
  SELECT strftime(v.dt,'%Y-%m') AS mois, count(*) AS n, sum(v.mv) AS ca,
    sum(COALESCE(ret.remb,0)) AS remb, sum(v.mv)-sum(COALESCE(ret.remb,0)) AS net
  FROM v LEFT JOIN ret ON v.vente_id=ret.vente_id GROUP BY 1
),
c AS (
  WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'),
  d AS (SELECT DISTINCT * FROM raw),
  f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
        TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d),
  ret AS (SELECT vente_id, sum(montant_rembourse) AS remb FROM 'donnees/retours.csv' GROUP BY vente_id),
  v AS (SELECT * FROM f WHERE is_livree AND dt IS NOT NULL
        AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31')
  SELECT strftime(v.dt,'%Y-%m') AS mois, count(*) AS n, sum(v.mv) AS ca,
    sum(COALESCE(ret.remb,0)) AS remb, sum(v.mv)-sum(COALESCE(ret.remb,0)) AS net
  FROM v LEFT JOIN ret ON v.vente_id=ret.vente_id GROUP BY 1
)
SELECT b.mois, b.n base_n, c.n csv_n, c.n-b.n diff_n,
  b.ca base_ca, c.ca csv_ca, c.ca-b.ca diff_ca,
  b.remb base_remb, c.remb csv_remb, c.remb-b.remb diff_remb,
  b.net base_net, c.net csv_net, c.net-b.net diff_net
FROM b FULL OUTER JOIN c ON b.mois=c.mois ORDER BY b.mois;
```

### X02a — `[base]+[CSV]` Comparaison des exclusions

```sql
-- X02a [base]+[CSV] : même structure que B01/C01 des deux côtés, avec lag(n), lag(mv), puis
WITH b AS (
  WITH raw AS (
    SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes
  ),
  d AS (SELECT DISTINCT * FROM raw),
  f AS (
    SELECT *,
      (strip_accents(lower(trim(statut)))='livree') AS is_livree,
      TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt
    FROM d
  ),
  stages AS (
    SELECT 0 ord, '0_brut' step, count(*) n, sum(mv) mv FROM raw
    UNION ALL SELECT 1, '1_dedup_distinct', count(*), sum(mv) FROM d
    UNION ALL SELECT 2, '2_livree', count(*), sum(mv) FROM f WHERE is_livree
    UNION ALL SELECT 3, '3_date_parsable', count(*), sum(mv) FROM f WHERE is_livree AND dt IS NOT NULL
    UNION ALL SELECT 4, '4_dans_periode', count(*), sum(mv) FROM f
      WHERE is_livree AND dt IS NOT NULL
        AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'
  )
  SELECT ord, step, n, mv,
    n - lag(n) OVER (ORDER BY ord) AS ex_n,
    mv - lag(mv) OVER (ORDER BY ord) AS ex_mv
  FROM stages
),
c AS (
  WITH raw AS (
    SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'
  ),
  d AS (SELECT DISTINCT * FROM raw),
  f AS (
    SELECT *,
      (strip_accents(lower(trim(statut)))='livree') AS is_livree,
      TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt
    FROM d
  ),
  stages AS (
    SELECT 0 ord, '0_brut' step, count(*) n, sum(mv) mv FROM raw
    UNION ALL SELECT 1, '1_dedup_distinct', count(*), sum(mv) FROM d
    UNION ALL SELECT 2, '2_livree', count(*), sum(mv) FROM f WHERE is_livree
    UNION ALL SELECT 3, '3_date_parsable', count(*), sum(mv) FROM f WHERE is_livree AND dt IS NOT NULL
    UNION ALL SELECT 4, '4_dans_periode', count(*), sum(mv) FROM f WHERE is_livree AND dt IS NOT NULL AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'
  )
  SELECT ord, step, n, mv,
    n - lag(n) OVER (ORDER BY ord) AS ex_n,
    mv - lag(mv) OVER (ORDER BY ord) AS ex_mv
  FROM stages
)
SELECT b.ord, b.step, b.n base_n, c.n csv_n, c.n-b.n diff_n,
  b.mv base_mv, c.mv csv_mv, c.mv-b.mv diff_mv,
  b.ex_n base_ex_n, c.ex_n csv_ex_n, c.ex_n-b.ex_n diff_ex_n,
  b.ex_mv base_ex_mv, c.ex_mv csv_ex_mv, c.ex_mv-b.ex_mv diff_ex_mv
FROM b JOIN c ON b.ord=c.ord ORDER BY b.ord;
```
