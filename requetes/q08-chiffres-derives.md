# Q08 — Chiffres dérivés du rapport : paid search = 80,4 % du coût pour 8,2 % du résultat ; les retours Ordinateurs pèsent 18,2 % de la baisse de marge

**Source** — `[base]` uniquement : `duckdb -readonly -markdown donnees/pixelshope_ia.duckdb < requete.sql`. Aucune écriture dans `donnees/`. Toutes les règles de `contexte.md` sont appliquées : `SELECT DISTINCT`, statut `livree`, période du 2024-01-01 au 2025-12-31, retours additionnés par `vente_id` avant la jointure, périmètre d'acquisition corrigé de q05.

**La question** — Quels chiffres dérivés, absents de q02, q05 et q07, justifient les constats et les recommandations du rapport final ?

**La requête** — Trois blocs indépendants, reproduits en entier.

```sql
-- D01 [base] évolution 2024 → 2025 du CA avant retours et du CA net de retours
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes),
d AS (SELECT DISTINCT * FROM raw),
v AS (SELECT *, TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d
      WHERE strip_accents(lower(trim(statut))) = 'livree'),
r AS (SELECT * FROM v WHERE dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'),
ret AS (SELECT vente_id, sum(montant_rembourse) AS remb FROM retours GROUP BY vente_id),
a AS (SELECT year(r.dt) AS annee, sum(r.mv) AS ca_avant, sum(r.mv) - sum(COALESCE(ret.remb,0)) AS ca_net
      FROM r LEFT JOIN ret ON r.vente_id = ret.vente_id GROUP BY 1)
SELECT round(a24.ca_avant, 2) AS ca_avant_2024, round(a25.ca_avant, 2) AS ca_avant_2025,
  round(100 * (a25.ca_avant / a24.ca_avant - 1), 1) AS evol_ca_avant_pct,
  round(a24.ca_net, 2) AS ca_net_2024, round(a25.ca_net, 2) AS ca_net_2025,
  round(100 * (a25.ca_net / a24.ca_net - 1), 1) AS evol_ca_net_pct
FROM a a24, a a25 WHERE a24.annee = 2024 AND a25.annee = 2025;
```

```sql
-- D02 [base] part de chaque source dans le coût d'acquisition et dans le résultat après acquisition (périmètre corrigé de q05)
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes),
d AS (SELECT DISTINCT * FROM raw),
fv AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
         TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' AS date_valide FROM d),
ret AS (SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout_trait FROM retours GROUP BY vente_id),
cmd AS (SELECT v.commande_id, sum(v.mv - v.cout_total - COALESCE(ret.remb,0) - COALESCE(ret.cout_trait,0)) AS marge_apres
        FROM fv v LEFT JOIN ret ON v.vente_id = ret.vente_id WHERE v.is_livree AND v.date_valide GROUP BY 1),
perim AS (SELECT DISTINCT commande_id FROM fv WHERE date_valide),
s AS (SELECT lower(trim(a.source)) AS source_norm, sum(a.cout_acquisition) AS cout_acq,
        sum(COALESCE(c.marge_apres,0)) - sum(a.cout_acquisition) AS resultat
      FROM acquisition a JOIN perim p ON a.commande_id = p.commande_id
      LEFT JOIN cmd c ON a.commande_id = c.commande_id GROUP BY 1)
SELECT source_norm, round(cout_acq, 2) AS cout_acquisition, round(resultat, 2) AS resultat_apres_acq,
  round(100 * cout_acq / sum(cout_acq) OVER (), 1) AS part_cout_pct,
  round(100 * resultat / sum(resultat) OVER (), 1) AS part_resultat_pct
FROM s ORDER BY cout_acq DESC, source_norm;
```

