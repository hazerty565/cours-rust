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
6. Erreurs fréquentes et messages du compilateur à savoir lire.
7. Trois exercices sans solution immédiate.
8. Environnement conseillé : Playground, Cargo local ou matériel.
9. Critères de réussite et compétences à démontrer.

## Exercices
- **Simple :** vérifier une seule notion.
- **Moyen :** combiner plusieurs notions déjà vues.
- **Difficile :** résoudre un problème plus ouvert, avec réflexion sur la conception.
- Les consignes doivent être testables et préciser les entrées/sorties attendues.
- Ne pas introduire une notion indispensable qui n'a pas encore été enseignée.
- Les corrections sont conservées séparément dans corrections/ ou dans un fichier de solution clairement identifié.
- Ne pas publier la correction avant que l'apprenant ait tenté l'exercice, sauf demande explicite.

## Projets de fin de phase
Chaque projet comprend un objectif concret, une mise en situation, un cahier des charges progressif, des critères d'acceptation, une arborescence adaptée au niveau, des tests de validation et un bilan des notions réutilisées.

Un projet existant peut évoluer au fil des phases. Les changements doivent rester compréhensibles et être introduits au bon moment.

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
