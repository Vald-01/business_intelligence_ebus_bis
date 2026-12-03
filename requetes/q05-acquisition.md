# Q05 — Les sources d’acquisition dégagent 165 001,22 € après coût, sans écart base/CSV au centime

**Source** — Traces d’exécution fournies par l’analyste ; comparaison base/CSV intégrée dans ce fichier unique, sans fichier séparé. Commandes réellement utilisées : base `duckdb -readonly donnees/pixelshope_ia.duckdb -c "<SQL>"` ; CSV `duckdb -c "<SQL>"` ; comparaisons `X01`–`X03` exécutées avec la base `-readonly` en une requête qui lit aussi les CSV. Aucune écriture, aucune erreur SQL, aucun chiffre inventé. Convention d’écart : **CSV − base** ; résidus `DOUBLE`, nuls au centime. 33 blocs au total : `M01` est le bloc principal, les 32 autres sont en annexe.

**La question** — Par source, au total et par année, quelle est la rentabilité des sources d’acquisition, et les chiffres sont-ils identiques en base et en CSV ?

**La requête** — Bloc principal `M01` (base, rentabilité par source). Décimales brutes conservées ci-dessous.

```sql
-- M01 [base]
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes), d AS (SELECT DISTINCT * FROM raw), f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree, TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d), ret AS (SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout_trait FROM retours GROUP BY vente_id), v AS (SELECT * FROM f WHERE is_livree AND dt IS NOT NULL AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'), vl AS (SELECT v.*, COALESCE(ret.remb,0) AS remb, COALESCE(ret.cout_trait,0) AS cout_trait FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id), acq AS (SELECT commande_id, lower(trim(source)) AS source_norm, cout_acquisition FROM acquisition), vparcmd AS (SELECT commande_id, count(*) AS nb_lignes, sum(mv) AS ca_avant, sum(remb) AS remboursements, sum(cout_trait) AS cout_traitement, sum(mv - cout_total - remb - cout_trait) AS marge_apres FROM vl GROUP BY 1), vcout AS (SELECT commande_id, sum(cout_total) AS cout_total FROM v GROUP BY 1) SELECT a.source_norm, count(DISTINCT a.commande_id) AS n_commandes, count(DISTINCT CASE WHEN a.cout_acquisition > 0 THEN a.commande_id END) AS n_commandes_cout_positif, count(DISTINCT vp.commande_id) AS n_commandes_avec_vente_retenue, count(DISTINCT CASE WHEN vp.marge_apres < 0 THEN vp.commande_id END) AS n_commandes_marge_negative, COALESCE(sum(vp.nb_lignes),0) AS nb_lignes, COALESCE(sum(vp.ca_avant),0) AS ca_avant, COALESCE(sum(vp.remboursements),0) AS remboursements, COALESCE(sum(vp.ca_avant),0) - COALESCE(sum(vp.remboursements),0) AS ca_net, COALESCE(sum(vc.cout_total),0) AS cout_total_ventes, COALESCE(sum(vp.cout_traitement),0) AS frais_traitement, COALESCE(sum(vp.marge_apres),0) AS marge_apres_tous, sum(a.cout_acquisition) AS cout_acquisition, COALESCE(sum(vp.marge_apres),0) - sum(a.cout_acquisition) AS resultat_apres_acq, (COALESCE(sum(vp.marge_apres),0) - sum(a.cout_acquisition)) / NULLIF(sum(a.cout_acquisition),0) AS resultat_par_euro, sum(a.cout_acquisition) / NULLIF(count(DISTINCT vp.commande_id),0) AS cout_acq_par_cmd_avec_vente FROM acq a LEFT JOIN vparcmd vp ON a.commande_id = vp.commande_id LEFT JOIN vcout vc ON a.commande_id = vc.commande_id GROUP BY 1 ORDER BY 1;
```

| source_norm:VARCHAR | n_commandes:BIGINT | n_commandes_cout_positif:BIGINT | n_commandes_avec_vente_retenue:BIGINT | n_commandes_marge_negative:BIGINT | nb_lignes:HUGEINT | ca_avant:DOUBLE | remboursements:DOUBLE | ca_net:DOUBLE | cout_total_ventes:DOUBLE | frais_traitement:DOUBLE | marge_apres_tous:DOUBLE | cout_acquisition:DOUBLE | resultat_apres_acq:DOUBLE | resultat_par_euro:DOUBLE | cout_acq_par_cmd_avec_vente:DOUBLE |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| affiliation | 242 | 242 | 229 | 36 | 407 | 45258.08999999998 | 3379.56 | 41878.529999999984 | 30344.51 | 238.30999999999997 | 11295.710000000003 | 3791.4600000000014 | 7504.250000000002 | 1.9792507371830375 | 16.55659388646289 |
| direct | 657 | 0 | 610 | 104 | 1236 | 148818.48999999996 | 15496.77 | 133321.71999999997 | 103676.50000000004 | 838.11 | 28807.109999999982 | 0.0 | 28807.109999999982 | NULL | 0.0 |
| email | 869 | 869 | 819 | 123 | 1827 | 255054.39999999985 | 15199.689999999997 | 239854.70999999985 | 173470.08000000025 | 1115.7599999999998 | 65268.86999999996 | 151.67999999999972 | 65117.18999999996 | 429.30636867088657 | 0.18520146520146485 |
| organique | 812 | 0 | 769 | 138 | 1447 | 148163.23999999996 | 16001.120000000006 | 132162.11999999997 | 98179.10000000005 | 1043.1000000000004 | 32939.920000000006 | 0.0 | 32939.920000000006 | NULL | 0.0 |
| paid_search | 1217 | 1217 | 1137 | 217 | 1989 | 194372.6899999997 | 23024.56999999999 | 171348.11999999973 | 130640.78000000017 | 1488.3900000000006 | 39218.95000000003 | 25954.859999999982 | 13264.090000000051 | 0.5110445596701373 | 22.827493403693914 |
| social | 703 | 703 | 648 | 118 | 1092 | 82573.25000000001 | 9278.469999999998 | 73294.78000000001 | 52756.71999999999 | 801.8899999999995 | 19736.170000000006 | 2367.509999999999 | 17368.660000000007 | 7.336256235454133 | 3.653564814814813 |

**Le résultat**

Lecture arrondie à 2 décimales pour les montants ; les ratios sont repris tels que fournis par l’analyste.

| Source | Commandes | Coût d’acquisition | Résultat après acquisition | Résultat par euro | Coût par commande avec vente retenue |
|---|---:|---:|---:|---:|---:|
| affiliation | 242 | 3 791,46 € | 7 504,25 € | 1,9792507371830375 | 16,55659388646289 |
| direct | 657 | 0 € | 28 807,11 € | non calculable (coût nul) | 0,0 |
| email | 869 | 151,68 € | 65 117,19 € | 429,30636867088657 | 0,18520146520146485 |
| organique | 812 | 0 € | 32 939,92 € | non calculable (coût nul) | 0,0 |
| paid_search | 1 217 | 25 954,86 € | 13 264,09 € | 0,5110445596701373 | 22,827493403693914 |
| social | 703 | 2 367,51 € | 17 368,66 € | 7,336256235454133 | 3,653564814814813 |

Le dénominateur du dernier ratio est `n_commandes_avec_vente_retenue` ; formule exacte : `sum(cout_acquisition) / NULLIF(count(DISTINCT vp.commande_id),0)`.

Par source et par année (`M02`, 12 lignes ; `CM02` identique au centime) :

| source_norm:VARCHAR | annee:BIGINT | nb_commandes:BIGINT | nb_lignes:HUGEINT | ca_avant:DOUBLE | remboursements:DOUBLE | cout_traitement:DOUBLE | marge_apres_tous:DOUBLE | cout_acquisition:DOUBLE | resultat_apres_acq:DOUBLE |
|---|---|---|---|---|---|---|---|---|---|
| affiliation | 2024 | 103 | 187 | 21202.29 | 1873.8899999999999 | 130.40000000000003 | 5967.480000000001 | 1700.7999999999997 | 4266.680000000002 |
| affiliation | 2025 | 126 | 220 | 24055.8 | 1505.67 | 107.91 | 5328.2300000000005 | 1932.33 | 3395.9000000000005 |
| direct | 2024 | 272 | 562 | 68274.76000000001 | 6806.290000000002 | 378.77 | 12789.129999999997 | 0.0 | 12789.129999999997 |
| direct | 2025 | 338 | 674 | 80543.73 | 8690.480000000001 | 459.34000000000003 | 16017.979999999989 | 0.0 | 16017.979999999989 |
| email | 2024 | 382 | 847 | 116940.19999999998 | 6115.9400000000005 | 451.28 | 30545.79 | 66.75 | 30479.04 |
| email | 2025 | 437 | 980 | 138114.19999999995 | 9083.75 | 664.48 | 34723.08 | 75.84000000000003 | 34647.240000000005 |
| organique | 2024 | 364 | 670 | 67419.4 | 5852.5199999999995 | 462.13 | 15262.509999999995 | 0.0 | 15262.509999999995 |
| organique | 2025 | 405 | 777 | 80743.84000000005 | 10148.6 | 580.97 | 17677.410000000003 | 0.0 | 17677.410000000003 |
| paid_search | 2024 | 521 | 901 | 85037.15 | 11882.079999999998 | 679.04 | 17926.47 | 11296.709999999994 | 6629.7600000000075 |
| paid_search | 2025 | 616 | 1088 | 109335.54000000002 | 11142.489999999998 | 809.3500000000001 | 21292.480000000014 | 12983.68 | 8308.800000000014 |
| social | 2024 | 305 | 505 | 36714.7 | 3835.4299999999994 | 354.32 | 9499.220000000001 | 1028.9800000000002 | 8470.240000000002 |
| social | 2025 | 343 | 587 | 45858.55000000001 | 5443.040000000001 | 447.57 | 10236.950000000004 | 1165.5699999999997 | 9071.380000000005 |

Réconciliations :

- `M03`/`CM03` et `P09`/`CP09` : 7 998 lignes retenues ; CA avant retours 874 240,16 € ; remboursements liés 82 380,18 € ; CA net 791 859,98 € ; coût des ventes 589 067,69 € ; frais de traitement liés 5 525,56 € ; marge après tous effets des retours 197 266,73 €.
- Total retours : remboursements 83 457,61 €, écart 1 077,43 € ; frais 5 604,94 €, écart 79,38 €. Ces écarts sont signalés, sans attribution.
- Résultat après acquisition total : 197 266,73 € − 32 265,51 € = 165 001,22 €. Il porte sur les 4 500 lignes de `acquisition`, y compris les 2 014,85 € classés hors coût retenu. Ce n’est **pas** le bénéfice de l’entreprise.

**La lecture** — Synthèse recopiée :

1. Coût acquisition total : 32 265,51 € sur 4 500 commandes.
2. Coût retenu : 4 212 commandes, 30 250,66 €.
3. Coût exclu : 288 commandes, 2 014,85 €.
4. Motifs exclus : hors période 14 commandes / 147,38 € ; dates impossibles 16 / 92,11 € ; annulées à date valide 258 / 1 775,36 €.
5. Résultat après acquisition par source : affiliation 7 504,25 € ; direct 28 807,11 € ; email 65 117,19 € ; organique 32 939,92 € ; paid_search 13 264,09 € ; social 17 368,66 €.
6. Résultat après acquisition total : 165 001,22 €.
7. Résultat par euro d’acquisition : affiliation 1,9792507371830375 ; email 429,30636867088657 ; paid_search 0,5110445596701373 ; social 7,336256235454133 ; direct et organique non calculables (coût nul).
8. Coût acquisition par commande avec vente retenue : affiliation 16,55659388646289 ; email 0,18520146520146485 ; paid_search 22,827493403693914 ; social 3,653564814814813 ; direct et organique 0,0.
9. Réconciliation q02 : 7 998 lignes retenues ; CA avant 874 240,16 € ; remboursements liés 82 380,18 € ; CA net 791 859,98 €.
10. Réconciliation q04 : coût ventes 589 067,69 € ; frais de traitement 5 525,56 € ; marge après tous effets 197 266,73 €.
11. Contrôle jointure CP09 : lignes_avant 4500, lignes_apres 4500, n_distinct_commande 4500, nb_lignes_retenues 7998 ; écarts du résultat brut : ecart_lignes 0, ecart_cout 1.0913936421275139e-11, ecart_ca 1.0477378964424133e-09, ecart_marge 8.731149137020111e-11.
12. Contrôle jointure CSV et comparaison : 4 500 / 4 500 / 4 500 / 7 998 ; écarts signés CSV − base : lignes 0, coût +7,275957614183426e−12 sur le coût retenu et sur le total, marge 0,0.
13. Comparaisons par source et par source × année : écarts signés CSV − base nuls au centime.
14. Commandes mêlées : 91 commandes, coût 720,49 € compté une fois, 0 € compté dans les motifs exclus.
15. Règles non tranchées à signaler au comité : SIG01–SIG10 et SIG13 ; aucun arbitrage supplémentaire ajouté.

Constats reliés à leur requête :

| Constat | Chiffre | Requête |
|---|---|---|
| Le coût d’acquisition total est établi sur 4 500 lignes, sans doublon de `commande_id`. | 32 265,51 € ; 3 031 coûts positifs, 1 469 coûts nuls. | `P01`, `CP01`, `X03` |
| Le coût retenu et le coût exclu se recomposent en 4 212 + 288 commandes. | 30 250,66 € retenus ; 2 014,85 € exclus. | `R01`, `CR01`, `X03` |
| Le résultat après acquisition est mesuré pour chaque source et au total. | Total 165 001,22 €. | `M01`, `CM01`, `X01` |
| La ventilation source × année contient 12 lignes, sans commande à plusieurs années de ventes valides. | 6 sources × 2 années. | `M02`, `CM02`, `P08`, `CP08`, `X02` |
| Les contrôles q02 et q04 sont retrouvés après jointure acquisition/ventes. | 7 998 lignes ; 197 266,73 € de marge après retours. | `M03`, `CM03`, `P09`, `CP09`, `X03` |
| Base et CSV donnent les mêmes chiffres au centime. | Écarts par source `0,0` ; résidus source × année de −2,9103830456733704e−11 à +1,4551915228366852e−11 sur CA. | `X01`, `X02`, `X03` |

**La vérification** — Traçabilité d’exécution (`SIG11`) : les versions intermédiaires ont été remplacées par les définitives. Le premier contrôle de jointure donnait 4 212 / 4 500 avec écart 288, puis 4 500 / 4 500 avec écart 0 ; une réconciliation intermédiaire affichait 19 016 lignes puis 7 998 ; la sortie source × année, d’abord tronquée, contient désormais 12 lignes. `CP09` est repris de la version complète, pas de la version tronquée.

Contrôle de jointure `CP09` (résultat brut retenu) : `lignes_avant 4500`, `lignes_apres 4500`, `n_distinct_commande 4500`, `lignes_cmd 4212`, `cout_acquisition_avant 32265.509999999947`, `cout_acquisition_apres 32265.50999999996`, `ca_avant_cmd 874240.1600000005`, `ca_avant_apres 874240.1600000005`, `marge_apres_cmd 197266.72999999984`, `marge_apres_jointure 197266.72999999992`, `ecart_lignes 0`, `ecart_cout 1.0913936421275139e-11`, `ecart_ca 1.0477378964424133e-09`, `ecart_marge 8.731149137020111e-11`, `nb_lignes_dans_cmd 7998`, `nb_lignes_v_retenues 7998`, `nb_lignes_apres 7998`.

Contrôle `M03`/`CM03` : seule la ligne `TOTAL` est utilisée comme contrôle, à savoir `7998` lignes, `874240.1600000001` de CA avant, `82380.18` de remboursements, `791859.9800000002` de CA net, `589067.6900000016` de coût des ventes, `5525.5599999999995` de frais, `197266.72999999992` de marge après retours et des écarts nuls au centime (`1.1641532182693481e-10`, `0.0`, `2.3283064365386963e-10`, `1.6298145055770874e-09`, `-9.094947017729282e-13`, `-8.731149137020111e-11`). Les lignes sources de `M03`/`CM03` comparent chaque part de source au total q02/q04 ; elles servent uniquement de décomposition et ne sont pas présentées comme des anomalies par source.

Comparaison base/CSV : `X01` donne des écarts par source tous `0,0` ; `X02` donne des résidus source × année de −2,9103830456733704e−11 à +1,4551915228366852e−11 sur le CA ; `X03` donne des écarts de coûts de +7,275957614183426e−12, des lignes à `0,0` et une marge à `0,0`. Ces résidus `DOUBLE` sont nuls au centime et non interprétés.