```sql
-- D03 [base] poids des retours Ordinateurs dans la baisse de marge, et marge finale si ces retours n'existaient pas
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes),
d AS (SELECT DISTINCT * FROM raw),
v AS (SELECT * FROM d WHERE strip_accents(lower(trim(statut))) = 'livree'
        AND TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'),
ret AS (SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout_trait FROM retours GROUP BY vente_id),
x AS (SELECT v.mv, v.cout_total, trim(p.categorie) = 'Ordinateurs' AS ordi,
        COALESCE(r.remb,0) AS remb, COALESCE(r.cout_trait,0) AS cout_trait
      FROM v JOIN produits p ON v.produit_key = p.produit_key LEFT JOIN ret r ON v.vente_id = r.vente_id),
t AS (SELECT sum(mv) AS ca_avant, sum(cout_total) AS cout, sum(remb) AS remb, sum(cout_trait) AS frais,
        sum(remb) FILTER (WHERE ordi) AS remb_ordi, sum(cout_trait) FILTER (WHERE ordi) AS frais_ordi FROM x)
SELECT round(remb + frais, 2) AS effet_total_retours_sur_marge,
  round(remb_ordi + frais_ordi, 2) AS effet_retours_ordinateurs,
  round(100 * (remb_ordi + frais_ordi) / (remb + frais), 1) AS part_ordinateurs_pct,
  round(100 * (ca_avant - cout - remb - frais) / (ca_avant - remb), 2) AS taux_marge_finale_pct,
  round(100 * (ca_avant - cout - (remb - remb_ordi) - (frais - frais_ordi)) / (ca_avant - (remb - remb_ordi)), 2) AS taux_marge_finale_sans_retours_ordi_pct,
  round(100 * (ca_avant - cout - (remb - remb_ordi) - (frais - frais_ordi)) / (ca_avant - (remb - remb_ordi))
      - 100 * (ca_avant - cout - remb - frais) / (ca_avant - remb), 2) AS gain_points
FROM t;
```

**Le résultat**

### D01 — Évolution 2024 → 2025

| | 2024 | 2025 | Évolution |
|---|---:|---:|---:|
| CA avant retours | 395 588,50 € | 478 651,66 € | **+21,0 %** |
| CA net de retours | 359 222,35 € | 432 637,63 € | **+20,4 %** |

### D02 — Part de chaque source dans le coût et dans le résultat après acquisition

| Source | Coût d'acquisition | Part du coût | Résultat après acquisition | Part du résultat |
|---|---:|---:|---:|---:|
| paid_search | 25 732,95 € | **80,4 %** | 13 486,00 € | **8,2 %** |
| affiliation | 3 791,46 € | 11,8 % | 7 504,25 € | 4,5 % |
| social | 2 350,43 € | 7,3 % | 17 385,74 € | 10,5 % |
| email | 151,18 € | **0,5 %** | 65 117,69 € | **39,4 %** |
| direct | 0,00 € | 0,0 % | 28 807,11 € | 17,4 % |
| organique | 0,00 € | 0,0 % | 32 939,92 € | 19,9 % |

### D03 — Poids des retours Ordinateurs dans la marge

| Indicateur | Valeur |
|---|---:|
| Baisse de marge due à tous les retours (remboursements + frais de traitement) | 87 905,74 € |
| dont retours Ordinateurs | 15 968,89 € |
| **Part des Ordinateurs dans cette baisse** | **18,2 %** |
| Marge finale (après tous les effets des retours), en % du CA net | 24,91 % |
| **Même taux si les retours Ordinateurs n'existaient pas** | **26,40 %** |
| Gain | **+1,49 point** |

**La lecture**
- Le CA avant retours progresse de 21,0 % et le CA net de retours de 20,4 % entre 2024 et 2025 : les retours augmentent un peu plus vite que les ventes.
- paid_search concentre 80,4 % du coût d'acquisition pour 8,2 % du résultat. L'email ne coûte que 0,5 % du budget et apporte 39,4 % du résultat.
- Les retours Ordinateurs expliquent 18,2 % de la baisse de marge due aux retours. Sans eux, la marge finale passerait de 24,91 % à 26,40 % du CA net. C'est un plafond théorique : supprimer tous ces retours n'est pas réaliste.

**La vérification**
- D01 : les quatre montants annuels sont égaux à q02 (B13) et q03 (C04).
- D02 : coûts et résultats par source égaux à q05 (`K01`). Les sommes donnent 32 026,02 € et 165 240,71 €, comme le total de q05.
- D03 : 87 905,74 € = 82 380,18 € + 5 525,56 € (q04) ; 15 968,89 € = 15 873,75 € + 95,14 € (q07, Ordinateurs). Le taux de 24,91 % est celui de q04.
- Base en lecture seule ; `donnees/` non modifié.

**L'impact** — Aucune correction : ce fichier ne fait que dériver des chiffres déjà établis, pour que chaque chiffre du rapport ait sa requête.

