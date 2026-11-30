# Perform — Pilotage comptable dans Pigment

Ce projet est un **prototype de pilotage comptable (POC)** réalisé dans Pigment à partir d’un classeur Excel. Il couvre la saisie des recettes et des dépenses, le calcul de la TVA, le suivi des objectifs et l’analyse des résultats par mois, année et catégorie.

**Cadre du projet** — Étude de cas EPM pour l’entreprise Perform, dans une mise en situation d’appel d’offres en tant que consultante Metriwaves.

<!-- Après avoir ajouté une capture anonymisée dans captures/, retire les balises de commentaire autour de cette ligne.
![Synthèse annuelle du POC Pigment filtrée sur FY 25](captures/synthese-annuelle.png)
-->

## 1. Besoin métier

Perform utilise un classeur Excel pour suivre ses recettes et ses dépenses. La préparation du reporting demande des manipulations manuelles et la direction souhaite disposer d’un suivi plus simple à actualiser.

Le POC répond à quatre besoins :

- **Centraliser les écritures** dans des registres accessibles depuis une même application.
- **Structurer la saisie** à l’aide de catégories et de comptes bancaires partagés.
- **Automatiser les calculs** de TVA, de résultat et de marge.
- **Analyser les résultats** par période et par catégorie, puis comparer le chiffre d’affaires réalisé aux objectifs.

## 2. Mon rôle

J’ai repris une application Pigment qui contenait déjà des référentiels, un calendrier et une liste de recettes. J’ai complété le modèle, importé les dépenses, configuré les calculs et construit les six écrans du POC.

| Domaine | Réalisation |
|---|---|
| Import de données | Chargement de 33 dépenses depuis un CSV et association des colonnes aux propriétés Pigment |
| Modélisation | Configuration des taux de TVA par défaut, des propriétés calculées et des agrégations par période et catégorie |
| Saisie | Publication de grilles et de formulaires pour les recettes, les dépenses et les catégories |
| Reporting | Construction des KPI, des graphiques et du sélecteur d’année |
| Validation | Contrôle des montants au niveau d’une facture, d’un mois et d’un exercice |

## 3. Les six écrans de l’application

| Board | Fonction |
|---|---|
| **Accueil** | Point d’entrée vers Paramétrage, Recettes, Dépenses, Objectifs et Synthèse annuelle. |
| **Paramétrage** | Consultation des catégories de recettes, des catégories de dépenses et des comptes bancaires. Des boutons ouvrent les formulaires d’ajout de catégories. |
| **Recettes** | Consultation et saisie des recettes, affichage du total TTC et de la TVA collectée, réglage du taux de TVA par défaut. |
| **Dépenses** | Consultation des dépenses importées et saisie de nouvelles dépenses, affichage du total TTC et de la TVA déductible selon les règles du POC. |
| **Objectifs** | Grille modifiable pour saisir les cibles de chiffre d’affaires par mois. |
| **Synthèse annuelle** | KPI filtrés par exercice, évolution mensuelle, répartition par catégorie, tableaux de détail et comparaison du réalisé avec l’objectif. |

## 4. Modèle de données et règles de calcul

Les **listes de transactions** stockent les factures. Les **dimensions** fournissent les catégories et les comptes proposés à la saisie. Le **calendrier** associe les écritures aux mois et aux exercices. Les **métriques** agrègent les montants, puis les **Boards** les présentent sous forme de grilles, de KPI et de graphiques.

```text
Catégories et comptes → Saisie et import des écritures
Date de facture      → Mois et exercice
Écritures            → Calculs HT et TVA → Totaux → Synthèse annuelle
Objectifs mensuels   → Comparaison avec le chiffre d’affaires HT réalisé
```

### Calcul de la TVA

Le taux renseigné sur la facture est utilisé en priorité. Quand la cellule est vide, Pigment applique le taux par défaut configuré dans le POC : **20 % pour les recettes** et **0 % pour les dépenses**.

```text
Montant HT  = Montant TTC ÷ (1 + Taux de TVA applicable)
Montant TVA = Montant TTC − Montant HT
```

### Agrégations dans Pigment