**L'impact** — Signalements recopiés, sans attribution ni arbitrage :

- SIG01 — Le coût nul est compté dans `n_commandes` et dans `n_commandes_cout_positif` séparément ; aucune règle n’impose de retenir un seul libellé. Preuve : 3 031 coûts positifs et 1 469 coûts nuls ; deux colonnes distinctes dans la sortie acquisition.
- SIG02 — Dates multiples et statuts multiples par commande : règle non tranchée pour le choix de date, la règle appliquée reste la date de `ventes`. Preuve : 98 commandes multi-`date_key`, 0 commande multi-statut normalisé, 130 commandes multi-statut brut ; contrôles brut et dédoublonnés.
- SIG03 — Écart entre date `ventes` et `acquisition.date_key` : règle non tranchée, la date de `ventes` a été utilisée. Preuve : 128 commandes et 129 lignes avec date brute différente ; 128 commandes avec date de vente unique différente ; 128 commandes et 129 lignes avec date parsée différente.
- SIG04 — Commandes mêlant lignes retenues et lignes à date exclue : traitement signalé. Preuve : 91 commandes ; 158 lignes retenues, 92 lignes à date exclue ; CA retenu 18 694,32 €, CA à date exclue 8 501,08 € ; coût 720,49 € compté une seule fois, 0 € dans les motifs exclus.
- SIG05 — Présence unilatérale acquisition / ventes : règle non tranchée, aucun cas observé. Preuve : 0 commande acquisition sans ventes, 0 commande ventes sans acquisition.
- SIG06 — Années multiples par commande : règle d’année non tranchée, sans effet sur les sorties. Preuve : 0 commande avec plusieurs années de ventes valides ; coût correspondant 0 €.
- SIG07 — Encaissement ou remboursement éventuel des lignes annulées (`contexte.md:84`) : règle non tranchée, non appliquée. Preuve : seules les lignes `livree` avec date valide en période contribuent au CA et à la marge ; les lignes annulées à date valide sont signalées avec coût et CA/marge nuls.
- SIG08 — Remboursabilité du coût d’acquisition des commandes annulées (`contexte.md:87`) : règle non tranchée, non appliquée. Preuve : coût des commandes `entierement_annulee_date_valide` : 1 775,36 €, signalé hors coût retenu.
- SIG09 — Remboursements et frais liés aux ventes retenues contre totaux du fichier retours : écarts signalés, sans attribution. Preuve : remboursements liés 82 380,18 € contre total 83 457,61 €, écart 1 077,43 € ; frais liés 5 525,56 € contre total 5 604,94 €, écart 79,38 €.
- SIG10 — Comparaisons base / CSV : écarts signés CSV − base, résidus `DOUBLE` nuls au centime. Preuve : écarts de source 0,0 ; écarts source × année de −2,9103830456733704e−11 à +1,4551915228366852e−11 sur CA ; écarts de contrôles coûts +7,275957614183426e−12, lignes et marge 0,0.
- SIG13 — La soustraction de `cout_acquisition` dans le résultat après acquisition porte sur les 4 500 lignes de `acquisition` (32 265,51 €), y compris les 2 014,85 € de commandes classées hors coût retenu ; `contexte.md:68` dit que le coût de ces commandes est « signalé à part » sans préciser s’il doit être exclu du résultat après acquisition. Aucun arbitrage supplémentaire n’est appliqué.

Aucun arbitrage supplémentaire n’a été ajouté.

---

## Annexe — les identifiants et leur SQL intégral

Commandes : `[base]` = `duckdb -readonly donnees/pixelshope_ia.duckdb -c "<SQL>"` ; `[CSV]` = `duckdb -c "<SQL>"` ; `[base+CSV]` = `duckdb -readonly donnees/pixelshope_ia.duckdb -c "<SQL>"`. Aucune écriture dans `donnees/`. Les blocs ci-dessous sont reproduits intégralement, avec leur résultat brut.

### P01 — [base]

```sql
-- P01 [base]
SELECT count(*) AS n_lignes, count(DISTINCT commande_id) AS n_commande_id_distinct, count(*) - count(DISTINCT commande_id) AS lignes_dupliques, (SELECT count(*) FROM (SELECT commande_id FROM acquisition GROUP BY 1 HAVING count(*) > 1)) AS n_groupes_dupliques, sum(cout_acquisition) AS somme_cout_acquisition, any_value(typeof(cout_acquisition)) AS type_duckdb, sum(CASE WHEN cout_acquisition IS NOT NULL AND TRY_CAST(cout_acquisition AS DOUBLE) IS NULL THEN 1 ELSE 0 END) AS echecs_cast, sum(CASE WHEN cout_acquisition > 0 THEN 1 ELSE 0 END) AS n_cout_positif, sum(CASE WHEN cout_acquisition = 0 THEN 1 ELSE 0 END) AS n_cout_zero FROM acquisition;
```

| n_lignes:BIGINT | n_commande_id_distinct:BIGINT | lignes_dupliques:BIGINT | n_groupes_dupliques:BIGINT | somme_cout_acquisition:DOUBLE | type_duckdb:VARCHAR | echecs_cast:HUGEINT | n_cout_positif:HUGEINT | n_cout_zero:HUGEINT |
|---|---|---|---|---|---|---|---|---|
| 4500 | 4500 | 0 | 0 | 32265.50999999995 | DOUBLE | 0 | 3031 | 1469 |

### P02 — [base]

```sql
-- P02 [base]
SELECT lower(trim(source)) AS source_norm, count(*) AS lignes, count(DISTINCT source) AS n_valeurs_brutes_distinctes, string_agg(DISTINCT source, ' | ' ORDER BY source) AS valeurs_brutes, sum(cout_acquisition) AS somme_cout FROM acquisition GROUP BY 1 ORDER BY 1;
```

| source_norm:VARCHAR | lignes:BIGINT | n_valeurs_brutes_distinctes:BIGINT | valeurs_brutes:VARCHAR | somme_cout:DOUBLE |
|---|---|---|---|---|
| affiliation | 242 | 1 | affiliation | 3791.46 |
| direct | 657 | 1 | direct | 0.0 |
| email | 869 | 1 | email | 151.68 |
| organique | 812 | 1 | organique | 0.0 |
| paid_search | 1217 | 1 | paid_search | 25954.86 |
| social | 703 | 1 | social | 2367.51 |

### P03 — [base]

```sql
-- P03 [base]
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes), d AS (SELECT DISTINCT * FROM raw), s AS (SELECT 'brut' AS niveau, commande_id, date_key, statut FROM raw UNION ALL SELECT 'dedup', commande_id, date_key, statut FROM d), g AS (SELECT niveau, commande_id, count(DISTINCT date_key) AS n_dates, count(DISTINCT strip_accents(lower(trim(statut)))) AS n_statuts_norm, count(DISTINCT statut) AS n_statuts_bruts FROM s GROUP BY 1,2) SELECT niveau, count(DISTINCT commande_id) AS n_commandes, sum(CASE WHEN n_dates > 1 THEN 1 ELSE 0 END) AS commandes_multi_dates, sum(CASE WHEN n_statuts_norm > 1 THEN 1 ELSE 0 END) AS commandes_multi_statuts_norm, sum(CASE WHEN n_statuts_bruts > 1 THEN 1 ELSE 0 END) AS commandes_multi_statuts_bruts FROM g GROUP BY 1 ORDER BY 1;
```

| niveau:VARCHAR | n_commandes:BIGINT | commandes_multi_dates:HUGEINT | commandes_multi_statuts_norm:HUGEINT | commandes_multi_statuts_bruts:HUGEINT |
|---|---|---|---|---|
| brut | 4500 | 98 | 0 | 130 |
| dedup | 4500 | 98 | 0 | 130 |

### P04 — [base]

```sql
-- P04 [base]
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes), d AS (SELECT DISTINCT * FROM raw), f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree, TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d), g AS (SELECT commande_id, sum(CASE WHEN is_livree AND dt IS NOT NULL AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) AS n_retenues, sum(CASE WHEN dt IS NULL OR dt NOT BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) AS n_date_exclue, sum(CASE WHEN is_livree AND dt IS NOT NULL AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN mv ELSE 0 END) AS ca_retenu, sum(CASE WHEN dt IS NULL OR dt NOT BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN mv ELSE 0 END) AS ca_date_exclue FROM f GROUP BY 1) SELECT count(*) AS n_commandes_melangees, sum(n_retenues) AS lignes_retenues, sum(n_date_exclue) AS lignes_date_exclue, sum(ca_retenu) AS ca_retenu, sum(ca_date_exclue) AS ca_date_exclue FROM g WHERE n_retenues > 0 AND n_date_exclue > 0;
```

| n_commandes_melangees:BIGINT | lignes_retenues:HUGEINT | lignes_date_exclue:HUGEINT | ca_retenu:DOUBLE | ca_date_exclue:DOUBLE |
|---|---|---|---|---|
| 91 | 158 | 92 | 18694.32 | 8501.08 |

### P05 — [base]

```sql
-- P05 [base]
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes), d AS (SELECT DISTINCT * FROM raw), f AS (SELECT *, TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt_v FROM d), a AS (SELECT commande_id, date_key AS date_acq, TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt_acq FROM acquisition), diff AS (SELECT f.commande_id, count(*) AS lignes_diff, count(DISTINCT f.date_key) AS n_dates_vente FROM f JOIN a ON f.commande_id = a.commande_id WHERE f.date_key <> a.date_acq GROUP BY 1), diff_parse AS (SELECT f.commande_id, count(*) AS lignes_diff_parse FROM f JOIN a ON f.commande_id = a.commande_id WHERE f.dt_v IS DISTINCT FROM a.dt_acq GROUP BY 1) SELECT (SELECT count(*) FROM diff) AS n_commandes_date_brute_differente, (SELECT sum(lignes_diff) FROM diff) AS n_lignes_date_brute_differente, (SELECT count(*) FROM diff WHERE n_dates_vente = 1) AS n_commandes_date_vente_unique_differente, (SELECT count(*) FROM diff_parse) AS n_commandes_date_parsee_differente, (SELECT sum(lignes_diff_parse) FROM diff_parse) AS n_lignes_date_parsee_differente FROM diff LIMIT 1;
```

| n_commandes_date_brute_differente:BIGINT | n_lignes_date_brute_differente:HUGEINT | n_commandes_date_vente_unique_differente:BIGINT | n_commandes_date_parsee_differente:BIGINT | n_lignes_date_parsee_differente:HUGEINT |
|---|---|---|---|---|
| 128 | 129 | 128 | 128 | 129 |

### P06 — [base]

```sql
-- P06 [base]
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes), d AS (SELECT DISTINCT * FROM raw), a AS (SELECT commande_id, cout_acquisition FROM acquisition), dv AS (SELECT DISTINCT commande_id FROM d) SELECT 'acquisition_sans_ventes' AS motif, count(*) AS n_commandes, sum(a.cout_acquisition) AS cout_acquisition, CAST(NULL AS BIGINT) AS nb_lignes, CAST(NULL AS DOUBLE) AS ca_avant FROM a LEFT JOIN dv ON a.commande_id = dv.commande_id WHERE dv.commande_id IS NULL UNION ALL SELECT 'ventes_sans_acquisition', count(DISTINCT d.commande_id), CAST(NULL AS DOUBLE), count(*), sum(d.mv) FROM d LEFT JOIN a ON d.commande_id = a.commande_id WHERE a.commande_id IS NULL;
```

| motif:VARCHAR | n_commandes:BIGINT | cout_acquisition:DOUBLE | nb_lignes:BIGINT | ca_avant:DOUBLE |
|---|---|---|---|---|
| acquisition_sans_ventes | 0 | NULL | NULL | NULL |
| ventes_sans_acquisition | 0 | NULL | 0 | NULL |

### P07 — [base]

```sql
-- P07 [base]
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes), d AS (SELECT DISTINCT * FROM raw), f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree, TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d), a AS (SELECT commande_id, cout_acquisition FROM acquisition), flags AS (SELECT a.commande_id, a.cout_acquisition, max(CASE WHEN f.commande_id IS NOT NULL THEN 1 ELSE 0 END) AS has_ventes, sum(CASE WHEN f.is_livree AND f.dt IS NOT NULL AND f.dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) AS n_retenues, max(CASE WHEN NOT f.is_livree AND f.dt IS NOT NULL AND f.dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) AS has_valid_nonlivree, max(CASE WHEN f.dt IS NULL THEN 1 ELSE 0 END) AS has_impossible, max(CASE WHEN f.dt IS NOT NULL AND f.dt NOT BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) AS has_hors_periode, count(f.commande_id) AS n_lignes, sum(CASE WHEN f.is_livree AND f.dt IS NOT NULL AND f.dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN f.mv ELSE 0 END) AS ca_retenu FROM a LEFT JOIN f ON a.commande_id = f.commande_id GROUP BY 1,2), cls AS (SELECT *, CASE WHEN n_retenues > 0 THEN 'retenue_livree' WHEN has_valid_nonlivree = 1 THEN 'entierement_annulee_date_valide' WHEN has_impossible = 1 THEN 'date_impossible_seulement' WHEN has_hors_periode = 1 THEN 'hors_periode_seulement' ELSE 'absente_ventes' END AS classe FROM flags) SELECT classe, count(*) AS n_commandes, sum(cout_acquisition) AS cout_acquisition, sum(ca_retenu) AS ca_avant, sum(n_lignes) AS nb_lignes_ventes, sum(n_retenues) AS nb_lignes_retenues FROM cls GROUP BY 1 UNION ALL SELECT 'TOTAL', count(*), sum(cout_acquisition), sum(ca_retenu), sum(n_lignes), sum(n_retenues) FROM cls;
```

| classe:VARCHAR | n_commandes:BIGINT | cout_acquisition:DOUBLE | ca_avant:DOUBLE | nb_lignes_ventes:HUGEINT | nb_lignes_retenues:HUGEINT |
|---|---|---|---|---|---|
| retenue_livree | 4212 | 30250.659999999978 | 874240.16 | 8090 | 7998 |
| hors_periode_seulement | 14 | 147.38 | 0.0 | 14 | 0 |
| entierement_annulee_date_valide | 258 | 1775.3600000000004 | 0.0 | 487 | 0 |
| date_impossible_seulement | 16 | 92.11 | 0.0 | 16 | 0 |
| TOTAL | 4500 | 32265.510000000017 | 874240.1599999991 | 8607 | 7998 |

### P08 — [base]

```sql
-- P08 [base]
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes), d AS (SELECT DISTINCT * FROM raw), f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree, TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d), v AS (SELECT * FROM f WHERE is_livree AND dt IS NOT NULL AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'), a AS (SELECT commande_id, cout_acquisition FROM acquisition), g AS (SELECT commande_id, count(DISTINCT year(dt)) AS n_annees FROM v GROUP BY 1 HAVING count(DISTINCT year(dt)) > 1) SELECT count(*) AS n_commandes_multi_annees, COALESCE(sum(a.cout_acquisition),0) AS cout_acquisition_correspondant FROM g JOIN a ON g.commande_id = a.commande_id;
```

| n_commandes_multi_annees:BIGINT | cout_acquisition_correspondant:DOUBLE |
|---|---|
| 0 | 0.0 |

### P09 — [base]

```sql
-- P09 [base]
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes), d AS (SELECT DISTINCT * FROM raw), f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree, TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d), ret AS (SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout_trait FROM retours GROUP BY vente_id), v AS (SELECT * FROM f WHERE is_livree AND dt IS NOT NULL AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'), vl AS (SELECT v.*, COALESCE(ret.remb,0) AS remb, COALESCE(ret.cout_trait,0) AS cout_trait FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id), cmd AS (SELECT commande_id, count(*) AS nb_lignes, sum(mv) AS ca_avant, sum(remb) AS remboursements, sum(cout_trait) AS cout_traitement, sum(mv - cout_total - remb - cout_trait) AS marge_apres FROM vl GROUP BY 1), a AS (SELECT commande_id, cout_acquisition FROM acquisition) SELECT (SELECT count(*) FROM a) AS lignes_avant, count(*) AS lignes_apres, count(DISTINCT a.commande_id) AS n_distinct_commande, (SELECT count(*) FROM cmd) AS lignes_cmd, (SELECT sum(cout_acquisition) FROM a) AS cout_acquisition_avant, sum(a.cout_acquisition) AS cout_acquisition_apres, (SELECT sum(ca_avant) FROM cmd) AS ca_avant_cmd, sum(c.ca_avant) AS ca_avant_apres, (SELECT sum(marge_apres) FROM cmd) AS marge_apres_cmd, sum(c.marge_apres) AS marge_apres_jointure, count(*) - (SELECT count(*) FROM a) AS ecart_lignes, sum(a.cout_acquisition) - (SELECT sum(cout_acquisition) FROM a) AS ecart_cout, sum(c.ca_avant) - (SELECT sum(ca_avant) FROM cmd) AS ecart_ca, sum(c.marge_apres) - (SELECT sum(marge_apres) FROM cmd) AS ecart_marge, (SELECT sum(nb_lignes) FROM cmd) AS nb_lignes_dans_cmd, (SELECT count(*) FROM v) AS nb_lignes_v_retenues, sum(c.nb_lignes) AS nb_lignes_apres FROM a LEFT JOIN cmd c ON a.commande_id = c.commande_id;
```