**Hypothèse à garder en tête** — D03 compare deux scénarios « toutes choses égales par ailleurs » : sans les retours Ordinateurs, on suppose que le coût des articles retournés reste perdu (hypothèse prudente de `contexte.md`). Ce n'est pas une prévision.

---

## Compléments demandés par le challenger

**Source** — `[base]` uniquement : `duckdb -readonly -markdown donnees/pixelshope_ia.duckdb < requete.sql`. Aucune écriture dans `donnees/`. Mêmes règles que plus haut : `SELECT DISTINCT`, statut `livree`, période du 2024-01-01 au 2025-12-31, retours additionnés par `vente_id` avant la jointure, périmètre d'acquisition corrigé de q05.

**La question**
- **A.** Les retours des ventes de fin 2025 sont-ils tous connus ? Quel CA avant retours peut encore voir son CA net baisser ?
- **B.** Que pèsent les sources sans coût dans le résultat après acquisition, et quel est le résultat par euro des seules sources payantes ?
- **C.** Sur combien de lignes de vente repose le taux de remboursement des Ordinateurs, année par année ?

**La requête**

```sql
-- E01 [base] délai vente → retour sur les ventes retenues, et dernier retour du fichier
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes),
d AS (SELECT DISTINCT * FROM raw),
v AS (SELECT *, CAST(TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS DATE) AS dt FROM d
      WHERE strip_accents(lower(trim(statut))) = 'livree'
        AND TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'),
rv AS (SELECT r.vente_id, r.date_retour, v.dt, date_diff('day', v.dt, r.date_retour) AS delai_j
       FROM retours r JOIN v ON r.vente_id = v.vente_id)
SELECT count(*) AS n_retours_lies,
  min(delai_j) AS delai_min_j, median(delai_j) AS delai_median_j,
  quantile_cont(delai_j, 0.9) AS delai_p90_j, max(delai_j) AS delai_max_j,
  count(*) FILTER (WHERE delai_j < 0) AS n_delai_negatif,
  (SELECT max(date_retour) FROM retours) AS dernier_retour_fichier,
  max(date_retour) AS dernier_retour_ventes_retenues
FROM rv;
```

```sql
-- E02 [base] ventes dont la fenêtre de retour (délai max observé) dépasse le dernier retour du fichier
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes),
d AS (SELECT DISTINCT * FROM raw),
v AS (SELECT *, CAST(TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS DATE) AS dt FROM d
      WHERE strip_accents(lower(trim(statut))) = 'livree'
        AND TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'),
ret AS (SELECT vente_id, sum(montant_rembourse) AS remb FROM retours GROUP BY vente_id),
rv AS (SELECT date_diff('day', v.dt, r.date_retour) AS delai_j FROM retours r JOIN v ON r.vente_id = v.vente_id),
p AS (SELECT (SELECT max(date_retour) FROM retours) AS dernier_retour, (SELECT max(delai_j) FROM rv) AS delai_max),
x AS (SELECT v.*, COALESCE(ret.remb,0) AS remb, (v.dt > p.dernier_retour - p.delai_max * INTERVAL 1 DAY) AS fenetre_incomplete
      FROM v CROSS JOIN p LEFT JOIN ret ON v.vente_id = ret.vente_id)
SELECT min(dt) FILTER (WHERE fenetre_incomplete) AS premiere_date_incomplete,
  max(dt) FILTER (WHERE fenetre_incomplete) AS derniere_date_incomplete,
  count(*) FILTER (WHERE fenetre_incomplete) AS lignes_concernees,
  round(sum(mv) FILTER (WHERE fenetre_incomplete), 2) AS ca_avant_concerne,
  round(sum(remb) FILTER (WHERE fenetre_incomplete), 2) AS remb_deja_observes,
  round(100 * sum(remb) FILTER (WHERE fenetre_incomplete) / sum(mv) FILTER (WHERE fenetre_incomplete), 2) AS pct_rembourse_observe,
  round(100 * sum(remb) FILTER (WHERE year(dt) = 2025 AND NOT fenetre_incomplete) / sum(mv) FILTER (WHERE year(dt) = 2025 AND NOT fenetre_incomplete), 2) AS pct_rembourse_reste_2025,
  round(100 * sum(mv) FILTER (WHERE fenetre_incomplete) / sum(mv) FILTER (WHERE year(dt) = 2025), 2) AS pct_ca_avant_2025,
  round(sum(mv) FILTER (WHERE year(dt) = 2025), 2) AS ca_avant_2025_controle_q02,
  round(sum(mv) - sum(remb), 2) AS ca_net_total_controle_q02
FROM x;
```

