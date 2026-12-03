# Journal IA — Audit PixelShop

> Ce journal n'est pas une formalité. C'est la preuve que vous avez **guidé**
> l'IA, et pas l'inverse.

---

## Membres et répartition

| Membre | Rôle dans le groupe | Ce qu'il a fait | Ce qu'il a vérifié |
|---|---|---|---|
| Marie | Orchestrateur et rédacteur | A organisé le travail, lancé les sessions OpenCode puis Claude Code, et fait rédiger le rapport | A relu le rapport et vérifié que chaque chiffre renvoie à un fichier de requetes/ |
| Titia | Analyste | A suivi les requêtes q01 à q08 et complété les règles de contexte.md quand une règle manquait | A recalculé les chiffres clés dans DuckDB et comparé les résultats entre les requêtes |
| Marie | Challenger | A relu les requêtes et le rapport pour chercher ce qui ne tient pas | A contrôlé que les règles de contexte.md étaient appliquées partout, et repéré les erreurs de l'IA |

---

## Modèle(s) utilisé(s)

- **OpenCode** (v1.19.6), lancé dans VS Code, avec l'équipe de 4 rôles fournie (orchestrateur, analyste, rédacteur, challenger), et le modèle gratuit « Big Pickle ». Nous l'avons choisi parce qu'il est gratuit, disponible sans clé API et déjà configuré par défaut. Il a servi pour l'exploration (q01) et les premiers calculs (q02 à q05).
- **Claude Code** (dans VS Code) pour la suite : correction de q05, nouvelles requêtes q06 à q08, rapport et relecture par le challenger. Nous avons repris dans nos prompts les règles de contexte.md et les instructions des 4 rôles de `.opencode/agents/`, pour garder la même méthode.
- **Claude** (chat) comme aide à côté : relecture des requêtes (c'est lui qui a signalé l'erreur de q05, voir Erreur 1), aide pour vérifier l'unité de la remise (Erreur 2), proposition de prompts et aide pour structurer ce journal.
- Requêtes exécutées avec DuckDB 2.0.1.

Comparaison : nous n'avons pas comparé deux modèles sur la même tâche.

---

## Les 5 prompts clés

### Prompt 1 — Exploration initiale

**Prompt :**

```
Explore les 9 fichiers de donnees/ sans rien modifier. Pour chaque fichier : nombre de lignes (compare avec le LISEZ-MOI), valeurs manquantes, doublons sur la clé, formats suspects (dates, nombres stockés en texte, casse, espaces), et clés orphelines entre fichiers. Pour chaque anomalie : combien de lignes, et l'impact possible sur le chiffre d'affaires. Ne corrige rien pour l'instant : signale seulement. Indique la requête DuckDB utilisée et la source (CSV ou base). Enregistre le résultat dans requetes/q01-qualite-des-donnees.md en suivant le gabarit de requetes/README.md.v
```

**Réponse obtenue :**

