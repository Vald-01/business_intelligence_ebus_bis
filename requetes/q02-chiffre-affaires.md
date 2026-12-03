# Q02 — Le CA net retenu est 791 859,98 € après 781 lignes exclues

**Source** — `[base]` uniquement : requêtes exécutées avec `duckdb -readonly donnees/pixelshope_ia.duckdb -c "<SQL>"`. Aucune écriture dans `donnees/`. Aucune marge n'est calculée : `marge` ne sert qu'à tester l'égalité des lignes dans B03b.

**La question** — Quel chiffre d'affaires net ressort de l'entonnoir appliqué, et comment les exclusions s'enchaînent-elles ?

**La requête** — Requête principale B01–B07 (entonnoir séquentiel, une seule requête). Les autres requêtes (B03a, B03b, B08, B09a, B09b, B10, B11, B12, B13, B14a, B14b) sont reproduites intégralement en annexe.

```sql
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
  n - lag(n) OVER (ORDER BY ord) AS lignes_exclues,
  mv - lag(mv) OVER (ORDER BY ord) AS montant_exclu
FROM stages ORDER BY ord;
```

**Le résultat**

### Entonnoir séquentiel (B01–B07)

| Étape | Lignes restantes | Lignes exclues à l'étape | Montant exclu à l'étape | CA restant |
|---|---:|---:|---:|---:|
| 0 — lignes brutes | 8 779 | — | — | 954 007,24 € |
| 1 — après `SELECT DISTINCT *` | 8 607 | 172 | 18 747,58 € | 935 259,66 € |
| 2 — après exclusion non-livrées | 8 119 | 488 | 48 810,82 € | 886 448,84 € |
| 3 — après exclusion `date_key` impossible | 8 052 | 67 | 6 648,50 € | 879 800,34 € |
| 4 — après exclusion hors période 2024-01-01 → 2025-12-31 | 7 998 | 54 | 5 560,18 € | 874 240,16 € |
| **CA avant retours** | **7 998** | — | — | **874 240,16 €** |

Vérification arithmétique fournie : `8 779 − (172 + 488 + 67 + 54) = 8 779 − 781 = 7 998` ; `954 007,24 − (18 747,58 + 48 810,82 + 6 648,50 + 5 560,18) = 954 007,24 − 79 767,08 = 874 240,16 €`.

### B03 — copies exactes

| Indicateur | Valeur |
|---|---:|
| Lignes brutes | 8 779 |
| `vente_id` distincts (brut) | 8 607 |
| Lignes après `SELECT DISTINCT *` | 8 607 |
| `vente_id` distincts après `DISTINCT *` | 8 607 |
| Copies exactes retirées | 172 |
| `vente_id` avec plusieurs lignes | 172 |
| `vente_id` avec plusieurs combinaisons distinctes de toutes les colonnes | **0** |
| `vente_id` avec copies exactes uniquement | 172 |

Note : `marge` sert uniquement à tester l'égalité des lignes, pas à calculer une marge.

### B08 — conversion `montant_vente`

`count(*)=8 779`, `count(mv)=8 779`, écart **0**, NULL 0, chaîne vide 0, échecs `TRY_CAST` sur valeurs non vides **0**, `sum(mv)=954 007,24 €`.

### B09a — retours agrégés

Lignes agrégat 863 ; `count(DISTINCT vente_id)` 863 ; total retours 863 ; somme remboursée 83 457,61 €. Contrôle brut : 863 / 863 / 83 457,61 €.

### B10 — jointure sans multiplication

Lignes après jointure 7 998 ; `count(v.vente_id)` 7 998 ; `count(DISTINCT v.vente_id)` **7 998** ; CA avant 874 240,16 € ; remboursements liés 82 380,18 € ; CA net 791 859,98 €.

### B11 — remboursements liés vs totaux

Liés 82 380,18 € ; totaux fichier 83 457,61 € ; écart (ventes exclues) **1 077,43 €**, non déduit.

### B12 — total

Ventes retenues 7 998 ; CA avant 874 240,16 € ; remboursements liés 82 380,18 € ; **CA net 791 859,98 €**.

### B13 — par année

| Année | Ventes retenues | CA avant retours | Remboursements liés | CA net |
|---|---:|---:|---:|---:|
| 2024 | 3 672 | 395 588,50 € | 36 366,15 € | 359 222,35 € |
| 2025 | 4 326 | 478 651,66 € | 46 014,03 € | 432 637,63 € |

### B14a — par mois (mois de la vente retenue)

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

Contrôle 24 mois avec ventes / 24 mois dans le calendrier sur la période ; `min(dt)=2024-01-01`, `max(dt)=2025-12-31`.

