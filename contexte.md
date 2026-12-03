# Contexte — Audit PixelShop

> **La mémoire de l'analyse.** Ce document se complète au fur et à mesure :
> chaque fois que vous découvrez quelque chose qui devra s'appliquer **encore**,
> ajoutez-le ici.

## Où noter quoi ?

| Ce que vous découvrez | Où le noter |
|---|---|
| Une **règle** qui doit s'appliquer à chaque calcul | ici, dans « Règles du métier » |
| Une **méthode** ou un traitement à refaire à chaque fois | ici, dans « Ce que nous avons appris » |
| Un **résultat chiffré** (constat, comparaison) | `requetes/`, un fichier par question |
| Une **erreur de l'IA** ou un apprentissage sur l'outil | `journal_ia.md` |
| Le **livrable final** | `rapport/`, en HTML |

## Les fichiers

| Fichier | Contenu | Grain |
|---|---|---|
| `ventes.csv` | Les lignes de commande | 1 ligne = 1 article vendu |
| `clients.csv` | Le référentiel clients | 1 ligne = 1 client |
| `produits.csv` | Le catalogue | 1 ligne = 1 produit |
| `canaux.csv` | Les canaux de vente | 1 ligne = 1 canal |
| `dates.csv` | Le calendrier | 1 ligne = 1 jour |
| `acquisition.csv` | D'où vient chaque commande, et ce qu'elle a coûté | 1 ligne = 1 commande |
| `trafic.csv` | Le tunnel de conversion du site | 1 ligne = 1 mois × 1 canal |
| `retours.csv` | Les retours produits | 1 ligne = 1 retour |
| `avis.csv` | Les avis clients | 1 ligne = 1 avis |

Les fichiers se joignent par `commande_id`, `vente_id`, `date_key`, `client_key`,
`produit_key` et `canal_key`.

## Les règles du métier

> ⚠️ **La section la plus importante.** Une règle = ce qu'un nouveau venu devrait
> connaître pour ne pas se tromper. Tout calcul doit s'y conformer.
>
> La définition du chiffre d'affaires retenue par le groupe est écrite ci-dessous.
- Les montants sont en euros.
- `montant_brut` est le montant avant remise ; `montant_vente` est ce qui a
  effectivement été encaissé, remise déduite.
- `marge` = `montant_vente` − `cout_total`.
- `trafic.csv` ne concerne que le site : le magasin et la place de marché  n'y
  figurent pas.
- **Définition du chiffre d'affaires retenue :** 
    - CA avant retours = somme de montant_vente sur les ventes au statut livré, sur la période d'analyse. Les ventes annulées sont exclues, car elles n'ont pas abouti.
    - CA net de retours (chiffre principal) = CA avant retours moins les montants remboursés (montant_rembourse) liés à ces mêmes ventes. Il tient compte de l'argent rendu aux clients.
    - Le coût de traitement des retours (cout_traitement) n'est pas déduit du CA : il est analysé comme un coût.
