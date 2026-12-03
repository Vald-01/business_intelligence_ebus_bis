# Q01 — Aucune ligne ne manque par rapport à la documentation ; 17 entrées documentées, dont 4 contrôles négatifs à 0 ligne et plusieurs éléments non applicables financièrement

**Source** — `[CSV]` : requêtes `FROM 'donnees/…csv'` (R01, R03 à R30, R34 à R58 sauf R53, avec les variantes R49b, R49c et R50b) ; R31 est fournie mais **sans résultat chiffré distinct, non utilisable comme preuve** ; `[base]` : requêtes `FROM …` sur `donnees/pixelshope_ia.duckdb` ouverte en `-readonly` (R02, R32, R33, R53). Aucune donnée personnelle brute n'est reproduite : seulement des comptages, des montants agrégés et des exemples de dates invalides.

**La question** — Manque-t-il des lignes par rapport à la documentation, et quelles anomalies appellent une règle ?

**La requête** — 61 identifiants de requêtes (R01 à R58, dont les variantes R49b, R49c et R50b), reproduits intégralement dans l'annexe SQL en fin de fichier. Chaque tableau ci-dessous cite l'identifiant de la requête qui a produit le chiffre ; R31 est exclu des preuves (fourni sans résultat chiffré distinct). `[CSV]` = `FROM 'donnees/xxx.csv'` ; `[base]` = `FROM xxx`. Aucune requête n'écrit dans `donnees/`. La requête de synthèse R01 est rappelée ici ; les autres sont renvoyées à l'annexe.

```sql
SELECT 'ventes' f, count(*) n, count(*)-8779 ecart FROM 'donnees/ventes.csv'
UNION ALL SELECT 'clients',count(*),count(*)-1200 FROM 'donnees/clients.csv'
UNION ALL SELECT 'produits',count(*),count(*)-100 FROM 'donnees/produits.csv'
UNION ALL SELECT 'canaux',count(*),count(*)-4 FROM 'donnees/canaux.csv'
UNION ALL SELECT 'dates',count(*),count(*)-731 FROM 'donnees/dates.csv'
UNION ALL SELECT 'acquisition',count(*),count(*)-4500 FROM 'donnees/acquisition.csv'
UNION ALL SELECT 'trafic',count(*),count(*)-48 FROM 'donnees/trafic.csv'
UNION ALL SELECT 'retours',count(*),count(*)-863 FROM 'donnees/retours.csv'
UNION ALL SELECT 'avis',count(*),count(*)-1224 FROM 'donnees/avis.csv';
```

**Le résultat**

### Synthèse par fichier

| Fichier | Lignes mesurées | Lignes LISEZ-MOI | Écart | Source | Requête |
|---|---:|---:|---:|---|---|
| `ventes.csv` | 8 779 | 8 779 | 0 | `[CSV]` | R01 |
| `clients.csv` | 1 200 | 1 200 | 0 | `[CSV]` | R01 |
| `produits.csv` | 100 | 100 | 0 | `[CSV]` | R01 |
| `canaux.csv` | 4 | 4 | 0 | `[CSV]` | R01 |
| `dates.csv` | 731 | 731 | 0 | `[CSV]` | R01 |
| `acquisition.csv` | 4 500 | 4 500 | 0 | `[CSV]` | R01 |
| `trafic.csv` | 48 | 48 | 0 | `[CSV]` | R01 |
| `retours.csv` | 863 | 863 | 0 | `[CSV]` | R01 |
| `avis.csv` | 1 224 | 1 224 | 0 | `[CSV]` | R01 |

Contrôle croisé base : mêmes comptages sur la base DuckDB en lecture seule (R02) — 0 écart sur les 9 fichiers.

### Expositions financières de référence — pas un CA