L'orchestrateur a lu les consignes et les 4 rôles, puis a délégué à l'analyste (79 appels d'outils, ~6 min) l'exploration des 9 fichiers, puis au rédacteur la mise en forme, puis au challenger la vérification. Résultat : requetes/q01-qualite-des-donnees.md, avec 34 requêtes (CSV et base), 9 fichiers complets (comptages identiques au LISEZ-MOI) et un tableau d'anomalies : montant_vente en texte avec virgule décimale (130 lignes), doublons de vente_id (172), statuts avec casse/accents, dates invalides ou hors calendrier, clés clients orphelines (132), etc. Aucun CA n'a été calculé, car sa définition manquait dans contexte.md.

**Ce que j'ai changé / relancé :**

L'agent ne pouvait pas calculer le CA sans définition. Nous avons donc écrit nous-mêmes la définition du CA (avant et net de retours), la période et le traitement des cas limites dans contexte.md, à partir des anomalies relevées, avant de lancer le calcul du CA (Prompt 3).

---

### Prompt 2 — Relance sur un point précis

**Prompt :**

```
Dans requetes/q05-acquisition.md, applique la règle de contexte.md : « Les commandes sans date de vente valide dans la période sont exclues, et leur coût est signalé à part ». Retire du coût les commandes hors période et à date impossible ; garde les commandes entièrement annulées à date valide. Mets à jour le titre, les tableaux par source, par année et le résultat total. Ajoute une section « Correction » qui montre l'avant/après (coût total et résultat après acquisition) et explique pourquoi. Exécute réellement les requêtes, en base et en CSV, et vérifie que les deux voies donnent le même résultat. Ne touche pas à donnees/.
```

**Réponse obtenue :**

q05 a été corrigé : 30 commandes sans date de vente valide dans la période (14 hors période et 16 à date impossible) sont retirées, et leur coût (239,49 €) est signalé à part. Le coût d'acquisition passe de 32 265,51 € à 32 026,02 €, et le résultat après acquisition de 165 001,22 € à 165 240,71 €. Les commandes entièrement annulées à date valide restent comptées. La base et les CSV donnent le même résultat.

**Ce que j'ai changé / relancé :**

Rien à relancer : les nouveaux totaux correspondent à ceux de notre propre vérification (voir Erreur 1). Le titre et tous les tableaux de q05 reprennent maintenant le périmètre corrigé.

---

### Prompt 3 — Vérification d'un chiffre

**Prompt :**

```
Lis contexte.md et applique toutes ses règles. Calcule le CA avant retours, les montants remboursés et le CA net de retours sur la période d'analyse : total, par année et par mois. Ne calcule pas encore la marge. Montre le passage entre le fichier brut et le périmètre retenu, étape par étape : lignes brutes, retrait des copies exactes, exclusion des annulations, puis exclusion des dates impossibles et des dates hors période. Pour chaque étape, indique le nombre de lignes et de montants écartés, sans compter une ligne deux fois, et vérifie que le total de départ moins les exclusions donne le CA avant retours. Vérifie avec une requête que les doublons de vente_id sont des copies exactes. Vérifie que la jointure avec les retours ne multiplie aucune ligne et qu'aucune conversion de montant_vente n'échoue. Enregistre le calcul sur la base DuckDB, ouverte en lecture seule, dans requetes/q02-chiffre-affaires.md. Refais le même calcul directement sur les CSV et enregistre la comparaison, avec les écarts, dans requetes/q03-comparaison-csv-base.md. Suis le gabarit de requetes/README.md, avec les requêtes SQL exactes et leurs résultats réellement exécutés. Ne modifie ni donnees/ ni contexte.md. Si une règle manque, signale-le sans la supposer.
```

**Réponse obtenue :**

sur 7 998 ventes retenues, CA avant retours de 874 240,16 €, remboursements de 82 380,18 € et CA net de 791 859,98 €. OpenCode annonce les mêmes résultats au centime sur les CSV et sur la base (q02 et q03).

**Ce que j'ai changé / relancé :**

j'ai relancé moi-même une requête sur la base DuckDB en lecture seule. J'ai obtenu les mêmes quatre résultats. Aucune correction des totaux n'a été nécessaire.

---

### Prompt 4 — Correction après une erreur

**Prompt :**

```
Correction importante après vérification dans DuckDB : remise n'est pas un montant en euros, c'est un taux, stocké sous deux formats : en fraction (ex. 0.132) sur la plupart des lignes, et en pourcentage (ex. 15.9) sur 87 lignes. Preuve : montant_vente = montant_brut × (1 − remise) à 0,01 € près sur 8 692 lignes sur 8 779 ; sur les 87 autres, l'écart disparaît si on divise remise par 100 (ex. 3062,16 × (1 − 0,159) = 2575,28). Reprends l'anomalie A07 (« remise > montant_brut »), qui comparait un taux à un montant : vérifie si elle recoupe ces 87 lignes, remplace-la par une anomalie « unité de remise mixte (fraction vs pourcentage) » avec son nombre de lignes, et corrige requetes/q01-qualite-des-donnees.md en conséquence (tableau, lecture, impact, doutes). Indique l'impact sur le CA (montant_vente) et sur un taux de remise moyen. Ne modifie rien dans donnees/.
```


**Réponse obtenue :**

A07 a été remplacée par « unité de remise mixte » (87 lignes). Les 5 anciennes lignes en font toutes partie. Après normalisation, la formule tient sur 8 779 lignes sur 8 779 (R52 sur CSV, R53 sur la base). Le montant_vente stocké ne change pas, donc le CA non plus.

**Ce que j'ai changé / relancé :**

Nous avons écrit la règle de normalisation (remise / 100 quand remise > 1) dans contexte.md, pour qu'elle s'applique à toute analyse future des remises.

---

### Prompt 5 — Mise en forme pour le comité

**Prompt :**

```
Rédige le rapport final dans rapport/index.html en suivant les instructions de .opencode/agents/redacteur.md (résumé exécutif de 5 lignes, méthode et qualité des données, constats, recommandations priorisées, feuille de route IA avec 2 cas d'usage, section « ce qu'il ne faut pas confier à l'IA »).
Lecteur : un comité de direction non technique. Titres qui annoncent un message.
Utilise UNIQUEMENT les chiffres présents dans requetes/ et contexte.md, et cite le fichier qXX pour chaque chiffre. N'invente aucun chiffre ; si un chiffre dérivé est nécessaire, signale-le pour qu'on le calcule dans une requête.
Distingue partout le CA avant retours et le CA net de retours.

Nos constats (choisis par nous) :
1. Le CA net de retours progresse de 20,4 % entre 2024 et 2025.
2. Les retours font baisser la marge : 32,62 % du CA avant retours, 24,91 % du CA net après retours.
3. Après coût d'acquisition, les sources dégagent 165 240,71 € de résultat.
4. Le paid search concentre 80 % du coût d'acquisition pour 8 % du résultat.
5. Le site perd 92,8 % des visites avant le panier, avec des données de trafic à confirmer.

Nos recommandations, à ne pas modifier sur le fond (mets-les en forme avec impact, effort, KPI, et responsable et échéance signalés comme propositions à valider) :
1. Tester une baisse du paid search et développer l'email.
2. Réduire les retours sur les Ordinateurs.

Mets les anomalies de données (q01) et les limites de contexte.md dans la section méthode, en séparant les vraies anomalies des règles appliquées.
Ajoute 2 graphiques simples en HTML, sans bibliothèque externe, chacun avec une fonction claire.
```

**Réponse obtenue :**

Le rapport `rapport/index.html` contient un titre qui porte le message, un résumé en 5 points, la méthode (ce qui a été vérifié, les règles appliquées séparées des vraies anomalies, les limites), les 5 constats avec leur fichier qXX, 2 graphiques (la cascade du CA à la marge finale, et la part du coût et du résultat par source), les 2 recommandations, la feuille de route IA et la section « ce qu'il ne faut pas confier à l'IA ». Certains chiffres dérivés (parts par source, effet des retours Ordinateurs) n'existaient dans aucune requête : ils ont été calculés dans requetes/q08-chiffres-derives.md.

**Ce que j'ai changé / relancé :**

Nous avons fait relire le rapport par le challenger. Il n'a trouvé aucun chiffre faux, mais 16 points de formulation ou de raisonnement (voir le tableau des rôles). Nous avons fait calculer les compléments manquants dans q08 (délai des retours, sources payantes seules, volume des Ordinateurs), puis corriger le rapport : réserve sur la croissance 2025, « budget » remplacé par « coût d'acquisition rattaché aux commandes », ratio de 5,16 € remplacé par celui des seules sources payantes (3,23 €), recommandation Ordinateurs passée en dernière priorité avec sa fragilité (14 retours) écrite clairement. Nous avons aussi ajouté dans contexte.md les règles et limites que le challenger avait trouvées appliquées mais non écrites.

---

## Les rôles

| Rôle | Description initiale | Modifiée ? | Pourquoi ? | Effet observé |
|---|---|---|---|---|
| `orchestrateur` | Coordonne l'équipe, délègue, ne produit pas les chiffres lui-même | non | Ses instructions correspondaient à ce qu'on voulait | Au Prompt 1, il a confié l'exploration à l'analyste, la mise en forme au rédacteur et la vérification au challenger, sans calculer lui-même. Il a refusé de calculer un CA tant que la définition n'était pas écrite. |
| `analyste` | Interroge les données, donne la requête exacte et signale les incohérences | non | Ses consignes (toujours donner la requête et la source, ne jamais estimer) étaient déjà celles de la consigne | Il a produit les requêtes q01 à q08 avec leurs requêtes SQL et leurs résultats, et signalé de lui-même les règles manquantes. Il a par contre d'abord traité la remise comme un montant en euros (Erreur 2), et ses fichiers sont devenus très longs. |
| `redacteur` | Rédige le rapport HTML pour le comité de direction | non | À utiliser pour le rapport | Il a respecté nos constats et nos recommandations, cité un fichier qXX pour chaque chiffre et signalé les chiffres dérivés manquants au lieu de les inventer. Il a proposé lui-même les responsables et les échéances, que nous avons gardés comme simples propositions. |
| `challenger` | Cherche ce qui ne tient pas, sans pouvoir modifier ni exécuter | non | Son interdiction de modifier les fichiers nous semblait importante : il conteste, il ne corrige pas | Sur le rapport, il a relevé 16 points sans trouver aucun chiffre faux : croissance 2025 provisoire, mot « budget » inexact, ratio de 5,16 € non conforme à la règle, phrase fausse sur les données personnelles, recommandation Ordinateurs fragile. Il a aussi repéré des règles appliquées mais absentes de contexte.md. C'est le rôle qui a le plus amélioré le rapport. |

---

## Les 2 erreurs attrapées

### Erreur 1 — Une erreur de chiffre

- **Contexte / prompt :** analyse de la rentabilité des sources d'acquisition (q05)
- **Réponse de l'IA :** coût d'acquisition de 32 265,51 € et résultat après acquisition de 165 001,22 €.
- **Comment je l'ai détectée :** Claude, à qui j'ai fait relire q05, a signalé que le calcul soustrayait tout le fichier acquisition, contrairement à contexte.md. J'ai vérifié avec une requête qu'il m'a proposée, exécutée sur la base DuckDB en lecture seule.
- **Correction :** retirer le coût des commandes sans date de vente valide dans la période (14 hors période : 147,38 € ; 16 à date impossible : 92,11 €). Les 258 commandes entièrement annulées à date valide restent comptées.
- **L'impact :** le coût passe de 32 265,51 € à 32 026,02 € et le résultat de 165 001,22 € à 165 240,71 €, soit 239,49 € d'écart.
- **Ce que j'ai appris :** des résultats identiques sur la base et les CSV ne prouvent pas que la règle est bien appliquée.

### Erreur 2 — Une erreur de raisonnement

- **Contexte / prompt : ** exploration de la qualité des données (prompt 1).
- **Réponse de l'IA : ** elle a traité remise comme un montant en euros (contrôle « remise > montant_brut », 5 lignes, et test montant_vente = montant_brut − remise).
- **Comment je l'ai détectée : ** avec l'aide de Claude, j'ai affiché des valeurs dans DuckDB (0.132, 0.294…), puis testé montant_brut × (1 − remise) : 8 692 lignes concordaient. Les 87 autres contenaient des pourcentages.
- **Correction : ** remise/100 quand remise > 1.
- **L'impact : ** la concordance passe de 8 692 à 8 779 lignes. Les 5 fausses alertes sont remplacées par une anomalie d'unité sur 87 lignes. Le montant_vente stocké ne change pas. Recalculer le montant sans normaliser fausserait le total de ces 87 lignes de 263 307,51 € (R56) : c'est un risque, pas une perte constatée.
- **Ce que j'ai appris :** regarder les valeurs et vérifier leur unité avant d'écrire un contrôle.

---

## Ce que nous n'avons pas délégué

- **La définition du chiffre d'affaires.** Nous avons choisi de présenter le CA net de retours comme chiffre principal, parce qu'il tient compte de l'argent rendu aux clients, et d'exclure les ventes annulées, parce qu'elles n'ont pas abouti.
- **Les hypothèses prudentes.** Considérer que le coût des articles retournés n'est pas récupéré, et ne pas inventer de date pour les ventes à date impossible : ce sont des choix, écrits dans contexte.md, que l'IA applique sans les décider.
- **Les règles ajoutées en cours de route.** Quand l'IA ou le challenger a signalé une règle manquante (unité de la remise, commandes à plusieurs dates, taux de conversion, catégorie la plus touchée), nous avons relu et validé la formulation avant de l'écrire dans contexte.md.
- **Le choix des constats et des recommandations.** L'IA a proposé une liste de constats possibles ; nous avons retenu les 5 constats et écrit les 2 recommandations.
- **L'arbitrage sur la recommandation Ordinateurs.** Après la remarque du challenger (14 retours seulement), nous avons choisi de la garder en dernière priorité, en écrivant clairement sa fragilité, plutôt que de la supprimer ou de changer de catégorie.

---

## Ce que nous ferions différemment

- **Demander des fichiers de requêtes plus courts.** Certains font plusieurs dizaines de milliers de caractères (q05 près de 190 000) : tout y est justifié, mais c'est difficile à relire. Nous aurions dû demander dès le début un fichier lisible, avec seulement les requêtes utiles.
- **Écrire les règles avant de lancer les calculs.** Plusieurs règles ont été ajoutées après coup, ce qui a obligé à revenir sur des fichiers déjà faits (q05 notamment).
- **Faire relire chaque requête juste après l'avoir produite**, et pas seulement à la fin : l'erreur de q05 serait apparue plus tôt.
- **Commiter plus souvent**, pour garder une trace propre de chaque étape.
- **Remplir le journal au fur et à mesure**, au lieu de reconstituer les prompts après coup.
