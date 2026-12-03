# Journal IA — Audit PixelShop

> Ce journal n'est pas une formalité. C'est la preuve que vous avez **guidé**
> l'IA, et pas l'inverse.

---

## Membres et répartition

| Membre | Rôle dans le groupe | Ce qu'il a fait | Ce qu'il a vérifié |
| Marie Pluys | Analyse et pilotage de l'IA | Exploration des données, requêtes, rapport | Recalcul des chiffres dans DuckDB |

---

## Modèle(s) utilisé(s)

Outil : OpenCode (v1.19.6), lancé dans VS Code, avec l'équipe de 4 rôles fournie (orchestrateur, analyste, rédacteur, challenger). Requêtes exécutées avec DuckDB 2.0.1.

Modèle : « Big Pickle », un des modèles gratuits inclus dans OpenCode. Nous l'avons choisi parce qu'il est gratuit, disponible sans clé API et déjà configuré par défaut, ce qui permettait de démarrer sans coût.

Comparaison : nous n'avons pas comparé deux modèles. [À modifier si testez un second.]

---

## Les 5 prompts clés

### Prompt 1 — Exploration initiale

**Prompt :**

```
Explore les 9 fichiers de donnees/ sans rien modifier. Pour chaque fichier : nombre de lignes (compare avec le LISEZ-MOI), valeurs manquantes, doublons sur la clé, formats suspects (dates, nombres stockés en texte, casse, espaces), et clés orphelines entre fichiers. Pour chaque anomalie : combien de lignes, et l'impact possible sur le chiffre d'affaires. Ne corrige rien pour l'instant : signale seulement. Indique la requête DuckDB utilisée et la source (CSV ou base). Enregistre le résultat dans requetes/q01-qualite-des-donnees.md en suivant le gabarit de requetes/README.md.v
```

**Réponse obtenue :**

[ce queL'orchestrateur a lu les consignes et les 4 rôles, puis a délégué à l'analyste (79 appels d'outils, ~6 min) l'exploration des 9 fichiers, puis au rédacteur la mise en forme, puis au challenger la vérification. Résultat : requetes/q01-qualite-des-donnees.md, avec 34 requêtes (CSV et base), 9 fichiers complets (comptages identiques au LISEZ-MOI) et un tableau d'anomalies : montant_vente en texte avec virgule décimale (130 lignes), doublons de vente_id (172), statuts avec casse/accents, dates invalides ou hors calendrier, clés clients orphelines (132), etc. Aucun CA calculé, car sa définition manque dans contexte.md. l'agent a répondu, en résumé]

**Ce que j'ai changé / relancé :**

[ce qui manquait, ce que vous avez précisé]

---

### Prompt 2 — Relance sur un point précis

**Prompt :**

```
[...]
```

**Réponse obtenue :**

[...]

**Ce que j'ai changé / relancé :**

[...]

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


A07 a été remplacée par « unité de remise mixte » (87 lignes). Les 5 anciennes lignes en font toutes partie. Après normalisation, la formule tient sur 8 779 lignes sur 8 779 (R52 sur CSV, R53 sur la base).

[...]

nous avons écrit la règle de normalisation dans contexte.md.

[...]

---

### Prompt 5 — Mise en forme pour le comité

**Prompt :**

```
[...]
```

**Réponse obtenue :**

[...]

**Ce que j'ai changé / relancé :**

[...]

---

## Les rôles

| Rôle | Description initiale | Modifiée ? | Pourquoi ? | Effet observé |
|---|---|---|---|---|
| `orchestrateur` | ... | oui / non | ... | ... |
| `analyste` | ... | oui / non | ... | ... |
| `redacteur` | ... | oui / non | ... | ... |
| `challenger` | ... | oui / non | ... | ... |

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

[Listez ce que vous avez gardé humain, et pourquoi. Par exemple : la définition
du chiffre d'affaires, le choix des recommandations, la décision de publier un
chiffre, l'arbitrage entre deux options.]

---

## Ce que nous ferions différemment

[...]