**La lecture**

- L'entonnoir retire 781 lignes et 79 767,08 € en quatre étapes, puis 82 380,18 € de remboursements liés : le net retenu est **791 859,98 €** sur 7 998 ventes.
- Les 172 lignes retirées au départ sont des **copies exactes** (`SELECT DISTINCT *`) : 0 `vente_id` présente plusieurs combinaisons distinctes de toutes les colonnes. Ce n'est pas un départage arbitraire.
- La conversion de `montant_vente` ne perd aucune ligne : 8 779 / 8 779, 0 NULL, 0 chaîne vide, 0 échec de cast, 954 007,24 € convertis.
- La jointure ne multiplie pas les ventes : 7 998 lignes et 7 998 `vente_id` distincts après jointure. Les remboursements liés (82 380,18 €) sont inférieurs au total du fichier retours (83 457,61 €) ; l'écart de 1 077,43 € porte sur des ventes exclues et n'est pas déduit.
- Par année, le net est 359 222,35 € en 2024 et 432 637,63 € en 2025 ; par mois, 24 mois sont couverts du 2024-01-01 au 2025-12-31. Aucune marge n'est calculée.

**Règles manquantes / interprétations appliquées, à valider**

1. Rattachement du remboursement au **mois de la vente retenue** : le contexte dit « liés à ces mêmes ventes, quelle que soit la date du retour » mais ne précise pas explicitement le mois d'affichage. Si le métier veut le mois du retour, les tableaux mensuels changeront.

   **Suite donnée :** Tranché : chaque remboursement est rattaché au mois et à l'année de la vente, contexte.md, « Les règles du métier », règle « Résultats par mois et par année ».
2. Copie exacte = `SELECT DISTINCT *` est appliqué à la CTE `raw`, qui contient les colonnes source **plus** la colonne calculée `mv` ; `mv` étant une fonction déterministe de `montant_vente`, le résultat est identique à un `DISTINCT` sur les seules colonnes source, ce que B03b vérifie séparément. Si une normalisation devait précéder le dédoublonnage, la définition changerait ; le contexte ne le prévoit pas.

   **Suite donnée :** Tranché : copies exactes retirées par `SELECT DISTINCT` avant tout calcul, contexte.md, « Les règles du métier », règle « Doublons » ; confirmé dans contexte.md, « Ce que nous avons appris », point « les doublons de vente_id sont des copies exactes ».
3. Dates impossibles exclues et chiffrées, sans imputation ; le contexte ne dit pas si elles doivent faire l'objet d'un tableau séparé.

   **Suite donnée :** Tranché : les exclure sans inventer de date et indiquer leur nombre et leur montant, contexte.md, « Les règles du métier », règle « Dates de vente impossibles ou hors période » ; c'est fait dans l'entonnoir (étape 3). Aucun tableau séparé n'est exigé.
4. Bornes de période traitées comme **incluses** (« du … au … ») ; le contexte ne précise pas. À valider.

   **Suite donnée :** Tranché : « Les deux dates sont incluses », contexte.md, « Les règles du métier », règle « Période d'analyse ».
5. Les 1 077,43 € de remboursements sur ventes exclues ne sont pas déduits, conformément à la règle ; ils sont seulement signalés.

   **Suite donnée :** Tranché : on ne déduit que les remboursements des ventes retenues, contexte.md, « Les règles du métier », règle « Retours ».
6. Clients orphelins gardés dans le CA total, conformément au contexte ; aucune analyse par client demandée.

   **Suite donnée :** Tranché : contexte.md, « Les règles du métier », règle « Clients introuvables ».
7. Marge non calculée ; les deux lignes à marge incohérente de Q01 restent un doute ouvert pour un calcul ultérieur.

   **Suite donnée :** Tranché : marge recalculée sans utiliser la colonne enregistrée, contexte.md, « Les règles du métier », règle « Marge » ; calcul fait dans q04.

**La vérification**

- Arithmétique fournie par l'analyste : `8 779 − 781 = 7 998` et `954 007,24 − 79 767,08 = 874 240,16 €`.
- B03a et B03b recoupent 8 779 / 8 607 / 8 607 / 8 607 / 172 et 0 `vente_id` à plusieurs combinaisons distinctes.
- B08 vérifie `count(*)=count(mv)=8 779` et 0 échec de cast sur valeurs non vides.
- B09a vérifie l'agrégat retours (863 / 863 / 863 / 83 457,61 €) et B09b le contrôle brut (863 / 863 / 83 457,61 €).
- B10 contrôle l'absence de multiplication par jointure (`count(DISTINCT v.vente_id)=7 998`) et B11 isole l'écart de 1 077,43 € non déduit.
- B13 et B14a donnent les mêmes totaux par année et par mois ; B14b confirme 24 mois avec ventes, 24 mois dans le calendrier sur la période et des bornes `2024-01-01` / `2025-12-31`.

