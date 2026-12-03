# Q06 — Le tunnel du site perd 93 % des visiteurs avant le panier ; le web convertit 3,8 fois mieux que le mobile en 2024, 1,6 fois en 2025, mais les taux sont fixés d'avance

**Source** — `[CSV]` uniquement : `FROM 'donnees/trafic.csv'`, mois 2024-01 à 2025-12. Commande utilisée : `duckdb -markdown < requete.sql`. Aucune écriture dans `donnees/`.

**Périmètre et limites** (`contexte.md`)
- `trafic.csv` ne couvre **que le site** : le magasin et la place de marché n'y figurent pas.
- Ses `commandes` comprennent peut-être les commandes annulées. Elles ne sont donc **ni comparées au CA, ni rapprochées de `ventes`**.
- Les taux sont calculés **sur les sommes** (Σ numérateur / Σ dénominateur), pas comme une moyenne de taux mensuels. Cette convention n'est pas écrite dans `contexte.md` : elle est **à valider**.

  **Suite donnée :** Non tranché : aucune règle dans contexte.md ; convention appliquée dans q06 et dans le rapport, à écrire dans contexte.md, « Les règles du métier » si le groupe la valide.

**La question** — Par canal (web, mobile) et par année, puis sur les deux ans : combien de visites, d'ajouts au panier et de commandes, avec quels taux de passage ? Où le tunnel perd-il le plus, et combien de fois le web convertit-il mieux que le mobile ?

**La requête** — Bloc principal `T02`. Les contrôles `T01` et `T03`–`T06` sont reproduits en entier plus bas.

```sql
-- T02 [CSV] tunnel par canal × année, par canal sur 2 ans, et total site
WITH t AS (
  SELECT lower(trim(canal)) AS canal, left(mois, 4) AS annee, visites, ajouts_panier, commandes
  FROM 'donnees/trafic.csv'
  WHERE mois BETWEEN '2024-01' AND '2025-12'
)
SELECT COALESCE(canal, 'TOTAL site') AS canal, COALESCE(annee, '2024-2025') AS periode,
  sum(visites) AS visites, sum(ajouts_panier) AS ajouts_panier, sum(commandes) AS commandes,
  round(100.0 * sum(ajouts_panier) / sum(visites), 2) AS taux_visite_panier_pct,
  round(100.0 * sum(commandes) / sum(ajouts_panier), 2) AS taux_panier_commande_pct,
  round(100.0 * sum(commandes) / sum(visites), 2) AS taux_visite_commande_pct,
  round(100.0 * (1 - sum(ajouts_panier) / sum(visites)), 2) AS perte_visite_panier_pct,
  round(100.0 * (1 - sum(commandes) / sum(ajouts_panier)), 2) AS perte_panier_commande_pct
FROM t
GROUP BY GROUPING SETS ((canal, annee), (canal), (annee), ())
ORDER BY canal = 'TOTAL site', canal, annee NULLS LAST;
```

**Le résultat**

### Tunnel (`T02`)

| Canal | Période | Visites | Ajouts au panier | Commandes | Visite → panier | Panier → commande | Visite → commande |
|---|---|---:|---:|---:|---:|---:|---:|
| mobile | 2024 | 57 221 | 2 452 | 515 | 4,29 % | 21,00 % | 0,90 % |
| mobile | 2025 | 53 529 | 4 333 | 910 | 8,09 % | 21,00 % | 1,70 % |
| mobile | 2024-2025 | 110 750 | 6 785 | 1 425 | 6,13 % | 21,00 % | 1,29 % |
| web | 2024 | 24 471 | 2 600 | 832 | 10,62 % | 32,00 % | 3,40 % |
| web | 2025 | 28 185 | 2 379 | 761 | 8,44 % | 31,99 % | 2,70 % |
| web | 2024-2025 | 52 656 | 4 979 | 1 593 | 9,46 % | 31,99 % | 3,03 % |
| **Site** | 2024 | 81 692 | 5 052 | 1 347 | 6,18 % | 26,66 % | 1,65 % |
| **Site** | 2025 | 81 714 | 6 712 | 1 671 | 8,21 % | 24,90 % | 2,04 % |
| **Site** | **2024-2025** | **163 406** | **11 764** | **3 018** | **7,20 %** | **25,65 %** | **1,85 %** |