| lignes_avant:BIGINT | lignes_apres:BIGINT | n_distinct_commande:BIGINT | lignes_cmd:BIGINT | cout_acquisition_avant:DOUBLE | cout_acquisition_apres:DOUBLE | ca_avant_cmd:DOUBLE | ca_avant_apres:DOUBLE | marge_apres_cmd:DOUBLE | marge_apres_jointure:DOUBLE | ecart_lignes:BIGINT | ecart_cout:DOUBLE | ecart_ca:DOUBLE | ecart_marge:DOUBLE | nb_lignes_dans_cmd:HUGEINT | nb_lignes_v_retenues:BIGINT | nb_lignes_apres:HUGEINT |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 4500 | 4500 | 4500 | 4212 | 32265.50999999995 | 32265.50999999995 | 874240.16 | 874240.1600000005 | 197266.72999999986 | 197266.72999999986 | 0 | 3.637978807091713e-12 | 3.4924596548080444e-10 | 0.0 | 7998 | 7998 | 7998 |

### M02 — [base]

```sql
-- M02 [base]
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes), d AS (SELECT DISTINCT * FROM raw), f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree, TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d), ret AS (SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout_trait FROM retours GROUP BY vente_id), v AS (SELECT * FROM f WHERE is_livree AND dt IS NOT NULL AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'), vl AS (SELECT v.*, COALESCE(ret.remb,0) AS remb, COALESCE(ret.cout_trait,0) AS cout_trait FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id), cmd AS (SELECT commande_id, year(dt) AS annee, count(*) AS nb_lignes, sum(mv) AS ca_avant, sum(remb) AS remboursements, sum(cout_trait) AS cout_traitement, sum(mv - cout_total - remb - cout_trait) AS marge_apres FROM vl GROUP BY 1,2), acq AS (SELECT commande_id, lower(trim(source)) AS source_norm, cout_acquisition FROM acquisition), acq_year AS (SELECT a.commande_id, a.source_norm, a.cout_acquisition, c.annee FROM acq a JOIN (SELECT DISTINCT commande_id, annee FROM cmd) c ON a.commande_id = c.commande_id) SELECT a.source_norm, a.annee, count(DISTINCT a.commande_id) AS nb_commandes, sum(c.nb_lignes) AS nb_lignes, sum(c.ca_avant) AS ca_avant, sum(c.remboursements) AS remboursements, sum(c.cout_traitement) AS cout_traitement, sum(c.marge_apres) AS marge_apres_tous, sum(a.cout_acquisition) AS cout_acquisition, sum(c.marge_apres) - sum(a.cout_acquisition) AS resultat_apres_acq FROM acq_year a JOIN cmd c ON a.commande_id = c.commande_id AND a.annee = c.annee GROUP BY 1,2 ORDER BY 1,2;
```

| source_norm:VARCHAR | annee:BIGINT | nb_commandes:BIGINT | nb_lignes:HUGEINT | ca_avant:DOUBLE | remboursements:DOUBLE | cout_traitement:DOUBLE | marge_apres_tous:DOUBLE | cout_acquisition:DOUBLE | resultat_apres_acq:DOUBLE |
|---|---|---|---|---|---|---|---|---|---|
| affiliation | 2024 | 103 | 187 | 21202.29 | 1873.8899999999999 | 130.40000000000003 | 5967.480000000001 | 1700.7999999999997 | 4266.680000000002 |
| affiliation | 2025 | 126 | 220 | 24055.8 | 1505.67 | 107.91 | 5328.2300000000005 | 1932.33 | 3395.9000000000005 |
| direct | 2024 | 272 | 562 | 68274.76000000001 | 6806.290000000002 | 378.77 | 12789.129999999997 | 0.0 | 12789.129999999997 |
| direct | 2025 | 338 | 674 | 80543.73 | 8690.480000000001 | 459.34000000000003 | 16017.979999999989 | 0.0 | 16017.979999999989 |
| email | 2024 | 382 | 847 | 116940.19999999998 | 6115.9400000000005 | 451.28 | 30545.79 | 66.75 | 30479.04 |
| email | 2025 | 437 | 980 | 138114.19999999995 | 9083.75 | 664.48 | 34723.08 | 75.84000000000003 | 34647.240000000005 |
| organique | 2024 | 364 | 670 | 67419.4 | 5852.5199999999995 | 462.13 | 15262.509999999995 | 0.0 | 15262.509999999995 |
| organique | 2025 | 405 | 777 | 80743.84000000005 | 10148.6 | 580.97 | 17677.410000000003 | 0.0 | 17677.410000000003 |
| paid_search | 2024 | 521 | 901 | 85037.15 | 11882.079999999998 | 679.04 | 17926.47 | 11296.709999999994 | 6629.7600000000075 |
| paid_search | 2025 | 616 | 1088 | 109335.54000000002 | 11142.489999999998 | 809.3500000000001 | 21292.480000000014 | 12983.68 | 8308.800000000014 |
| social | 2024 | 305 | 505 | 36714.7 | 3835.4299999999994 | 354.32 | 9499.220000000001 | 1028.9800000000002 | 8470.240000000002 |
| social | 2025 | 343 | 587 | 45858.55000000001 | 5443.040000000001 | 447.57 | 10236.950000000004 | 1165.5699999999997 | 9071.380000000005 |
12 rows, hash 04d2e2f26f1a4e1d

### M03 — [base]

```sql
-- M03 [base]
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes), d AS (SELECT DISTINCT * FROM raw), f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree, TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d), ret AS (SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout_trait FROM retours GROUP BY vente_id), v AS (SELECT * FROM f WHERE is_livree AND dt IS NOT NULL AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'), vl AS (SELECT v.*, COALESCE(ret.remb,0) AS remb, COALESCE(ret.cout_trait,0) AS cout_trait FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id), cmd AS (SELECT commande_id, count(*) AS nb_lignes, sum(mv) AS ca_avant, sum(remb) AS remboursements, sum(cout_trait) AS cout_traitement, sum(mv - cout_total - remb - cout_trait) AS marge_apres FROM vl GROUP BY 1), vcout AS (SELECT commande_id, sum(cout_total) AS cout_total FROM v GROUP BY 1), a AS (SELECT commande_id, lower(trim(source)) AS source_norm FROM acquisition) SELECT a.source_norm, COALESCE(sum(c.nb_lignes),0) AS nb_lignes, COALESCE(sum(c.ca_avant),0) AS ca_avant, COALESCE(sum(c.remboursements),0) AS remboursements, COALESCE(sum(c.ca_avant),0) - COALESCE(sum(c.remboursements),0) AS ca_net, COALESCE(sum(vc.cout_total),0) AS cout_total, COALESCE(sum(c.cout_traitement),0) AS frais_traitement, COALESCE(sum(c.marge_apres),0) AS marge_apres_tous, COALESCE(sum(c.nb_lignes),0) - 7998 AS ecart_nb_lignes, COALESCE(sum(c.ca_avant),0) - 874240.16 AS ecart_ca_avant, COALESCE(sum(c.remboursements),0) - 82380.18 AS ecart_remboursements, (COALESCE(sum(c.ca_avant),0) - COALESCE(sum(c.remboursements),0)) - 791859.98 AS ecart_ca_net, COALESCE(sum(vc.cout_total),0) - 589067.69 AS ecart_cout_total, COALESCE(sum(c.cout_traitement),0) - 5525.56 AS ecart_frais_traitement, COALESCE(sum(c.marge_apres),0) - 197266.73 AS ecart_marge_apres_tous FROM a LEFT JOIN cmd c ON a.commande_id = c.commande_id LEFT JOIN vcout vc ON a.commande_id = vc.commande_id GROUP BY 1 UNION ALL SELECT 'TOTAL', COALESCE(sum(c.nb_lignes),0), COALESCE(sum(c.ca_avant),0), COALESCE(sum(c.remboursements),0), COALESCE(sum(c.ca_avant),0) - COALESCE(sum(c.remboursements),0), COALESCE(sum(vc.cout_total),0), COALESCE(sum(c.cout_traitement),0), COALESCE(sum(c.marge_apres),0), COALESCE(sum(c.nb_lignes),0) - 7998, COALESCE(sum(c.ca_avant),0) - 874240.16, COALESCE(sum(c.remboursements),0) - 82380.18, (COALESCE(sum(c.ca_avant),0) - COALESCE(sum(c.remboursements),0)) - 791859.98, COALESCE(sum(vc.cout_total),0) - 589067.69, COALESCE(sum(c.cout_traitement),0) - 5525.56, COALESCE(sum(c.marge_apres),0) - 197266.73 FROM a LEFT JOIN cmd c ON a.commande_id = c.commande_id LEFT JOIN vcout vc ON a.commande_id = vc.commande_id ORDER BY 1;
```

| source_norm:VARCHAR | nb_lignes:HUGEINT | ca_avant:DOUBLE | remboursements:DOUBLE | ca_net:DOUBLE | cout_total:DOUBLE | frais_traitement:DOUBLE | marge_apres_tous:DOUBLE | ecart_nb_lignes:HUGEINT | ecart_ca_avant:DOUBLE | ecart_remboursements:DOUBLE | ecart_ca_net:DOUBLE | ecart_cout_total:DOUBLE | ecart_frais_traitement:DOUBLE | ecart_marge_apres_tous:DOUBLE |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TOTAL | 7998 | 874240.1600000001 | 82380.18 | 791859.9800000002 | 589067.6900000016 | 5525.5599999999995 | 197266.72999999992 | 0 | 1.1641532182693481e-10 | 0.0 | 2.3283064365386963e-10 | 1.6298145055770874e-09 | -9.094947017729282e-13 | -8.731149137020111e-11 |
| affiliation | 407 | 45258.08999999998 | 3379.56 | 41878.529999999984 | 30344.51 | 238.31 | 11295.71 | -7591 | -828982.0700000001 | -79000.62 | -749981.45 | -558723.1799999999 | -5287.25 | -185971.02000000002 |
| direct | 1236 | 148818.49 | 15496.770000000004 | 133321.71999999997 | 103676.5 | 838.11 | 28807.109999999993 | -6762 | -725421.67 | -66883.40999999999 | -658538.26 | -485391.18999999994 | -4687.450000000001 | -168459.62000000002 |
| email | 1827 | 255054.39999999997 | 15199.690000000002 | 239854.70999999996 | 173470.08000000002 | 1115.7600000000002 | 65268.87000000001 | -6171 | -619185.76 | -67180.48999999999 | -552005.27 | -415597.6099999999 | -4409.8 | -131997.86 |
| organique | 1447 | 148163.24000000008 | 16001.120000000003 | 132162.12000000008 | 98179.09999999998 | 1043.1000000000001 | 32939.92000000001 | -6551 | -726076.9199999999 | -66379.06 | -659697.8599999999 | -490888.58999999997 | -4482.46 | -164326.81 |
| paid_search | 1989 | 194372.68999999992 | 23024.570000000003 | 171348.1199999999 | 130640.78000000001 | 1488.39 | 39218.95000000001 | -6009 | -679867.4700000001 | -59355.60999999999 | -620511.8600000001 | -458426.9099999999 | -4037.17 | -158047.78 |
| social | 1092 | 82573.25 | 9278.470000000001 | 73294.78 | 52756.71999999997 | 801.8899999999999 | 19736.170000000006 | -6906 | -791666.91 | -73101.70999999999 | -718565.2 | -536310.97 | -4723.67 | -177530.56 |

### M04 — [base]

```sql
-- M04 [base]
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes), d AS (SELECT DISTINCT * FROM raw), f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree, TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d), ret AS (SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout_trait FROM retours GROUP BY vente_id), v AS (SELECT * FROM f WHERE is_livree AND dt IS NOT NULL AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'), vl AS (SELECT v.*, COALESCE(ret.remb,0) AS remb, COALESCE(ret.cout_trait,0) AS cout_trait FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id), cmd AS (SELECT commande_id, year(dt) AS annee, count(*) AS nb_lignes, sum(mv) AS ca_avant, sum(remb) AS remboursements, sum(cout_trait) AS cout_traitement, sum(mv - cout_total - remb - cout_trait) AS marge_apres FROM vl GROUP BY 1,2), vcout AS (SELECT commande_id, year(dt) AS annee, sum(cout_total) AS cout_total FROM v GROUP BY 1,2), a AS (SELECT commande_id, lower(trim(source)) AS source_norm FROM acquisition) SELECT a.source_norm, c.annee, COALESCE(sum(c.nb_lignes),0) AS nb_lignes, COALESCE(sum(c.ca_avant),0) AS ca_avant, COALESCE(sum(c.remboursements),0) AS remboursements, COALESCE(sum(c.ca_avant),0) - COALESCE(sum(c.remboursements),0) AS ca_net, COALESCE(sum(vc.cout_total),0) AS cout_total, COALESCE(sum(c.cout_traitement),0) AS frais_traitement, COALESCE(sum(c.marge_apres),0) AS marge_apres_tous, COALESCE(sum(c.nb_lignes),0) - CASE WHEN c.annee = 2024 THEN 3672 ELSE 4326 END AS ecart_nb_lignes, COALESCE(sum(c.ca_avant),0) - CASE WHEN c.annee = 2024 THEN 395588.50 ELSE 478651.66 END AS ecart_ca_avant, COALESCE(sum(c.remboursements),0) - CASE WHEN c.annee = 2024 THEN 36366.15 ELSE 46014.03 END AS ecart_remboursements, (COALESCE(sum(c.ca_avant),0) - COALESCE(sum(c.remboursements),0)) - CASE WHEN c.annee = 2024 THEN 359222.35 ELSE 432637.63 END AS ecart_ca_net, COALESCE(sum(vc.cout_total),0) - CASE WHEN c.annee = 2024 THEN 264775.81 ELSE 324291.88 END AS ecart_cout_total, COALESCE(sum(c.cout_traitement),0) - CASE WHEN c.annee = 2024 THEN 2455.94 ELSE 3069.62 END AS ecart_frais_traitement, COALESCE(sum(c.marge_apres),0) - CASE WHEN c.annee = 2024 THEN 91990.60 ELSE 105276.13 END AS ecart_marge_apres_tous FROM a JOIN cmd c ON a.commande_id = c.commande_id LEFT JOIN vcout vc ON c.commande_id = vc.commande_id AND c.annee = vc.annee GROUP BY 1,2 ORDER BY 1,2;
```