```sql
-- E03 [base] résultat après acquisition : sources sans coût vs sources payantes (périmètre corrigé de q05)
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes),
d AS (SELECT DISTINCT * FROM raw),
fv AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree,
         TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' AS date_valide FROM d),
ret AS (SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout_trait FROM retours GROUP BY vente_id),
cmd AS (SELECT v.commande_id, sum(v.mv - v.cout_total - COALESCE(ret.remb,0) - COALESCE(ret.cout_trait,0)) AS marge_apres
        FROM fv v LEFT JOIN ret ON v.vente_id = ret.vente_id WHERE v.is_livree AND v.date_valide GROUP BY 1),
perim AS (SELECT DISTINCT commande_id FROM fv WHERE date_valide),
s AS (SELECT lower(trim(a.source)) AS source_norm, sum(a.cout_acquisition) AS cout_acq,
        sum(COALESCE(c.marge_apres,0)) - sum(a.cout_acquisition) AS resultat
      FROM acquisition a JOIN perim p ON a.commande_id = p.commande_id
      LEFT JOIN cmd c ON a.commande_id = c.commande_id GROUP BY 1),
g AS (SELECT CASE WHEN sum(cout_acq) OVER (PARTITION BY source_norm) = 0 THEN 'sans_cout' ELSE 'payantes' END AS groupe, * FROM s)
SELECT COALESCE(groupe, 'TOTAL') AS groupe, string_agg(source_norm, ', ' ORDER BY source_norm) AS sources,
  round(sum(cout_acq), 2) AS cout_acquisition, round(sum(resultat), 2) AS resultat_apres_acq,
  round(sum(resultat) / NULLIF(sum(cout_acq), 0), 2) AS resultat_par_euro
FROM g GROUP BY ROLLUP (groupe) ORDER BY groupe NULLS LAST;
```

```sql
-- E04 [base] lignes de vente retenues d'Ordinateurs par année
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes),
d AS (SELECT DISTINCT * FROM raw),
v AS (SELECT *, CAST(TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS DATE) AS dt FROM d
      WHERE strip_accents(lower(trim(statut))) = 'livree'
        AND TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'),
ret AS (SELECT vente_id, sum(montant_rembourse) AS remb, count(*) AS n_retours FROM retours GROUP BY vente_id)
SELECT COALESCE(CAST(year(v.dt) AS VARCHAR), 'TOTAL') AS annee, count(*) AS lignes_retenues,
  sum(COALESCE(ret.n_retours,0)) AS n_retours, round(sum(v.mv), 2) AS ca_avant_retours,
  round(sum(COALESCE(ret.remb,0)), 2) AS remboursements,
  round(100 * sum(COALESCE(ret.remb,0)) / sum(v.mv), 2) AS pct_ca_rembourse
FROM v JOIN produits p ON v.produit_key = p.produit_key LEFT JOIN ret ON v.vente_id = ret.vente_id
WHERE trim(p.categorie) = 'Ordinateurs'
GROUP BY ROLLUP (year(v.dt)) ORDER BY annee;
```

**Le résultat**

### A — Délai entre la vente et le retour (`E01`), et ventes de fin 2025 à surveiller (`E02`)

| Indicateur | Valeur |
|---|---:|
| Retours liés aux ventes retenues | 851 |
| Délai minimum | 3 jours |
| Délai médian | 12 jours |
| 90 % des retours arrivent en moins de | 19 jours |
| Délai maximum | 21 jours |
| Retours datés avant leur vente | 0 |
| Dernier retour présent dans `retours` | **2026-01-18** |

Une vente datée après le 2026-01-18 − 21 jours = 2025-12-28 n'a pas encore eu les 21 jours de délai maximum observé. **Les retours peuvent donc être incomplets pour les ventes du 29 au 31 décembre 2025.**

| Ventes du 2025-12-29 au 2025-12-31 | Valeur |
|---|---:|
| Lignes de vente retenues | 65 |
| CA avant retours concerné | **8 644,98 €** |
| soit, en part du CA avant retours 2025 | 1,81 % |
| Remboursements déjà connus | 280,83 € |
| Taux de remboursement observé sur ces 3 jours | 3,25 % |
| Taux de remboursement du reste de 2025 | 9,73 % |

### B — Sources sans coût et sources payantes (`E03`)