**Où le tunnel perd-il le plus ?** Entre la visite et le panier : **92,80 %** des visites n'aboutissent à aucun ajout au panier sur les deux ans, contre **74,35 %** des paniers qui ne deviennent pas une commande. C'est vrai pour chaque canal et chaque année (pertes visite → panier de 89,38 % à 95,71 %).

### Web contre mobile : combien de fois mieux (`T03`)

| Période | Visite → panier | Panier → commande | **Visite → commande** |
|---|---:|---:|---:|
| 2024 | 2,48 | 1,52 | **3,78** |
| 2025 | 1,04 | 1,52 | **1,59** |
| 2024-2025 | 1,54 | 1,52 | 2,35 |

L'écart se resserre en 2025 parce que le taux visite → panier du **mobile double** (4,29 % → 8,09 %) pendant que celui du web baisse (10,62 % → 8,44 %). En 2025, les deux canaux font presque jeu égal à l'entrée du tunnel. Le web garde son avantage au panier (32 % contre 21 %).

### Taux anormalement stables (`T04`–`T06`) — ⚠️ signalement

| Canal | Année | Visite → panier (min–max mensuel) | Panier → commande (min–max) | Visite → commande (min–max) |
|---|---|---|---|---|
| mobile | 2024 | 4,27 – 4,29 % | 20,96 – 21,05 % | 0,90 – 0,90 % |
| mobile | 2025 | 8,07 – 8,10 % | 20,98 – 21,05 % | 1,70 – 1,70 % |
| web | 2024 | 10,60 – 10,65 % | 31,91 – 32,10 % | 3,40 – 3,40 % |
| web | 2025 | 8,42 – 8,47 % | 31,90 – 32,07 % | 2,70 – 2,70 % |

- Pendant chaque année, les **trois taux sont constants mois après mois**, alors que les visites varient fortement (mobile : de 2 118 à 10 000 par mois, coefficient de variation 46 %). Le taux panier → commande vaut 21 % (mobile) ou 32 % (web) sur les **24 mois** (coefficient de variation 0,1 à 0,2 %). Les autres taux changent **d'un bloc en janvier 2025**, sans transition.
- `T06` le confirme pour **48 lignes sur 48** : `commandes = arrondi(ajouts_panier × 21 % ou 32 %)` et `visites = arrondi(commandes / taux visite → commande de l'année)`. Les petites variations mensuelles ne viennent que de l'arrondi à l'entier.
- **Lecture prudente** : ces chiffres se comportent comme des **valeurs calculées à partir de taux fixés**, pas comme une mesure du comportement des visiteurs. Ils peuvent décrire un ordre de grandeur, mais **pas une saisonnalité** ni l'effet d'une action mois par mois. La hausse du mobile en 2025 est une **marche**, dont l'origine est inconnue (changement de mesure, de définition, ou réel changement du site ?). **À faire confirmer par le propriétaire des données** avant de citer ces taux dans le livrable.

**La lecture**
- Le site convertit **1,85 %** des visites en commandes sur 2024-2025. Le gros de la perte se situe **avant le panier** (92,8 % des visites).
- Le web convertit **3,78 fois** mieux que le mobile en 2024 et **1,59 fois** en 2025. Le rapprochement vient du mobile à l'entrée du tunnel. Au panier, l'écart reste le même (×1,52).
- Ces taux sont fixés par canal et par année : il faut les présenter comme des **paramètres déclarés**, pas comme des mesures.