| source_norm:VARCHAR | annee:BIGINT | nb_lignes:HUGEINT | ca_avant:DOUBLE | remboursements:DOUBLE | ca_net:DOUBLE | cout_total:DOUBLE | frais_traitement:DOUBLE | marge_apres_tous:DOUBLE | ecart_nb_lignes:HUGEINT | ecart_ca_avant:DOUBLE | ecart_remboursements:DOUBLE | ecart_ca_net:DOUBLE | ecart_cout_total:DOUBLE | ecart_frais_traitement:DOUBLE | ecart_marge_apres_tous:DOUBLE |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| affiliation | 2024 | 187 | 21202.290000000008 | 1873.8899999999999 | 19328.40000000001 | 13230.52 | 130.4 | 5967.4800000000005 | -3485 | -374386.20999999996 | -34492.26 | -339893.94999999995 | -251545.29 | -2325.54 | -86023.12000000001 |
| affiliation | 2025 | 220 | 24055.800000000007 | 1505.67 | 22550.130000000005 | 17113.989999999994 | 107.91 | 5328.229999999999 | -4106 | -454595.86 | -44508.36 | -410087.5 | -307177.89 | -2961.71 | -99947.90000000001 |
| direct | 2024 | 562 | 68274.75999999998 | 6806.29 | 61468.46999999998 | 48300.57 | 378.7700000000001 | 12789.129999999996 | -3110 | -327313.74 | -29559.86 | -297753.88 | -216475.24 | -2077.17 | -79201.47000000002 |
| direct | 2025 | 674 | 80543.73000000005 | 8690.480000000001 | 71853.25000000006 | 55375.93 | 459.3400000000001 | 16017.980000000003 | -3652 | -398107.92999999993 | -37323.549999999996 | -360784.37999999995 | -268915.95 | -2610.2799999999997 | -89258.15 |
| email | 2024 | 847 | 116940.20000000006 | 6115.9400000000005 | 110824.26000000005 | 79827.18999999997 | 451.2799999999999 | 30545.790000000015 | -2825 | -278648.29999999993 | -30250.21 | -248398.0899999999 | -184948.62000000002 | -2004.66 | -61444.80999999999 |
| email | 2025 | 980 | 138114.20000000007 | 9083.75 | 129030.45000000007 | 93642.89 | 664.4800000000002 | 34723.079999999994 | -3346 | -340537.4599999999 | -36930.28 | -303607.17999999993 | -230648.99 | -2405.1399999999994 | -70553.05000000002 |
| organique | 2024 | 670 | 67419.40000000008 | 5852.52 | 61566.88000000008 | 45842.23999999998 | 462.13000000000005 | 15262.51000000001 | -3002 | -328169.0999999999 | -30513.63 | -297655.4699999999 | -490888.58999999997 | -1993.81 | -76728.09 |
| organique | 2025 | 777 | 80743.84000000007 | 10148.599999999995 | 70595.24000000008 | 52336.86000000001 | 580.9699999999999 | 17677.409999999996 | -3549 | -397907.8199999999 | -35865.43000000001 | -362042.3899999999 | -271955.02 | -2488.65 | -87598.72 |
| paid_search | 2024 | 901 | 85037.15000000001 | 11882.079999999998 | 73155.07 | 54549.55999999998 | 679.0400000000003 | 17926.47 | -2771 | -310551.35 | -24484.070000000003 | -286067.27999999997 | -210226.25 | -1776.8999999999996 | -74064.13 |
| paid_search | 2025 | 1088 | 109335.54000000002 | 11142.489999999998 | 98193.05000000002 | 76091.22000000006 | 809.35 | 21292.479999999978 | -3238 | -369316.11999999994 | -34871.54 | -334444.57999999996 | -248200.65999999995 | -2260.27 | -83983.65000000002 |
| social | 2024 | 505 | 36714.70000000001 | 3835.430000000001 | 32879.27000000001 | 23025.729999999996 | 354.32000000000005 | 9499.219999999998 | -3167 | -358873.8 | -32530.72 | -326343.07999999996 | -241750.08000000002 | -2101.62 | -82491.38 |
| social | 2025 | 587 | 45858.55000000002 | 5443.039999999998 | 40415.51000000002 | 29730.989999999994 | 447.57000000000005 | 10236.950000000008 | -3739 | -432793.11 | -40570.99 | -392222.12 | -294560.89 | -2622.0499999999997 | -95039.18 |
12 rows, hash f14418cde3ec5d74

### R01 — [base]

```sql
-- R01 [base]
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes), d AS (SELECT DISTINCT * FROM raw), f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree, TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d), a AS (SELECT commande_id, cout_acquisition FROM acquisition), flags AS (SELECT a.commande_id, a.cout_acquisition, sum(CASE WHEN f.is_livree AND f.dt IS NOT NULL AND f.dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) AS n_retenues, max(CASE WHEN NOT f.is_livree AND f.dt IS NOT NULL AND f.dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) AS has_valid_nonlivree, max(CASE WHEN f.dt IS NULL THEN 1 ELSE 0 END) AS has_impossible, max(CASE WHEN f.dt IS NOT NULL AND f.dt NOT BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) AS has_hors_periode FROM a LEFT JOIN f ON a.commande_id = f.commande_id GROUP BY 1,2), cls AS (SELECT commande_id, cout_acquisition, CASE WHEN n_retenues > 0 THEN 'retenue_livree' WHEN has_valid_nonlivree = 1 THEN 'entierement_annulee_date_valide' WHEN has_impossible = 1 THEN 'date_impossible_seulement' WHEN has_hors_periode = 1 THEN 'hors_periode_seulement' ELSE 'absente_ventes' END AS classe FROM flags), part AS (SELECT classe, count(*) AS nb_commandes, sum(cout_acquisition) AS cout FROM cls GROUP BY 1) SELECT classe, nb_commandes, cout, CASE WHEN classe = 'retenue_livree' THEN cout ELSE 0 END AS cout_retenu, CASE WHEN classe <> 'retenue_livree' THEN cout ELSE 0 END AS cout_exclu FROM part UNION ALL SELECT 'TOTAL', sum(nb_commandes), sum(cout), (SELECT cout FROM part WHERE classe = 'retenue_livree'), sum(cout) - (SELECT cout FROM part WHERE classe = 'retenue_livree') FROM part;
```

| classe:VARCHAR | nb_commandes:HUGEINT | cout:DOUBLE | cout_retenu:DOUBLE | cout_exclu:DOUBLE |
|---|---|---|---|---|
| retenue_livree | 4212 | 30250.65999999998 | 30250.65999999998 | 0.0 |
| hors_periode_seulement | 14 | 147.38 | 0.0 | 147.38 |
| date_impossible_seulement | 16 | 92.10999999999999 | 0.0 | 92.10999999999999 |
| entierement_annulee_date_valide | 258 | 1775.3600000000001 | 0.0 | 1775.3600000000001 |
| TOTAL | 4500 | 32265.509999999984 | 30250.65999999998 | 2014.8500000000022 |

### R02 — [base]

```sql
-- R02 [base]
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes), d AS (SELECT DISTINCT * FROM raw), f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree, TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d), a AS (SELECT commande_id, cout_acquisition FROM acquisition), g AS (SELECT commande_id, sum(CASE WHEN is_livree AND dt IS NOT NULL AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) AS n_retenues, sum(CASE WHEN dt IS NULL OR dt NOT BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) AS n_date_exclue FROM f GROUP BY 1), mixed AS (SELECT commande_id FROM g WHERE n_retenues > 0 AND n_date_exclue > 0), flags AS (SELECT a.commande_id, a.cout_acquisition, sum(CASE WHEN f.is_livree AND f.dt IS NOT NULL AND f.dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) AS n_retenues, max(CASE WHEN NOT f.is_livree AND f.dt IS NOT NULL AND f.dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) AS has_valid_nonlivree, max(CASE WHEN f.dt IS NULL THEN 1 ELSE 0 END) AS has_impossible, max(CASE WHEN f.dt IS NOT NULL AND f.dt NOT BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) AS has_hors_periode FROM a LEFT JOIN f ON a.commande_id = f.commande_id GROUP BY 1,2), cls AS (SELECT commande_id, cout_acquisition, CASE WHEN n_retenues > 0 THEN 'retenue_livree' WHEN has_valid_nonlivree = 1 THEN 'entierement_annulee_date_valide' WHEN has_impossible = 1 THEN 'date_impossible_seulement' WHEN has_hors_periode = 1 THEN 'hors_periode_seulement' ELSE 'absente_ventes' END AS classe FROM flags) SELECT count(*) AS nb_commandes_melangees, sum(a.cout_acquisition) AS cout_acquisition_compté_une_fois, sum(CASE WHEN cls.classe <> 'retenue_livree' THEN a.cout_acquisition ELSE 0 END) AS cout_dans_motifs_exclus, count(CASE WHEN cls.classe <> 'retenue_livree' THEN 1 END) AS nb_dans_motifs_exclus FROM mixed JOIN a ON mixed.commande_id = a.commande_id JOIN cls ON mixed.commande_id = cls.commande_id;
```

| nb_commandes_melangees:BIGINT | cout_acquisition_compté_une_fois:DOUBLE | cout_dans_motifs_exclus:DOUBLE | nb_dans_motifs_exclus:BIGINT |
|---|---|---|---|
| 91 | 720.49 | 0.0 | 0 |

### CP01 — [CSV]

```sql
-- CP01 [CSV]
SELECT count(*) AS n_lignes, count(DISTINCT commande_id) AS n_commande_id_distinct, count(*) - count(DISTINCT commande_id) AS lignes_dupliques, (SELECT count(*) FROM (SELECT commande_id FROM 'donnees/acquisition.csv' GROUP BY 1 HAVING count(*) > 1)) AS n_groupes_dupliques, sum(cout_acquisition) AS somme_cout_acquisition, any_value(typeof(cout_acquisition)) AS type_duckdb, sum(CASE WHEN cout_acquisition IS NOT NULL AND TRY_CAST(cout_acquisition AS DOUBLE) IS NULL THEN 1 ELSE 0 END) AS echecs_cast, sum(CASE WHEN cout_acquisition > 0 THEN 1 ELSE 0 END) AS n_cout_positif, sum(CASE WHEN cout_acquisition = 0 THEN 1 ELSE 0 END) AS n_cout_zero FROM 'donnees/acquisition.csv';
```

| n_lignes:BIGINT | n_commande_id_distinct:BIGINT | lignes_dupliques:BIGINT | n_groupes_dupliques:BIGINT | somme_cout_acquisition:DOUBLE | type_duckdb:VARCHAR | echecs_cast:HUGEINT | n_cout_positif:HUGEINT | n_cout_zero:HUGEINT |
|---|---|---|---|---|---|---|---|---|
| 4500 | 4500 | 0 | 0 | 32265.509999999937 | DOUBLE | 0 | 3031 | 1469 |

### CP02 — [CSV]

```sql
-- CP02 [CSV]
SELECT lower(trim(source)) AS source_norm, count(*) AS lignes, count(DISTINCT source) AS n_valeurs_brutes_distinctes, string_agg(DISTINCT source, ' | ' ORDER BY source) AS valeurs_brutes, sum(cout_acquisition) AS somme_cout FROM 'donnees/acquisition.csv' GROUP BY 1 ORDER BY 1;
```

| source_norm:VARCHAR | lignes:BIGINT | n_valeurs_brutes_distinctes:BIGINT | valeurs_brutes:VARCHAR | somme_cout:DOUBLE |
|---|---|---|---|---|
| affiliation | 242 | 1 | affiliation | 3791.4600000000014 |
| direct | 657 | 1 | direct | 0.0 |
| email | 869 | 1 | email | 151.67999999999972 |
| organique | 812 | 1 | organique | 0.0 |
| paid_search | 1217 | 1 | paid_search | 25954.859999999982 |
| social | 703 | 1 | social | 2367.509999999999 |

### CP03 — [CSV]

```sql
-- CP03 [CSV]
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'), d AS (SELECT DISTINCT * FROM raw), s AS (SELECT 'brut' AS niveau, commande_id, date_key, statut FROM raw UNION ALL SELECT 'dedup', commande_id, date_key, statut FROM d), g AS (SELECT niveau, commande_id, count(DISTINCT date_key) AS n_dates, count(DISTINCT strip_accents(lower(trim(statut)))) AS n_statuts_norm, count(DISTINCT statut) AS n_statuts_bruts FROM s GROUP BY 1,2) SELECT niveau, count(DISTINCT commande_id) AS n_commandes, sum(CASE WHEN n_dates > 1 THEN 1 ELSE 0 END) AS commandes_multi_dates, sum(CASE WHEN n_statuts_norm > 1 THEN 1 ELSE 0 END) AS commandes_multi_statuts_norm, sum(CASE WHEN n_statuts_bruts > 1 THEN 1 ELSE 0 END) AS commandes_multi_statuts_bruts FROM g GROUP BY 1 ORDER BY 1;
```

| niveau:VARCHAR | n_commandes:BIGINT | commandes_multi_dates:HUGEINT | commandes_multi_statuts_norm:HUGEINT | commandes_multi_statuts_bruts:HUGEINT |
|---|---|---|---|---|
| brut | 4500 | 98 | 0 | 130 |
| dedup | 4500 | 98 | 0 | 130 |

### CP04 — [CSV]

```sql
-- CP04 [CSV]
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'), d AS (SELECT DISTINCT * FROM raw), f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree, TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d), g AS (SELECT commande_id, sum(CASE WHEN is_livree AND dt IS NOT NULL AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) AS n_retenues, sum(CASE WHEN dt IS NULL OR dt NOT BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) AS n_date_exclue, sum(CASE WHEN is_livree AND dt IS NOT NULL AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN mv ELSE 0 END) AS ca_retenu, sum(CASE WHEN dt IS NULL OR dt NOT BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN mv ELSE 0 END) AS ca_date_exclue FROM f GROUP BY 1) SELECT count(*) AS n_commandes_melangees, sum(n_retenues) AS lignes_retenues, sum(n_date_exclue) AS lignes_date_exclue, sum(ca_retenu) AS ca_retenu, sum(ca_date_exclue) AS ca_date_exclue FROM g WHERE n_retenues > 0 AND n_date_exclue > 0;
```

| n_commandes_melangees:BIGINT | lignes_retenues:HUGEINT | lignes_date_exclue:HUGEINT | ca_retenu:DOUBLE | ca_date_exclue:DOUBLE |
|---|---|---|---|---|
| 91 | 158 | 92 | 18694.32 | 8501.08 |

### CP05 — [CSV]

```sql
-- CP05 [CSV]
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'), d AS (SELECT DISTINCT * FROM raw), f AS (SELECT *, TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt_v FROM d), a AS (SELECT commande_id, date_key AS date_acq, TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt_acq FROM 'donnees/acquisition.csv'), diff AS (SELECT f.commande_id, count(*) AS lignes_diff, count(DISTINCT f.date_key) AS n_dates_vente FROM f JOIN a ON f.commande_id = a.commande_id WHERE f.date_key <> a.date_acq GROUP BY 1), diff_parse AS (SELECT f.commande_id, count(*) AS lignes_diff_parse FROM f JOIN a ON f.commande_id = a.commande_id WHERE f.dt_v IS DISTINCT FROM a.dt_acq GROUP BY 1) SELECT (SELECT count(*) FROM diff) AS n_commandes_date_brute_differente, (SELECT sum(lignes_diff) FROM diff) AS n_lignes_date_brute_differente, (SELECT count(*) FROM diff WHERE n_dates_vente = 1) AS n_commandes_date_vente_unique_differente, (SELECT count(*) FROM diff_parse) AS n_commandes_date_parsee_differente, (SELECT sum(lignes_diff_parse) FROM diff_parse) AS n_lignes_date_parsee_differente FROM diff LIMIT 1;
```

| n_commandes_date_brute_differente:BIGINT | n_lignes_date_brute_differente:HUGEINT | n_commandes_date_vente_unique_differente:BIGINT | n_commandes_date_parsee_differente:BIGINT | n_lignes_date_parsee_differente:HUGEINT |
|---|---|---|---|---|
| 128 | 129 | 128 | 128 | 129 |

### CP06 — [CSV]

```sql
-- CP06 [CSV]
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'), d AS (SELECT DISTINCT * FROM raw), a AS (SELECT commande_id, cout_acquisition FROM 'donnees/acquisition.csv'), dv AS (SELECT DISTINCT commande_id FROM d) SELECT 'acquisition_sans_ventes' AS motif, count(*) AS n_commandes, sum(a.cout_acquisition) AS cout_acquisition, CAST(NULL AS BIGINT) AS nb_lignes, CAST(NULL AS DOUBLE) AS ca_avant FROM a LEFT JOIN dv ON a.commande_id = dv.commande_id WHERE dv.commande_id IS NULL UNION ALL SELECT 'ventes_sans_acquisition', count(DISTINCT d.commande_id), CAST(NULL AS DOUBLE), count(*), sum(d.mv) FROM d LEFT JOIN a ON d.commande_id = a.commande_id WHERE a.commande_id IS NULL;
```

| motif:VARCHAR | n_commandes:BIGINT | cout_acquisition:DOUBLE | nb_lignes:BIGINT | ca_avant:DOUBLE |
|---|---|---|---|---|
| acquisition_sans_ventes | 0 | NULL | NULL | NULL |
| ventes_sans_acquisition | 0 | NULL | 0 | NULL |

### CP07 — [CSV]