**L'impact**

Aucune correction n'est appliquée à la source : la transformation est visible dans la requête et l'écart est mesuré étape par étape.

| Étape | Avant | Après | Écart |
|---|---|---|---|
| Copies exactes (B03) | 8 779 / 954 007,24 € | 8 607 / 935 259,66 € | 172 / 18 747,58 € |
| Non-livrées | 8 607 / 935 259,66 € | 8 119 / 886 448,84 € | 488 / 48 810,82 € |
| Dates impossibles | 8 119 / 886 448,84 € | 8 052 / 879 800,34 € | 67 / 6 648,50 € |
| Hors période | 8 052 / 879 800,34 € | 7 998 / 874 240,16 € | 54 / 5 560,18 € |
| Remboursements liés (B10/B12) | 7 998 / 874 240,16 € | 7 998 / 791 859,98 € | 82 380,18 € non déduits du total retours |
| Remboursements sur ventes exclues (B11) | 83 457,61 € au total | 82 380,18 € liés | 1 077,43 € signalés, non déduits |

---

## Annexe — les requêtes exactes

Commande d'appel réellement utilisée pour chaque bloc : `duckdb -readonly donnees/pixelshope_ia.duckdb -c "<SQL>"`. `[base]` = `FROM ventes`, `FROM retours`, `FROM dates`. Aucune écriture dans `donnees/`.

### B01–B07 — `[base]` Entonnoir séquentiel (requête unique)

```sql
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
  n - lag(n) OVER (ORDER BY ord) AS lignes_exclues,
  mv - lag(mv) OVER (ORDER BY ord) AS montant_exclu
FROM stages ORDER BY ord;
```

### B03a — `[base]` Copies exactes retirées

```sql
-- B03a [base]
WITH raw AS (SELECT * FROM ventes),
d AS (SELECT DISTINCT * FROM raw)
SELECT
  (SELECT count(*) FROM raw) AS n_raw,
  (SELECT count(DISTINCT vente_id) FROM raw) AS n_distinct_vente_id_raw,
  (SELECT count(*) FROM d) AS n_distinct_star,
  (SELECT count(DISTINCT vente_id) FROM d) AS n_distinct_vente_id_distinct,
  (SELECT count(*) FROM raw) - (SELECT count(*) FROM d) AS lignes_copie_exacte_retirees;
```

### B03b — `[base]` Copies exactes vs combinaisons distinctes

```sql
-- B03b [base]
WITH raw AS (SELECT * FROM ventes)
SELECT
  count(*) FILTER (WHERE n_lignes > 1) AS vente_id_multi_lignes,
  count(*) FILTER (WHERE n_lignes > 1 AND n_combinaisons_distinctes > 1) AS vente_id_plusieurs_combinaisons,
  count(*) FILTER (WHERE n_lignes > 1 AND n_combinaisons_distinctes = 1) AS vente_id_copies_exactes
FROM (
  SELECT vente_id, count(*) AS n_lignes,
    count(DISTINCT (commande_id,date_key,client_key,produit_key,canal_key,statut,
                    quantite,prix_unitaire,remise,montant_brut,montant_vente,
                    cout_total,marge)) AS n_combinaisons_distinctes
  FROM raw GROUP BY vente_id
) t;
```

### B08 — `[base]` Conversion `montant_vente`

```sql
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes
)
SELECT count(*) AS n_total, count(mv) AS n_mv_cast, count(*)-count(mv) AS ecart,
  sum(CASE WHEN montant_vente IS NULL THEN 1 ELSE 0 END) AS mv_null,
  sum(CASE WHEN montant_vente = '' THEN 1 ELSE 0 END) AS mv_chaine_vide,
  sum(CASE WHEN montant_vente IS NOT NULL AND montant_vente <> '' AND mv IS NULL THEN 1 ELSE 0 END) AS echecs_try_cast_non_vides,
  sum(mv) AS somme_mv
FROM raw;
```

### B09a — `[base]` Retours agrégés

```sql
WITH agg AS (
  SELECT vente_id, count(*) AS n_retours, sum(montant_rembourse) AS remb
  FROM retours GROUP BY vente_id
)
SELECT count(*) AS n_lignes_agregat, count(DISTINCT vente_id) AS n_distinct_vente_id_agregat,
  sum(n_retours) AS total_retours, sum(remb) AS total_rembourse FROM agg;
```