**La vérification**

- `T01` : 48 lignes, soit 48 couples mois × canal distincts sur 24 mois ; canaux bruts `mobile` et `web` sans espace ni variante ; 0 NULL, 0 ligne où `ajouts_panier > visites` ou `commandes > ajouts_panier`, 0 mois hors période.
- Additions : 57 221 + 53 529 = 110 750 ; 110 750 + 52 656 = 163 406 visites. 1 425 + 1 593 = 3 018 commandes. Les totaux de `T02` sont cohérents entre les niveaux canal × année, canal et site.
- Ratio recalculé à la main : 3,40 % / 0,90 % = 3,78 (2024) ; 2,70 % / 1,70 % = 1,59 (2025). Identique à `T03`.

```sql
-- T01 [CSV] contrôles de qualité
SELECT count(*) AS n_lignes,
  count(DISTINCT (mois, canal)) AS n_couples_mois_canal,
  count(DISTINCT mois) AS n_mois,
  string_agg(DISTINCT '[' || canal || ']', ' ') AS canaux_bruts,
  count(*) FILTER (WHERE visites IS NULL OR ajouts_panier IS NULL OR commandes IS NULL) AS n_null,
  count(*) FILTER (WHERE ajouts_panier > visites OR commandes > ajouts_panier) AS n_tunnel_incoherent,
  count(*) FILTER (WHERE mois NOT BETWEEN '2024-01' AND '2025-12') AS n_hors_periode
FROM 'donnees/trafic.csv';
-- → 48 | 48 | 24 | [mobile] [web] | 0 | 0 | 0
```

```sql
-- T03 [CSV] combien de fois le web convertit mieux que le mobile (taux sur sommes)
WITH t AS (
  SELECT lower(trim(canal)) AS canal, left(mois, 4) AS annee, visites, ajouts_panier, commandes
  FROM 'donnees/trafic.csv' WHERE mois BETWEEN '2024-01' AND '2025-12'
),
r AS (
  SELECT COALESCE(annee, '2024-2025') AS periode, canal,
    sum(ajouts_panier) / sum(visites) AS t_vp,
    sum(commandes) / sum(ajouts_panier) AS t_pc,
    sum(commandes) / sum(visites) AS t_vc
  FROM t GROUP BY GROUPING SETS ((annee, canal), (canal))
)
SELECT w.periode,
  round(w.t_vp / m.t_vp, 2) AS ratio_web_mobile_visite_panier,
  round(w.t_pc / m.t_pc, 2) AS ratio_web_mobile_panier_commande,
  round(w.t_vc / m.t_vc, 2) AS ratio_web_mobile_visite_commande
FROM r w JOIN r m ON w.periode = m.periode AND w.canal = 'web' AND m.canal = 'mobile'
ORDER BY 1;
```

```sql
-- T04 [CSV] dispersion des volumes et des taux mensuels sur 24 mois
WITH m AS (
  SELECT lower(trim(canal)) AS canal, mois, visites,
    ajouts_panier / visites AS t_vp, commandes / ajouts_panier AS t_pc, commandes / visites AS t_vc
  FROM 'donnees/trafic.csv' WHERE mois BETWEEN '2024-01' AND '2025-12'
)
SELECT canal, count(*) AS n_mois,
  min(visites) AS visites_min, max(visites) AS visites_max,
  round(100 * stddev_samp(visites) / avg(visites), 1) AS cv_visites_pct,
  round(100 * stddev_samp(t_vp) / avg(t_vp), 1) AS cv_vp_pct,
  round(100 * stddev_samp(t_pc) / avg(t_pc), 1) AS cv_pc_pct,
  round(100 * stddev_samp(t_vc) / avg(t_vc), 1) AS cv_vc_pct
FROM m GROUP BY 1 ORDER BY 1;
-- → mobile | 24 | 2 118 | 10 000 | 46,4 | 31,4 | 0,1 | 31,4
-- → web    | 24 | 1 370 |  3 852 | 28,6 | 11,7 | 0,2 | 11,7
--   (le CV de 31 % / 12 % sur visite→panier et visite→commande vient uniquement de la marche de janvier 2025)
```

