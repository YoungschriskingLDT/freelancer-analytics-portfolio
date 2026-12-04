# Roadmap — Freelancer Analytics Portfolio

> Version: 1.0  
> Langues de travail : français et anglais  
> Public cible : clients Freelancer recherchant des prestations Python, analyse de données, automatisation CSV, visualisation et prototypage analytique.  
> Environnement : GitHub Codespaces / navigateur, priorité aux outils gratuits.

## Objectif général

Construire cinq études de cas indépendantes, reproductibles et présentables à des clients. Les données seront synthétiques ou publiques avec licence vérifiée. Aucun projet ne sera présenté comme une mission client réelle.

**Règle de transparence :** chaque étude de cas doit préciser son objectif, ses données, ses hypothèses, ses limites, les commandes de reproduction, les tests et les résultats observés. Ne jamais inventer de résultats, de clients, de témoignages ou de gains commerciaux.

## Ordre et progression

| Ordre | Projet | Niveau | Livrable principal | Compétence démontrée |
|---|---|---|---|---|
| 1 | Data Analytics Engine | Débutant | Analyse CSV, indicateurs et graphiques | Python, pandas, statistiques |
| 2 | CSV Quality Checker | Débutant | CLI de contrôle qualité et rapport | Automatisation, validation |
| 3 | Mini Search Engine | Intermédiaire | Recherche textuelle classée | Indexation, TF-IDF |
| 4 | Recommendation Engine | Intermédiaire | Recommandations sur données synthétiques | Similarité, scoring, évaluation |
| 5 | AI Evaluation Harness | Avancé | Banc d'essai de réponses IA | Tests, métriques, reproductibilité |

Chaque projet est livré séparément et validé avant de passer au suivant. La roadmap ne signifie pas que les cinq projets sont déjà implémentés.

---

## Projet 1 — Data Analytics Engine

**But :** transformer un CSV synthétique USD → HTG en analyse statistique documentée.

### Fonctionnalités
- Générer un jeu de données synthétiques avec graine aléatoire fixe.
- Valider schéma, types, valeurs positives, identifiants uniques et formule HTG = USD × taux.
- Nettoyer et produire un jeu traité sans écraser les données sources.
- Calculer moyenne, médiane, min/max, écart-type, quartiles, totaux et variations.
- Produire au moins quatre graphiques et un rapport interprétatif.
- Expliquer clairement que le taux est fictif et ne représente pas un taux de change réel.

### Technologies
Python, pandas, NumPy, Matplotlib, pytest.

### Livrables
- CSV synthétique brut et CSV traité (générés localement, non commités par défaut).
- Scripts de génération, validation, analyse et visualisation.
- Rapport Markdown et images d'exemple non sensibles.
- Tests automatisés et instructions de reproduction.

### Critères d'acceptation
- Même seed = même dataset.
- Les validations détectent données manquantes, doublons et valeurs invalides.
- Les calculs HTG respectent la formule et une tolérance numérique documentée.
- Les graphiques et le rapport sont générés par commande.
- Les tests passent depuis un environnement propre.

## Projet 2 — CSV Quality Checker

**But :** fournir un outil en ligne de commande qui inspecte un CSV et produit un rapport de qualité.

### Fonctionnalités
- Accepter un chemin de fichier et un schéma attendu.
- Détecter colonnes manquantes, types inattendus, valeurs manquantes, doublons et valeurs hors plage.
- Résumer le nombre de lignes valides et invalides.
- Exporter un rapport JSON et Markdown.
- Ne jamais modifier le fichier source.
- Retourner un code de sortie non nul lorsqu'une validation bloquante échoue.

### Technologies
Python, pandas ou csv standard library, argparse, json, pytest.

### Livrables
CLI documentée, fichiers d'exemple synthétiques, rapports de démonstration, tests.

### Critères d'acceptation
- Exécution documentée en une commande.
- Fichier source préservé.
- Résultat reproductible et code de sortie testé.
- Aucun secret ni donnée personnelle dans les exemples.

## Projet 3 — Mini Search Engine

**But :** indexer un petit corpus de documents de démonstration et classer les résultats d'une recherche textuelle.

### Fonctionnalités
- Charger des documents Markdown ou texte locaux.
- Normaliser les textes et tokeniser de façon simple.
- Construire un index inversé.
- Calculer un score TF-IDF.
- Retourner les documents les plus pertinents avec un extrait et un score.
- Ajouter des tests sur les recherches connues et les cas sans résultat.