- **`TIMEDIM`** associe une date de facture à son mois ou à son exercice.
- **`BY SUM`** additionne les écritures par mois, année ou catégorie.
- **`YEARTODATE`** cumule le résultat mensuel depuis le début de l’exercice.
- **`SELECT: Year - 1`** récupère la valeur de l’exercice précédent pour la comparaison N−1.

### Indicateurs financiers

| Indicateur | Calcul dans le POC |
|---|---|
| **Résultat** | Recettes HT − Dépenses TTC, selon la convention du récapitulatif mensuel du classeur |
| **Marge** | Résultat ÷ Recettes HT, lorsque les recettes HT sont non nulles |
| **Seuil de couverture simplifié** | CA HT nécessaire pour couvrir les dépenses TTC, hors cotisations sociales |
| **Écart à l’objectif de CA** | CA HT réalisé − Objectif de CA |
| **Variation des dépenses vs N−1** | Écart entre les deux exercices ÷ Dépenses TTC de l’exercice précédent, lorsque la référence est disponible et non nulle |

## 5. Résultats sur le jeu de données du POC

Le registre comporte **76 recettes préexistantes** et **33 dépenses importées**. Le total TTC des dépenses importées est de **53 175,50 €** sur l’ensemble des exercices chargés.

### Synthèse de l’exercice 2025

| Indicateur | Valeur |
|---|---:|
| Recettes TTC | 52 216,96 € |
| Recettes HT | 43 514,13 € |
| Dépenses TTC | 27 114,85 € |
| Résultat du POC | 16 399,28 € |
| Marge | 37,69 % |

### Exemple de contrôle d’une facture

La dépense **DP03** est de **499,00 € TTC** avec un taux de TVA saisi de **20 %**. Pigment calcule **415,83 € HT** et **83,17 € de TVA**. Le contrôle a également été réalisé sur **DP05**, dont le taux est vide. Le défaut de **0 %** donne un montant de **30,00 € HT** pour **30,00 € TTC**.

### Exemple d’analyse d’un objectif

En **février 2025**, le chiffre d’affaires HT réalisé est de **1 054,71 €** pour un objectif de **2 000,00 €**. Le graphique affiche un écart défavorable de **945,29 €** par rapport à la cible.

Le POC inclut aussi un suivi du bénéfice cumulé. La cible annuelle de bénéfice de **24 000 €** utilisée pour cette démonstration est une **hypothèse de simulation distincte** de l’objectif de chiffre d’affaires.

### Exemple de comparaison avec l’année précédente

Les dépenses TTC passent de **26 060,65 € en 2024** à **27 114,85 € en 2025**, soit une hausse de **1 054,20 € (+4,05 %)**.

## 6. Parcours de démonstration

1. Depuis **Accueil**, ouvrir **Paramétrage** pour présenter les catégories et les comptes utilisés dans les formulaires.
2. Aller dans **Recettes** et ouvrir **Ajouter une recette** pour montrer la saisie guidée et le réglage de TVA par défaut.
3. Aller dans **Dépenses** et retrouver **DP03** pour expliquer le calcul du HT et de la TVA à partir d’une écriture importée.
4. Ouvrir **Synthèse annuelle**, sélectionner **FY 25** et lire les KPI, l’évolution mensuelle et la répartition par catégorie.
5. Afficher le graphique **CA réalisé vs objectif** et examiner l’écart de février 2025.
6. Passer de **FY 25** à **FY 24** pour montrer que le sélecteur actualise les vues liées.

<!-- Retire ces commentaires après avoir ajouté les fichiers correspondants.

## Captures et présentation

![Comparaison du chiffre d’affaires HT et de l’objectif mensuel](captures/ca-vs-objectif.png)

[Consulter le support de présentation du POC](presentation-perform.pdf)
-->

## 7. Périmètre et accès

Ce dépôt documente le modèle, les calculs et les écrans du prototype. La démonstration interactive se fait dans un espace Pigment disposant des accès nécessaires.

Le POC utilise les conventions de calcul de l’étude de cas. Le seuil de couverture présenté est simplifié. Les cotisations sociales, le contrôle des plafonds et l’estimation de l’impôt restent des extensions possibles.
