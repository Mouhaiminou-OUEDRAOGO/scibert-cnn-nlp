# Classification multi-étiquette de textes avec SciBERT-CNN

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-2563EB)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white)

## Présentation du projet

Ce projet porte sur la conception et le développement d'une preuve de concept (POC) en intelligence artificielle permettant d'attribuer automatiquement plusieurs étiquettes à des questions issues de Stack Overflow.

La solution repose sur une architecture hybride associant SciBERT, un modèle de langage préentraîné, à un réseau de neurones convolutif (CNN).

Le projet couvre plusieurs étapes du cycle de développement d'une solution d'intelligence artificielle, de la préparation des données à la conteneurisation d'une application de démonstration.

## Objectifs

- Automatiser la classification multi-étiquette de documents textuels.
- Concevoir une architecture hybride associant Transformers et CNN.
- Entraîner et évaluer un modèle de Deep Learning.
- Développer une interface utilisateur interactive.
- Conteneuriser l'application avec Docker.
- Étudier une solution de déploiement dans le Cloud AWS.

## Données

Le corpus initial est constitué de 50 000 questions issues de Stack Overflow.

Le travail expérimental comprend notamment :

- L'exploration et la préparation des données.
- Le nettoyage des contenus textuels.
- La sélection des étiquettes.
- La tokenisation des textes avec SciBERT.
- L'augmentation des données.
- La constitution des ensembles d'entraînement et d'évaluation.

## Architecture technique

```mermaid
flowchart TD
    A[Questions Stack Overflow] --> B[Prétraitement des textes]
    B --> C[Tokenisation SciBERT]
    C --> D[Représentations contextuelles SciBERT]
    D --> E[Réseau convolutif CNN]
    E --> F[Couche de classification]
    F --> G[Activation Sigmoïde]
    G --> H[Prédiction des étiquettes]
    H --> I[Interface Streamlit]
```

L'architecture associe :

- SciBERT pour la représentation contextuelle des textes.
- Deux couches convolutives pour l'extraction de caractéristiques.
- Une couche de classification multi-étiquette.
- Une fonction d'activation sigmoïde permettant de prédire plusieurs étiquettes.

## Technologies utilisées

| Domaine | Technologies |
|---|---|
| Programmation | Python |
| Manipulation des données | Pandas, NumPy |
| Traitement automatique du langage | NLP, SciBERT, Transformers |
| Deep Learning | PyTorch, CNN |
| Environnement expérimental | Jupyter Notebook |
| Interface utilisateur | Streamlit |
| Conteneurisation | Docker |
| Infrastructure Cloud étudiée | AWS ECS |

## Résultats expérimentaux

Les résultats suivants sont issus de la quatrième époque d'entraînement de l'expérimentation initiale.

| Indicateur | Résultat |
|---|---:|
| F1-score micro | 74,67 % |
| Précision micro | 80,81 % |
| Rappel micro | 69,39 % |
| Exactitude multi-étiquette | 69,15 % |

Ces résultats historiques illustrent le potentiel de l'approche hybride SciBERT-CNN. Ils ne constituent pas une validation indépendante des performances du modèle en production.

## Application de démonstration

Une interface Streamlit a été développée afin de permettre :

- La saisie d'un texte par l'utilisateur.
- Le traitement du texte par le modèle.
- La prédiction automatique des étiquettes.
- L'affichage des résultats de classification.

La conteneurisation avec Docker facilite la préparation d'un environnement d'exécution reproductible.

## Contenu du dépôt

Le dépôt rassemble les principaux livrables du projet :

- Notebook d'expérimentation et d'entraînement.
- Plan de travail.
- Note méthodologique.
- Code source de l'application Streamlit.
- Fichiers de conteneurisation et de configuration.
- Support de présentation du projet.

## Reproductibilité et limites

L'exécution complète de l'application nécessite les dépendances Python et les poids du modèle entraîné.

Plusieurs améliorations méthodologiques restent envisageables :

- Séparer les données avant toute augmentation afin de limiter les risques de fuite de données.
- Confirmer les performances sur un jeu de test indépendant.
- Optimiser les seuils de classification.
- Renforcer les tests automatisés.
- Améliorer la gestion des dépendances et la sécurisation du déploiement.
- Mettre en place un suivi des performances du modèle.

## Applications potentielles au service public

Les méthodes expérimentées dans ce projet pourraient être adaptées à différents besoins des systèmes d'information publics :

- Classification automatique des documents administratifs.
- Catégorisation des demandes des usagers.
- Orientation des tickets d'assistance informatique.
- Indexation et recherche documentaire.
- Automatisation de certaines tâches de traitement de l'information.

Une telle adaptation nécessiterait une étude spécifique des besoins, de la sécurité, de la protection des données et de la supervision humaine.

## Compétences mobilisées

- Analyse des besoins et conception technique.
- Programmation Python.
- Traitement automatique du langage naturel.
- Conception et entraînement de modèles de Deep Learning.
- Évaluation des performances algorithmiques.
- Développement d'applications informatiques.
- Conteneurisation et préparation au déploiement Cloud.
- Documentation technique et gestion de projet.

## Auteur

**Mouhaïminou OUEDRAOGO**

Data Scientist | Data Analyst | Intelligence artificielle et développement informatique

- [GitHub](https://github.com/Mouhaiminou-OUEDRAOGO)
- [LinkedIn](https://www.linkedin.com/in/mouhaiminou-ouedraogo/)