### Technologies
Python, scikit-learn (si retenu), pytest.

### Livrables
Corpus synthétique ou sous licence compatible, moteur de recherche, CLI, rapport expliquant TF-IDF.

### Critères d'acceptation
- Le corpus est documenté et redistribuable.
- Les résultats sont classés de façon déterministe.
- Les tests couvrent les requêtes pertinentes, inconnues et vides.
- Les limites (langue, accents, synonymes, taille du corpus) sont expliquées.

## Projet 4 — Recommendation Engine

**But :** démontrer un moteur de recommandations simple sur un jeu de données synthétiques utilisateurs/contenus.

### Fonctionnalités
- Générer des interactions synthétiques (consultations, évaluations ou favoris).
- Calculer la similarité entre contenus ou profils.
- Produire des recommandations avec explication du score.
- Exclure les contenus déjà consommés selon la règle choisie.
- Prévoir une solution de repli pour les nouveaux utilisateurs ou contenus.
- Évaluer avec un jeu de test séparé et des métriques adaptées.

### Technologies
Python, pandas, NumPy, scikit-learn (optionnel), pytest.

### Livrables
Dataset synthétique, moteur, rapport d'évaluation, exemples de recommandations et tests.

### Critères d'acceptation
- Aucune donnée utilisateur réelle.
- Séparation claire entre données d'entraînement et de test.
- Métriques et limites documentées.
- Recommandations explicables et reproductibles.
- Biais et problème de démarrage à froid discutés.

## Projet 5 — AI Evaluation Harness

**But :** créer un banc d'essai qui compare les sorties d'un système IA à des critères explicites.

### Fonctionnalités
- Définir des cas de test versionnés (entrée, critères, sortie attendue ou règles).
- Exécuter un ensemble de réponses de référence déterministes sans clé API.
- Mesurer exactitude selon règles, conformité au format, champs manquants et taux de réussite.
- Produire un rapport JSON/Markdown.
- Prévoir une interface adaptateur facultative pour un fournisseur LLM, désactivée par défaut.
- Ne jamais placer de clé API dans le dépôt ou dans le navigateur.

### Technologies
Python, pytest, json, dataclasses ou pydantic (facultatif).

### Livrables
Jeu de tests synthétique, runner, métriques, rapport et documentation.

### Critères d'acceptation
- Le mode local fonctionne sans compte ni clé API.
- Les critères sont explicites et vérifiables.
- Les résultats sont reproductibles.
- Les limites des métriques automatiques sont décrites.
- Les secrets sont chargés uniquement depuis l'environnement local et exclus de Git.

---

## Standards communs de qualité

- Structure claire, fonctions petites et typées lorsque cela aide.
- Gestion d'erreurs explicite et messages compréhensibles.
- Tests unitaires et tests de cas limites.
- README français et anglais ou documentation bilingue équivalente.
- Dépendances épinglées ou bornées et instructions d'installation.
- Licence choisie explicitement après vérification des dépendances et des sources.
- Aucune donnée sensible, aucun secret, aucun code provenant de VIBE ou CashSwap.
- Aucun déploiement payant requis pour valider les projets.

## Workflow GitHub

1. Travailler dans ce dépôt portfolio uniquement.
2. Développer sur une branche dédiée par projet.
3. Créer une Pull Request vers la branche par défaut.
4. Vérifier les fichiers, les tests et les secrets avant fusion.
5. Fusionner uniquement après validation.
6. Taguer une version de démonstration lorsque les critères d'acceptation sont atteints.

## Définition de « prêt pour Freelancer »

Un projet est publiable lorsque :
- un visiteur comprend le problème et la solution en moins d'une minute ;
- les étapes de reproduction fonctionnent ;
- les captures et résultats proviennent d'une exécution réelle ;
- les limites et l'origine des données sont déclarées ;
- les tests passent ;
- le README explique précisément ce qui a été construit et ce qui reste hors périmètre.

## Hors périmètre

- Pas de promesse de taux de change réel ni de conseil financier.
- Pas de traitement de données client ou personnelles.
- Pas d'exécution de code fourni par des tiers sur un serveur.
- Pas de déploiement ou de service payant nécessaire pour la démonstration.