```sql
-- CP07 [CSV]
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'), d AS (SELECT DISTINCT * FROM raw), f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree, TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d), a AS (SELECT commande_id, cout_acquisition FROM 'donnees/acquisition.csv'), flags AS (SELECT a.commande_id, a.cout_acquisition, max(CASE WHEN f.commande_id IS NOT NULL THEN 1 ELSE 0 END) AS has_ventes, sum(CASE WHEN f.is_livree AND f.dt IS NOT NULL AND f.dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) AS n_retenues, max(CASE WHEN NOT f.is_livree AND f.dt IS NOT NULL AND f.dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) AS has_valid_nonlivree, max(CASE WHEN f.dt IS NULL THEN 1 ELSE 0 END) AS has_impossible, max(CASE WHEN f.dt IS NOT NULL AND f.dt NOT BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) AS has_hors_periode, count(f.commande_id) AS n_lignes, sum(CASE WHEN f.is_livree AND f.dt IS NOT NULL AND f.dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN f.mv ELSE 0 END) AS ca_retenu FROM a LEFT JOIN f ON a.commande_id = f.commande_id GROUP BY 1,2), cls AS (SELECT *, CASE WHEN n_retenues > 0 THEN 'retenue_livree' WHEN has_valid_nonlivree = 1 THEN 'entierement_annulee_date_valide' WHEN has_impossible = 1 THEN 'date_impossible_seulement' WHEN has_hors_periode = 1 THEN 'hors_periode_seulement' ELSE 'absente_ventes' END AS classe FROM flags) SELECT classe, count(*) AS n_commandes, sum(cout_acquisition) AS cout_acquisition, sum(ca_retenu) AS ca_avant, sum(n_lignes) AS nb_lignes_ventes, sum(n_retenues) AS nb_lignes_retenues FROM cls GROUP BY 1 UNION ALL SELECT 'TOTAL', count(*), sum(cout_acquisition), sum(ca_retenu), sum(n_lignes), sum(n_retenues) FROM cls;
```

| classe:VARCHAR | n_commandes:BIGINT | cout_acquisition:DOUBLE | ca_avant:DOUBLE | nb_lignes_ventes:HUGEINT | nb_lignes_retenues:HUGEINT |
|---|---|---|---|---|---|
| retenue_livree | 4212 | 30250.659999999978 | 874240.16 | 8090 | 7998 |
| hors_periode_seulement | 14 | 147.38 | 0.0 | 14 | 0 |
| entierement_annulee_date_valide | 258 | 1775.3600000000004 | 0.0 | 487 | 0 |
| date_impossible_seulement | 16 | 92.11 | 0.0 | 16 | 0 |
| TOTAL | 4500 | 32265.510000000017 | 874240.1599999991 | 8607 | 7998 |

### CP08 — [CSV]

```sql
-- CP08 [CSV]
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'), d AS (SELECT DISTINCT * FROM raw), f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree, TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d), v AS (SELECT * FROM f WHERE is_livree AND dt IS NOT NULL AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'), a AS (SELECT commande_id, cout_acquisition FROM 'donnees/acquisition.csv'), g AS (SELECT commande_id, count(DISTINCT year(dt)) AS n_annees FROM v GROUP BY 1 HAVING count(DISTINCT year(dt)) > 1) SELECT count(*) AS n_commandes_multi_annees, COALESCE(sum(a.cout_acquisition),0) AS cout_acquisition_correspondant FROM g JOIN a ON g.commande_id = a.commande_id;
```

| n_commandes_multi_annees:BIGINT | cout_acquisition_correspondant:DOUBLE |
|---|---|
| 0 | 0.0 |

### CP09 — [CSV]

```sql
-- CP09 [CSV]
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'), d AS (SELECT DISTINCT * FROM raw), f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree, TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d), ret AS (SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout_trait FROM 'donnees/retours.csv' GROUP BY vente_id), v AS (SELECT * FROM f WHERE is_livree AND dt IS NOT NULL AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'), vl AS (SELECT v.*, COALESCE(ret.remb,0) AS remb, COALESCE(ret.cout_trait,0) AS cout_trait FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id), cmd AS (SELECT commande_id, count(*) AS nb_lignes, sum(mv) AS ca_avant, sum(remb) AS remboursements, sum(cout_trait) AS cout_traitement, sum(mv - cout_total - remb - cout_trait) AS marge_apres FROM vl GROUP BY 1), a AS (SELECT commande_id, cout_acquisition FROM 'donnees/acquisition.csv') SELECT (SELECT count(*) FROM a) AS lignes_avant, count(*) AS lignes_apres, count(DISTINCT a.commande_id) AS n_distinct_commande, (SELECT count(*) FROM cmd) AS lignes_cmd, (SELECT sum(cout_acquisition) FROM a) AS cout_acquisition_avant, sum(a.cout_acquisition) AS cout_acquisition_apres, (SELECT sum(ca_avant) FROM cmd) AS ca_avant_cmd, sum(c.ca_avant) AS ca_avant_apres, (SELECT sum(marge_apres) FROM cmd) AS marge_apres_cmd, sum(c.marge_apres) AS marge_apres_jointure, count(*) - (SELECT count(*) FROM a) AS ecart_lignes, sum(a.cout_acquisition) - (SELECT sum(cout_acquisition) FROM a) AS ecart_cout, sum(c.ca_avant) - (SELECT sum(ca_avant) FROM cmd) AS ecart_ca, sum(c.marge_apres) - (SELECT sum(marge_apres) FROM cmd) AS ecart_marge, (SELECT sum(nb_lignes) FROM cmd) AS nb_lignes_dans_cmd, (SELECT count(*) FROM v) AS nb_lignes_v_retenues, sum(c.nb_lignes) AS nb_lignes_apres FROM a LEFT JOIN cmd c ON a.commande_id = c.commande_id;
```

| lignes_avant:BIGINT | lignes_apres:BIGINT | n_distinct_commande:BIGINT | lignes_cmd:BIGINT | cout_acquisition_avant:DOUBLE | cout_acquisition_apres:DOUBLE | ca_avant_cmd:DOUBLE | ca_avant_apres:DOUBLE | marge_apres_cmd:DOUBLE | marge_apres_jointure:DOUBLE | ecart_lignes:BIGINT | ecart_cout:DOUBLE | ecart_ca:DOUBLE | ecart_marge:DOUBLE | nb_lignes_dans_cmd:HUGEINT | nb_lignes_v_retenues:BIGINT | nb_lignes_apres:HUGEINT |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 4500 | 4500 | 4500 | 4212 | 32265.509999999947 | 32265.50999999996 | 874240.1600000005 | 874240.1600000005 | 197266.72999999984 | 197266.72999999992 | 0 | 1.0913936421275139e-11 | 1.0477378964424133e-09 | 8.731149137020111e-11 | 7998 | 7998 | 7998 |

### CM01 — [CSV]

```sql
-- CM01 [CSV]
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'), d AS (SELECT DISTINCT * FROM raw), f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree, TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d), ret AS (SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout_trait FROM 'donnees/retours.csv' GROUP BY vente_id), v AS (SELECT * FROM f WHERE is_livree AND dt IS NOT NULL AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'), vl AS (SELECT v.*, COALESCE(ret.remb,0) AS remb, COALESCE(ret.cout_trait,0) AS cout_trait FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id), acq AS (SELECT commande_id, lower(trim(source)) AS source_norm, cout_acquisition FROM 'donnees/acquisition.csv'), vparcmd AS (SELECT commande_id, count(*) AS nb_lignes, sum(mv) AS ca_avant, sum(remb) AS remboursements, sum(cout_trait) AS cout_traitement, sum(mv - cout_total - remb - cout_trait) AS marge_apres FROM vl GROUP BY 1), vcout AS (SELECT commande_id, sum(cout_total) AS cout_total FROM v GROUP BY 1) SELECT a.source_norm, count(DISTINCT a.commande_id) AS n_commandes, count(DISTINCT CASE WHEN a.cout_acquisition > 0 THEN a.commande_id END) AS n_commandes_cout_positif, count(DISTINCT vp.commande_id) AS n_commandes_avec_vente_retenue, count(DISTINCT CASE WHEN vp.marge_apres < 0 THEN vp.commande_id END) AS n_commandes_marge_negative, COALESCE(sum(vp.nb_lignes),0) AS nb_lignes, COALESCE(sum(vp.ca_avant),0) AS ca_avant, COALESCE(sum(vp.remboursements),0) AS remboursements, COALESCE(sum(vp.ca_avant),0) - COALESCE(sum(vp.remboursements),0) AS ca_net, COALESCE(sum(vc.cout_total),0) AS cout_total_ventes, COALESCE(sum(vp.cout_traitement),0) AS frais_traitement, COALESCE(sum(vp.marge_apres),0) AS marge_apres_tous, sum(a.cout_acquisition) AS cout_acquisition, COALESCE(sum(vp.marge_apres),0) - sum(a.cout_acquisition) AS resultat_apres_acq, (COALESCE(sum(vp.marge_apres),0) - sum(a.cout_acquisition)) / NULLIF(sum(a.cout_acquisition),0) AS resultat_par_euro, sum(a.cout_acquisition) / NULLIF(count(DISTINCT vp.commande_id),0) AS cout_acq_par_cmd_avec_vente FROM acq a LEFT JOIN vparcmd vp ON a.commande_id = vp.commande_id LEFT JOIN vcout vc ON a.commande_id = vc.commande_id GROUP BY 1 ORDER BY 1;
```

| source_norm:VARCHAR | n_commandes:BIGINT | n_commandes_cout_positif:BIGINT | n_commandes_avec_vente_retenue:BIGINT | n_commandes_marge_negative:BIGINT | nb_lignes:HUGEINT | ca_avant:DOUBLE | remboursements:DOUBLE | ca_net:DOUBLE | cout_total_ventes:DOUBLE | frais_traitement:DOUBLE | marge_apres_tous:DOUBLE | cout_acquisition:DOUBLE | resultat_apres_acq:DOUBLE | resultat_par_euro:DOUBLE | cout_acq_par_cmd_avec_vente:DOUBLE |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| affiliation | 242 | 242 | 229 | 36 | 407 | 45258.08999999998 | 3379.56 | 41878.529999999984 | 30344.51 | 238.30999999999997 | 11295.710000000003 | 3791.4600000000014 | 7504.250000000002 | 1.9792507371830375 | 16.55659388646289 |
| direct | 657 | 0 | 610 | 104 | 1236 | 148818.48999999996 | 15496.77 | 133321.71999999997 | 103676.50000000004 | 838.11 | 28807.109999999982 | 0.0 | 28807.109999999982 | NULL | 0.0 |
| email | 869 | 869 | 819 | 123 | 1827 | 255054.39999999985 | 15199.689999999997 | 239854.70999999985 | 173470.08000000025 | 1115.7599999999998 | 65268.86999999996 | 151.67999999999972 | 65117.18999999996 | 429.30636867088657 | 0.18520146520146485 |
| organique | 812 | 0 | 769 | 138 | 1447 | 148163.23999999996 | 16001.120000000006 | 132162.11999999997 | 98179.10000000005 | 1043.1000000000004 | 32939.920000000006 | 0.0 | 32939.920000000006 | NULL | 0.0 |
| paid_search | 1217 | 1217 | 1137 | 217 | 1989 | 194372.6899999997 | 23024.56999999999 | 171348.11999999973 | 130640.78000000017 | 1488.3900000000006 | 39218.95000000003 | 25954.859999999982 | 13264.090000000051 | 0.5110445596701373 | 22.827493403693914 |
| social | 703 | 703 | 648 | 118 | 1092 | 82573.25000000001 | 9278.469999999998 | 73294.78000000001 | 52756.71999999999 | 801.8899999999995 | 19736.170000000006 | 2367.509999999999 | 17368.660000000007 | 7.336256235454133 | 3.653564814814813 |

### CM02 — [CSV]

```sql
-- CM02 [CSV]
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'), d AS (SELECT DISTINCT * FROM raw), f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree, TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d), ret AS (SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout_trait FROM 'donnees/retours.csv' GROUP BY vente_id), v AS (SELECT * FROM f WHERE is_livree AND dt IS NOT NULL AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'), vl AS (SELECT v.*, COALESCE(ret.remb,0) AS remb, COALESCE(ret.cout_trait,0) AS cout_trait FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id), cmd AS (SELECT commande_id, year(dt) AS annee, count(*) AS nb_lignes, sum(mv) AS ca_avant, sum(remb) AS remboursements, sum(cout_trait) AS cout_traitement, sum(mv - cout_total - remb - cout_trait) AS marge_apres FROM vl GROUP BY 1,2), acq AS (SELECT commande_id, lower(trim(source)) AS source_norm, cout_acquisition FROM 'donnees/acquisition.csv'), acq_year AS (SELECT a.commande_id, a.source_norm, a.cout_acquisition, c.annee FROM acq a JOIN (SELECT DISTINCT commande_id, annee FROM cmd) c ON a.commande_id = c.commande_id) SELECT a.source_norm, a.annee, count(DISTINCT a.commande_id) AS nb_commandes, sum(c.nb_lignes) AS nb_lignes, sum(c.ca_avant) AS ca_avant, sum(c.remboursements) AS remboursements, sum(c.cout_traitement) AS cout_traitement, sum(c.marge_apres) AS marge_apres_tous, sum(a.cout_acquisition) AS cout_acquisition, sum(c.marge_apres) - sum(a.cout_acquisition) AS resultat_apres_acq FROM acq_year a JOIN cmd c ON a.commande_id = c.commande_id AND a.annee = c.annee GROUP BY 1,2 ORDER BY 1,2;
```

| source_norm:VARCHAR | annee:BIGINT | nb_commandes:BIGINT | nb_lignes:HUGEINT | ca_avant:DOUBLE | remboursements:DOUBLE | cout_traitement:DOUBLE | marge_apres_tous:DOUBLE | cout_acquisition:DOUBLE | resultat_apres_acq:DOUBLE |
|---|---|---|---|---|---|---|---|---|---|
| affiliation | 2024 | 103 | 187 | 21202.289999999997 | 1873.8899999999999 | 130.4 | 5967.4800000000005 | 1700.7999999999997 | 4266.68 |
| affiliation | 2025 | 126 | 220 | 24055.800000000003 | 1505.67 | 107.91000000000001 | 5328.229999999999 | 1932.33 | 3395.8999999999987 |
| direct | 2024 | 272 | 562 | 68274.76 | 6806.29 | 378.77 | 12789.129999999994 | 0.0 | 12789.129999999994 |
| direct | 2025 | 338 | 674 | 80543.73000000001 | 8690.480000000001 | 459.34000000000003 | 16017.98 | 0.0 | 16017.98 |
| email | 2024 | 382 | 847 | 116940.19999999997 | 6115.9400000000005 | 451.28 | 30545.790000000005 | 66.75 | 30479.040000000005 |
| email | 2025 | 437 | 980 | 138114.19999999998 | 9083.75 | 664.4799999999999 | 34723.07999999999 | 75.83999999999997 | 34647.23999999999 |
| organique | 2024 | 364 | 670 | 67419.39999999998 | 5852.5199999995 | 462.12999999999994 | 15262.509999999995 | 0.0 | 15262.509999999995 |
| organique | 2025 | 405 | 777 | 80743.84000000005 | 10148.6 | 580.97 | 17677.410000000007 | 0.0 | 17677.410000000007 |
| paid_search | 2024 | 521 | 901 | 85037.15 | 11882.079999999998 | 679.04 | 17926.47 | 11296.709999999995 | 6629.760000000006 |
| paid_search | 2025 | 616 | 1088 | 109335.53999999998 | 11142.490000000002 | 809.3500000000001 | 21292.48 | 12983.68 | 8308.8 |
| social | 2024 | 305 | 505 | 36714.70000000001 | 3835.43 | 354.32 | 9499.220000000001 | 1028.98 | 8470.240000000002 |
| social | 2025 | 343 | 587 | 45858.55 | 5443.040000000001 | 447.56999999999994 | 10236.95 | 1165.5700000000002 | 9071.380000000001 |
12 rows, hash 4d3b39aa88f9fff5

### CM03 — [CSV]

