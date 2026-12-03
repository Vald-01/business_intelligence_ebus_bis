# Q07 — Les Ordinateurs perdent 19,4 % de leur CA en remboursements (14 retours seulement) ; les retours coûtent 9,4 % du CA retenu

**Source** — `[base]` uniquement : `duckdb -readonly -markdown donnees/pixelshope_ia.duckdb < requete.sql` (tables `ventes`, `retours`, `produits`). Aucune écriture dans `donnees/`.

**La question** — Sur les ventes retenues, combien de retours, de remboursements et de frais de traitement par catégorie de produit, puis par motif ? Quelle part du CA avant retours les remboursements représentent-ils dans chaque catégorie ? Quels motifs pèsent dans la catégorie la plus touchée ?

**Règles appliquées** (`contexte.md`) : `SELECT DISTINCT` avant tout calcul ; statut `livree` normalisé ; dates valides du 2024-01-01 au 2025-12-31 (bornes incluses) ; `montant_vente` converti ; retours **additionnés par `vente_id` avant la jointure**, et tous ceux des ventes retenues sont déduits, quelle que soit la date du retour.

**La requête** — Le CTE commun ci-dessous sert de préfixe aux six requêtes `R00`–`R05` (on le colle devant chaque `SELECT`). Bloc principal : `R01`.

```sql
-- CTE commun [base]
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes),
d AS (SELECT DISTINCT * FROM raw),
v AS (SELECT * FROM d
      WHERE strip_accents(lower(trim(statut))) = 'livree'
        AND TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'),
-- retours additionnés par vente_id AVANT la jointure ; motif unique par vente_id contrôlé en R00
ret AS (SELECT vente_id, count(*) AS n_retours, sum(montant_rembourse) AS remb,
               sum(cout_traitement) AS cout_trait, any_value(trim(motif)) AS motif
        FROM retours GROUP BY vente_id),
vr AS (SELECT v.vente_id, v.mv, trim(p.categorie) AS categorie, r.motif,
              COALESCE(r.n_retours,0) AS n_retours, COALESCE(r.remb,0) AS remb, COALESCE(r.cout_trait,0) AS cout_trait
       FROM v LEFT JOIN produits p ON v.produit_key = p.produit_key
              LEFT JOIN ret r ON v.vente_id = r.vente_id)
```

```sql
-- R01 [base] retours par catégorie + part du CA avant retours remboursée
SELECT COALESCE(categorie, 'TOTAL') AS categorie,
  count(*) AS ventes_retenues, sum(n_retours) AS n_retours,
  round(100.0 * count(*) FILTER (WHERE n_retours > 0) / count(*), 2) AS pct_ventes_retournees,
  round(sum(mv), 2) AS ca_avant_retours, round(sum(remb), 2) AS remboursements,
  round(sum(cout_trait), 2) AS frais_traitement,
  round(100 * sum(remb) / sum(mv), 2) AS pct_ca_rembourse
FROM vr GROUP BY ROLLUP (categorie)
ORDER BY categorie IS NULL, pct_ca_rembourse DESC;
```

**Le résultat**

### Par catégorie (`R01`), triée par part du CA remboursée

| Catégorie | Ventes retenues | Retours | % ventes retournées | CA avant retours | Remboursements | Frais de traitement | **% du CA remboursé** |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ordinateurs | 80 | 14 | 17,50 % | 81 928,67 € | 15 873,75 € | 95,14 € | **19,38 %** |
| Accessoires high-tech | 1 250 | 183 | 14,64 % | 143 852,22 € | 19 014,62 € | 1 209,58 € | 13,22 % |
| Chaussures | 860 | 129 | 15,00 % | 106 888,43 € | 13 266,15 € | 847,95 € | 12,41 % |
| Vêtements | 1 936 | 253 | 13,07 % | 108 873,23 € | 12 341,56 € | 1 631,07 € | 11,34 % |
| Outdoor | 360 | 38 | 10,56 % | 54 013,16 € | 5 916,96 € | 244,17 € | 10,95 % |
| Fitness | 515 | 53 | 10,29 % | 44 115,31 € | 4 582,45 € | 335,84 € | 10,39 % |
| Décoration | 692 | 56 | 8,09 % | 49 917,14 € | 3 183,06 € | 368,81 € | 6,38 % |
| Beauté | 1 429 | 82 | 5,74 % | 73 484,25 € | 3 774,46 € | 515,12 € | 5,14 % |
| Cuisine | 677 | 39 | 5,76 % | 67 696,08 € | 3 003,08 € | 251,74 € | 4,44 % |
| Smartphones | 199 | 4 | 2,01 % | 143 471,67 € | 1 424,09 € | 26,14 € | 0,99 % |
| **Total** | **7 998** | **851** | **10,64 %** | **874 240,16 €** | **82 380,18 €** | **5 525,56 €** | **9,42 %** |