```sql
-- T05 [CSV] min / max des taux mensuels par canal × année (→ tableau « Taux anormalement stables »)
WITH m AS (
  SELECT lower(trim(canal)) AS canal, left(mois, 4) AS annee, mois,
    ajouts_panier / visites AS t_vp, commandes / ajouts_panier AS t_pc, commandes / visites AS t_vc
  FROM 'donnees/trafic.csv' WHERE mois BETWEEN '2024-01' AND '2025-12'
)
SELECT canal, annee, count(*) AS n_mois,
  round(100 * min(t_vp), 2) AS vp_min_pct, round(100 * max(t_vp), 2) AS vp_max_pct,
  round(100 * min(t_pc), 2) AS pc_min_pct, round(100 * max(t_pc), 2) AS pc_max_pct,
  round(100 * min(t_vc), 2) AS vc_min_pct, round(100 * max(t_vc), 2) AS vc_max_pct
FROM m GROUP BY 1, 2 ORDER BY 1, 2;
```

```sql
-- T06 [CSV] les volumes se déduisent-ils de taux fixes par canal × année ?
WITH t AS (
  SELECT lower(trim(canal)) AS canal, left(mois, 4) AS annee, visites, ajouts_panier, commandes
  FROM 'donnees/trafic.csv' WHERE mois BETWEEN '2024-01' AND '2025-12'
),
p AS (  -- taux annuels arrondis lus dans T05
  SELECT * FROM (VALUES ('mobile','2024',0.21,0.009), ('mobile','2025',0.21,0.017),
                        ('web','2024',0.32,0.034),   ('web','2025',0.32,0.027)) v(canal, annee, t_pc, t_vc)
)
SELECT t.canal, t.annee, count(*) AS n_mois,
  count(*) FILTER (WHERE abs(t.commandes - t.ajouts_panier * p.t_pc) < 0.5) AS n_commandes_egal_arrondi_panier_x_taux,
  count(*) FILTER (WHERE abs(t.visites - t.commandes / p.t_vc) < 0.5) AS n_visites_egal_arrondi_commandes_div_taux
FROM t JOIN p USING (canal, annee) GROUP BY 1, 2 ORDER BY 1, 2;
-- → 12 / 12 / 12 sur chacune des 4 combinaisons canal × année, soit 48 lignes sur 48
```

**L'impact** — Aucune correction : le fichier est propre (`T01`). Le seul impact est sur l'**interprétation** : les taux sont déterministes par canal et par année. Les seules mesures exploitables sont les **volumes de visites** et le niveau des taux. Les variations mensuelles des taux ne veulent rien dire.

**Règles manquantes / à valider**
1. Taux calculés sur les sommes, et non comme une moyenne de taux mensuels : convention absente de `contexte.md`.

   **Suite donnée :** Non tranché : aucune règle dans contexte.md ; convention appliquée, à écrire dans contexte.md, « Les règles du métier » si le groupe la valide.
2. Les commandes de `trafic` incluent-elles les annulées ? Inconnu (`contexte.md`). Elles ne sont pas rapprochées de `ventes`.

   **Suite donnée :** Non tranché, et pas encore écrit dans contexte.md, « Ce que nous ne savons pas ». Appliqué : les commandes de trafic ne sont ni comparées au CA ni rapprochées de ventes (q06 et rapport).
3. Origine des taux fixes et de la marche de janvier 2025 : à demander au propriétaire des données.

   **Suite donnée :** Non tranché : question au propriétaire des données, pas encore écrite dans contexte.md, « Ce que nous ne savons pas ». Signalée dans le rapport (constat 5).