```sql
-- CM03 [CSV]
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'), d AS (SELECT DISTINCT * FROM raw), f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree, TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d), ret AS (SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout_trait FROM 'donnees/retours.csv' GROUP BY vente_id), v AS (SELECT * FROM f WHERE is_livree AND dt IS NOT NULL AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'), vl AS (SELECT v.*, COALESCE(ret.remb,0) AS remb, COALESCE(ret.cout_trait,0) AS cout_trait FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id), cmd AS (SELECT commande_id, count(*) AS nb_lignes, sum(mv) AS ca_avant, sum(remb) AS remboursements, sum(cout_trait) AS cout_traitement, sum(mv - cout_total - remb - cout_trait) AS marge_apres FROM vl GROUP BY 1), vcout AS (SELECT commande_id, sum(cout_total) AS cout_total FROM v GROUP BY 1), a AS (SELECT commande_id, lower(trim(source)) AS source_norm FROM 'donnees/acquisition.csv') SELECT a.source_norm, COALESCE(sum(c.nb_lignes),0) AS nb_lignes, COALESCE(sum(c.ca_avant),0) AS ca_avant, COALESCE(sum(c.remboursements),0) AS remboursements, COALESCE(sum(c.ca_avant),0) - COALESCE(sum(c.remboursements),0) AS ca_net, COALESCE(sum(vc.cout_total),0) AS cout_total, COALESCE(sum(c.cout_traitement),0) AS frais_traitement, COALESCE(sum(c.marge_apres),0) AS marge_apres_tous, COALESCE(sum(c.nb_lignes),0) - 7998 AS ecart_nb_lignes, COALESCE(sum(c.ca_avant),0) - 874240.16 AS ecart_ca_avant, COALESCE(sum(c.remboursements),0) - 82380.18 AS ecart_remboursements, (COALESCE(sum(c.ca_avant),0) - COALESCE(sum(c.remboursements),0)) - 791859.98 AS ecart_ca_net, COALESCE(sum(vc.cout_total),0) - 589067.69 AS ecart_cout_total, COALESCE(sum(c.cout_traitement),0) - 5525.56 AS ecart_frais_traitement, COALESCE(sum(c.marge_apres),0) - 197266.73 AS ecart_marge_apres_tous FROM a LEFT JOIN cmd c ON a.commande_id = c.commande_id LEFT JOIN vcout vc ON a.commande_id = vc.commande_id GROUP BY 1 UNION ALL SELECT 'TOTAL', COALESCE(sum(c.nb_lignes),0), COALESCE(sum(c.ca_avant),0), COALESCE(sum(c.remboursements),0), COALESCE(sum(c.ca_avant),0) - COALESCE(sum(c.remboursements),0), COALESCE(sum(vc.cout_total),0), COALESCE(sum(c.cout_traitement),0), COALESCE(sum(c.marge_apres),0), COALESCE(sum(c.nb_lignes),0) - 7998, COALESCE(sum(c.ca_avant),0) - 874240.16, COALESCE(sum(c.remboursements),0) - 82380.18, (COALESCE(sum(c.ca_avant),0) - COALESCE(sum(c.remboursements),0)) - 791859.98, COALESCE(sum(vc.cout_total),0) - 589067.69, COALESCE(sum(c.cout_traitement),0) - 5525.56, COALESCE(sum(c.marge_apres),0) - 197266.73 FROM a LEFT JOIN cmd c ON a.commande_id = c.commande_id LEFT JOIN vcout vc ON a.commande_id = vc.commande_id ORDER BY 1;
```

| source_norm:VARCHAR | nb_lignes:HUGEINT | ca_avant:DOUBLE | remboursements:DOUBLE | ca_net:DOUBLE | cout_total:DOUBLE | frais_traitement:DOUBLE | marge_apres_tous:DOUBLE | ecart_nb_lignes:HUGEINT | ecart_ca_avant:DOUBLE | ecart_remboursements:DOUBLE | ecart_ca_net:DOUBLE | ecart_cout_total:DOUBLE | ecart_frais_traitement:DOUBLE | ecart_marge_apres_tous:DOUBLE |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TOTAL | 7998 | 874240.1600000001 | 82380.18 | 791859.9800000002 | 589067.6900000016 | 5525.5599999999995 | 197266.72999999992 | 0 | 1.1641532182693481e-10 | 0.0 | 2.3283064365386963e-10 | 1.6298145055770874e-09 | -9.094947017729282e-13 | -8.731149137020111e-11 |
| affiliation | 407 | 45258.08999999998 | 3379.56 | 41878.529999999984 | 30344.51 | 238.31 | 11295.71 | -7591 | -828982.0700000001 | -79000.62 | -749981.45 | -558723.1799999999 | -5287.25 | -185971.02000000002 |
| direct | 1236 | 148818.49 | 15496.770000000004 | 133321.71999999997 | 103676.5 | 838.11 | 28807.109999999993 | -6762 | -725421.67 | -66883.40999999999 | -658538.26 | -485391.18999999994 | -4687.450000000001 | -168459.62000000002 |
| email | 1827 | 255054.39999999997 | 15199.690000000002 | 239854.70999999996 | 173470.08000000002 | 1115.7600000000002 | 65268.87000000001 | -6171 | -619185.76 | -67180.48999999999 | -552005.27 | -415597.6099999999 | -4409.8 | -131997.86 |
| organique | 1447 | 148163.24000000008 | 16001.120000000003 | 132162.12000000008 | 98179.09999999998 | 1043.1000000000001 | 32939.92000000001 | -6551 | -726076.9199999999 | -66379.06 | -659697.8599999999 | -490888.58999999997 | -4482.46 | -164326.81 |
| paid_search | 1989 | 194372.68999999992 | 23024.570000000003 | 171348.1199999999 | 130640.78000000001 | 1488.39 | 39218.95000000001 | -6009 | -679867.4700000001 | -59355.609999999986 | -620511.8600000001 | -458426.9099999999 | -4037.17 | -158047.78 |
| social | 1092 | 82573.25 | 9278.470000000001 | 73294.78 | 52756.71999999997 | 801.8899999999999 | 19736.170000000006 | -6906 | -791666.91 | -73101.70999999999 | -718565.2 | -536310.97 | -4723.67 | -177530.56 |

### CM04 — [CSV]

```sql
-- CM04 [CSV]
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'), d AS (SELECT DISTINCT * FROM raw), f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree, TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d), ret AS (SELECT vente_id, sum(montant_rembourse) AS remb, sum(cout_traitement) AS cout_trait FROM 'donnees/retours.csv' GROUP BY vente_id), v AS (SELECT * FROM f WHERE is_livree AND dt IS NOT NULL AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'), vl AS (SELECT v.*, COALESCE(ret.remb,0) AS remb, COALESCE(ret.cout_trait,0) AS cout_trait FROM v LEFT JOIN ret ON v.vente_id = ret.vente_id), cmd AS (SELECT commande_id, year(dt) AS annee, count(*) AS nb_lignes, sum(mv) AS ca_avant, sum(remb) AS remboursements, sum(cout_trait) AS cout_traitement, sum(mv - cout_total - remb - cout_trait) AS marge_apres FROM vl GROUP BY 1,2), vcout AS (SELECT commande_id, year(dt) AS annee, sum(cout_total) AS cout_total FROM v GROUP BY 1,2), a AS (SELECT commande_id, lower(trim(source)) AS source_norm FROM 'donnees/acquisition.csv') SELECT a.source_norm, c.annee, COALESCE(sum(c.nb_lignes),0) AS nb_lignes, COALESCE(sum(c.ca_avant),0) AS ca_avant, COALESCE(sum(c.remboursements),0) AS remboursements, COALESCE(sum(c.ca_avant),0) - COALESCE(sum(c.remboursements),0) AS ca_net, COALESCE(sum(vc.cout_total),0) AS cout_total, COALESCE(sum(c.cout_traitement),0) AS frais_traitement, COALESCE(sum(c.marge_apres),0) AS marge_apres_tous, COALESCE(sum(c.nb_lignes),0) - CASE WHEN c.annee = 2024 THEN 3672 ELSE 4326 END AS ecart_nb_lignes, COALESCE(sum(c.ca_avant),0) - CASE WHEN c.annee = 2024 THEN 395588.50 ELSE 478651.66 END AS ecart_ca_avant, COALESCE(sum(c.remboursements),0) - CASE WHEN c.annee = 2024 THEN 36366.15 ELSE 46014.03 END AS ecart_remboursements, (COALESCE(sum(c.ca_avant),0) - COALESCE(sum(c.remboursements),0)) - CASE WHEN c.annee = 2024 THEN 359222.35 ELSE 432637.63 END AS ecart_ca_net, COALESCE(sum(vc.cout_total),0) - CASE WHEN c.annee = 2024 THEN 264775.81 ELSE 324291.88 END AS ecart_cout_total, COALESCE(sum(c.cout_traitement),0) - CASE WHEN c.annee = 2024 THEN 2455.94 ELSE 3069.62 END AS ecart_frais_traitement, COALESCE(sum(c.marge_apres),0) - CASE WHEN c.annee = 2024 THEN 91990.60 ELSE 105276.13 END AS ecart_marge_apres_tous FROM a JOIN cmd c ON a.commande_id = c.commande_id LEFT JOIN vcout vc ON c.commande_id = vc.commande_id AND c.annee = vc.annee GROUP BY 1,2 ORDER BY 1,2;
```

| source_norm:VARCHAR | annee:BIGINT | nb_lignes:HUGEINT | ca_avant:DOUBLE | remboursements:DOUBLE | ca_net:DOUBLE | cout_total:DOUBLE | frais_traitement:DOUBLE | marge_apres_tous:DOUBLE | ecart_nb_lignes:HUGEINT | ecart_ca_avant:DOUBLE | ecart_remboursements:DOUBLE | ecart_ca_net:DOUBLE | ecart_cout_total:DOUBLE | ecart_frais_traitement:DOUBLE | ecart_marge_apres_tous:DOUBLE |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| affiliation | 2024 | 187 | 21202.290000000008 | 1873.8899999999999 | 19328.40000000001 | 13230.52 | 130.4 | 5967.4800000000005 | -3485 | -374386.20999999996 | -34492.26 | -339893.94999999995 | -251545.29 | -2325.54 | -86023.12000000001 |
| affiliation | 2025 | 220 | 24055.800000000007 | 1505.67 | 22550.130000000005 | 17113.989999999994 | 107.91 | 5328.229999999999 | -4106 | -454595.86 | -44508.36 | -410087.5 | -307177.89 | -2961.71 | -99947.90000000001 |
| direct | 2024 | 562 | 68274.75999999998 | 6806.29 | 61468.46999999998 | 48300.57 | 378.7700000000001 | 12789.129999999996 | -3110 | -327313.74 | -29559.86 | -297753.88 | -216475.24 | -2077.17 | -79201.47000000002 |
| direct | 2025 | 674 | 80543.73000000005 | 8690.480000000001 | 71853.25000000006 | 55375.93 | 459.3400000000001 | 16017.980000000003 | -3652 | -398107.92999999993 | -37323.549999999996 | -360784.37999999995 | -268915.95 | -2610.2799999999997 | -89258.15 |
| email | 2024 | 847 | 116940.20000000006 | 6115.9400000000005 | 110824.26000000005 | 79827.18999999997 | 451.2799999999999 | 30545.790000000015 | -2825 | -278648.29999999993 | -30250.21 | -248398.0899999999 | -184948.62000000002 | -2004.66 | -61444.80999999999 |
| email | 2025 | 980 | 138114.20000000007 | 9083.75 | 129030.45000000007 | 93642.89 | 664.4800000000002 | 34723.079999999994 | -3346 | -340537.4599999999 | -36930.28 | -303607.17999999993 | -230648.99 | -2405.1399999999994 | -70553.05000000002 |
| organique | 2024 | 670 | 67419.40000000008 | 5852.52 | 61566.88000000008 | 45842.23999999998 | 462.13000000000005 | 15262.51000000001 | -3002 | -328169.0999999999 | -30513.63 | -297655.4699999999 | -490888.58999999997 | -1993.81 | -76728.09 |
| organique | 2025 | 777 | 80743.84000000007 | 10148.599999999995 | 70595.24000000008 | 52336.86000000001 | 580.9699999999999 | 17677.409999999996 | -3549 | -397907.8199999999 | -35865.43000000001 | -362042.3899999999 | -271955.02 | -2488.65 | -87598.72 |
| paid_search | 2024 | 901 | 85037.15000000001 | 11882.079999999998 | 73155.07 | 54549.55999999998 | 679.0400000000003 | 17926.47 | -2771 | -310551.35 | -24484.070000000003 | -286067.27999999997 | -210226.25 | -1776.8999999999996 | -74064.13 |
| paid_search | 2025 | 1088 | 109335.54000000002 | 11142.489999999998 | 98193.05000000002 | 76091.22000000006 | 809.35 | 21292.479999999978 | -3238 | -369316.11999999994 | -34871.54 | -334444.57999999996 | -248200.65999999995 | -2260.27 | -83983.65000000002 |
| social | 2024 | 505 | 36714.70000000001 | 3835.430000000001 | 32879.27000000001 | 23025.729999999996 | 354.32000000000005 | 9499.219999999998 | -3167 | -358873.8 | -32530.72 | -326343.07999999996 | -241750.08000000002 | -2101.62 | -82491.38 |
| social | 2025 | 587 | 45858.55000000002 | 5443.039999999998 | 40415.51000000002 | 29730.989999999994 | 447.57000000000005 | 10236.950000000008 | -3739 | -432793.11 | -40570.99 | -392222.12 | -294560.89 | -2622.0499999999997 | -95039.18 |
12 rows, hash 20552125c19d56e1

### CR01 — [CSV]

```sql
-- CR01 [CSV]
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'), d AS (SELECT DISTINCT * FROM raw), f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree, TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d), a AS (SELECT commande_id, cout_acquisition FROM 'donnees/acquisition.csv'), flags AS (SELECT a.commande_id, a.cout_acquisition, sum(CASE WHEN f.is_livree AND f.dt IS NOT NULL AND f.dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) AS n_retenues, max(CASE WHEN NOT f.is_livree AND f.dt IS NOT NULL AND f.dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) AS has_valid_nonlivree, max(CASE WHEN f.dt IS NULL THEN 1 ELSE 0 END) AS has_impossible, max(CASE WHEN f.dt IS NOT NULL AND f.dt NOT BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) AS has_hors_periode FROM a LEFT JOIN f ON a.commande_id = f.commande_id GROUP BY 1,2), cls AS (SELECT commande_id, cout_acquisition, CASE WHEN n_retenues > 0 THEN 'retenue_livree' WHEN has_valid_nonlivree = 1 THEN 'entierement_annulee_date_valide' WHEN has_impossible = 1 THEN 'date_impossible_seulement' WHEN has_hors_periode = 1 THEN 'hors_periode_seulement' ELSE 'absente_ventes' END AS classe FROM flags), part AS (SELECT classe, count(*) AS nb_commandes, sum(cout_acquisition) AS cout FROM cls GROUP BY 1) SELECT classe, nb_commandes, cout, CASE WHEN classe = 'retenue_livree' THEN cout ELSE 0 END AS cout_retenu, CASE WHEN classe <> 'retenue_livree' THEN cout ELSE 0 END AS cout_exclu FROM part UNION ALL SELECT 'TOTAL', sum(nb_commandes), sum(cout), (SELECT cout FROM part WHERE classe = 'retenue_livree'), sum(cout) - (SELECT cout FROM part WHERE classe = 'retenue_livree') FROM part;
```

| classe:VARCHAR | nb_commandes:HUGEINT | cout:DOUBLE | cout_retenu:DOUBLE | cout_exclu:DOUBLE |
|---|---|---|---|---|
| hors_periode_seulement | 14 | 147.38 | 0.0 | 147.38 |
| entierement_annulee_date_valide | 258 | 1775.3600000000001 | 0.0 | 1775.3600000000001 |
| retenue_livree | 4212 | 30250.660000000003 | 30250.660000000003 | 0.0 |
| date_impossible_seulement | 16 | 92.11000000000001 | 0.0 | 92.11000000000001 |
| TOTAL | 4500 | 32265.510000000006 | 30250.660000000003 | 2014.8500000000022 |

### CR02 — [CSV]