Ces sommes portent sur les 8 779 lignes, **y compris les statuts annulés** (486 `annulee` + 7 `Annulée` + 3 `ANNULEE`, 49 442,58 € de `mv` d'après R03) ; `contexte.md` ne définit ni le CA ni les statuts à inclure. Aucun CA n'est publié : ces montants sont des expositions brutes à rejouer après validation humaine.

| Référence | Valeur | Source | Requête |
|---|---:|---|---|
| `ventes` — lignes | 8 779 | `[CSV]` | R03 |
| `ventes` — `somme_montant_vente_cast` | 954 007,24 € | `[CSV]` | R03 |
| `ventes` — `somme_montant_brut` | 1 085 433,19 € | `[CSV]` | R03 |
| `ventes` — `somme_marge` | 312 318,03 € | `[CSV]` | R03 |
| `acquisition` — lignes | 4 500 | `[CSV]` | R18 |
| `acquisition` — `somme_cout_acquisition` | 32 265,51 € | `[CSV]` | R18 |
| `retours` — lignes | 863 | `[CSV]` | R22 |
| `retours` — `somme_montant_rembourse` | 83 457,61 € | `[CSV]` | R22 |
| `retours` — `somme_cout_traitement` | 5 604,94 € | `[CSV]` | R22 |

Cast de mesure utilisé pour `montant_vente` (diagnostic, pas une correction source) : `TRY_CAST(replace(replace(trim(CAST(montant_vente AS VARCHAR)),',','.'),' ','') AS DOUBLE)`.

### Tableau des anomalies

| ID | Fichier | Anomalie | Colonne/clé | Nb lignes | Exposition financière | Source | Requête |
|---|---|---|---|---:|---|---|---|
| A01 | `ventes` | **Type suspect / format mixte** : `montant_vente` stocké en `VARCHAR` (CSV et base). 130 valeurs contiennent une virgule décimale ; 0 non castables après normalisation de mesure, 0 espace, 0 symbole devise. Risque de calcul faux si cast implicite/naïf. R35 confirme `count(*)=8779`, `count(mv)=8779`, `mv_ecartes_cast=0`, `mv_null=0`, `mv_vide=0`, `mv_blanc=0` ; `montant_brut`, `cout_total`, `marge`, `quantite` ont 0 NULL. Cela lève le risque de perte silencieuse au cast, mais pas la validité métier des valeurs. Espaces externes 0, espaces internes après trim 0, espaces regex brut 0 (R43). | `montant_vente` | 130 | `mv_cast=12 718,20 €` ; `mb=14 447,74 €` ; `marge=4 670,52 €` (sur 954 007,24 € / 1 085 433,19 € / 312 318,03 €) | `[CSV]+[base]` | R04, R05, R06, R33, R35, R43 |
| A02 | `ventes` | **Doublons clé primaire implicite** : `vente_id` dupliqué. 172 lignes surnuméraires, 344 lignes appartenant à des clés dupliquées. Simulation de dédoublonnage `row_number() OVER (PARTITION BY vente_id ORDER BY commande_id)=1` (**simulation de dédoublonnage — non appliquée**). R44 : 172 paires `(vente_id, commande_id)` dupliquées sur 172, donc toutes les clés dupliquées sont des ex aequo ; le tri de R08 n'avait pas de départage métier. R08 et R45 donnent les mêmes totaux **au centime près** (R51 : deltas 0 €, −2,33×10⁻¹⁰ €, 0 €), mais R45 reste un second tirage arbitraire : `row_number() OVER ()` n'a pas d'ordre garanti et les 172 clés dupliquées sont toutes des ex aequo (R44). Ce n'est pas une validation métier du dédoublonnage. R08 et R45 restent des **simulations non canoniques tant que la règle de départage n'est pas arbitrée**. | `vente_id` | 344 (172 surnum.) | Avant exposition simulée : 8 779 / 954 007,24 € / 1 085 433,19 € / 312 318,03 €. Après exposition simulée (R08, R45) : 8 607 / 935 259,66 € / 1 064 049,12 € / 305 929,00 €. Écart potentiel : -172 / -18 747,58 € / -21 384,07 € / -6 389,03 € | `[CSV]+[base]` | R07, R08, R33, R44, R45, R51 |
| A03 | `ventes` | **Variantes de casse/accents observées** : valeurs observées `livree`, `annulee`, `Livrée`, `LIVREE`, `Annulée`, `ANNULEE`. 175 lignes avec casse/espace non normalisée ; 98 lignes hors codage observé (`livree`,`annulee`) après trim+lower. Les 98 lignes sont un **sous-ensemble strict** des 175 (98 = 91 `Livrée` + 7 `Annulée`). `contexte.md` ne définit aucun statut comme inclus ou exclu du CA. | `statut` | 175 (casse/espace) ; 98 (hors codage observé) | Casse/espace : `mv=23 653,87 €` ; `mb=27 114,59 €` ; `marge=7 022,09 €`. Hors codage observé : `mv=12 942,12 €` ; `mb=14 232,31 €` ; `marge=4 434,49 €`. Les expositions 23 653,87 € et 12 942,12 € **ne sont pas additives**. Distribution complète par statut : R03 | `[CSV]` | R03, R06 |
| A04 | `ventes` | **Date invalide** : `date_key` non parsable au format `YYYYMMDD` (ex. `20240230`, `20240431`, `20250631`). | `date_key` | 72 | `mv=6 967,64 €` ; `mb=8 078,49 €` ; `marge=2 137,90 €` | `[CSV]` | R09, R10 |
| A05 | `ventes` | **Date hors calendrier** : `date_key` au format `YYYYMMDD` valide mais absente de `dates.csv`. | `date_key` → `dates.date_key` | 59 | `mv=5 866,91 €` ; `mb=6 819,05 €` ; `marge=2 121,86 €` | `[CSV]` | R10 |
| A06 | `ventes` | **Clé orpheline client** : `client_key` sans correspondance dans `clients`. | `client_key` → `clients.client_key` | 132 | `mv=12 364,69 €` ; `mb=14 527,06 €` ; `marge=3 721,37 €` | `[CSV]` | R11 |
| A07 | `ventes` | Unité de remise mixte (fraction vs pourcentage) : remise est un taux ; 87 lignes stockent un pourcentage (>1, ex. 15,9) au lieu d'une fraction. L'ancien contrôle "remise > montant_brut" comparait un taux à un montant et doit être retiré. | `remise` | 87 | mv=10 945,05 € ; mb=13 604,73 € ; marge=2 402,34 € (totaux de référence : 954 007,24 € / 1 085 433,19 € / 312 318,03 €) | `[CSV]+[base]` | R52, R53, R54, R56, R57, R58 |
| A08 | `ventes` | **Incohérence arithmétique marge** : `abs(marge - (mv_cast - cout_total)) > 0,01` (tolérance 0,01 €). | `marge`, `montant_vente`, `cout_total` | 2 | `mv=235,70 €` ; `mb=269,36 €` ; `marge=-31,20 €` | `[CSV]` | R05, R06 |
| A09 | `ventes` | **Contrôles arithmétiques/formats complémentaires** : `remise < 0` = 0 ; `mv_cast > montant_brut+0,01` = 0 ; `abs(montant_brut - quantite*prix_unitaire) > 0,01` = 0 (tolérance 0,01 €) ; `quantite <= 0` = 0 ; `date_key` longueur != 8 = 0. | plusieurs | 0 | 0 € (contrôle négatif) | `[CSV]` | R05 |
| A10 | `clients` | **Valeurs manquantes** : `ville` NULL/vide. Aucune autre colonne NULL/vide détectée, `date_inscription` NULL = 0. | `ville` | 24 | Non applicable (table référentiel) | `[CSV]` | R12 |
| A11 | `clients` | **Casse/espaces catégoriels** : `segment` contient des espaces traînants (`particulier `, `pro `, `vip `). Normalisation lower+trim ramène à 3 valeurs (`particulier`, `pro`, `vip`). Espaces seuls 24, casse seule 0 (R41). | `segment` | 24 | Non applicable ; impact potentiel sur jointures/segments si non normalisé | `[CSV]` | R13, R14, R41 |
| A12 | `produits` | **Casse catégorielle** : toutes les `categorie` ont une majuscule initiale (100/100), donc `categorie <> lower(categorie)`. Casse seule 100/100, espaces seuls 0 (R40) ; à confirmer comme convention. | `categorie` | 100 | Non applicable ; impact potentiel sur agrégations par catégorie | `[CSV]` | R15, R16, R40 |
| A13 | `acquisition` | **Contrôles clés/qualité** : pas de doublon `commande_id`, pas de NULL/vide source, pas de coût négatif/null, pas de date_key invalide, pas d'orphelin vers `ventes.commande_id` ni `dates`. | `commande_id`, `source`, `cout_acquisition`, `date_key` | 0 | 0 € d'exposition d'anomalie ; 32 265,51 € = total de référence du coût d'acquisition sur 4 500 lignes (R18), non imputable à cette ligne sans anomalie | `[CSV]` | R17, R18, R19 |
| A14 | `trafic` | **Périmètre / vocabulaire non-FK** : `trafic.canal` contient `web,mobile` uniquement, tous présents dans `canaux`. `canaux` contient aussi `magasin,marketplace` absents de `trafic` — cohérent avec la règle `contexte.md` (« trafic = site uniquement »), **pas une FK orpheline**. R47/R48 sur 48 lignes : `mois_format_bad=0`, `canal_casse_espace=0`, `negatifs=0`, `ajouts_gt_visites=0`, `cmd_gt_ajouts=0`, doublons `(mois,canal)=0`. | `canal` | 0 | Non applicable ; risque d'interprétation si jointure assimilée à FK complète | `[CSV]` | R20, R21, R47, R48 |
| A15 | `retours` | **Dates hors calendrier** : `date_retour` (DATE) convertie en `YYYYMMDD` absente de `dates.date_key`. Pas d'orphelin `vente_id`, pas de quantité <=0, pas de `quantite_retournee > ventes.quantite`. Après `lower(trim(motif))`, `n_hors_vocab=0`, `remb_hors_vocab=0,00 €`, `cout_hors_vocab=0,00 €` (R50b) ; distribution normalisée : `changement_d_avis=314`, `ne_correspond_pas=190`, `taille_inadaptee=151`, `produit_defectueux=128`, `erreur_de_commande=40`, `livraison_en_retard=40` (R50). Ce contrôle porte sur le vocabulaire, pas sur l'exactitude sémantique du motif déclaré. NULL, =0 et <0 : tous 0 pour `montant_rembourse` et `cout_traitement` (R42). | `date_retour` → `dates` | 25 | 25 lignes : `remboursement=2 161,07 €`, `cout_traitement=158,94 €` (R37) ; complément 838 lignes dans calendrier = 81 296,54 € / 5 446,00 €. Les 83 457,61 € / 5 604,94 € restent le **total de référence des 863 retours**, pas l'exposition de l'anomalie. | `[CSV]` | R22, R23, R24, R25, R37, R42, R50, R50b |
| A16 | `avis` | **Dates hors calendrier** : `date_avis` absente de `dates.date_key`. Pas d'orphelin `vente_id` ni `produit_key`, pas de note hors 1–5, pas de NULL/vide commentaire. | `date_avis` → `dates` | 52 | Non applicable (pas de montant financier dans `avis`) | `[CSV]` | R26, R27, R28 |
| A17 | `ventes` | **Clés orphelines produit/canal** : aucun orphelin détecté vers `produits` et `canaux`. | `produit_key`, `canal_key` | 0 | 0 € | `[CSV]` | R29, R30 |

**Suite donnée :** Suites données au tableau : A01 → conversion `TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE)`, contexte.md, « Ce que nous avons appris », point « montant_vente stocké en texte » et contexte.md, « Les règles du métier », règle « montant_vente ». A02 → copies exactes retirées par `SELECT DISTINCT`, contexte.md, « Les règles du métier », règle « Doublons ». A03 → statuts normalisés, seul `livree` gardé, contexte.md, « Les règles du métier », règle « Statuts ». A04 et A05 → dates impossibles ou hors période exclues et chiffrées, contexte.md, « Les règles du métier », règle « Dates de vente impossibles ou hors période ». A06 → orphelins gardés dans le CA total, contexte.md, « Les règles du métier », règle « Clients introuvables ». A07 → remise normalisée (remise/100 si > 1), contexte.md, « Ce que nous avons appris », point « remise est un taux ». A08 → marge recalculée sans la colonne enregistrée, contexte.md, « Les règles du métier », règle « Marge ». A10, A11, A12, A16 → non tranché : aucune règle dans contexte.md ; sans effet sur les chiffres publiés (aucune analyse par ville, segment ou avis ; catégories regroupées telles quelles dans q07). A14 → trafic = site uniquement, contexte.md, « Les règles du métier », règle « trafic.csv ne concerne que le site ». A15 → retours déduits quelle que soit leur date, contexte.md, « Les règles du métier », règle « Retours ».

> **A07 — recoupement (R54, R55).** Les 5 anciennes lignes `remise > montant_brut` sont **5/5** dans les 87 lignes « pourcentage » (R54), 0 hors. Détail financier (R55) — les `vente_id` sont des identifiants techniques, pas des données personnelles :
>
> | `vente_id` | `remise_brut` | `remise_norm` | `mv` | `mv_calc_brut` (30,5 pris comme fraction) | `mv_calc_norm` |
> |---:|---:|---:|---:|---:|---:|
> | 320 | 30,5 | 0,305 | 15,17 € | −643,98 € | 15,17 € |
> | 4796 | 26,1 | 0,261 | 16,46 € | −559,23 € | 16,46 € |
> | 5851 | 37,4 | 0,374 | 9,19 € | −534,35 € | 9,19 € |
> | 5874 | 35,3 | 0,353 | 15,77 € | −836,23 € | 15,77 € |
> | 7175 | 33,3 | 0,333 | 15,58 € | −754,53 € | 15,58 € |
>
> Conclusion : A07 était un artefact de comparaison taux ↔ montant, pas une anomalie financière autonome.

### Répartition des statuts (R03, `[CSV]`)

`livree` 8 118 / 881 381,83 € ; `annulee` 486 / 48 971,54 € ; `Livrée` 91 / 12 558,52 € ; `LIVREE` 74 / 10 624,31 € ; `Annulée` 7 / 383,60 € ; `ANNULEE` 3 / 87,44 € (montants = `mv_cast`, pas un CA validé).

### Motifs `retours` normalisés (R50, `[CSV]`)

| Motif normalisé (`lower(trim(motif))`) | Lignes | Source | Requête |
|---|---:|---|---|
| `changement_d_avis` | 314 | `[CSV]` | R50 |
| `ne_correspond_pas` | 190 | `[CSV]` | R50 |
| `taille_inadaptee` | 151 | `[CSV]` | R50 |
| `produit_defectueux` | 128 | `[CSV]` | R50 |
| `erreur_de_commande` | 40 | `[CSV]` | R50 |
| `livraison_en_retard` | 40 | `[CSV]` | R50 |

Contrôle de vocabulaire (R50b) : `n_hors_vocab=0`, `remb_hors_vocab=0,00 €`, `cout_hors_vocab=0,00 €`. Ce contrôle porte sur le vocabulaire, pas sur l'exactitude sémantique du motif déclaré ; aucune donnée individuelle n'est reproduite.

**La lecture**

> ⚠️ `contexte.md` porte « Définition du chiffre d'affaires retenue : (règle pas encore écrite à ce moment-là) », « Période d'analyse : (règle pas encore écrite à ce moment-là) » et « Traitement des cas limites : (règle pas encore écrite à ce moment-là) ». **Aucun CA n'est publié ici ; ces montants sont des expositions brutes à rejouer après validation humaine.** L'impact est **conditionnel à la validation humaine de la règle**. Aucune définition de CA n'est choisie ; si le CA retenu est `Σ(montant_vente)` sur les lignes retenues après validation humaine des règles, l'impact devra être rejoué avec la règle validée.

**Suite donnée :** Les trois champs sont désormais remplis dans contexte.md, « Les règles du métier » : définition du CA (règle « Définition du chiffre d'affaires retenue »), période (règle « Période d'analyse »), cas limites (règle « Traitement des cas limites »). Le CA est calculé et publié dans q02.

- Aucune ligne ne manque par rapport à la documentation (0 écart avec le LISEZ-MOI en CSV comme en base). Les 17 entrées documentées comprennent 4 contrôles négatifs à 0 ligne et plusieurs éléments non applicables financièrement ; environ 11 entrées appellent réellement un arbitrage.
- Le typage reste le risque le plus structurant : `montant_vente` est `VARCHAR` **dans les deux voies** (R34, R32). R35 (`count(*)=8779`, `count(mv)=8779`, `mv_ecartes_cast=0`) lève le risque de perte silencieuse au cast, mais pas la validité métier des valeurs ; le cast de mesure ne corrige pas la source.
- Le doublon `vente_id` (344 lignes, 172 surnuméraires) reste une **simulation de dédoublonnage — non appliquée** (R08). R44 montre 172 paires `(vente_id, commande_id)` dupliquées sur 172 : toutes les clés dupliquées sont des ex aequo et le tri de R08 n'avait pas de départage métier. R08 et R45 donnent les mêmes totaux **au centime près** (R51 : deltas 0 €, −2,33×10⁻¹⁰ €, 0 €), mais R45 reste un second tirage arbitraire : `row_number() OVER ()` n'a pas d'ordre garanti et les 172 clés dupliquées sont toutes des ex aequo (R44). Ce n'est pas une validation métier du dédoublonnage. R08 et R45 restent des **simulations non canoniques** tant que la règle de départage n'est pas arbitrée. Les 6 911 lignes à `commande_id` multi-lignes sont, elles, normales au grain ligne/article.

  **Suite donnée :** Tranché : pas de départage par `row_number()`, on retire les copies exactes par `SELECT DISTINCT`, contexte.md, « Les règles du métier », règle « Doublons » ; les 172 doublons sont des copies exactes (contexte.md, « Ce que nous avons appris », point « les doublons de vente_id sont des copies exactes ». Appliqué dans q02.
- Les statuts présentent des variantes de casse/accents (`Livrée`, `Annulée`…) : 98 lignes hors codage observé (`livree`, `annulee`) après `lower(trim(...))` — un **sous-ensemble strict** des 175 lignes à casse/espace (98 = 91 `Livrée` + 7 `Annulée`). Les expositions 23 653,87 € et 12 942,12 € **ne sont pas additives**. Aucun statut n'est validé comme inclus ou exclu du CA.

  **Suite donnée :** Tranché : normaliser avec `strip_accents(lower(trim(statut)))` et garder uniquement `livree`, contexte.md, « Les règles du métier », règle « Statuts » et définition du CA (règle « Définition du chiffre d'affaires retenue »).
- `remise` est un **taux**, pas un montant en euros : fraction `<= 1` (ex. 0,132) sur 8 692 lignes, pourcentage `> 1` (ex. 15,9, min 5,5 / max 37,4) sur 87 lignes. Avec la normalisation `remise_norm = CASE WHEN remise > 1 THEN remise/100 ELSE remise END`, la relation `montant_vente = montant_brut × (1 − remise_norm)` tient sur 8 779 / 8 779 lignes à 0,01 € près en `[CSV]` (R52) comme en `[base]` `-readonly` (R53). L'ancien contrôle R36 (`mv ≈ montant_brut − remise`) n'était pas la bonne formule : avec la normalisation du taux, la relation `mv ≈ montant_brut × (1 − remise_norm)` tient sur 8 779 / 8 779 lignes (tolérance 0,01 €). Les 4 630 lignes précédemment dites "contredites" s'expliquent par le mélange des deux unités de `remise`. Les 5 anciennes lignes `remise > montant_brut` sont 5/5 dans les 87 lignes pourcentage (R54) : A07 était un artefact de comparaison taux ↔ montant, pas une anomalie financière autonome.
- Après `lower(trim())`, les segments sont `particulier=883`, `pro=228`, `vip=89` (R46). `pro` est bien présent dans la source ; `professionnel` n'y est pas. Le dictionnaire `LISEZ-MOI.md` annonce pourtant « professionnel, VIP » : écart signalé, sans choisir de libellé canonique.

  **Suite donnée :** Non tranché : aucune règle dans contexte.md sur le libellé du segment ; sans effet sur les chiffres publiés (aucune analyse par segment).
- `clients.categorie` n'apparaît pas dans les résultats de l'analyste : la seule entrée de catégorie documentée concerne `produits.categorie` (A12, R15/R16, R40 : casse seule 100/100, espaces seuls 0) et reste **à confirmer** comme convention ; elle n'est pas érigée en anomalie avérée.

  **Suite donnée :** Non tranché : aucune règle dans contexte.md sur la casse des catégories ; sans effet : q07 regroupe les 10 catégories telles quelles, sans variante (R00).
- `trafic.canal` ne doit pas être lu comme une FK orpheline : `web/mobile` sont présents dans `canaux`, et l'absence de `magasin`/`marketplace` est cohérente avec la règle « trafic = site uniquement » de `contexte.md`. R47/R48 confirment par ailleurs 0 anomalie de format, de casse, de négatif, d'ordre du tunnel et de doublon `(mois,canal)` sur 48 lignes.

#### Limites / règles manquantes

1. Définition du CA absente (`contexte.md` : « Définition du chiffre d'affaires retenue : (règle pas encore écrite à ce moment-là) »). Aucun CA publié ; expositions brutes à rejouer après validation humaine. Condition à rejouer : si CA = `Σ(montant_vente_cast)` sur lignes retenues, préciser quels `statut` inclure/exclure.

   **Suite donnée :** Tranché : contexte.md, « Les règles du métier », règle « Définition du chiffre d'affaires retenue ». Appliqué dans q02.
2. Période d'analyse absente. `dates.csv` : min/max = 2024-01-01 / 2025-12-31, 731 lignes, `date_key` 20240101 / 20251231 (R38) ; `ventes.date_key` valides : min/max = 20231115 / 20260115, 8 707 lignes (R39). Aucune fenêtre n'est validée ; les 72 dates invalides sont hors de ces min/max.

   **Suite donnée :** Tranché : du 2024-01-01 au 2025-12-31, bornes incluses, contexte.md, « Les règles du métier », règle « Période d'analyse ».
3. Traitement des cas limites absent. Points restant à arbitrer : départage des doublons `vente_id` (toutes les clés sont des ex aequo, R44), dates invalides/hors calendrier, marge incohérente, variantes de casse/accents des statuts, virgule décimale dans `montant_vente`, orphelins `client_key`, retours/avis hors calendrier. **LEVÉ — unité de remise vérifiée par l'utilisateur et confirmée en DuckDB (R52/R53) : taux mixte fraction/pourcentage. A07 est remplacée.** L'ancien contrôle R36 (`mv ≈ montant_brut − remise`) n'était pas la bonne formule : avec la normalisation du taux, la relation `mv ≈ montant_brut × (1 − remise_norm)` tient sur 8 779 / 8 779 lignes (tolérance 0,01 €). Les 4 630 lignes précédemment dites "contredites" s'expliquent par le mélange des deux unités de `remise`. La règle de remise devrait être écrite dans `contexte.md` par un humain, conformément à `CONSIGNE.md` règle 3 / `AGENTS.md` ; ce fichier n'a pas été modifié car la consigne ne le demandait pas. A09 est conservé : ces contrôles négatifs ne valident pas à eux seuls la règle de remise.

   **Suite donnée :** Tranché : contexte.md, « Les règles du métier », règle « Traitement des cas limites » — doublons (règle « Doublons »), dates (règle « Dates de vente impossibles ou hors période »), marge (règle « Marge »), statuts (règle « Statuts »), `montant_vente` (règle « montant_vente », et contexte.md, « Ce que nous avons appris », point « montant_vente stocké en texte »), orphelins (règle « Clients introuvables »), retours quelle que soit leur date (règle « Retours ») ; remise : contexte.md, « Ce que nous avons appris », point « remise est un taux ». Dates des avis hors calendrier : non tranché, avis non utilisés.
4. Statuts inclus/exclus du CA non définis (distribution ci-dessus).

   **Suite donnée :** Tranché : seul `livree` entre dans le CA, les annulées sont exclues, contexte.md, « Les règles du métier », règles « Définition du chiffre d'affaires retenue » et « Statuts ».
5. `montant_vente` en `VARCHAR` dans CSV et base : anomalie de type confirmée des deux côtés. Le cast est un diagnostic, pas une correction source ; R35 écarte la perte silencieuse, pas l'invalidité métier éventuelle des valeurs.

   **Suite donnée :** Tranché : conversion obligatoire, contexte.md, « Ce que nous avons appris », point « montant_vente stocké en texte » et contexte.md, « Les règles du métier », règle « montant_vente ».
6. `clients.ville` manquante (24 lignes) : impact métier inconnu ; comptage agrégé seulement.

   **Suite donnée :** Non tranché : aucune règle dans contexte.md ; sans effet sur les chiffres publiés (aucune analyse par ville).
7. Dates `retours`/`avis` hors `dates` : 25 et 52 lignes. Peut refléter un calendrier `dates` incomplet ou des événements hors période ; règle à valider.

   **Suite donnée :** Retours : tranché, déduits quelle que soit la date du retour, contexte.md, « Les règles du métier », règle « Retours » et frais de traitement (règle « Coût des articles retournés »). Avis : non tranché, avis non utilisés dans les calculs.
8. `trafic.canal` : aligné avec `web/mobile` du référentiel canaux, mais la règle « site uniquement » explique l'absence de magasin/marketplace ; ce n'est pas une FK orpheline.

   **Suite donnée :** Tranché : trafic = site uniquement, contexte.md, « Les règles du métier », règle « trafic.csv ne concerne que le site ».
9. R31 est une requête fournie **sans résultat chiffré distinct** : ne pas l'utiliser comme preuve. Le contrôle des dates invalides/hors calendrier est porté par R09/R10.
10. Aucune écriture effectuée : uniquement `SELECT`/`DESCRIBE`, base ouverte en `-readonly` pour les requêtes `[base]`. `donnees/` non modifié. Aucune donnée personnelle brute incluse.
11. Signalements de périmètre, sans correction : (a) le fichier de comparaison dédié `qXX-comparaison-csv-base.md` demandé par `README.md` n'est pas produit dans cette étape (la comparaison est intégrée à Q01) ; (b) ce livrable intermédiaire ne trace aucune correction, donc ne satisfait pas encore les règles 4 et 9 de `CONSIGNE.md` sur le « traitement » des anomalies — à trancher au rapport final.

   **Suite donnée :** (a) Comparaison dédiée produite : `requetes/q03-comparaison-csv-base.md` (exigence de `requetes/README.md`, pas de contexte.md). (b) Les traitements d'anomalies sont tracés dans q02, q04 et q05, et repris dans la section méthode du rapport ; ce n'est pas une règle de contexte.md.

Doutes conservés ouverts, non résolus : CA non défini ; statuts inclus non définis ; période non définie ; départage des doublons non arbitré ; fichier de comparaison dédié absent ; règles 4 et 9 de `CONSIGNE.md` non satisfaites par ce livrable intermédiaire ; `contexte.md` non mis à jour. Doubt levé : unité de `remise` vérifiée par l'utilisateur et confirmée en DuckDB (R52/R53) ; la règle devrait être écrite dans `contexte.md` par un humain (`CONSIGNE.md` règle 3 / `AGENTS.md`), ce qui n'a pas été fait ici car la consigne ne le demandait pas.

**Suite donnée :** CA, statuts, période et doublons : tranchés dans contexte.md, « Les règles du métier », règles « Définition du chiffre d'affaires retenue », « Période d'analyse », « Statuts » et « Doublons ». Comparaison dédiée : q03. Règle de remise : écrite dans contexte.md, « Ce que nous avons appris », point « remise est un taux ». Restent ouverts, sans règle dans contexte.md : ville manquante, libellé des segments, casse des catégories, dates des avis.

**Limite d'outil** — R45 utilise un proxy `row_number() OVER ()` car `read_csv(..., file_row_number=true)` n'est pas supporté dans cet environnement : `Binder: The file_row_number option is not supported by this reader`. La formulation « à epsilon près » est désormais chiffrée par R51 (deltas 0 €, −2,33×10⁻¹⁰ €, 0 €).

Bizarreries de libellé conservées telles quelles, sans correction : le libellé `marge_incoherente_tol0.01` (R06) désigne la tolérance de 0,01 € ; les valeurs de statut accentuées (`Livrée`, `Annulée`) sont reproduites telles qu'observées.

**La vérification**

> ⚠️ Rappel en tête : `contexte.md` porte les trois champs « (règle pas encore écrite à ce moment-là) » (CA, période, cas limites). Aucun CA n'est publié ; les montants sont des expositions financières brutes et tout impact reste conditionnel à la validation humaine de la règle.

**Suite donnée :** Les trois champs sont désormais remplis dans contexte.md, « Les règles du métier », règles « Définition du chiffre d'affaires retenue », « Période d'analyse » et « Traitement des cas limites ». Le CA est publié dans q02.

##### Comparaison CSV / base des 9 `count(*)`

| Fichier | Count CSV | Count base | Écart | Explication | Requêtes |
|---|---:|---:|---:|---|---|
| `acquisition` | 4 500 | 4 500 | 0 | Identique | R01/R02 |
| `avis` | 1 224 | 1 224 | 0 | Identique | R01/R02 |
| `canaux` | 4 | 4 | 0 | Identique | R01/R02 |
| `clients` | 1 200 | 1 200 | 0 | Identique | R01/R02 |
| `dates` | 731 | 731 | 0 | Identique | R01/R02 |
| `produits` | 100 | 100 | 0 | Identique | R01/R02 |
| `retours` | 863 | 863 | 0 | Identique | R01/R02 |
| `trafic` | 48 | 48 | 0 | Identique | R01/R02 |
| `ventes` | 8 779 | 8 779 | 0 | Identique | R01/R02 |

##### Comparaison des schémas

Comparaison schéma/type (CSV vs base) : les schémas observés sont identiques sur les 9 fichiers (R32, R34). Point notable : `ventes.montant_vente` est `VARCHAR` **dans les deux** (CSV et base), ce qui confirme un problème de typage à la source/import, pas un écart de lecture CSV vs base. `dates.date`, `clients.date_inscription`, `retours.date_retour`, `avis.date_avis` sont typés `DATE` dans les deux voies ; `trafic.mois` est `VARCHAR` dans les deux.

Comparaison anomalies clés ventes (CSV vs base) : doublons `vente_id` (344 lignes, 172 surnum.), variantes de casse/accents observées sur `statut` (98), virgules `montant_vente` (130) — résultats identiques (R07/R06 vs R33).

##### Vérifications de jointures orphelines et contrôles croisés

| Vérification | Résultat | Source | Requête |
|---|---|---|---|
| `acquisition.commande_id` orphelins vs `ventes.commande_id` distinct | 0 orphelin / 4 500 ; `cout_acquisition` orphelin = 0 € | `[CSV]` | R19 |
| `acquisition.date_key` orphelins vs `dates` | 0 / 0 € | `[CSV]` | R19 |
| `retours.vente_id` orphelins vs `ventes` | 0 ; `montant_rembourse` = 0 € ; `cout_traitement` = 0 € | `[CSV]` | R24 |
| `retours.quantite_retournee > ventes.quantite` | 0 ligne | `[CSV]` | R25 |
| `avis.vente_id` orphelins vs `ventes` | 0 | `[CSV]` | R28 |
| `avis.produit_key` orphelins vs `produits` | 0 | `[CSV]` | R28 |
| `ventes.produit_key` orphelins vs `produits` | 0 / 0 € | `[CSV]` | R29 |
| `ventes.canal_key` orphelins vs `canaux` | 0 / 0 € | `[CSV]` | R30 |
| `trafic.canal` vs `canaux.canal` | `web/mobile` présents ; `magasin/marketplace` absents de trafic (attendu selon `contexte.md`, non-FK) | `[CSV]` | R21 |
| Cohérence arithmétique ventes | `montant_brut ≈ quantite*prix_unitaire` : 0 écart >0,01 € ; `marge ≈ mv_cast-cout_total` : 2 écarts >0,01 € | `[CSV]` | R05 |
| Duplicats clés secondaires attendus | `ventes.commande_id` multi-lignes : 6 911 lignes concernées (normal, grain ligne/article). `acquisition.commande_id` : 0 doublon (normal). | `[CSV]` | R07, R17 |
| `clients.client_id` doublons | 0 surnuméraire (contrôle secondaire) | `[CSV]` | R13/R14 |
| Cast `montant_vente` (R35) | `count(*)=8779`, `count(mv)=8779`, `mv_ecartes_cast=0`, `mv_null=0`, `mv_vide=0`, `mv_blanc=0` ; `montant_brut`, `cout_total`, `marge`, `quantite` : 0 NULL | `[CSV]` | R35 |
| Relation taux de remise (R36 historique → R52/R53) | L'ancien contrôle R36 (`mv ≈ montant_brut − remise`) n'était pas la bonne formule : avec la normalisation du taux, la relation `mv ≈ montant_brut × (1 − remise_norm)` tient sur 8 779 / 8 779 lignes (tolérance 0,01 €). Les 4 630 lignes précédemment dites "contredites" s'expliquent par le mélange des deux unités de `remise`. Confirmé en `[CSV]` (R52) et `[base]` `-readonly` (R53). | `[CSV]+[base]` | R36, R52, R53 |
| Retours hors/dans calendrier | 25 hors : 2 161,07 € / 158,94 € ; 838 dans : 81 296,54 € / 5 446,00 € | `[CSV]` | R37 |
| Montants retours nuls/négatifs | NULL, =0 et <0 : tous 0 pour `montant_rembourse` et `cout_traitement` | `[CSV]` | R42 |
| Espaces `montant_vente` | externes 0, internes après trim 0, regex brut 0 | `[CSV]` | R43 |
| Ex aequo `vente_id`/`commande_id` | 172 paires dupliquées sur 172 | `[CSV]` | R44 |
| Casse/espaces catégoriels | `produits.categorie` : casse seule 100/100, espaces seuls 0 ; `clients.segment` : espaces seuls 24, casse seule 0 | `[CSV]` | R40, R41 |
| Segments normalisés | `particulier=883`, `pro=228`, `vip=89` ; `professionnel` absent de la source | `[CSV]` | R46 |
| Contrôles `trafic` | `mois_format_bad=0`, `canal_casse_espace=0`, `negatifs=0`, `ajouts_gt_visites=0`, `cmd_gt_ajouts=0` ; 48 lignes, 0 doublon `(mois,canal)` | `[CSV]` | R47, R48 |
| Vocabulaire motifs `retours` | `n_hors_vocab=0`, `remb_hors_vocab=0,00 €`, `cout_hors_vocab=0,00 €` ; distribution normalisée en R50 | `[CSV]` | R50, R50b |
| Delta dédup R08 vs R45 | `0 €`, `−2,33×10⁻¹⁰ €`, `0 €` : mêmes totaux au centime près, sans validation métier du départage | `[CSV]` | R51 |
| Échappement regex `montant_vente` | R49 : variante A `n_match=0`, variante B `n_match=0` ; R49b : `mv_espaces_externes=0`, `mv_backslash_litteral=0` ; R49c : `'a b'` → true dans les deux formes, `'a\\sb'` → false dans les deux formes | `[CSV]` | R49, R49b, R49c |

R49 a testé les deux formes, `'\s'` (une barre visible) et `'\\s'` (deux barres visibles) : dans cet environnement DuckDB, toutes deux matchent un espace (R49c), aucune ne matche un backslash littéral suivi de `s`. Le « 0 espace interne » de A01 n'est donc pas un faux négatif d'échappement ici. La forme à deux barres visibles est conservée dans R43.

Les jointures ne sont pas toutes nulles : `ventes.client_key` compte 132 orphelins (A06, R11), `date_key` compte 72 dates invalides (A04, R09/R10) et 59 dates bien formatées mais absentes du calendrier (A05, R10). R31 est une requête fournie **sans résultat chiffré distinct** : ne pas l'utiliser comme preuve. Le contrôle des dates invalides/hors calendrier est porté par R09/R10.

L'analyste n'a utilisé que `SELECT`/`DESCRIBE` en base `-readonly` (R02, R32, R33, R53) ; `donnees/` n'a pas été modifié.

**L'impact**

> ⚠️ En tête : `contexte.md` porte « Définition du chiffre d'affaires retenue : (règle pas encore écrite à ce moment-là) », « Période d'analyse : (règle pas encore écrite à ce moment-là) » et « Traitement des cas limites : (règle pas encore écrite à ce moment-là) ». **Aucun CA n'est publié**, les montants sont des **expositions financières** brutes et l'impact est **conditionnel à la validation humaine de la règle**. Aucune définition de CA n'est retenue ici.

**Suite donnée :** Les trois champs sont désormais remplis dans contexte.md, « Les règles du métier », règles « Définition du chiffre d'affaires retenue », « Période d'analyse » et « Traitement des cas limites ». Les impacts ont été rejoués avec ces règles dans q02 (CA), q04 (marge) et q05 (acquisition).

Anomalie par anomalie — aucun correctif appliqué à la source ; « après » et « écart » ne sont renseignés que pour la simulation A02.

| ID | Avant | Après potentiel | Écart | Exposition / lecture conditionnelle |
|---|---|---|---|---|
| A01 | — | — | — | `mv_cast=12 718,20 €` ; `mb=14 447,74 €` ; `marge=4 670,52 €` sur 954 007,24 € / 1 085 433,19 € / 312 318,03 € (130 valeurs à virgule). Condition : validation du traitement du `VARCHAR`. |
| A02 | Avant exposition simulée : 8 779 / 954 007,24 € / 1 085 433,19 € / 312 318,03 € | Après exposition simulée (R08, R45) : 8 607 / 935 259,66 € / 1 064 049,12 € / 305 929,00 € | -172 / -18 747,58 € / -21 384,07 € / -6 389,03 € | **Simulations non canoniques — non appliquées** : R08 trie sur `commande_id` sans départage métier ; R44 montre 172 paires `(vente_id, commande_id)` dupliquées sur 172 (toutes ex aequo) ; R08 et R45 donnent les mêmes totaux **au centime près** (R51 : deltas 0 €, −2,33×10⁻¹⁰ €, 0 €), mais R45 reste un second tirage arbitraire : `row_number() OVER ()` n'a pas d'ordre garanti et les 172 clés dupliquées sont toutes des ex aequo (R44). Ce n'est pas une validation métier du dédoublonnage. Simulations non canoniques. Condition : arbitrage humain du départage avant tout rejeu. |
| A03 | — | — | — | Variantes de casse/espace (175) : `mv=23 653,87 €` ; `mb=27 114,59 €` ; `marge=7 022,09 €`. Hors codage observé (98 = 91 `Livrée` + 7 `Annulée`, sous-ensemble strict) : `mv=12 942,12 €` ; `mb=14 232,31 €` ; `marge=4 434,49 €`. Les expositions 23 653,87 € et 12 942,12 € ne sont pas additives. Condition : aucun statut validé comme inclus/exclu du CA. |
| A04 | — | — | — | 72 lignes : `mv=6 967,64 €` ; `mb=8 078,49 €` ; `marge=2 137,90 €`. Condition : traitement des dates invalides à arbitrer. |
| A05 | — | — | — | 59 lignes : `mv=5 866,91 €` ; `mb=6 819,05 €` ; `marge=2 121,86 €`. Condition : traitement des dates hors calendrier à arbitrer. |
| A06 | — | — | — | 132 lignes : `mv=12 364,69 €` ; `mb=14 527,06 €` ; `marge=3 721,37 €`. Condition : conservation ou exclusion des orphelins `client_key` à arbitrer. |
| A07 | — | — | — | **Exposition `montant_vente` — base CA candidate**, pas un CA validé : 87 lignes « pourcentage », `mv observé = 10 945,05 €`, `mb = 13 604,73 €`, `marge = 2 402,34 €` (R56). Avec normalisation : `sum(mb*(1-remise_norm)) = 10 945,06 €`, écart vs observé `−0,008 €` (~0 à tolérance). **Scénario non corrigé** (si `15,9` est traité comme une fraction) : `sum(mb*(1-remise_brut)) = −252 362,46 €`, soit un écart de `+263 307,51 €` par rapport au `montant_vente` observé sur ces 87 lignes. Contrôle global (R57) : 8 692 lignes fraction `mv observé = 943 062,19 €`, `mv normalisé = 943 062,24 €`, écart `−0,05 €` ; total 8 779 `mv observé = 954 007,24 €`, `mv normalisé = 954 007,30 €`, écart `−0,06 €`. **Le `montant_vente` stocké est déjà cohérent ; l'impact de 263 307,51 € est le risque de recalcul erroné si l'unité mixte n'est pas normalisée, pas une perte constatée.** L'ancien contrôle R36 (`mv ≈ montant_brut − remise`) n'était pas la bonne formule ; avec la normalisation du taux, la relation `mv ≈ montant_brut × (1 − remise_norm)` tient sur 8 779 / 8 779 lignes (tolérance 0,01 €). Les 4 630 lignes précédemment dites "contredites" s'expliquent par le mélange des deux unités de `remise`. |
| A08 | — | — | — | 2 lignes : `mv=235,70 €` ; `mb=269,36 €` ; `marge=-31,20 €`. Condition : tolérance et correction de marge à arbitrer. |
| A09 | — | — | — | 0 € (contrôle négatif). Aucun correctif à appliquer sur ces contrôles. |
| A10 | — | — | — | Non applicable (table référentiel) ; 24 `ville` manquantes, impact métier inconnu. |
| A11 | — | — | — | Non applicable ; impact potentiel sur jointures/segments si `segment` non normalisé (espaces seuls 24, casse seule 0, R41). Après normalisation : `particulier=883`, `pro=228`, `vip=89` (R46) ; `professionnel` absent, malgré `LISEZ-MOI.md`. |
| A12 | — | — | — | Non applicable ; impact potentiel sur agrégations par catégorie (casse seule 100/100, espaces seuls 0, R40). À confirmer comme convention. |
| A13 | — | — | — | 0 € d'exposition d'anomalie ; 32 265,51 € = total de référence du coût d'acquisition sur 4 500 lignes (R18), non imputable à cette ligne sans anomalie. |
| A14 | — | — | — | Non applicable ; risque d'interprétation si la jointure `trafic.canal` → `canaux` est assimilée à une FK complète. Ce n'est pas une FK orpheline : R47/R48 donnent 0 sur tous les contrôles de `trafic` (48 lignes). |
| A15 | — | — | — | 25 lignes hors calendrier : `remboursement=2 161,07 €`, `cout_traitement=158,94 €` (R37) ; complément 838 lignes dans calendrier = 81 296,54 € / 5 446,00 €. Après `lower(trim(motif))` : `n_hors_vocab=0`, `remb_hors_vocab=0,00 €`, `cout_hors_vocab=0,00 €` (R50b) — contrôle de vocabulaire, pas d'exactitude sémantique du motif déclaré. Les 83 457,61 € / 5 604,94 € sont le total de référence des 863 retours, pas l'exposition de l'anomalie. Condition : calendrier ou période à valider. |
| A16 | — | — | — | Non applicable (pas de montant financier dans `avis`) ; 52 dates hors calendrier. |
| A17 | — | — | — | 0 € ; aucun orphelin `produit_key`/`canal_key`. Aucun correctif à appliquer. |

#### Taux de remise moyen — deux lectures possibles, aucune publiée

| Mesure (R58, `[CSV]`) | Valeur | Lecture |
|---|---:|---|
| `avg(remise_brut)` | 0,328333 (32,83 %) | **non publiable** : unité mixte, la moyenne additionne fractions et pourcentages |
| `avg(remise_norm)` — simple | 0,118763 (11,88 %) | taux moyen non pondéré, après normalisation de l'unité |
| `sum(montant_brut*remise_norm)/sum(montant_brut)` — pondéré | 0,121082 (12,11 %) | taux moyen pondéré par `montant_brut` |
| `avg(1 - mv/montant_brut)` — implicite simple | 0,118763 | redondant avec la moyenne normalisée simple |
| `sum(montant_brut*(1 - mv/montant_brut))/sum(montant_brut)` — implicite pondéré | 0,121082 | redondant avec la moyenne normalisée pondérée |
| `avg(remise_norm)` sur les 87 lignes pourcentage | 0,213609 (21,36 %) | sous-groupe à unité pourcentage |
| `avg(remise_norm)` sur les 8 692 lignes fraction | 0,117814 (11,78 %) | sous-groupe à unité fraction |

Les taux normalisés convergent vers ~11,88 % en moyenne simple et ~12,11 % en moyenne pondérée ; le brut 32,83 % n'a pas d'unité stable. Aucun de ces chiffres n'est retenu comme « le » taux de remise : ce sont des mesures, pas un KPI validé. Aucun CA n'est publié.

Les expositions ci-dessus sont des mesures brutes : si le CA retenu est `Σ(montant_vente)` sur les lignes retenues après validation humaine des règles, l'impact devra être rejoué avec la règle validée. Aucun chiffre n'est corrigé dans ce fichier.

---

## Annexe — les 61 requêtes exactes

Reproduction intégrale : marqueur de source, titre et bloc SQL. `[CSV]` = `FROM 'donnees/xxx.csv'` ; `[base]` = `FROM xxx` (DuckDB `-readonly`). R01 à R34 : première passe ; R35 à R48 : seconde passe après contestation du challenger ; R49 à R51 (avec variantes R49b, R49c, R50b) : troisième passe documentaire ; R52 à R58 : quatrième passe, unité de remise vérifiée par l'utilisateur (R52 `[CSV]` + R53 `[base]`), sans écraser les chiffres antérieurs.

### R01 — `[CSV]` Comptage des 9 fichiers vs LISEZ-MOI

```sql
SELECT 'ventes' f, count(*) n, count(*)-8779 ecart FROM 'donnees/ventes.csv'
UNION ALL SELECT 'clients',count(*),count(*)-1200 FROM 'donnees/clients.csv'
UNION ALL SELECT 'produits',count(*),count(*)-100 FROM 'donnees/produits.csv'
UNION ALL SELECT 'canaux',count(*),count(*)-4 FROM 'donnees/canaux.csv'
UNION ALL SELECT 'dates',count(*),count(*)-731 FROM 'donnees/dates.csv'
UNION ALL SELECT 'acquisition',count(*),count(*)-4500 FROM 'donnees/acquisition.csv'
UNION ALL SELECT 'trafic',count(*),count(*)-48 FROM 'donnees/trafic.csv'
UNION ALL SELECT 'retours',count(*),count(*)-863 FROM 'donnees/retours.csv'
UNION ALL SELECT 'avis',count(*),count(*)-1224 FROM 'donnees/avis.csv';
```

### R02 — `[base]` Comptage des 9 tables (DuckDB readonly)

```sql
SELECT 'ventes' f, count(*) n FROM ventes
UNION ALL SELECT 'clients',count(*) FROM clients
UNION ALL SELECT 'produits',count(*) FROM produits
UNION ALL SELECT 'canaux',count(*) FROM canaux
UNION ALL SELECT 'dates',count(*) FROM dates
UNION ALL SELECT 'acquisition',count(*) FROM acquisition
UNION ALL SELECT 'trafic',count(*) FROM trafic
UNION ALL SELECT 'retours',count(*) FROM retours
UNION ALL SELECT 'avis',count(*) FROM avis
ORDER BY f;
```

### R03 — `[CSV]` Distribution statuts & exposition

```sql
SELECT statut, count(*) n,
  sum(TRY_CAST(replace(replace(trim(CAST(montant_vente AS VARCHAR)),',','.'),' ','') AS DOUBLE)) AS somme_montant_vente_cast,
  sum(montant_brut) AS somme_montant_brut,
  sum(marge) AS somme_marge
FROM 'donnees/ventes.csv'
GROUP BY statut ORDER BY n DESC;
```

### R04 — `[CSV]` Qualité/format `montant_vente`

```sql
SELECT
  count(*) AS total,
  sum(CASE WHEN TRY_CAST(replace(replace(trim(CAST(montant_vente AS VARCHAR)),',','.'),' ','') AS DOUBLE) IS NULL
           AND montant_vente IS NOT NULL AND trim(CAST(montant_vente AS VARCHAR))<>'' THEN 1 ELSE 0 END) AS montant_vente_non_castable,
  sum(CASE WHEN CAST(montant_vente AS VARCHAR) <> trim(CAST(montant_vente AS VARCHAR)) THEN 1 ELSE 0 END) AS montant_vente_espaces,
  sum(CASE WHEN CAST(montant_vente AS VARCHAR) LIKE '%,%' THEN 1 ELSE 0 END) AS montant_vente_virgule,
  sum(CASE WHEN regexp_matches(CAST(montant_vente AS VARCHAR),'[€$]') THEN 1 ELSE 0 END) AS montant_vente_devise
FROM 'donnees/ventes.csv';
```

### R05 — `[CSV]` Contrôles numériques/dates ventes

```sql
WITH d AS (
  SELECT *, TRY_CAST(replace(replace(trim(CAST(montant_vente AS VARCHAR)),',','.'),' ','') AS DOUBLE) mv
  FROM 'donnees/ventes.csv'
)
SELECT
  sum(CASE WHEN quantite IS NULL OR quantite <= 0 THEN 1 ELSE 0 END) AS qte_le0,
  sum(CASE WHEN remise < 0 THEN 1 ELSE 0 END) AS remise_neg,
  sum(CASE WHEN remise > montant_brut THEN 1 ELSE 0 END) AS remise_gt_brut,
  sum(CASE WHEN mv > montant_brut + 0.01 THEN 1 ELSE 0 END) AS mv_gt_brut,
  sum(CASE WHEN abs(montant_brut - quantite*prix_unitaire) > 0.01 THEN 1 ELSE 0 END) AS brut_incoherent,
  sum(CASE WHEN abs(marge - (mv - cout_total)) > 0.01 THEN 1 ELSE 0 END) AS marge_incoherente,
  sum(CASE WHEN date_key IS NULL THEN 1 ELSE 0 END) AS date_key_null,
  sum(CASE WHEN length(CAST(date_key AS VARCHAR)) <> 8 THEN 1 ELSE 0 END) AS date_key_len_not8
FROM d;
```

### R06 — `[CSV]` Exposition anomalies ventes sélectionnées

```sql
WITH d AS (
  SELECT *, TRY_CAST(replace(replace(trim(CAST(montant_vente AS VARCHAR)),',','.'),' ','') AS DOUBLE) mv
  FROM 'donnees/ventes.csv'
)
SELECT 'remise_gt_brut' ano, count(*) n, sum(mv) mv, sum(montant_brut) mb, sum(marge) mg FROM d WHERE remise > montant_brut
UNION ALL
SELECT 'marge_incoherente_tol0.01', count(*), sum(mv), sum(montant_brut), sum(marge) FROM d WHERE abs(marge - (mv-cout_total))>0.01
UNION ALL
SELECT 'montant_vente_virgule', count(*), sum(mv), sum(montant_brut), sum(marge) FROM d WHERE CAST(montant_vente AS VARCHAR) LIKE '%,%'
UNION ALL
SELECT 'statut_non_canonique', count(*), sum(mv), sum(montant_brut), sum(marge) FROM d WHERE lower(trim(statut)) NOT IN ('livree','annulee')
UNION ALL
SELECT 'statut_casse_espace', count(*), sum(mv), sum(montant_brut), sum(marge) FROM d WHERE statut <> lower(trim(statut));
```

### R07 — `[CSV]` Doublons `vente_id`

```sql
WITH d AS (
  SELECT *, TRY_CAST(replace(replace(trim(CAST(montant_vente AS VARCHAR)),',','.'),' ','') AS DOUBLE) mv
  FROM 'donnees/ventes.csv'
)
SELECT
  count(*) AS n,
  sum(CASE WHEN vente_id IN (SELECT vente_id FROM d GROUP BY vente_id HAVING count(*)>1) THEN 1 ELSE 0 END) AS lignes_vente_id_dupe,
  count(DISTINCT vente_id) AS distinct_vente_id,
  count(*)-count(DISTINCT vente_id) AS lignes_surnum_vente_id,
  sum(CASE WHEN commande_id IN (SELECT commande_id FROM d GROUP BY commande_id HAVING count(*)>1) THEN 1 ELSE 0 END) AS lignes_commande_id_multi
FROM d;
```

### R08 — `[CSV]` Impact potentiel dédoublonnage `vente_id` (simulation, non appliquée)

```sql
WITH d AS (
  SELECT *, TRY_CAST(replace(replace(trim(CAST(montant_vente AS VARCHAR)),',','.'),' ','') AS DOUBLE) mv
  FROM 'donnees/ventes.csv'
), dedup AS (
  SELECT * EXCLUDE(rn) FROM (
    SELECT *, row_number() OVER (PARTITION BY vente_id ORDER BY commande_id) rn FROM d
  ) WHERE rn=1
)
SELECT 'avant' etat, count(*) n, sum(mv) mv, sum(montant_brut) mb, sum(marge) mg FROM d
UNION ALL
SELECT 'apres_dedup_potentiel', count(*), sum(mv), sum(montant_brut), sum(marge) FROM dedup;
```

### R09 — `[CSV]` `date_key` invalides (format)

```sql
SELECT date_key, count(*) n FROM 'donnees/ventes.csv'
WHERE TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') IS NULL
GROUP BY date_key ORDER BY n DESC LIMIT 20;
```

### R10 — `[CSV]` Dates invalides vs hors calendrier

```sql
WITH d AS (
  SELECT *, TRY_CAST(replace(replace(trim(CAST(montant_vente AS VARCHAR)),',','.'),' ','') AS DOUBLE) mv
  FROM 'donnees/ventes.csv'
)
SELECT
  sum(CASE WHEN TRY_STRPTIME(CAST(d.date_key AS VARCHAR),'%Y%m%d') IS NULL THEN 1 ELSE 0 END) AS date_key_invalide_format,
  sum(CASE WHEN TRY_STRPTIME(CAST(d.date_key AS VARCHAR),'%Y%m%d') IS NOT NULL AND dt.date_key IS NULL THEN 1 ELSE 0 END) AS date_key_format_ok_absent_calendrier,
  sum(CASE WHEN TRY_STRPTIME(CAST(d.date_key AS VARCHAR),'%Y%m%d') IS NOT NULL AND dt.date_key IS NULL THEN d.mv ELSE 0 END) AS mv_absent_calendrier,
  sum(CASE WHEN TRY_STRPTIME(CAST(d.date_key AS VARCHAR),'%Y%m%d') IS NULL THEN d.mv ELSE 0 END) AS mv_format_invalide
FROM d LEFT JOIN 'donnees/dates.csv' dt ON d.date_key=dt.date_key;
```

### R11 — `[CSV]` Orphelins `ventes.client_key`

```sql
SELECT
  sum(CASE WHEN v.client_key IS NULL THEN 1 ELSE 0 END) AS client_key_null,
  sum(CASE WHEN c.client_key IS NULL THEN 1 ELSE 0 END) AS client_orphelin,
  sum(CASE WHEN c.client_key IS NULL THEN TRY_CAST(replace(replace(trim(CAST(v.montant_vente AS VARCHAR)),',','.'),' ','') AS DOUBLE) ELSE 0 END) AS mv_orphelin,
  sum(CASE WHEN c.client_key IS NULL THEN v.montant_brut ELSE 0 END) AS mb_orphelin,
  sum(CASE WHEN c.client_key IS NULL THEN v.marge ELSE 0 END) AS mg_orphelin
FROM 'donnees/ventes.csv' v LEFT JOIN 'donnees/clients.csv' c ON v.client_key=c.client_key;
```

### R12 — `[CSV]` Valeurs manquantes `clients` (ne pas reproduire les noms de colonnes personnelles dans un tableau de résultat ; la requête seule suffit)

```sql
SELECT
  count(*) n,
  sum(CASE WHEN client_key IS NULL OR trim(CAST(client_key AS VARCHAR))='' THEN 1 ELSE 0 END) AS client_key_null_vide,
  sum(CASE WHEN client_id IS NULL THEN 1 ELSE 0 END) AS client_id_null,
  sum(CASE WHEN nom IS NULL OR trim(nom)='' THEN 1 ELSE 0 END) AS nom_null_vide,
  sum(CASE WHEN email IS NULL OR trim(email)='' THEN 1 ELSE 0 END) AS email_null_vide,
  sum(CASE WHEN ville IS NULL OR trim(ville)='' THEN 1 ELSE 0 END) AS ville_null_vide,
  sum(CASE WHEN pays IS NULL OR trim(pays)='' THEN 1 ELSE 0 END) AS pays_null_vide,
  sum(CASE WHEN segment IS NULL OR trim(segment)='' THEN 1 ELSE 0 END) AS segment_null_vide,
  sum(CASE WHEN date_inscription IS NULL THEN 1 ELSE 0 END) AS date_inscription_null
FROM 'donnees/clients.csv';
```

### R13 — `[CSV]` Doublons/formats `clients`

```sql
SELECT count(*) n, count(DISTINCT client_key) dk, count(*)-count(DISTINCT client_key) surnum,
sum(CASE WHEN client_key IN (SELECT client_key FROM 'donnees/clients.csv' GROUP BY client_key HAVING count(*)>1) THEN 1 ELSE 0 END) lignes_dupes
FROM 'donnees/clients.csv';
SELECT
  sum(CASE WHEN segment <> trim(segment) THEN 1 ELSE 0 END) AS segment_espaces,
  sum(CASE WHEN segment <> lower(trim(segment)) THEN 1 ELSE 0 END) AS segment_casse_espaces,
  sum(CASE WHEN ville <> trim(ville) THEN 1 ELSE 0 END) AS ville_espaces,
  sum(CASE WHEN pays <> trim(pays) THEN 1 ELSE 0 END) AS pays_espaces
FROM 'donnees/clients.csv';
```

### R14 — `[CSV]` Distribution `segment` clients (brute et normalisée)

```sql
SELECT segment, count(*) n FROM 'donnees/clients.csv' GROUP BY segment ORDER BY n DESC;
SELECT lower(trim(segment)) seg_norm, count(*) n FROM 'donnees/clients.csv' GROUP BY 1 ORDER BY n DESC;
```

### R15 — `[CSV]` Qualité `produits`

```sql
SELECT
  count(*) n,
  sum(CASE WHEN produit_key IS NULL THEN 1 ELSE 0 END) AS produit_key_null,
  sum(CASE WHEN produit_id IS NULL THEN 1 ELSE 0 END) AS produit_id_null,
  sum(CASE WHEN nom IS NULL OR trim(nom)='' THEN 1 ELSE 0 END) AS nom_null_vide,
  sum(CASE WHEN categorie IS NULL OR trim(categorie)='' THEN 1 ELSE 0 END) AS categorie_null_vide,
  sum(CASE WHEN famille IS NULL OR trim(famille)='' THEN 1 ELSE 0 END) AS famille_null_vide,
  sum(CASE WHEN marque IS NULL OR trim(marque)='' THEN 1 ELSE 0 END) AS marque_null_vide,
  sum(CASE WHEN prix_catalogue IS NULL THEN 1 ELSE 0 END) AS prix_catalogue_null,
  sum(CASE WHEN prix_catalogue <= 0 THEN 1 ELSE 0 END) AS prix_catalogue_le0
FROM 'donnees/produits.csv';
```

### R16 — `[CSV]` Doublons/formats `produits`

```sql
SELECT count(*) n, count(DISTINCT produit_key) dk, count(*)-count(DISTINCT produit_key) surnum,
sum(CASE WHEN produit_key IN (SELECT produit_key FROM 'donnees/produits.csv' GROUP BY produit_key HAVING count(*)>1) THEN 1 ELSE 0 END) lignes_dupes
FROM 'donnees/produits.csv';
SELECT
  sum(CASE WHEN categorie <> trim(categorie) OR categorie <> lower(categorie) THEN 1 ELSE 0 END) AS categorie_casse_espace,
  sum(CASE WHEN marque <> trim(marque) THEN 1 ELSE 0 END) AS marque_espaces
FROM 'donnees/produits.csv';
SELECT categorie, count(*) n FROM 'donnees/produits.csv' GROUP BY categorie ORDER BY n DESC;
```

### R17 — `[CSV]` Qualité/doublons `acquisition`

```sql
SELECT
  count(*) n,
  sum(CASE WHEN commande_id IS NULL THEN 1 ELSE 0 END) AS commande_id_null,
  sum(CASE WHEN date_key IS NULL THEN 1 ELSE 0 END) AS date_key_null,
  sum(CASE WHEN source IS NULL OR trim(source)='' THEN 1 ELSE 0 END) AS source_null_vide,
  sum(CASE WHEN cout_acquisition IS NULL THEN 1 ELSE 0 END) AS cout_acq_null,
  sum(CASE WHEN cout_acquisition < 0 THEN 1 ELSE 0 END) AS cout_acq_neg
FROM 'donnees/acquisition.csv';
SELECT count(*) n, count(DISTINCT commande_id) dk, count(*)-count(DISTINCT commande_id) surnum,
sum(CASE WHEN commande_id IN (SELECT commande_id FROM 'donnees/acquisition.csv' GROUP BY commande_id HAVING count(*)>1) THEN 1 ELSE 0 END) lignes_dupes
FROM 'donnees/acquisition.csv';
```

### R18 — `[CSV]` Distribution `acquisition.source` et exposition

```sql
SELECT source, count(*) n, sum(cout_acquisition) ca
FROM 'donnees/acquisition.csv' GROUP BY source ORDER BY n DESC;
SELECT sum(CASE WHEN source <> lower(trim(source)) THEN 1 ELSE 0 END) AS source_casse_espace,
       sum(CASE WHEN TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') IS NULL THEN 1 ELSE 0 END) AS date_key_bad
FROM 'donnees/acquisition.csv';
```

### R19 — `[CSV]` Orphelins `acquisition`

```sql
SELECT count(*) n_acq, sum(CASE WHEN v.commande_id IS NULL THEN 1 ELSE 0 END) orphelins,
       sum(CASE WHEN v.commande_id IS NULL THEN a.cout_acquisition ELSE 0 END) ca_orphelin
FROM 'donnees/acquisition.csv' a
LEFT JOIN (SELECT DISTINCT commande_id FROM 'donnees/ventes.csv') v ON a.commande_id=v.commande_id;
SELECT sum(CASE WHEN d.date_key IS NULL THEN 1 ELSE 0 END) AS acq_date_orpheline,
       sum(CASE WHEN d.date_key IS NULL THEN cout_acquisition ELSE 0 END) AS cout_acq_date_orpheline
FROM 'donnees/acquisition.csv' a LEFT JOIN 'donnees/dates.csv' d ON a.date_key=d.date_key;
```

### R20 — `[CSV]` Qualité `trafic`

```sql
SELECT
  count(*) n,
  sum(CASE WHEN mois IS NULL OR trim(mois)='' THEN 1 ELSE 0 END) mois_null_vide,
  sum(CASE WHEN canal IS NULL OR trim(canal)='' THEN 1 ELSE 0 END) canal_null_vide,
  sum(CASE WHEN visites IS NULL THEN 1 ELSE 0 END) visites_null,
  sum(CASE WHEN ajouts_panier IS NULL THEN 1 ELSE 0 END) ajouts_null,
  sum(CASE WHEN commandes IS NULL THEN 1 ELSE 0 END) commandes_null,
  sum(CASE WHEN visites < 0 OR ajouts_panier < 0 OR commandes < 0 THEN 1 ELSE 0 END) negatifs,
  sum(CASE WHEN ajouts_panier > visites THEN 1 ELSE 0 END) ajouts_gt_visites,
  sum(CASE WHEN commandes > ajouts_panier THEN 1 ELSE 0 END) cmd_gt_ajouts
FROM 'donnees/trafic.csv';
SELECT count(*) n, count(DISTINCT (mois||'|'||canal)) dk, count(*)-count(DISTINCT (mois||'|'||canal)) surnum FROM 'donnees/trafic.csv';
SELECT sum(CASE WHEN mois NOT SIMILAR TO '[0-9]{4}-[0-9]{2}' THEN 1 ELSE 0 END) mois_format_bad,
       sum(CASE WHEN canal <> lower(trim(canal)) THEN 1 ELSE 0 END) canal_casse_espace
FROM 'donnees/trafic.csv';
```

### R21 — `[CSV]` Vocabulaire `trafic.canal` vs `canaux` (non-FK)

```sql
SELECT t.canal, CASE WHEN c.canal IS NULL THEN 'absent_canaux' ELSE 'present' END statut, count(*) n
FROM 'donnees/trafic.csv' t
LEFT JOIN 'donnees/canaux.csv' c ON lower(trim(t.canal))=lower(trim(c.canal))
GROUP BY 1,2 ORDER BY 1;
SELECT DISTINCT canal FROM 'donnees/canaux.csv';
```

### R22 — `[CSV]` Qualité/doublons `retours`

```sql
SELECT
  count(*) n,
  sum(CASE WHEN retour_id IS NULL THEN 1 ELSE 0 END) retour_id_null,
  sum(CASE WHEN vente_id IS NULL THEN 1 ELSE 0 END) vente_id_null,
  sum(CASE WHEN date_retour IS NULL THEN 1 ELSE 0 END) date_retour_null,
  sum(CASE WHEN motif IS NULL OR trim(motif)='' THEN 1 ELSE 0 END) motif_null_vide,
  sum(CASE WHEN quantite_retournee IS NULL THEN 1 ELSE 0 END) qte_null,
  sum(CASE WHEN quantite_retournee <= 0 THEN 1 ELSE 0 END) qte_le0,
  sum(CASE WHEN montant_rembourse IS NULL THEN 1 ELSE 0 END) montant_remb_null,
  sum(CASE WHEN cout_traitement IS NULL THEN 1 ELSE 0 END) cout_trait_null,
  sum(CASE WHEN montant_rembourse < 0 THEN 1 ELSE 0 END) montant_remb_neg,
  sum(CASE WHEN cout_traitement < 0 THEN 1 ELSE 0 END) cout_trait_neg
FROM 'donnees/retours.csv';
SELECT count(*) n, count(DISTINCT retour_id) dk, count(*)-count(DISTINCT retour_id) surnum,
sum(CASE WHEN retour_id IN (SELECT retour_id FROM 'donnees/retours.csv' GROUP BY retour_id HAVING count(*)>1) THEN 1 ELSE 0 END) lignes_dupes
FROM 'donnees/retours.csv';
```

### R23 — `[CSV]` Distribution motifs `retours` et exposition

```sql
SELECT motif, count(*) n, sum(montant_rembourse) remb, sum(cout_traitement) cout
FROM 'donnees/retours.csv' GROUP BY motif ORDER BY n DESC;
SELECT sum(CASE WHEN motif <> lower(trim(motif)) THEN 1 ELSE 0 END) motif_casse_espace FROM 'donnees/retours.csv';
```

### R24 — `[CSV]` Orphelins `retours.vente_id`

```sql
SELECT sum(CASE WHEN v.vente_id IS NULL THEN 1 ELSE 0 END) orphelins,
sum(CASE WHEN v.vente_id IS NULL THEN r.montant_rembourse ELSE 0 END) remb_orphelin,
sum(CASE WHEN v.vente_id IS NULL THEN r.cout_traitement ELSE 0 END) cout_orphelin
FROM 'donnees/retours.csv' r LEFT JOIN 'donnees/ventes.csv' v ON r.vente_id=v.vente_id;
```

### R25 — `[CSV]` Contrôles dates/cohérence `retours`

```sql
SELECT count(*) n, sum(CASE WHEN TRY_CAST(date_retour AS DATE) IS NULL AND date_retour IS NOT NULL THEN 1 ELSE 0 END) bad_date
FROM 'donnees/retours.csv';
SELECT sum(CASE WHEN d.date_key IS NULL THEN 1 ELSE 0 END) retours_date_orpheline
FROM 'donnees/retours.csv' r
LEFT JOIN 'donnees/dates.csv' d ON CAST(strftime(r.date_retour,'%Y%m%d') AS BIGINT)=d.date_key;
SELECT sum(CASE WHEN r.quantite_retournee > v.quantite THEN 1 ELSE 0 END) AS qte_retour_gt_qte_vente,
       sum(CASE WHEN r.quantite_retournee > v.quantite THEN r.montant_rembourse ELSE 0 END) AS remb_concerne,
       sum(CASE WHEN r.quantite_retournee > v.quantite THEN r.cout_traitement ELSE 0 END) AS cout_concerne
FROM 'donnees/retours.csv' r JOIN 'donnees/ventes.csv' v ON r.vente_id=v.vente_id;
```

### R26 — `[CSV]` Qualité/doublons `avis`

```sql
SELECT
  count(*) n,
  sum(CASE WHEN avis_id IS NULL THEN 1 ELSE 0 END) avis_id_null,
  sum(CASE WHEN vente_id IS NULL THEN 1 ELSE 0 END) vente_id_null,
  sum(CASE WHEN produit_key IS NULL THEN 1 ELSE 0 END) produit_key_null,
  sum(CASE WHEN date_avis IS NULL THEN 1 ELSE 0 END) date_avis_null,
  sum(CASE WHEN note IS NULL THEN 1 ELSE 0 END) note_null,
  sum(CASE WHEN commentaire IS NULL OR trim(commentaire)='' THEN 1 ELSE 0 END) commentaire_null_vide,
  sum(CASE WHEN note < 1 OR note > 5 THEN 1 ELSE 0 END) note_hors_1_5
FROM 'donnees/avis.csv';
SELECT count(*) n, count(DISTINCT avis_id) dk, count(*)-count(DISTINCT avis_id) surnum,
sum(CASE WHEN avis_id IN (SELECT avis_id FROM 'donnees/avis.csv' GROUP BY avis_id HAVING count(*)>1) THEN 1 ELSE 0 END) lignes_dupes
FROM 'donnees/avis.csv';
```

### R27 — `[CSV]` Distribution notes `avis`

```sql
SELECT note, count(*) n FROM 'donnees/avis.csv' GROUP BY note ORDER BY note;
```

### R28 — `[CSV]` Orphelins/dates `avis`

```sql
SELECT sum(CASE WHEN v.vente_id IS NULL THEN 1 ELSE 0 END) avis_orphelin_vente,
       sum(CASE WHEN p.produit_key IS NULL THEN 1 ELSE 0 END) avis_orphelin_produit
FROM 'donnees/avis.csv' a
LEFT JOIN 'donnees/ventes.csv' v ON a.vente_id=v.vente_id
LEFT JOIN 'donnees/produits.csv' p ON a.produit_key=p.produit_key;
SELECT count(*) n, sum(CASE WHEN TRY_CAST(date_avis AS DATE) IS NULL AND date_avis IS NOT NULL THEN 1 ELSE 0 END) bad_date
FROM 'donnees/avis.csv';
SELECT sum(CASE WHEN d.date_key IS NULL THEN 1 ELSE 0 END) avis_date_orpheline
FROM 'donnees/avis.csv' a
LEFT JOIN 'donnees/dates.csv' d ON CAST(strftime(a.date_avis,'%Y%m%d') AS BIGINT)=d.date_key;
```

### R29 — `[CSV]` Orphelins `ventes.produit_key`

```sql
SELECT
  sum(CASE WHEN p.produit_key IS NULL THEN 1 ELSE 0 END) AS produit_orphelin,
  sum(CASE WHEN p.produit_key IS NULL THEN TRY_CAST(replace(replace(trim(CAST(v.montant_vente AS VARCHAR)),',','.'),' ','') AS DOUBLE) ELSE 0 END) AS mv_orphelin,
  sum(CASE WHEN p.produit_key IS NULL THEN v.montant_brut ELSE 0 END) AS mb_orphelin,
  sum(CASE WHEN p.produit_key IS NULL THEN v.marge ELSE 0 END) AS mg_orphelin
FROM 'donnees/ventes.csv' v LEFT JOIN 'donnees/produits.csv' p ON v.produit_key=p.produit_key;
```

### R30 — `[CSV]` Orphelins `ventes.canal_key`

```sql
SELECT
  sum(CASE WHEN ca.canal_key IS NULL THEN 1 ELSE 0 END) AS canal_orphelin,
  sum(CASE WHEN ca.canal_key IS NULL THEN TRY_CAST(replace(replace(trim(CAST(v.montant_vente AS VARCHAR)),',','.'),' ','') AS DOUBLE) ELSE 0 END) AS mv_orphelin,
  sum(CASE WHEN ca.canal_key IS NULL THEN v.montant_brut ELSE 0 END) AS mb_orphelin,
  sum(CASE WHEN ca.canal_key IS NULL THEN v.marge ELSE 0 END) AS mg_orphelin
FROM 'donnees/ventes.csv' v LEFT JOIN 'donnees/canaux.csv' ca ON v.canal_key=ca.canal_key;
```

### R31 — `[CSV]` Orphelins `ventes.date_key` (join direct)

```sql
SELECT
  sum(CASE WHEN d.date_key IS NULL THEN 1 ELSE 0 END) AS date_orpheline,
  sum(CASE WHEN d.date_key IS NULL THEN TRY_CAST(replace(replace(trim(CAST(v.montant_vente AS VARCHAR)),',','.'),' ','') AS DOUBLE) ELSE 0 END) AS mv_orphelin,
  sum(CASE WHEN d.date_key IS NULL THEN v.montant_brut ELSE 0 END) AS mb_orphelin,
  sum(CASE WHEN d.date_key IS NULL THEN v.marge ELSE 0 END) AS mg_orphelin
FROM 'donnees/ventes.csv' v LEFT JOIN 'donnees/dates.csv' d ON v.date_key=d.date_key;
```

### R32 — `[base]` Schémas/tables (DuckDB readonly)

```sql
-- exécuté via: duckdb -readonly donnees/pixelshope_ia.duckdb -c "..."
DESCRIBE ventes; DESCRIBE clients; DESCRIBE produits; DESCRIBE canaux; DESCRIBE dates;
DESCRIBE acquisition; DESCRIBE trafic; DESCRIBE retours; DESCRIBE avis;
```

### R33 — `[base]` Contrôle anomalies clés ventes (DuckDB readonly)

```sql
-- exécuté via: duckdb -readonly donnees/pixelshope_ia.duckdb -c "..."
WITH d AS (
  SELECT *, TRY_CAST(replace(replace(trim(CAST(montant_vente AS VARCHAR)),',','.'),' ','') AS DOUBLE) mv
  FROM ventes
)
SELECT
  sum(CASE WHEN vente_id IN (SELECT vente_id FROM d GROUP BY vente_id HAVING count(*)>1) THEN 1 ELSE 0 END) AS lignes_vente_id_dupe,
  count(*)-count(DISTINCT vente_id) AS lignes_surnum_vente_id,
  sum(CASE WHEN lower(trim(statut)) NOT IN ('livree','annulee') THEN 1 ELSE 0 END) AS statut_non_canonique,
  sum(CASE WHEN CAST(montant_vente AS VARCHAR) LIKE '%,%' THEN 1 ELSE 0 END) AS montant_vente_virgule
FROM d;
```

### R34 — `[CSV]` Schémas CSV

```sql
DESCRIBE SELECT * FROM 'donnees/ventes.csv'; DESCRIBE SELECT * FROM 'donnees/clients.csv';
DESCRIBE SELECT * FROM 'donnees/produits.csv'; DESCRIBE SELECT * FROM 'donnees/canaux.csv';
DESCRIBE SELECT * FROM 'donnees/dates.csv'; DESCRIBE SELECT * FROM 'donnees/acquisition.csv';
DESCRIBE SELECT * FROM 'donnees/trafic.csv'; DESCRIBE SELECT * FROM 'donnees/retours.csv';
DESCRIBE SELECT * FROM 'donnees/avis.csv';
```

### R35 — `[CSV]` Contrôle du cast `montant_vente`

```sql
WITH d AS (
  SELECT *, TRY_CAST(replace(replace(trim(CAST(montant_vente AS VARCHAR)),',','.'),' ','') AS DOUBLE) AS mv
  FROM 'donnees/ventes.csv'
)
SELECT count(*) AS n_total, count(mv) AS n_mv_cast, count(*) - count(mv) AS mv_ecartes_cast,
  sum(CASE WHEN montant_vente IS NULL THEN 1 ELSE 0 END) AS mv_null,
  sum(CASE WHEN CAST(montant_vente AS VARCHAR) = '' THEN 1 ELSE 0 END) AS mv_vide,
  sum(CASE WHEN montant_vente IS NOT NULL AND trim(CAST(montant_vente AS VARCHAR))='' THEN 1 ELSE 0 END) AS mv_blanc,
  sum(mv) AS somme_mv,
  count(montant_brut) AS n_montant_brut, sum(CASE WHEN montant_brut IS NULL THEN 1 ELSE 0 END) AS montant_brut_null,
  count(cout_total) AS n_cout_total, sum(CASE WHEN cout_total IS NULL THEN 1 ELSE 0 END) AS cout_total_null,
  count(marge) AS n_marge, sum(CASE WHEN marge IS NULL THEN 1 ELSE 0 END) AS marge_null,
  count(quantite) AS n_quantite, sum(CASE WHEN quantite IS NULL THEN 1 ELSE 0 END) AS quantite_null
FROM d;
```

### R36 — `[CSV]` Relation remise / montant brut / montant vendu

```sql
WITH d AS (
  SELECT *, TRY_CAST(replace(replace(trim(CAST(montant_vente AS VARCHAR)),',','.'),' ','') AS DOUBLE) AS mv
  FROM 'donnees/ventes.csv'
)
SELECT sum(CASE WHEN abs(mv - (montant_brut - remise)) <= 0.01 THEN 1 ELSE 0 END) AS n_relation_ok_tol001,
  sum(CASE WHEN remise > montant_brut THEN 1 ELSE 0 END) AS n_remise_gt_brut,
  sum(CASE WHEN remise > montant_brut THEN mv ELSE 0 END) AS mv_remise_gt_brut,
  sum(CASE WHEN remise > montant_brut THEN montant_brut ELSE 0 END) AS mb_remise_gt_brut,
  sum(CASE WHEN remise > montant_brut THEN marge ELSE 0 END) AS marge_remise_gt_brut,
  sum(CASE WHEN mv < 0 THEN 1 ELSE 0 END) AS n_mv_negatif,
  min(remise) AS min_remise, max(remise) AS max_remise,
  min(montant_brut - remise) AS min_brut_moins_remise, max(montant_brut - remise) AS max_brut_moins_remise
FROM d;
```

**R36 — note historique.** Formule historique, conservée telle quelle ; remplacée par R52 pour l'interprétation de l'unité de remise (taux mixte fraction/pourcentage). La relation correcte est `mv ≈ montant_brut × (1 − remise_norm)` (R52/R53), pas `mv ≈ montant_brut − remise`.

### R37 — `[CSV]` Retours hors/dans calendrier — exposition isolée

```sql
WITH r AS (
  SELECT r.*, CAST(strftime(r.date_retour,'%Y%m%d') AS BIGINT) AS dk
  FROM 'donnees/retours.csv' r
), j AS (
  SELECT r.*, CASE WHEN d.date_key IS NULL THEN 1 ELSE 0 END AS hors_cal
  FROM r LEFT JOIN 'donnees/dates.csv' d ON r.dk=d.date_key
)
SELECT sum(CASE WHEN hors_cal=1 THEN 1 ELSE 0 END) AS n_hors_calendrier,
  sum(CASE WHEN hors_cal=1 THEN montant_rembourse ELSE 0 END) AS remb_hors_cal,
  sum(CASE WHEN hors_cal=1 THEN cout_traitement ELSE 0 END) AS cout_hors_cal,
  sum(CASE WHEN hors_cal=0 THEN 1 ELSE 0 END) AS n_dans_calendrier,
  sum(CASE WHEN hors_cal=0 THEN montant_rembourse ELSE 0 END) AS remb_dans_cal,
  sum(CASE WHEN hors_cal=0 THEN cout_traitement ELSE 0 END) AS cout_dans_cal
FROM j;
```

### R38 — `[CSV]` Min/max du calendrier `dates`

```sql
SELECT min(date) AS min_date, max(date) AS max_date, count(*) AS n, min(date_key) AS min_date_key, max(date_key) AS max_date_key
FROM 'donnees/dates.csv';
```

### R39 — `[CSV]` Min/max des `date_key` valides de `ventes`

```sql
SELECT min(date_key) AS min_date_key_valide, max(date_key) AS max_date_key_valide, count(*) AS n_valide
FROM 'donnees/ventes.csv'
WHERE TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') IS NOT NULL;
```

### R40 — `[CSV]` Casse/espaces `produits.categorie` distingués

```sql
SELECT sum(CASE WHEN categorie <> lower(categorie) AND categorie = trim(categorie) THEN 1 ELSE 0 END) AS casse_seule,
  sum(CASE WHEN categorie <> trim(categorie) AND categorie = lower(categorie) THEN 1 ELSE 0 END) AS espaces_seuls,
  sum(CASE WHEN categorie <> lower(categorie) OR categorie <> trim(categorie) THEN 1 ELSE 0 END) AS casse_ou_espace,
  sum(CASE WHEN categorie <> lower(trim(categorie)) THEN 1 ELSE 0 END) AS casse_ou_espace_normalise
FROM 'donnees/produits.csv';
```

### R41 — `[CSV]` Casse/espaces `clients.segment` distingués

```sql
SELECT sum(CASE WHEN segment <> lower(segment) AND segment = trim(segment) THEN 1 ELSE 0 END) AS casse_seule,
  sum(CASE WHEN segment <> trim(segment) AND segment = lower(segment) THEN 1 ELSE 0 END) AS espaces_seuls,
  sum(CASE WHEN segment <> lower(segment) OR segment <> trim(segment) THEN 1 ELSE 0 END) AS casse_ou_espace,
  sum(CASE WHEN segment <> lower(trim(segment)) THEN 1 ELSE 0 END) AS casse_ou_espace_normalise
FROM 'donnees/clients.csv';
```

### R42 — `[CSV]` Montants retours nuls/zéro/négatifs

```sql
SELECT sum(CASE WHEN montant_rembourse IS NULL THEN 1 ELSE 0 END) AS remb_null,
  sum(CASE WHEN montant_rembourse = 0 THEN 1 ELSE 0 END) AS remb_zero,
  sum(CASE WHEN montant_rembourse < 0 THEN 1 ELSE 0 END) AS remb_neg,
  sum(CASE WHEN cout_traitement IS NULL THEN 1 ELSE 0 END) AS cout_null,
  sum(CASE WHEN cout_traitement = 0 THEN 1 ELSE 0 END) AS cout_zero,
  sum(CASE WHEN cout_traitement < 0 THEN 1 ELSE 0 END) AS cout_neg
FROM 'donnees/retours.csv';
```

### R43 — `[CSV]` Espaces dans `montant_vente` distingués

```sql
WITH d AS (
  SELECT CAST(montant_vente AS VARCHAR) AS mv_txt,
    TRY_CAST(replace(replace(trim(CAST(montant_vente AS VARCHAR)),',','.'),' ','') AS DOUBLE) AS mv
  FROM 'donnees/ventes.csv'
)
SELECT sum(CASE WHEN mv_txt IS NULL THEN 1 ELSE 0 END) AS mv_null,
  sum(CASE WHEN mv_txt = '' THEN 1 ELSE 0 END) AS mv_vide,
  sum(CASE WHEN mv_txt IS NOT NULL AND trim(mv_txt)='' THEN 1 ELSE 0 END) AS mv_blanc,
  sum(CASE WHEN mv_txt <> trim(mv_txt) THEN 1 ELSE 0 END) AS mv_espaces_externes,
  sum(CASE WHEN regexp_matches(trim(mv_txt), '\\s') THEN 1 ELSE 0 END) AS mv_espaces_internes_apres_trim,
  sum(CASE WHEN regexp_matches(mv_txt, '\\s') THEN 1 ELSE 0 END) AS mv_espaces_regex_brut
FROM d;
```

> R49 a testé les deux formes, `'\s'` (une barre visible) et `'\\s'` (deux barres visibles) : dans cet environnement DuckDB, toutes deux matchent un espace (R49c), aucune ne matche un backslash littéral suivi de `s`. Le « 0 espace interne » de A01 n'est donc pas un faux négatif d'échappement ici. La forme B à deux barres visibles est conservée dans R43.

### R44 — `[CSV]` Ex aequo des clés dupliquées `vente_id`

```sql
WITH d AS (SELECT vente_id, commande_id, count(*) AS n FROM 'donnees/ventes.csv' GROUP BY 1,2)
SELECT count(*) AS paires_vente_commande_dupliquees,
  sum(CASE WHEN n>1 THEN 1 ELSE 0 END) AS paires_avec_exaequo,
  sum(CASE WHEN n>1 THEN n ELSE 0 END) AS lignes_dans_paires_exaequo
FROM d
WHERE vente_id IN (SELECT vente_id FROM 'donnees/ventes.csv' GROUP BY vente_id HAVING count(*)>1);
```

### R45 — `[CSV]` Déduplication par proxy `file_row_number` (simulation, non appliquée)

```sql
-- Tentative non exécutable ici : read_csv('donnees/ventes.csv', file_row_number=true)
-- Erreur : Binder: The file_row_number option is not supported by this reader
-- Proxy exécutable utilisé :
WITH d AS (
  SELECT *, TRY_CAST(replace(replace(trim(CAST(montant_vente AS VARCHAR)),',','.'),' ','') AS DOUBLE) AS mv,
    row_number() OVER () AS file_row_number
  FROM read_csv('donnees/ventes.csv', header=true, auto_detect=true)
), dedup AS (
  SELECT * EXCLUDE(rn) FROM (
    SELECT *, row_number() OVER (PARTITION BY vente_id ORDER BY file_row_number) rn FROM d
  ) WHERE rn=1
)
SELECT 'avant' etat, count(*) n, sum(mv) mv, sum(montant_brut) mb, sum(marge) mg FROM d
UNION ALL
SELECT 'apres_dedup_file_row_number', count(*), sum(mv), sum(montant_brut), sum(marge) FROM dedup;
```

### R46 — `[CSV]` Distribution `clients.segment` normalisée

```sql
SELECT lower(trim(segment)) AS segment_norm, count(*) AS n
FROM 'donnees/clients.csv' GROUP BY 1 ORDER BY n DESC, 1;
```

### R47 — `[CSV]` Contrôles qualité `trafic`

```sql
SELECT sum(CASE WHEN mois NOT SIMILAR TO '[0-9]{4}-[0-9]{2}' THEN 1 ELSE 0 END) AS mois_format_bad,
  sum(CASE WHEN canal <> lower(trim(canal)) THEN 1 ELSE 0 END) AS canal_casse_espace,
  sum(CASE WHEN visites < 0 OR ajouts_panier < 0 OR commandes < 0 THEN 1 ELSE 0 END) AS negatifs,
  sum(CASE WHEN ajouts_panier > visites THEN 1 ELSE 0 END) AS ajouts_gt_visites,
  sum(CASE WHEN commandes > ajouts_panier THEN 1 ELSE 0 END) AS cmd_gt_ajouts
FROM 'donnees/trafic.csv';
```

### R48 — `[CSV]` Doublons `(mois, canal)` `trafic`

```sql
SELECT count(*) n, count(DISTINCT (mois||'|'||canal)) dk, count(*)-count(DISTINCT (mois||'|'||canal)) surnum
FROM 'donnees/trafic.csv';
```

### R49 — `[CSV]` Échappement regex — comparaison des deux formes

```sql
WITH d AS (SELECT CAST(montant_vente AS VARCHAR) AS mv_txt FROM 'donnees/ventes.csv')
SELECT 'A_one_backslash' AS variant, sum(CASE WHEN regexp_matches(trim(mv_txt), '\s') THEN 1 ELSE 0 END) AS n_match FROM d
UNION ALL
SELECT 'B_two_backslashes', sum(CASE WHEN regexp_matches(trim(mv_txt), '\\s') THEN 1 ELSE 0 END) FROM d;
```

> Résultat : variante A `n_match=0`, variante B `n_match=0`.

### R49b — `[CSV]` Espaces externes et backslash littéral

```sql
WITH d AS (SELECT CAST(montant_vente AS VARCHAR) AS mv_txt FROM 'donnees/ventes.csv')
SELECT sum(CASE WHEN mv_txt <> trim(mv_txt) THEN 1 ELSE 0 END) AS mv_espaces_externes,
  sum(CASE WHEN regexp_matches(mv_txt, '\\\\') THEN 1 ELSE 0 END) AS mv_backslash_litteral
FROM d;
```

> Résultat : `mv_espaces_externes=0`, `mv_backslash_litteral=0`.

### R49c — `[CSV]` Sémantique des deux formes sur des chaînes témoins

```sql
SELECT regexp_matches('a b', '\s') AS a_one, regexp_matches('a b', '\\s') AS b_two,
  regexp_matches('a\\sb', '\s') AS lit_one, regexp_matches('a\\sb', '\\s') AS lit_two;
```

> Résultat : `'a b'` → true dans les deux formes ; `'a\\sb'` → false dans les deux formes.

### R50 — `[CSV]` Distribution des motifs `retours` normalisée

```sql
WITH obs AS (
  SELECT lower(trim(motif)) AS motif_norm, count(*) AS n,
         sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout
  FROM 'donnees/retours.csv' GROUP BY 1
)
SELECT * FROM obs ORDER BY n DESC, motif_norm;
```

### R50b — `[CSV]` Contrôle du vocabulaire des motifs `retours`

```sql
WITH obs AS (
  SELECT lower(trim(motif)) AS motif_norm, count(*) AS n,
         sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout
  FROM 'donnees/retours.csv' GROUP BY 1
)
SELECT sum(CASE WHEN motif_norm NOT IN (
  'taille_inadaptee','produit_defectueux','ne_correspond_pas',
  'changement_d_avis','erreur_de_commande','livraison_en_retard'
) THEN n ELSE 0 END) AS n_hors_vocab,
sum(CASE WHEN motif_norm NOT IN (
  'taille_inadaptee','produit_defectueux','ne_correspond_pas',
  'changement_d_avis','erreur_de_commande','livraison_en_retard'
) THEN remb ELSE 0 END) AS remb_hors_vocab,
sum(CASE WHEN motif_norm NOT IN (
  'taille_inadaptee','produit_defectueux','ne_correspond_pas',
  'changement_d_avis','erreur_de_commande','livraison_en_retard'
) THEN cout ELSE 0 END) AS cout_hors_vocab
FROM obs;
```

> Résultat : `n_hors_vocab=0`, `remb_hors_vocab=0,00 €`, `cout_hors_vocab=0,00 €`. Contrôle de vocabulaire uniquement, pas d'exactitude sémantique du motif déclaré.

### R51 — `[CSV]` Deltas R08 vs R45 au centime près

```sql
WITH d AS (
  SELECT vente_id,
    TRY_CAST(replace(replace(trim(CAST(montant_vente AS VARCHAR)),',','.'),' ','') AS DOUBLE) AS mv,
    montant_brut, marge, row_number() OVER () AS file_row_number
  FROM read_csv('donnees/ventes.csv', header=true, auto_detect=true)
), dedup AS (
  SELECT * EXCLUDE(rn) FROM (
    SELECT *, row_number() OVER (PARTITION BY vente_id ORDER BY file_row_number) rn FROM d
  ) WHERE rn=1
), agg AS (SELECT sum(mv) AS mv_raw, sum(montant_brut) AS mb_raw, sum(marge) AS mg_raw FROM dedup)
SELECT mv_raw, mb_raw, mg_raw,
  mv_raw - 935259.66 AS delta_mv_vs_r08,
  mb_raw - 1064049.12 AS delta_mb_vs_r08,
  mg_raw - 305929.00 AS delta_mg_vs_r08,
  abs(mv_raw - 935259.66) <= 0.005 AS mv_nul_centime,
  abs(mb_raw - 1064049.12) <= 0.005 AS mb_nul_centime,
  abs(mg_raw - 305929.00) <= 0.005 AS mg_nul_centime
FROM agg;
```

> Résultat : deltas `0 €`, `−2,33×10⁻¹⁰ €`, `0 €` — mêmes totaux au centime près, sans validation métier du départage.

### R52 — `[CSV]` Unité de remise : fraction vs pourcentage

```sql
-- R52 — [CSV]
WITH d AS (
  SELECT *, TRY_CAST(replace(replace(trim(CAST(montant_vente AS VARCHAR)),',','.'),' ','') AS DOUBLE) AS mv,
    CASE WHEN remise > 1 THEN remise/100.0 ELSE remise END AS remise_norm,
    CASE WHEN remise > 1 THEN 'pourcentage' ELSE 'fraction' END AS fmt
  FROM 'donnees/ventes.csv'
)
SELECT count(*) AS n_total, sum(CASE WHEN remise IS NULL THEN 1 ELSE 0 END) AS remise_null,
  sum(CASE WHEN remise < 0 THEN 1 ELSE 0 END) AS remise_neg,
  sum(CASE WHEN remise > 1 THEN 1 ELSE 0 END) AS n_remise_gt1,
  min(CASE WHEN remise > 1 THEN remise END) AS min_remise_gt1,
  max(CASE WHEN remise > 1 THEN remise END) AS max_remise_gt1,
  min(CASE WHEN remise <= 1 THEN remise END) AS min_remise_le1,
  max(CASE WHEN remise <= 1 THEN remise END) AS max_remise_le1,
  sum(CASE WHEN abs(mv - montant_brut*(1-remise_norm)) <= 0.01 THEN 1 ELSE 0 END) AS n_relation_norm_ok
FROM d;
```

### R53 — `[base]` Confirmation de l'unité de remise en base `-readonly`

```sql
-- R53 — [base], duckdb -readonly donnees/pixelshope_ia.duckdb
WITH d AS (
  SELECT *, TRY_CAST(replace(replace(trim(CAST(montant_vente AS VARCHAR)),',','.'),' ','') AS DOUBLE) AS mv,
    CASE WHEN remise > 1 THEN remise/100.0 ELSE remise END AS remise_norm
  FROM ventes
)
SELECT count(*) AS n_total, sum(CASE WHEN remise > 1 THEN 1 ELSE 0 END) AS n_remise_gt1,
  sum(CASE WHEN abs(mv - montant_brut*(1-remise_norm)) <= 0.01 THEN 1 ELSE 0 END) AS n_relation_norm_ok
FROM d;
```

### R54 — `[CSV]` Recoupement de l'ancien contrôle A07 avec les 87 lignes pourcentage

```sql
-- R54 — [CSV]
WITH d AS (
  SELECT *, TRY_CAST(replace(replace(trim(CAST(montant_vente AS VARCHAR)),',','.'),' ','') AS DOUBLE) AS mv,
    CASE WHEN remise > 1 THEN remise/100.0 ELSE remise END AS remise_norm
  FROM 'donnees/ventes.csv'
)
SELECT sum(CASE WHEN remise > montant_brut THEN 1 ELSE 0 END) AS n_a07,
  sum(CASE WHEN remise > montant_brut AND remise > 1 THEN 1 ELSE 0 END) AS a07_dans_87,
  sum(CASE WHEN remise > montant_brut AND remise <= 1 THEN 1 ELSE 0 END) AS a07_hors_87
FROM d;
```

### R55 — `[CSV]` Détail financier des 5 anciennes lignes A07

```sql
-- R55 — [CSV]
WITH d AS (
  SELECT vente_id, commande_id, montant_brut, remise, marge,
    TRY_CAST(replace(replace(trim(CAST(montant_vente AS VARCHAR)),',','.'),' ','') AS DOUBLE) AS mv,
    CASE WHEN remise > 1 THEN remise/100.0 ELSE remise END AS remise_norm,
    CASE WHEN remise > 1 THEN 'pourcentage' ELSE 'fraction' END AS fmt
  FROM 'donnees/ventes.csv'
)
SELECT vente_id, commande_id, montant_brut, remise AS remise_brut, remise_norm, fmt, mv, marge,
  round(montant_brut*(1-remise_norm),2) AS mv_calc_norm,
  round(montant_brut*(1-remise),2) AS mv_calc_brut
FROM d WHERE remise > montant_brut ORDER BY vente_id;
```

### R56 — `[CSV]` Exposition des 87 lignes pourcentage et scénario non corrigé

```sql
-- R56 — [CSV]
WITH d AS (
  SELECT *, TRY_CAST(replace(replace(trim(CAST(montant_vente AS VARCHAR)),',','.'),' ','') AS DOUBLE) AS mv,
    CASE WHEN remise > 1 THEN remise/100.0 ELSE remise END AS remise_norm,
    CASE WHEN remise > 1 THEN 1 ELSE 0 END AS is_pct
  FROM 'donnees/ventes.csv'
)
SELECT sum(CASE WHEN is_pct=1 THEN 1 ELSE 0 END) AS n_87,
  sum(CASE WHEN is_pct=1 THEN mv ELSE 0 END) AS mv_obs_87,
  sum(CASE WHEN is_pct=1 THEN montant_brut ELSE 0 END) AS mb_87,
  sum(CASE WHEN is_pct=1 THEN marge ELSE 0 END) AS mg_87,
  sum(CASE WHEN is_pct=1 THEN montant_brut*(1-remise_norm) ELSE 0 END) AS mv_calc_norm_87,
  sum(CASE WHEN is_pct=1 THEN mv - montant_brut*(1-remise_norm) ELSE 0 END) AS ecart_obs_vs_norm_87,
  sum(CASE WHEN is_pct=1 THEN montant_brut*(1-remise) ELSE 0 END) AS mv_calc_brut_87,
  sum(CASE WHEN is_pct=1 THEN mv - montant_brut*(1-remise) ELSE 0 END) AS ecart_obs_vs_brut_87
FROM d;
```

### R57 — `[CSV]` Contrôle global des deux unités sur 8 779 lignes

```sql
-- R57 — [CSV]
WITH d AS (
  SELECT *, TRY_CAST(replace(replace(trim(CAST(montant_vente AS VARCHAR)),',','.'),' ','') AS DOUBLE) AS mv,
    CASE WHEN remise > 1 THEN remise/100.0 ELSE remise END AS remise_norm,
    CASE WHEN remise > 1 THEN 1 ELSE 0 END AS is_pct
  FROM 'donnees/ventes.csv'
)
SELECT sum(CASE WHEN is_pct=0 THEN 1 ELSE 0 END) AS n_8692,
  sum(CASE WHEN is_pct=0 THEN mv ELSE 0 END) AS mv_obs_8692,
  sum(CASE WHEN is_pct=0 THEN montant_brut*(1-remise_norm) ELSE 0 END) AS mv_calc_norm_8692,
  sum(CASE WHEN is_pct=0 THEN mv - montant_brut*(1-remise_norm) ELSE 0 END) AS ecart_8692,
  count(*) AS n_total, sum(mv) AS mv_obs_total,
  sum(montant_brut*(1-remise_norm)) AS mv_calc_norm_total,
  sum(mv - montant_brut*(1-remise_norm)) AS ecart_total
FROM d;
```

### R58 — `[CSV]` Taux de remise moyen : lectures brutes et normalisées

```sql
-- R58 — [CSV]
WITH d AS (
  SELECT *, TRY_CAST(replace(replace(trim(CAST(montant_vente AS VARCHAR)),',','.'),' ','') AS DOUBLE) AS mv,
    CASE WHEN remise > 1 THEN remise/100.0 ELSE remise END AS remise_norm,
    CASE WHEN remise > 1 THEN 1 ELSE 0 END AS is_pct
  FROM 'donnees/ventes.csv'
)
SELECT avg(remise) AS avg_remise_brut, avg(remise_norm) AS avg_remise_norm_all,
  sum(montant_brut*remise_norm)/sum(montant_brut) AS avg_remise_norm_pond_mb,
  avg(CASE WHEN montant_brut<>0 THEN 1 - mv/montant_brut END) AS avg_taux_implicite_simple,
  sum(CASE WHEN montant_brut<>0 THEN montant_brut*(1 - mv/montant_brut) ELSE 0 END)/sum(montant_brut) AS avg_taux_implicite_pond_mb,
  avg(CASE WHEN is_pct=1 THEN remise_norm END) AS avg_norm_87,
  avg(CASE WHEN is_pct=0 THEN remise_norm END) AS avg_norm_8692
FROM d;
```