- **Période d'analyse :** ventes datées du 2024-01-01 au 2025-12-31. Les deux dates sont incluses.
- **Traitement des cas limites :**
    - Statuts : normaliser avec strip_accents(lower(trim(statut))) et garder uniquement livree. 
    - Doublons : retirer les copies exactes de ventes (SELECT DISTINCT) avant tout calcul et toute jointure.
    - montant_vente : le convertir en nombre avec la règle indiquée plus bas.
    - Dates de vente impossibles ou hors période : les exclure sans inventer de date, et indiquer leur nombre et leur montant.
    - Retours : additionner les remboursements par vente_id avant la jointure. Déduire tous ceux des ventes retenues, quelle que soit la date du retour.
    - Clients introuvables (client_key orphelin) :  garder les ventes dans le CA total et les signaler à part dans les analyses par client.
    - Résultats par mois et par année : chaque remboursement est rattaché au mois et à l'année de la vente, même si le retour a lieu plus tard. Le CA net d'une période passée peut donc encore changer.
    - Marge : la recalculer sur toutes les ventes retenues avec montant_vente converti moins cout_total, sans utiliser la colonne marge enregistrée. Trois niveaux :
        - Marge avant retours = CA avant retours moins cout_total des ventes retenues.
        - Marge après remboursements = marge avant retours moins les montants remboursés.
        - Marge après tous les effets des retours = marge après remboursements moins cout_traitement.
     - Coût des articles retournés (hypothèse prudente) : il n'est pas considéré comme récupéré. Les frais de traitement sont additionnés par vente_id avant la jointure et rattachés au mois et à l'année de la vente. Les frais de traitement des ventes retenues sont tous déduits, quelle que soit la date du retour.
    - Acquisition : regrouper les ventes dédoublonnées par commande_id avant la jointure avec acquisition, pour compter chaque coût une seule fois.
     - Résultat après acquisition = marge après tous les effets des retours moins cout_acquisition. Ce n'est pas le bénéfice de l'entreprise.
     - Résultat par euro d'acquisition = résultat après acquisition divisé par cout_acquisition, calculé sur les totaux de chaque source. Il est non calculable si le coût est nul.
     - Commandes entièrement annulées : leur coût est compté, avec un CA et une marge de zéro.
     - Période : utiliser la date de la commande dans ventes. Les commandes sans date de vente valide dans la période sont exclues, et leur coût est signalé à part.
     - Sources : normaliser avec lower(trim(source)).
     - Commandes à plusieurs dates ou mêlant lignes valides et exclues : les règles de statut et de période s'appliquent ligne par ligne, et seules les lignes livrées à date valide entrent dans le CA et la marge. La commande est retenue si au moins une de ses lignes dédoublonnées a une date valide dans la période, quel que soit son statut ; son coût d'acquisition est alors compté une seule fois, en entier, et rattaché à l'année de ses lignes à date valide (q05).
- **Taux de conversion (trafic.csv) :** les calculer sur les sommes de la période (par exemple total des commandes ÷ total des visites), pas comme la moyenne des taux mensuels. Même règle pour les taux visite → panier et panier → commande (q06).
- **Catégorie « la plus touchée » par les retours :** celle dont les remboursements liés aux ventes retenues représentent la plus grande part de son propre CA avant retours (q07).

## Ce que nous avons appris sur les données (règles et méthode)

> Ici, uniquement ce qui change la façon de travailler **désormais** : une règle, une convention, un traitement à appliquer à chaque calcul.
> Un **résultat chiffré** va dans `requetes/`, pas ici.

- `montant_vente` est stocké en texte (VARCHAR) dans les CSV et dans la base ; 130 valeurs utilisent une virgule décimale. Toujours convertir avec : TRY_CAST(replace(montant_vente, ',', '.') AS DOUBLE).
- `remise` est un taux, pas un montant en euros. Il existe sous deux formats : en fraction (ex. 0.132) sur la plupart des lignes, et en pourcentage (ex. 15.9) sur 87 lignes (valeurs de 5,5 à 37,4). Normalisation : remise/100 quand remise > 1. 
Avec cette règle, montant_vente = montant_brut × (1 − remise normalisée), à 0,01 € près, sur 8 779 lignes sur 8 779.
- Les 172 doublons de `vente_id` sont des copies exactes des lignes (8 607 lignes distinctes sur 8 779).
- Le calendrier `dates.csv` couvre du 2024-01-01 au 2025-12-31 (731 jours).

## Ce que nous ne savons pas

- Des lignes annulées ont un montant_vente : nous n'avons pas vérifié s'il a été encaissé puis remboursé.
- Certaines ventes à date impossible appartiennent peut-être à la période 2024-2025.
- Les colonnes de retours.csv ne disent pas si les articles retournés sont remis en stock ou revendus. La marge après retours peut donc être sous-estimée.
- Nous ne savons pas si le coût d'acquisition d'une commande annulée peut être remboursé.
- Les commandes de trafic.csv incluent peut-être les commandes annulées : on ne les compare donc pas au CA (q06).
- Les taux du tunnel de trafic.csv sont presque identiques d'un mois à l'autre et ressemblent à des chiffres générés, pas à des mesures (q06).
- Le délai de retour de 21 jours est le maximum observé, pas une règle connue : des retours des ventes de fin décembre 2025 peuvent encore manquer (q08).