### B09b — `[base]` Contrôle brut des retours

```sql
SELECT count(*) AS n_retours, count(DISTINCT vente_id) AS n_distinct_vente_id,
  sum(montant_rembourse) AS sum_remb FROM retours;
```

### B10 — `[base]` Jointure sans multiplication

```sql
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes
),
d AS (SELECT DISTINCT * FROM raw),
f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d),
ret AS (SELECT vente_id, sum(montant_rembourse) AS remb FROM retours GROUP BY vente_id),
v AS (SELECT * FROM f WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31')
SELECT count(*) AS n_lignes_apres_jointure, count(v.vente_id) AS n_vente_id_non_null,
  count(DISTINCT v.vente_id) AS n_distinct_vente_id,
  sum(v.mv) AS ca_avant_retours, sum(COALESCE(ret.remb,0)) AS remboursements_lies,
  sum(v.mv) - sum(COALESCE(ret.remb,0)) AS ca_net
FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id;
```

### B11 — `[base]` Remboursements liés vs totaux

```sql
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes),
d AS (SELECT DISTINCT * FROM raw),
f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d),
v AS (SELECT * FROM f WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'),
ret AS (SELECT vente_id, sum(montant_rembourse) AS remb FROM retours GROUP BY vente_id)
SELECT sum(COALESCE(ret.remb,0)) AS remb_lies_ventes_retenues,
  (SELECT sum(montant_rembourse) FROM retours) AS remb_total_fichier,
  (SELECT sum(montant_rembourse) FROM retours) - sum(COALESCE(ret.remb,0)) AS ecart_remb_ventes_exclues
FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id;
```

### B12 — `[base]` Total

```sql
-- B12 [base] : même SQL que B10
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes
),
d AS (SELECT DISTINCT * FROM raw),
f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d),
ret AS (SELECT vente_id, sum(montant_rembourse) AS remb FROM retours GROUP BY vente_id),
v AS (SELECT * FROM f WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31')
SELECT count(*) AS n_lignes_apres_jointure, count(v.vente_id) AS n_vente_id_non_null,
  count(DISTINCT v.vente_id) AS n_distinct_vente_id,
  sum(v.mv) AS ca_avant_retours, sum(COALESCE(ret.remb,0)) AS remboursements_lies,
  sum(v.mv) - sum(COALESCE(ret.remb,0)) AS ca_net
FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id;
```

### B13 — `[base]` Par année

```sql
-- B13 [base] : même CTE que B10, puis
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes
),
d AS (SELECT DISTINCT * FROM raw),
f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d),
ret AS (SELECT vente_id, sum(montant_rembourse) AS remb FROM retours GROUP BY vente_id),
v AS (SELECT * FROM f WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31')
SELECT year(v.dt) AS annee, count(*) AS n_ventes_retenues,
  sum(v.mv) AS ca_avant_retours, sum(COALESCE(ret.remb,0)) AS remboursements_lies,
  sum(v.mv) - sum(COALESCE(ret.remb,0)) AS ca_net
FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id
GROUP BY 1 ORDER BY 1;
```

### B14a — `[base]` Par mois de la vente retenue

```sql
-- B14a [base] : même CTE que B10, puis
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes
),
d AS (SELECT DISTINCT * FROM raw),
f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d),
ret AS (SELECT vente_id, sum(montant_rembourse) AS remb FROM retours GROUP BY vente_id),
v AS (SELECT * FROM f WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31')
SELECT strftime(v.dt,'%Y-%m') AS mois, count(*) AS n_ventes_retenues,
  sum(v.mv) AS ca_avant_retours, sum(COALESCE(ret.remb,0)) AS remboursements_lies,
  sum(v.mv) - sum(COALESCE(ret.remb,0)) AS ca_net
FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id
GROUP BY 1 ORDER BY 1;
```

### B14b — `[base]` Contrôle mois

```sql
-- contrôle mois [base] : même CTE que B10 (sans ret), puis
WITH raw AS (
  SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes
),
d AS (SELECT DISTINCT * FROM raw),
f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
    TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d),
v AS (SELECT * FROM f WHERE is_livree AND dt IS NOT NULL
    AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31')
SELECT count(DISTINCT strftime(dt,'%Y-%m')) AS nb_mois_avec_ventes,
  min(dt) AS min_date_vente, max(dt) AS max_date_vente,
  (SELECT count(DISTINCT strftime(date,'%Y-%m')) FROM dates
   WHERE date BETWEEN DATE '2024-01-01' AND DATE '2025-12-31') AS nb_mois_calendrier_periode
FROM v;
```