```sql
-- CR02 [CSV]
WITH raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'), d AS (SELECT DISTINCT * FROM raw), f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree, TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM d), a AS (SELECT commande_id, cout_acquisition FROM 'donnees/acquisition.csv'), g AS (SELECT commande_id, sum(CASE WHEN is_livree AND dt IS NOT NULL AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) AS n_retenues, sum(CASE WHEN dt IS NULL OR dt NOT BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) AS n_date_exclue FROM f GROUP BY 1), mixed AS (SELECT commande_id FROM g WHERE n_retenues > 0 AND n_date_exclue > 0), flags AS (SELECT a.commande_id, a.cout_acquisition, sum(CASE WHEN f.is_livree AND f.dt IS NOT NULL AND f.dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) AS n_retenues, max(CASE WHEN NOT f.is_livree AND f.dt IS NOT NULL AND f.dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) AS has_valid_nonlivree, max(CASE WHEN f.dt IS NULL THEN 1 ELSE 0 END) AS has_impossible, max(CASE WHEN f.dt IS NOT NULL AND f.dt NOT BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) AS has_hors_periode FROM a LEFT JOIN f ON a.commande_id = f.commande_id GROUP BY 1,2), cls AS (SELECT commande_id, cout_acquisition, CASE WHEN n_retenues > 0 THEN 'retenue_livree' WHEN has_valid_nonlivree = 1 THEN 'entierement_annulee_date_valide' WHEN has_impossible = 1 THEN 'date_impossible_seulement' WHEN has_hors_periode = 1 THEN 'hors_periode_seulement' ELSE 'absente_ventes' END AS classe FROM flags) SELECT count(*) AS nb_commandes_melangees, sum(a.cout_acquisition) AS cout_acquisition_compté_une_fois, sum(CASE WHEN cls.classe <> 'retenue_livree' THEN a.cout_acquisition ELSE 0 END) AS cout_dans_motifs_exclus, count(CASE WHEN cls.classe <> 'retenue_livree' THEN 1 END) AS nb_dans_motifs_exclus FROM mixed JOIN a ON mixed.commande_id = a.commande_id JOIN cls ON mixed.commande_id = cls.commande_id;
```

| nb_commandes_melangees:BIGINT | cout_acquisition_compté_une_fois:DOUBLE | cout_dans_motifs_exclus:DOUBLE | nb_dans_motifs_exclus:BIGINT |
|---|---|---|---|
| 91 | 720.4899999999999 | 0.0 | 0 |

### X01 — [base+CSV]

```sql
-- X01 [base+CSV]
WITH b_raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes), b_d AS (SELECT DISTINCT * FROM b_raw), b_f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree, TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM b_d), b_ret AS (SELECT vente_id, sum(montant_rembourse) remb, sum(cout_traitement) cout_trait FROM retours GROUP BY 1), b_v AS (SELECT * FROM b_f WHERE is_livree AND dt IS NOT NULL AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'), b_vl AS (SELECT b_v.*, COALESCE(b_ret.remb,0) remb, COALESCE(b_ret.cout_trait,0) cout_trait FROM b_v LEFT JOIN b_ret ON b_v.vente_id=b_ret.vente_id), b_acq AS (SELECT commande_id, lower(trim(source)) source_norm, cout_acquisition FROM acquisition), b_vpc AS (SELECT commande_id, count(*) nb_lignes, sum(mv) ca_avant, sum(remb) remboursements, sum(cout_trait) cout_traitement, sum(mv-cout_total-remb-cout_trait) marge_apres FROM b_vl GROUP BY 1), b_vc AS (SELECT commande_id, sum(cout_total) cout_total FROM b_v GROUP BY 1), b AS (SELECT a.source_norm, count(DISTINCT a.commande_id) n_commandes, COALESCE(sum(v.nb_lignes),0) nb_lignes, COALESCE(sum(v.ca_avant),0) ca_avant, COALESCE(sum(v.remboursements),0) remboursements, COALESCE(sum(c.cout_total),0) cout_total, COALESCE(sum(v.cout_traitement),0) frais_traitement, COALESCE(sum(v.marge_apres),0) marge_apres_tous, sum(a.cout_acquisition) cout_acquisition, COALESCE(sum(v.marge_apres),0)-sum(a.cout_acquisition) resultat_apres_acq FROM b_acq a LEFT JOIN b_vpc v ON a.commande_id=v.commande_id LEFT JOIN b_vc c ON a.commande_id=c.commande_id GROUP BY 1), c_raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'), c_d AS (SELECT DISTINCT * FROM c_raw), c_f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree, TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM c_d), c_ret AS (SELECT vente_id, sum(montant_rembourse) remb, sum(cout_traitement) cout_trait FROM 'donnees/retours.csv' GROUP BY 1), c_v AS (SELECT * FROM c_f WHERE is_livree AND dt IS NOT NULL AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'), c_vl AS (SELECT c_v.*, COALESCE(c_ret.remb,0) remb, COALESCE(c_ret.cout_trait,0) cout_trait FROM c_v LEFT JOIN c_ret ON c_v.vente_id=c_ret.vente_id), c_acq AS (SELECT commande_id, lower(trim(source)) source_norm, cout_acquisition FROM 'donnees/acquisition.csv'), c_vpc AS (SELECT commande_id, count(*) nb_lignes, sum(mv) ca_avant, sum(remb) remboursements, sum(cout_trait) cout_traitement, sum(mv-cout_total-remb-cout_trait) marge_apres FROM c_vl GROUP BY 1), c_vc AS (SELECT commande_id, sum(cout_total) cout_total FROM c_v GROUP BY 1), c AS (SELECT a.source_norm, count(DISTINCT a.commande_id) n_commandes, COALESCE(sum(v.nb_lignes),0) nb_lignes, COALESCE(sum(v.ca_avant),0) ca_avant, COALESCE(sum(v.remboursements),0) remboursements, COALESCE(sum(c2.cout_total),0) cout_total, COALESCE(sum(v.cout_traitement),0) frais_traitement, COALESCE(sum(v.marge_apres),0) marge_apres_tous, sum(a.cout_acquisition) cout_acquisition, COALESCE(sum(v.marge_apres),0)-sum(a.cout_acquisition) resultat_apres_acq FROM c_acq a LEFT JOIN c_vpc v ON a.commande_id=v.commande_id LEFT JOIN c_vc c2 ON a.commande_id=c2.commande_id GROUP BY 1) SELECT b.source_norm, b.n_commandes AS base_n_commandes, c.n_commandes AS csv_n_commandes, c.n_commandes-b.n_commandes AS d_n_commandes, b.nb_lignes AS base_nb_lignes, c.nb_lignes AS csv_nb_lignes, c.nb_lignes-b.nb_lignes AS d_nb_lignes, b.ca_avant AS base_ca_avant, c.ca_avant AS csv_ca_avant, c.ca_avant-b.ca_avant AS d_ca_avant, b.remboursements AS base_remb, c.remboursements AS csv_remb, c.remboursements-b.remboursements AS d_remb, b.cout_total AS base_cout_total, c.cout_total AS csv_cout_total, c.cout_total-b.cout_total AS d_cout_total, b.frais_traitement AS base_frais, c.frais_traitement AS csv_frais, c.frais_traitement-b.frais_traitement AS d_frais, b.marge_apres_tous AS base_marge, c.marge_apres_tous AS csv_marge, c.marge_apres_tous-b.marge_apres_tous AS d_marge, b.cout_acquisition AS base_cout_acq, c.cout_acquisition AS csv_cout_acq, c.cout_acquisition-b.cout_acquisition AS d_cout_acq, b.resultat_apres_acq AS base_resultat, c.resultat_apres_acq AS csv_resultat, c.resultat_apres_acq-b.resultat_apres_acq AS d_resultat FROM b JOIN c ON b.source_norm=c.source_norm ORDER BY 1;
```

| source_norm:VARCHAR | base_n_commandes:BIGINT | csv_n_commandes:BIGINT | d_n_commandes:BIGINT | base_nb_lignes:HUGEINT | csv_nb_lignes:HUGEINT | d_nb_lignes:HUGEINT | base_ca_avant:DOUBLE | csv_ca_avant:DOUBLE | d_ca_avant:DOUBLE | base_remb:DOUBLE | csv_remb:DOUBLE | d_remb:DOUBLE | base_cout_total:DOUBLE | csv_cout_total:DOUBLE | d_cout_total:DOUBLE | base_frais:DOUBLE | csv_frais:DOUBLE | d_frais:DOUBLE | base_marge:DOUBLE | csv_marge:DOUBLE | d_marge:DOUBLE | base_cout_acq:DOUBLE | csv_cout_acq:DOUBLE | d_cout_acq:DOUBLE | base_resultat:DOUBLE | csv_resultat:DOUBLE | d_resultat:DOUBLE |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| affiliation | 242 | 242 | 0 | 407 | 407 | 0 | 45258.08999999998 | 45258.08999999998 | 0.0 | 3379.56 | 3379.56 | 0.0 | 30344.51 | 30344.51 | 0.0 | 238.30999999999997 | 238.30999999999997 | 0.0 | 11295.710000000003 | 11295.710000000003 | 0.0 | 3791.4600000000014 | 3791.4600000000014 | 0.0 | 7504.250000000002 | 7504.250000000002 | 0.0 |
| direct | 657 | 657 | 0 | 1236 | 1236 | 0 | 148818.48999999996 | 148818.48999999996 | 0.0 | 15496.77 | 15496.77 | 0.0 | 103676.50000000004 | 103676.50000000004 | 0.0 | 838.11 | 838.11 | 0.0 | 28807.109999999982 | 28807.109999999982 | 0.0 | 0.0 | 0.0 | 0.0 | 28807.109999999982 | 28807.109999999982 | 0.0 |
| email | 869 | 869 | 0 | 1827 | 1827 | 0 | 255054.39999999985 | 255054.39999999985 | 0.0 | 15199.689999999997 | 15199.689999999997 | 0.0 | 173470.08000000025 | 173470.08000000025 | 0.0 | 1115.7599999999998 | 1115.7599999999998 | 0.0 | 65268.86999999996 | 65268.86999999996 | 0.0 | 151.67999999999972 | 151.67999999999972 | 0.0 | 65117.18999999996 | 65117.18999999996 | 0.0 |
| organique | 812 | 812 | 0 | 1447 | 1447 | 0 | 148163.23999999996 | 148163.23999999996 | 0.0 | 16001.120000000006 | 16001.120000000006 | 0.0 | 98179.10000000005 | 98179.10000000005 | 0.0 | 1043.1000000000004 | 1043.1000000000004 | 0.0 | 32939.920000000006 | 32939.920000000006 | 0.0 | 0.0 | 0.0 | 0.0 | 32939.920000000006 | 32939.920000000006 | 0.0 |
| paid_search | 1217 | 1217 | 0 | 1989 | 1989 | 0 | 194372.6899999997 | 194372.6899999997 | 0.0 | 23024.56999999999 | 23024.56999999999 | 0.0 | 130640.78000000017 | 130640.78000000017 | 0.0 | 1488.3900000000006 | 1488.3900000000006 | 0.0 | 39218.95000000003 | 39218.95000000003 | 0.0 | 25954.859999999982 | 25954.859999999982 | 0.0 | 13264.090000000051 | 13264.090000000051 | 0.0 |
| social | 703 | 703 | 0 | 1092 | 1092 | 0 | 82573.25000000001 | 82573.25000000001 | 0.0 | 9278.469999999998 | 9278.469999999998 | 0.0 | 52756.71999999999 | 52756.71999999999 | 0.0 | 801.8899999999995 | 801.8899999999995 | 0.0 | 19736.170000000006 | 19736.170000000006 | 0.0 | 2367.509999999999 | 2367.509999999999 | 0.0 | 17368.660000000007 | 17368.660000000007 | 0.0 |

### X02 — [base+CSV]

```sql
-- X02 [base+CSV]
WITH b_raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM ventes), b_d AS (SELECT DISTINCT * FROM b_raw), b_f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree, TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM b_d), b_ret AS (SELECT vente_id, sum(montant_rembourse) remb, sum(cout_traitement) cout_trait FROM retours GROUP BY 1), b_v AS (SELECT * FROM b_f WHERE is_livree AND dt IS NOT NULL AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'), b_vl AS (SELECT b_v.*, COALESCE(b_ret.remb,0) remb, COALESCE(b_ret.cout_trait,0) cout_trait FROM b_v LEFT JOIN b_ret ON b_v.vente_id=b_ret.vente_id), b_cmd AS (SELECT commande_id, year(dt) annee, count(*) nb_lignes, sum(mv) ca_avant, sum(remb) remboursements, sum(cout_trait) cout_traitement, sum(mv-cout_total-remb-cout_trait) marge_apres FROM b_vl GROUP BY 1,2), b_acq AS (SELECT commande_id, lower(trim(source)) source_norm, cout_acquisition FROM acquisition), b_ay AS (SELECT a.commande_id, a.source_norm, a.cout_acquisition, c.annee FROM b_acq a JOIN (SELECT DISTINCT commande_id, annee FROM b_cmd) c ON a.commande_id=c.commande_id), b AS (SELECT a.source_norm, a.annee, sum(c.nb_lignes) nb_lignes, sum(c.ca_avant) ca_avant, sum(c.remboursements) remboursements, sum(c.cout_traitement) frais_traitement, sum(c.marge_apres) marge_apres_tous, sum(a.cout_acquisition) cout_acquisition, sum(c.marge_apres)-sum(a.cout_acquisition) resultat_apres_acq FROM b_ay a JOIN b_cmd c ON a.commande_id=c.commande_id AND a.annee=c.annee GROUP BY 1,2), c_raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) AS mv FROM 'donnees/ventes.csv'), c_d AS (SELECT DISTINCT * FROM c_raw), c_f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') AS is_livree, TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') AS dt FROM c_d), c_ret AS (SELECT vente_id, sum(montant_rembourse) remb, sum(cout_traitement) cout_trait FROM 'donnees/retours.csv' GROUP BY 1), c_v AS (SELECT * FROM c_f WHERE is_livree AND dt IS NOT NULL AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'), c_vl AS (SELECT c_v.*, COALESCE(c_ret.remb,0) remb, COALESCE(c_ret.cout_trait,0) cout_trait FROM c_v LEFT JOIN c_ret ON c_v.vente_id=c_ret.vente_id), c_cmd AS (SELECT commande_id, year(dt) annee, count(*) nb_lignes, sum(mv) ca_avant, sum(remb) remboursements, sum(cout_trait) cout_traitement, sum(mv-cout_total-remb-cout_trait) marge_apres FROM c_vl GROUP BY 1,2), c_acq AS (SELECT commande_id, lower(trim(source)) source_norm, cout_acquisition FROM 'donnees/acquisition.csv'), c_ay AS (SELECT a.commande_id, a.source_norm, a.cout_acquisition, c.annee FROM c_acq a JOIN (SELECT DISTINCT commande_id, annee FROM c_cmd) c ON a.commande_id=c.commande_id), c AS (SELECT a.source_norm, a.annee, sum(c.nb_lignes) nb_lignes, sum(c.ca_avant) ca_avant, sum(c.remboursements) remboursements, sum(c.cout_traitement) frais_traitement, sum(c.marge_apres) marge_apres_tous, sum(a.cout_acquisition) cout_acquisition, sum(c.marge_apres)-sum(a.cout_acquisition) resultat_apres_acq FROM c_ay a JOIN c_cmd c ON a.commande_id=c.commande_id AND a.annee=c.annee GROUP BY 1,2) SELECT b.source_norm, b.annee, b.nb_lignes AS base_nb_lignes, c.nb_lignes AS csv_nb_lignes, c.nb_lignes-b.nb_lignes AS d_nb_lignes, b.ca_avant AS base_ca_avant, c.ca_avant AS csv_ca_avant, c.ca_avant-b.ca_avant AS d_ca_avant, b.remboursements AS base_remb, c.remboursements AS csv_remb, c.remboursements-b.remboursements AS d_remb, b.frais_traitement AS base_frais, c.frais_traitement AS csv_frais, c.frais_traitement-b.frais_traitement AS d_frais, b.marge_apres_tous AS base_marge, c.marge_apres_tous AS csv_marge, c.marge_apres_tous-b.marge_apres_tous AS d_marge, b.cout_acquisition AS base_cout_acq, c.cout_acquisition AS csv_cout_acq, c.cout_acquisition-b.cout_acquisition AS d_cout_acq, b.resultat_apres_acq AS base_resultat, c.resultat_apres_acq AS csv_resultat, c.resultat_apres_acq-b.resultat_apres_acq AS d_resultat FROM b JOIN c ON b.source_norm=c.source_norm AND b.annee=c.annee ORDER BY 1,2;
```