### Par motif (`R02`)

| Motif | Retours | Remboursements | Frais de traitement | Part des remboursements |
|---|---:|---:|---:|---:|
| changement_d_avis | 308 | 23 484,79 € | 2 023,70 € | 28,51 % |
| produit_defectueux | 126 | 22 527,92 € | 841,59 € | 27,35 % |
| ne_correspond_pas | 189 | 14 000,05 € | 1 203,91 € | 16,99 % |
| taille_inadaptee | 148 | 10 242,22 € | 947,97 € | 12,43 % |
| erreur_de_commande | 40 | 8 379,33 € | 254,11 € | 10,17 % |
| livraison_en_retard | 40 | 3 745,87 € | 254,28 € | 4,55 % |
| **Total** | **851** | **82 380,18 €** | **5 525,56 €** | **100 %** |

### Catégorie la plus touchée : détail des motifs (`R03`)

Le critère retenu est la **part du CA remboursée** (Ordinateurs). En **montant remboursé**, c'est Accessoires high-tech qui arrive en tête : il est détaillé aussi.

| Catégorie | Motif | Retours | Remboursements | Frais | Remboursement moyen |
|---|---|---:|---:|---:|---:|
| Ordinateurs | produit_defectueux | 8 | 10 026,16 € | 59,67 € | 1 253,27 € |
| Ordinateurs | erreur_de_commande | 6 | 5 847,59 € | 35,47 € | 974,60 € |
| **Ordinateurs** | **Total** | **14** | **15 873,75 €** | **95,14 €** | **1 133,84 €** |
| Accessoires high-tech | produit_defectueux | 95 | 10 187,63 € | 623,70 € | 107,24 € |
| Accessoires high-tech | changement_d_avis | 88 | 8 826,99 € | 585,88 € | 100,31 € |
| **Accessoires high-tech** | **Total** | **183** | **19 014,62 €** | **1 209,58 €** | **103,91 €** |

