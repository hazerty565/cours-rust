# Conventions pédagogiques

## Langue et style
- Cours, consignes et commentaires pédagogiques en français.
- Conserver les noms techniques Rust en anglais et les définir lors de leur première apparition.
- Explications simples, précises et progressives.
- Ne pas supposer qu'une notion a été comprise parce qu'elle a été présentée.

## Format d'un cours
Chaque cours quotidien est un fichier Markdown nommé jour-NNN.md dans le dossier cours/ de sa phase.

Structure attendue :
1. Titre, numéro, phase et prérequis.
2. Objectifs pédagogiques observables.
3. Durée estimée.
4. Cours détaillé correspondant à 10–15 minutes de lecture.
5. Exemples Rust commentés et explication ligne par ligne lorsque nécessaire.
6. Exemples en langage naturel lorsque cela facilite la compréhension : situation concrète, étapes décrites avec des mots simples, puis éventuellement pseudo-code et traduction en Rust. Par exemple, expliquer `for` par « Pour chaque valeur de 1 à 10, répéter l'action » et `while` par « Tant que la condition reste vraie, répéter l'action » avant de montrer le code Rust.
7. Erreurs fréquentes et messages du compilateur à savoir lire.
8. Trois exercices sans solution immédiate, présentés uniquement après une pause dédiée aux questions.
9. Environnement conseillé : Playground, Cargo local ou matériel.
10. Critères de réussite et compétences à démontrer.

## Transition entre le cours et les exercices
- Ne jamais enchaîner automatiquement le cours et les exercices.
- À la fin de chaque cours, s'arrêter et demander explicitement à l'apprenant s'il a des questions ou souhaite revoir un point.
- Répondre aux questions et approfondir les notions nécessaires avant de proposer les exercices.
- Si l'apprenant n'a pas de question et se sent prêt, présenter ensuite les trois exercices.
- L'apprenant peut demander des exemples supplémentaires, notamment en langage naturel, avant de commencer.

## Exercices
- **Simple :** vérifier une seule notion.
- **Moyen :** combiner plusieurs notions déjà vues.
- **Difficile :** résoudre un problème plus ouvert, avec réflexion sur la conception.
- Les consignes doivent être testables et préciser les entrées/sorties attendues.
- Lorsque cela aide, présenter d'abord le problème en langage naturel : contexte, objectif et étapes de raisonnement, avant de demander une traduction en Rust.
- Ne pas introduire une notion indispensable qui n'a pas encore été enseignée.
- Les corrections sont conservées séparément dans corrections/ ou dans un fichier de solution clairement identifié.
- Ne pas publier la correction avant que l'apprenant ait tenté l'exercice, sauf demande explicite.

## Projets de fin de phase
Chaque projet comprend un objectif concret, une mise en situation, un cahier des charges progressif, des critères d'acceptation, une arborescence adaptée au niveau, des tests de validation et un bilan des notions réutilisées.

Un projet existant peut évoluer au fil des phases. Les changements doivent rester compréhensibles et être introduits au bon moment.

## Algorithmique et logique de programmation
- Évaluer au fil des cours si une notion d'algorithmique ou de logique est nécessaire pour comprendre ou résoudre les exercices.
- Ne pas présumer que l'apprenant maîtrise l'algorithmique. Expliquer les notions nécessaires avant de demander de les appliquer en Rust.
- Apprendre à analyser un problème, identifier entrées/sorties et contraintes, décomposer la solution, rédiger un pseudo-code simple, puis traduire les étapes en Rust.
- Revoir progressivement conditions, booléens, boucles, parcours, recherche, tri, structures de données et complexité, au moment où ces sujets deviennent utiles.
- Si un rappel important ne tient pas dans le cours prévu, le découper en une ou plusieurs séances dédiées. Adapter les exercices pour ne mobiliser que des notions déjà enseignées.
- Relier systématiquement l'algorithmique à des problèmes concrets et au code Rust du parcours.

## QCM et évaluations de connaissances
- Ne pas ajouter de QCM à chaque cours quotidien. Au début du parcours, privilégier les explications, les exemples guidés et la pratique.
- Prévoir un QCM court à la fin de chaque phase et, si cela apporte une vraie valeur, à la fin d'une grande partie cohérente (plusieurs cours autour d'un même ensemble de notions).
- Un QCM comporte généralement 5 à 10 questions, avec une difficulté adaptée aux notions effectivement enseignées. Il peut mêler compréhension de concepts, lecture de code, prédiction du résultat et repérage d'erreurs.
- Ne jamais interroger sur une notion qui n'a pas encore été enseignée.
- Demander les réponses avant de donner le corrigé, sauf demande explicite. Après la tentative, expliquer chaque réponse, y compris les bonnes réponses lorsque cela aide à consolider la compréhension.
- Utiliser les erreurs du QCM pour identifier les notions à revoir et proposer une reprise ou des exercices ciblés. Le QCM est un outil de diagnostic et ne remplace ni les exercices de programmation ni le projet.

## Progression et validation
- Une séance est « étudiée » lorsque le cours a été parcouru.
- Elle est « exercée » lorsque les trois exercices ont été tentés.
- Elle est « validée » après correction et démonstration des compétences attendues.
- Une phase est validée après son évaluation et son projet final.
- Les notions fragiles sont inscrites dans la progression et révisées.

## Environnements
- Rust Playground en priorité pour les exemples autonomes compatibles.
- Cargo local pour les projets multi-fichiers, les dépendances, les tests, les accès fichiers et le réseau.
- Cible embarquée locale pour no_std, la compilation croisée et le RP2350.
- Toujours préciser les limites du Playground et ne jamais prétendre qu'un exemple matériel ou réseau s'y exécute réellement.

## Nommage
- Cours : jour-001.md, jour-002.md, etc.
- Corrections : jour-001-correction.md ou dossier corrections/.
- Projets : dossiers avec un nom court en kebab-case.
- Utiliser des chemins et des noms cohérents dans tout le dépôt.