| source_norm:VARCHAR | annee:BIGINT | base_nb_lignes:HUGEINT | csv_nb_lignes:HUGEINT | d_nb_lignes:HUGEINT | base_ca_avant:DOUBLE | csv_ca_avant:DOUBLE | d_ca_avant:DOUBLE | base_remb:DOUBLE | csv_remb:DOUBLE | d_remb:DOUBLE | base_frais:DOUBLE | csv_frais:DOUBLE | d_frais:DOUBLE | base_marge:DOUBLE | csv_marge:DOUBLE | d_marge:DOUBLE | base_cout_acq:DOUBLE | csv_cout_acq:DOUBLE | d_cout_acq:DOUBLE | base_resultat:DOUBLE | csv_resultat:DOUBLE | d_resultat:DOUBLE |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| affiliation | 2024 | 187 | 187 | 0 | 21202.29 | 21202.29 | 0.0 | 1873.8899999999999 | 1873.89 | 2.2737367544323206e-13 | 130.4 | 130.4 | 0.0 | 5967.48 | 5967.4800000000005 | 9.094947017729282e-13 | 1700.7999999999997 | 1700.8000000000002 | 4.547473508864641e-13 | 4266.68 | 4266.68 | 0.0 |
| affiliation | 2025 | 220 | 220 | 0 | 24055.800000000003 | 24055.800000000003 | 0.0 | 1505.67 | 1505.67 | 0.0 | 107.91 | 107.91 | 0.0 | 5328.23 | 5328.23 | 0.0 | 1932.3300000000004 | 1932.3300000000002 | -2.2737367544323206e-13 | 3395.899999999999 | 3395.8999999999996 | 4.547473508864641e-13 |
| direct | 2024 | 562 | 562 | 0 | 68274.76000000002 | 68274.76000000001 | -1.4551915228366852e-11 | 6806.29 | 6806.29 | 0.0 | 378.77 | 378.77 | 0.0 | 12789.130000000001 | 12789.13 | -1.8189894035458565e-12 | 0.0 | 0.0 | 0.0 | 12789.130000000001 | 12789.13 | -1.8189894035458565e-12 |
| direct | 2025 | 674 | 674 | 0 | 80543.72999999998 | 80543.72999999998 | 0.0 | 8690.48 | 8690.48 | 0.0 | 459.3399999999999 | 459.34000000000003 | 1.1368683772161603e-13 | 16017.980000000001 | 16017.979999999996 | -5.4569682106375694e-12 | 0.0 | 0.0 | 0.0 | 16017.980000000001 | 16017.979999999996 | -5.4569682106375694e-12 |
| email | 2024 | 847 | 847 | 0 | 116940.19999999998 | 116940.2 | 1.4551915228366852e-11 | 6115.9400000000005 | 6115.94 | -9.094947017729282e-13 | 451.28 | 451.2799999999999 | -5.684341886080802e-14 | 30545.79 | 30545.790000000015 | 1.4551915228366852e-11 | 66.75000000000001 | 66.75 | -1.4210854715202004e-14 | 30479.04 | 30479.040000000015 | 1.4551915228366852e-11 |
| email | 2025 | 980 | 980 | 0 | 138114.20000000004 | 138114.20000000004 | 0.0 | 9083.750000000002 | 9083.750000000004 | 1.8189894035458565e-12 | 664.4800000000001 | 664.48 | -1.1368683772161603e-13 | 34723.08 | 34723.08 | 0.0 | 75.84000000000002 | 75.84 | -1.4210854715202004e-14 | 34647.240000000005 | 34647.240000000005 | 0.0 |
| organique | 2024 | 670 | 670 | 0 | 67419.40000000001 | 67419.4 | -1.4551915228366852e-11 | 5852.519999999999 | 5852.52 | 1.8189894035458565e-12 | 462.1300000000001 | 462.1300000000001 | 0.0 | 15262.509999999998 | 15262.510000000002 | 3.637978807091713e-12 | 0.0 | 0.0 | 0.0 | 15262.509999999998 | 15262.510000000002 | 3.637978807091713e-12 |
| organique | 2025 | 777 | 777 | 0 | 80743.84 | 80743.84000000003 | 2.9103830456733704e-11 | 10148.599999999999 | 10148.6 | 1.8189894035458565e-12 | 580.97 | 580.9700000000001 | 1.1368683772161603e-13 | 17677.410000000003 | 17677.41 | -3.637978807091713e-12 | 0.0 | 0.0 | 0.0 | 17677.410000000003 | 17677.41 | -3.637978807091713e-12 |
| paid_search | 2024 | 901 | 901 | 0 | 85037.15000000001 | 85037.15 | -1.4551915228366852e-11 | 11882.079999999998 | 11882.080000000002 | 3.637978807091713e-12 | 679.04 | 679.04 | 0.0 | 17926.47 | 17926.469999999994 | -7.275957614183426e-12 | 11296.71 | 11296.709999999995 | -3.637978807091713e-12 | 6629.760000000002 | 6629.759999999998 | -3.637978807091713e-12 |
| paid_search | 2025 | 1088 | 1088 | 0 | 109335.53999999998 | 109335.53999999998 | 0.0 | 11142.490000000002 | 11142.489999999998 | -3.637978807091713e-12 | 809.3500000000001 | 809.3500000000001 | 0.0 | 21292.48000000001 | 21292.48000000001 | 0.0 | 12983.68 | 12983.679999999997 | -3.637978807091713e-12 | 8308.80000000001 | 8308.800000000014 | 3.637978807091713e-12 |
| social | 2024 | 505 | 505 | 0 | 36714.700000000004 | 36714.70000000001 | 7.275957614183426e-12 | 3835.4299999999994 | 3835.4300000000003 | 9.094947017729282e-13 | 354.31999999999994 | 354.32 | 5.684341886080802e-14 | 9499.219999999998 | 9499.220000000001 | 3.637978807091713e-12 | 1028.9800000000002 | 1028.9799999999993 | -9.094947017729282e-13 | 8470.239999999998 | 8470.240000000002 | 3.637978807091713e-12 |
| social | 2025 | 587 | 587 | 0 | 45858.54999999999 | 45858.549999999996 | 7.275957614183426e-12 | 5443.039999999999 | 5443.039999999999 | 0.0 | 447.57000000000005 | 447.56999999999994 | -1.1368683772161603e-13 | 10236.95 | 10236.95 | 0.0 | 1165.5699999999997 | 1165.5699999999997 | 0.0 | 9071.380000000001 | 9071.380000000001 | 0.0 |
12 rows, hash ae72a4c4b06c139d

### X03 — [base+CSV]

```sql
-- X03 [base+CSV]
WITH b_acq AS (SELECT count(*) n, count(DISTINCT commande_id) nd, sum(cout_acquisition) s FROM acquisition), c_acq AS (SELECT count(*) n, count(DISTINCT commande_id) nd, sum(cout_acquisition) s FROM 'donnees/acquisition.csv'), b_raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) mv FROM ventes), b_d AS (SELECT DISTINCT * FROM b_raw), b_f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') is_livree, TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') dt FROM b_d), b_flags AS (SELECT a.commande_id, a.cout_acquisition, sum(CASE WHEN b_f.is_livree AND b_f.dt IS NOT NULL AND b_f.dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) n_retenues, max(CASE WHEN NOT b_f.is_livree AND b_f.dt IS NOT NULL AND b_f.dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) has_valid_nonlivree, max(CASE WHEN b_f.dt IS NULL THEN 1 ELSE 0 END) has_impossible, max(CASE WHEN b_f.dt IS NOT NULL AND b_f.dt NOT BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) has_hors_periode FROM acquisition a LEFT JOIN b_f ON a.commande_id=b_f.commande_id GROUP BY 1,2), b_cls AS (SELECT commande_id, cout_acquisition, CASE WHEN n_retenues > 0 THEN 'retenue_livree' WHEN has_valid_nonlivree=1 THEN 'entierement_annulee_date_valide' WHEN has_impossible=1 THEN 'date_impossible_seulement' WHEN has_hors_periode=1 THEN 'hors_periode_seulement' ELSE 'absente_ventes' END classe FROM b_flags), c_raw AS (SELECT *, TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE) mv FROM 'donnees/ventes.csv'), c_d AS (SELECT DISTINCT * FROM c_raw), c_f AS (SELECT *, (strip_accents(lower(trim(statut)))='livree') is_livree, TRY_STRPTIME(CAST(date_key AS VARCHAR),'%Y%m%d') dt FROM c_d), c_flags AS (SELECT a.commande_id, a.cout_acquisition, sum(CASE WHEN c_f.is_livree AND c_f.dt IS NOT NULL AND c_f.dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) n_retenues, max(CASE WHEN NOT c_f.is_livree AND c_f.dt IS NOT NULL AND c_f.dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) has_valid_nonlivree, max(CASE WHEN c_f.dt IS NULL THEN 1 ELSE 0 END) has_impossible, max(CASE WHEN c_f.dt IS NOT NULL AND c_f.dt NOT BETWEEN DATE '2024-01-01' AND DATE '2025-12-31' THEN 1 ELSE 0 END) has_hors_periode FROM 'donnees/acquisition.csv' a LEFT JOIN c_f ON a.commande_id=c_f.commande_id GROUP BY 1,2), c_cls AS (SELECT commande_id, cout_acquisition, CASE WHEN n_retenues > 0 THEN 'retenue_livree' WHEN has_valid_nonlivree=1 THEN 'entierement_annulee_date_valide' WHEN has_impossible=1 THEN 'date_impossible_seulement' WHEN has_hors_periode=1 THEN 'hors_periode_seulement' ELSE 'absente_ventes' END classe FROM c_flags), b_part AS (SELECT classe, count(*) n, sum(cout_acquisition) cout FROM b_cls GROUP BY 1), c_part AS (SELECT classe, count(*) n, sum(cout_acquisition) cout FROM c_cls GROUP BY 1), b_p6 AS (SELECT (SELECT count(*) FROM b_cls WHERE classe='absente_ventes') sans_ventes, (SELECT count(*) FROM b_d d LEFT JOIN acquisition a ON d.commande_id=a.commande_id WHERE a.commande_id IS NULL) sans_acq), c_p6 AS (SELECT (SELECT count(*) FROM c_cls WHERE classe='absente_ventes') sans_ventes, (SELECT count(*) FROM c_d d LEFT JOIN 'donnees/acquisition.csv' a ON d.commande_id=a.commande_id WHERE a.commande_id IS NULL) sans_acq), b_ret AS (SELECT vente_id, sum(montant_rembourse) remb, sum(cout_traitement) cout_trait FROM retours GROUP BY 1), c_ret AS (SELECT vente_id, sum(montant_rembourse) remb, sum(cout_traitement) cout_trait FROM 'donnees/retours.csv' GROUP BY 1), b_v AS (SELECT * FROM b_f WHERE is_livree AND dt IS NOT NULL AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'), c_v AS (SELECT * FROM c_f WHERE is_livree AND dt IS NOT NULL AND dt BETWEEN DATE '2024-01-01' AND DATE '2025-12-31'), b_vl AS (SELECT b_v.*, COALESCE(b_ret.remb,0) remb, COALESCE(b_ret.cout_trait,0) cout_trait FROM b_v LEFT JOIN b_ret ON b_v.vente_id=b_ret.vente_id), c_vl AS (SELECT c_v.*, COALESCE(c_ret.remb,0) remb, COALESCE(c_ret.cout_trait,0) cout_trait FROM c_v LEFT JOIN c_ret ON c_v.vente_id=c_ret.vente_id), b_cmd AS (SELECT commande_id, count(*) nb_lignes, sum(mv-cout_total-remb-cout_trait) marge_apres FROM b_vl GROUP BY 1), c_cmd AS (SELECT commande_id, count(*) nb_lignes, sum(mv-cout_total-remb-cout_trait) marge_apres FROM c_vl GROUP BY 1), b_m3 AS (SELECT sum(c.nb_lignes) nb_lignes, sum(c.marge_apres) marge FROM acquisition a LEFT JOIN b_cmd c ON a.commande_id=c.commande_id), c_m3 AS (SELECT sum(c.nb_lignes) nb_lignes, sum(c.marge_apres) marge FROM 'donnees/acquisition.csv' a LEFT JOIN c_cmd c ON a.commande_id=c.commande_id) SELECT 'P01.n_lignes' indicateur, (SELECT n FROM b_acq) base_val, (SELECT n FROM c_acq) csv_val, (SELECT n FROM c_acq)-(SELECT n FROM b_acq) ecart_csv_base UNION ALL SELECT 'P01.n_distinct', (SELECT nd FROM b_acq), (SELECT nd FROM c_acq), (SELECT nd FROM c_acq)-(SELECT nd FROM b_acq) UNION ALL SELECT 'P01.somme_cout', (SELECT s FROM b_acq), (SELECT s FROM c_acq), (SELECT s FROM c_acq)-(SELECT s FROM b_acq) UNION ALL SELECT 'P06.acquisition_sans_ventes', (SELECT sans_ventes FROM b_p6), (SELECT sans_ventes FROM c_p6), (SELECT sans_ventes FROM c_p6)-(SELECT sans_ventes FROM b_p6) UNION ALL SELECT 'P06.ventes_sans_acquisition', (SELECT sans_acq FROM b_p6), (SELECT sans_acq FROM c_p6), (SELECT sans_acq FROM c_p6)-(SELECT sans_acq FROM b_p6) UNION ALL SELECT 'P07.retenue_livree.nb', (SELECT n FROM b_part WHERE classe='retenue_livree'), (SELECT n FROM c_part WHERE classe='retenue_livree'), (SELECT n FROM c_part WHERE classe='retenue_livree')-(SELECT n FROM b_part WHERE classe='retenue_livree') UNION ALL SELECT 'P07.retenue_livree.cout', (SELECT cout FROM b_part WHERE classe='retenue_livree'), (SELECT cout FROM c_part WHERE classe='retenue_livree'), (SELECT cout FROM c_part WHERE classe='retenue_livree')-(SELECT cout FROM b_part WHERE classe='retenue_livree') UNION ALL SELECT 'P07.total.cout', (SELECT sum(cout) FROM b_part), (SELECT sum(cout) FROM c_part), (SELECT sum(cout) FROM c_part)-(SELECT sum(cout) FROM b_part) UNION ALL SELECT 'M03.total.nb_lignes', (SELECT nb_lignes FROM b_m3), (SELECT nb_lignes FROM c_m3), (SELECT nb_lignes FROM c_m3)-(SELECT nb_lignes FROM b_m3) UNION ALL SELECT 'M03.total.marge_apres', (SELECT marge FROM b_m3), (SELECT marge FROM c_m3), (SELECT marge FROM c_m3)-(SELECT marge FROM b_m3) UNION ALL SELECT 'R01.total.cout_retenu', (SELECT cout FROM b_part WHERE classe='retenue_livree'), (SELECT cout FROM c_part WHERE classe='retenue_livree'), (SELECT cout FROM c_part WHERE classe='retenue_livree')-(SELECT cout FROM b_part WHERE classe='retenue_livree') UNION ALL SELECT 'R01.total.cout_exclu', (SELECT sum(cout) FROM b_part WHERE classe<>'retenue_livree'), (SELECT sum(cout) FROM c_part WHERE classe<>'retenue_livree'), (SELECT sum(cout) FROM c_part WHERE classe<>'retenue_livree')-(SELECT sum(cout) FROM b_part WHERE classe<>'retenue_livree');
```

| indicateur:VARCHAR | base_val:DOUBLE | csv_val:DOUBLE | ecart_csv_base:DOUBLE |
|---|---|---|---|
| P01.n_lignes | 4500.0 | 4500.0 | 0.0 |
| P01.n_distinct | 4500.0 | 4500.0 | 0.0 |
| P01.somme_cout | 32265.509999999937 | 32265.509999999937 | 0.0 |
| P06.acquisition_sans_ventes | 0.0 | 0.0 | 0.0 |
| P06.ventes_sans_acquisition | 0.0 | 0.0 | 0.0 |
| P07.retenue_livree.nb | 4212.0 | 4212.0 | 0.0 |
| P07.retenue_livree.cout | 30250.659999999974 | 30250.65999999998 | 7.275957614183426e-12 |
| P07.total.cout | 32265.509999999977 | 32265.509999999984 | 7.275957614183426e-12 |
| M03.total.nb_lignes | 7998.0 | 7998.0 | 0.0 |
| M03.total.marge_apres | 197266.7299999999 | 197266.7299999999 | 0.0 |
| R01.total.cout_retenu | 30250.659999999974 | 30250.65999999998 | 7.275957614183426e-12 |
| R01.total.cout_exclu | 2014.8500000000001 | 2014.8500000000001 | 0.0 |
12 rows, hash b000a46e5e6eeb95