**La lecture**
- Les remboursements représentent **9,42 %** du CA avant retours. L'écart va de **0,99 %** (Smartphones) à **19,38 %** (Ordinateurs).
- **Ordinateurs** : 14 retours sur 80 ventes suffisent à rembourser près d'un cinquième du CA, parce que chaque retour vaut en moyenne 1 134 €. Seuls deux motifs apparaissent : `produit_defectueux` (8 retours, 63 % du montant) et `erreur_de_commande` (6). Avec si peu de retours, le taux est **fragile** : un ou deux retours de plus ou de moins le déplacent de plusieurs points.
- **Accessoires high-tech** : la catégorie la plus coûteuse en euros (19 014,62 €), avec beaucoup de petits retours (183, environ 104 € chacun). Ils viennent de `produit_defectueux` et de `changement_d_avis`.
- Tous produits confondus, `changement_d_avis` et `produit_defectueux` pèsent chacun environ 28 % des remboursements. Le défaut produit concentre les gros montants (179 € par retour, contre 76 € pour un changement d'avis).
- Les frais de traitement suivent le **nombre** de retours, pas leur valeur : Vêtements porte les frais les plus élevés (1 631,07 €), Ordinateurs seulement 95,14 €.

**La vérification**

```sql
-- R00 [base] contrôles : granularité des retours, jointures, clés orphelines, témoins q04
SELECT (SELECT count(*) FROM retours) AS n_retours_fichier,
  (SELECT count(DISTINCT vente_id) FROM retours) AS n_vente_id_retournees,
  (SELECT count(*) FROM (SELECT vente_id FROM retours GROUP BY 1 HAVING count(DISTINCT trim(motif)) > 1)) AS n_vente_id_multi_motifs,
  (SELECT count(DISTINCT categorie) FROM produits) AS n_categories_brutes,
  (SELECT count(DISTINCT trim(categorie)) FROM produits) AS n_categories_trim,
  (SELECT count(*) FROM v) AS n_ventes_retenues,
  count(*) AS n_lignes_apres_jointures,
  count(DISTINCT vente_id) AS n_vente_id_apres_jointures,
  count(*) FILTER (WHERE categorie IS NULL) AS n_produit_orphelin,
  sum(n_retours) AS n_retours_lies, sum(remb) AS remb_lies, sum(cout_trait) AS frais_lies,
  round(sum(remb) - 82380.18, 2) AS ecart_remb_q04, round(sum(cout_trait) - 5525.56, 2) AS ecart_frais_q04
FROM vr;
-- → 863 | 863 | 0 | 10 | 10 | 7998 | 7998 | 7998 | 0 | 851 | 82380.18 | 5525.56 | 0.0 | 0.0
```

- **Totaux q04 retrouvés** : 82 380,18 € remboursés et 5 525,56 € de frais, écart **0,00 €** sur les deux. Ils sont aussi égaux à la ligne Total de `R01` et de `R02`.
- **Pas de multiplication** : 7 998 lignes après les deux jointures, soit 7 998 `vente_id` distincts. Aucun produit orphelin. 10 catégories, sans variante d'espaces.
- **Motif par vente** : chaque `vente_id` retournée n'a qu'un retour et qu'un motif (863 retours = 863 `vente_id`, 0 vente à plusieurs motifs). Garder le motif après l'agrégation par `vente_id` ne perd donc aucune information.
- **Périmètre** : 863 retours dans le fichier, dont 851 liés aux ventes retenues. Les 12 autres (1 077,43 € et 79,38 €, cf. q04) portent sur des ventes exclues et ne sont pas comptés.
- **Cohérence** (`R04`) : aucun remboursement ne dépasse le montant de sa vente (ratio maximum 1,0).
- **Détail** : les sous-totaux de `R03` (14 / 15 873,75 € et 183 / 19 014,62 €) sont égaux aux lignes correspondantes de `R01`.

```sql
-- R02 [base] retours par motif (ventes retenues)
SELECT COALESCE(motif, 'TOTAL') AS motif, sum(n_retours) AS n_retours,
  round(sum(remb), 2) AS remboursements, round(sum(cout_trait), 2) AS frais_traitement,
  round(100 * sum(remb) / (SELECT sum(remb) FROM vr), 2) AS pct_remboursements
FROM vr WHERE n_retours > 0 GROUP BY ROLLUP (motif)
ORDER BY motif IS NULL, remboursements DESC;

-- R03 [base] motifs dans les deux catégories les plus touchées
SELECT categorie, COALESCE(motif, 'TOTAL') AS motif, sum(n_retours) AS n_retours,
  round(sum(remb), 2) AS remboursements, round(sum(cout_trait), 2) AS frais_traitement,
  round(sum(remb) / sum(n_retours), 2) AS remb_moyen_par_retour
FROM vr WHERE n_retours > 0 AND categorie IN ('Ordinateurs', 'Accessoires high-tech')
GROUP BY categorie, ROLLUP (motif)
ORDER BY categorie DESC, motif IS NULL, n_retours DESC, remboursements DESC;

-- R04 [base] cohérence : remboursement > montant de la vente ?
SELECT count(*) FILTER (WHERE n_retours > 0) AS ventes_retournees,
  count(*) FILTER (WHERE remb > mv + 0.005) AS n_remb_superieur_vente,
  round(max(remb / NULLIF(mv,0)), 4) AS ratio_max_remb_sur_vente
FROM vr;
-- → 851 | 0 | 1.0

-- R05 [base] motifs présents par catégorie
SELECT categorie, count(DISTINCT motif) AS n_motifs,
  string_agg(motif || ' (' || n_retours || ')', ', ' ORDER BY motif) AS motifs
FROM (SELECT categorie, motif, sum(n_retours) AS n_retours FROM vr WHERE n_retours > 0 GROUP BY 1, 2)
GROUP BY 1 ORDER BY 1;
```

**L'impact** — Aucune correction : les totaux sont ceux de q04. À signaler (`R05`) : la répartition des motifs est très tranchée selon la catégorie.
- Smartphones : 1 seul motif (`ne_correspond_pas`).
- Ordinateurs, Accessoires high-tech et Beauté : 2 motifs chacun.
- Cuisine, Décoration, Fitness et Outdoor : les 6 motifs.
- `taille_inadaptee` n'apparaît que dans Chaussures, Vêtements et ces quatre dernières catégories.

Ce profil peut refléter la réalité, ou un jeu de données construit. Il faut en tenir compte avant de conclure sur les causes de retour par catégorie.

**Règles manquantes / à valider**
1. « Catégorie la plus touchée » : le critère retenu est la part du CA remboursée. Le métier peut préférer le montant remboursé (→ Accessoires high-tech) ou le nombre de retours (→ Vêtements, 253).

   **Suite donnée :** Tranché : la catégorie la plus touchée est celle dont les remboursements représentent la plus grande part de son propre CA avant retours, contexte.md, « Les règles du métier », règle « Catégorie la plus touchée par les retours » ; ici, Ordinateurs.
2. Retours sur ventes exclues (12 retours, 1 077,43 €) : non comptés, comme dans q04.

   **Suite donnée :** Tranché : contexte.md, « Les règles du métier », règle « Retours ».