| Groupe | Sources | Coût d'acquisition | Résultat après acquisition | Résultat par euro |
|---|---|---:|---:|---:|
| Sources sans coût | direct, organique | 0,00 € | **61 747,03 €** | non calculable |
| **Sources payantes** | affiliation, email, paid_search, social | 32 026,02 € | 103 493,68 € | **3,23** |
| Total | 6 sources | 32 026,02 € | 165 240,71 € | 5,16 (indicatif seulement, non conforme à la règle de contexte.md, qui calcule ce ratio par source ; non utilisé dans le rapport — voir le ratio des seules sources payantes, 3,23 (E03 ci-dessus)) |

### C — Ordinateurs : lignes de vente retenues par année (`E04`)

| Année | Lignes retenues | Retours | CA avant retours | Remboursements | Part du CA remboursée |
|---|---:|---:|---:|---:|---:|
| 2024 | 28 | 5 | 26 866,02 € | 5 619,44 € | 20,92 % |
| 2025 | 52 | 9 | 55 062,65 € | 10 254,31 € | 18,62 % |
| **Total** | **80** | **14** | **81 928,67 €** | **15 873,75 €** | **19,38 %** |

**La lecture**
- **A.** Le risque sur le CA net 2025 est **limité mais réel** : seuls 8 644,98 € de CA avant retours (1,81 % du CA avant retours 2025) ont une fenêtre de retour encore ouverte. Leur taux de remboursement observé (3,25 %) est nettement sous celui du reste de 2025 (9,73 %), ce qui confirme que des retours manquent probablement. Le CA net 2025 (432 637,63 €) et la hausse de +20,4 % peuvent donc encore baisser légèrement. Ces chiffres ne permettent pas de dire de combien : aucune estimation n'est faite ici.
- **B.** Les sources sans coût (direct et organique) apportent 61 747,03 € du résultat après acquisition. Calculé sur les seules sources payantes, le résultat par euro est de **3,23**, et non 5,16 (indicatif seulement, non conforme à la règle de contexte.md, qui calcule ce ratio par source ; non utilisé dans le rapport — voir le ratio des seules sources payantes, 3,23 (E03 ci-dessus)) : ce dernier chiffre mêle des sources qui ne coûtent rien.
- **C.** Le taux de remboursement des Ordinateurs repose sur 28 lignes de vente en 2024 et 52 en 2025, soit 5 et 9 retours. Il reste proche d'une année à l'autre (20,92 % puis 18,62 %), mais chaque retour pèse lourd : un suivi trimestriel serait très instable.

**La vérification**
- **A.** 851 retours liés, comme dans q04 et q07. Le CA avant retours 2025 (478 651,66 €) et le CA net total (791 859,98 €) recalculés dans `E02` sont égaux à q02. Aucun délai négatif.
- **B.** 61 747,03 € = 28 807,11 € (direct) + 32 939,92 € (organique) de q05. 103 493,68 € + 61 747,03 € = 165 240,71 €, et 32 026,02 € de coût : les deux totaux sont égaux à q05 (`K01`).
- **C.** Total de 80 lignes, 14 retours, 81 928,67 € de CA avant retours et 15 873,75 € de remboursements, égal à la ligne Ordinateurs de q07 (`R01`). 28 + 52 = 80.

**L'impact** — Aucune correction de chiffre publié. Trois précisions à reporter dans le rapport :
- le CA net 2025 et sa hausse de +20,4 % sont provisoires pour 8 644,98 € de CA avant retours (ventes du 29 au 31 décembre 2025) ;
- le résultat par euro des sources payantes est de 3,23, et non 5,16 (indicatif seulement, non conforme à la règle de contexte.md, qui calcule ce ratio par source ; non utilisé dans le rapport — voir le ratio des seules sources payantes, 3,23 (E03 ci-dessus)) ;
- le taux de remboursement des Ordinateurs repose sur 28 puis 52 lignes de vente.

**Limite** — Le délai maximum de 21 jours est celui **observé** dans les données. Rien ne garantit qu'un retour plus tardif soit impossible, et on ne sait pas jusqu'à quelle date le fichier `retours` a été extrait. Le 2026-01-18 est seulement la date du dernier retour présent.

**Suite donnée :** Laissé ouvert, et écrit comme tel dans contexte.md, « Ce que nous ne savons pas », point « délai de retour de 21 jours ».
