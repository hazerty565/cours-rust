# Parcours d'apprentissage Rust

Formation progressive en Rust, du niveau débutant à l'autonomie sur des projets avancés, avec un objectif au **30 novembre 2027**.

## Objectifs
- Étudier régulièrement, environ **20 à 30 minutes par séance**.
- Lire un cours détaillé de **10 à 15 minutes**.
- Réaliser trois exercices par séance : simple, moyen et difficile, avec un 4e ou un 5e exercice lorsque la valeur pédagogique le justifie.
- Construire un projet concret à la fin de chaque phase.
- Comprendre le langage et son écosystème, pas seulement recopier des exemples.
- Développer progressivement le raisonnement, la conception algorithmique et la capacité à justifier des décisions techniques.
- Suivre séparément la lecture, la compréhension, la conception d'une solution et la production de code : comprendre un programme ne signifie pas encore savoir en concevoir un.

## Organisation

Chaque journée de formation est répartie en trois fichiers distincts : cours, énoncés des exercices et correction. Pour la Phase 1 :
- [Cours Jours 001 à 010](phases/01-fondations/cours/)
- [Exercices Jours 001 à 010](phases/01-fondations/exercices/)
- [Corrections Jours 001 à 010](phases/01-fondations/corrections/)

Les exercices ne sont proposés qu'après une pause explicite pour les questions à la fin du cours.
- [Programme des phases](docs/PROGRAMME.md)
- [Méthode pédagogique détaillée](docs/METHODE_PEDAGOGIQUE.md)
- [Conventions pédagogiques et procédure de synchronisation GitHub](docs/CONVENTIONS.md)
- [Progression personnelle](docs/PROGRESSION.md)
- [Journal des séances](docs/JOURNAL.md)
- [Phases et cours](phases/)
- [Projets fil rouge](projets/)

## Méthode de travail
Les cours sont rédigés en français. Les exercices sont proposés sans solution immédiate. Les corrections sont ajoutées après tentative et discussion. Une phase est validée par les compétences acquises et son projet final, pas uniquement par le nombre de cours lus.

Le dépôt est la source de vérité pour les cours, exercices, corrections et la progression. Quand l'apprenant demande « synchronise sur GitHub », tous les fichiers concernés par la séance sont mis à jour et vérifiés : cours, exercices, correction (si les tentatives ont eu lieu), progression, journal et documents de référence si nécessaire. La synchronisation est déclenchée explicitement, elle n'est pas automatique en arrière-plan.

## Environnements
1. **Rust Playground** pour les premières notions et les exemples compatibles.
2. **Cargo en local** dès que les projets nécessitent plusieurs fichiers, des dépendances ou des tests.
3. **Cible embarquée et carte RP2350** lorsque les bases Rust et no_std seront suffisamment solides.

Le Playground ne remplace pas un environnement local : les applications desktop Tauri, les serveurs réseau complets et les programmes exécutés sur un microcontrôleur nécessitent un environnement adapté.

## Suivi
Après chaque séance ou validation importante, le journal et la progression sont mis à jour. Les statuts reflètent uniquement le travail réellement réalisé et les compétences démontrées.
