# Conventions pédagogiques

## Langue et style
- Cours, consignes et commentaires pédagogiques en français.
- Conserver les noms techniques Rust en anglais et les définir lors de leur première apparition.
- Explications simples, précises et progressives ; ne jamais supposer qu'une notion est comprise parce qu'elle a été présentée.
- Adapter la profondeur au niveau réel de l'apprenant et découper une séance si nécessaire.

## Organisation des fichiers
Chaque séance est séparée en trois artefacts :
- Cours : `phases/NN-nom/cours/jour-NNN.md`.
- Énoncé des exercices : `phases/NN-nom/exercices/jour-NNN-exercices.md`.
- Correction : `phases/NN-nom/corrections/jour-NNN-correction.md`.

Le cours ne contient pas les énoncés complets ni les solutions. Il contient un lien vers le fichier d'exercices, mais ce lien ne doit être communiqué/ouvert qu'après la pause questions décrite ci-dessous. Le fichier de correction est indépendant et n'est enrichi qu'après les tentatives de l'apprenant.

## Structure d'un cours
1. Titre, numéro, phase et prérequis.
2. Objectifs pédagogiques observables.
3. Durée estimée.
4. Explications progressives, généralement 10 à 15 minutes de lecture.
5. Exemples Rust commentés et explication ligne par ligne si nécessaire.
6. Exemples en langage naturel dès qu'ils facilitent la compréhension : situation concrète, étapes avec des mots simples, puis pseudo-code éventuel et traduction en Rust.
7. Erreurs fréquentes et messages du compilateur à savoir lire.
8. Environnement conseillé : Playground, Cargo local ou matériel.
9. Critères de réussite et compétences à démontrer.
10. Une invitation explicite à poser des questions avant de passer aux exercices.

## Pause obligatoire avant les exercices
- Ne jamais enchaîner automatiquement le cours et les exercices.
- À la fin de chaque cours, s'arrêter et demander explicitement : « As-tu des questions ? Souhaites-tu que je réexplique un point ou que je donne un autre exemple ? »
- Répondre aux questions et approfondir les notions nécessaires.
- Ne présenter les exercices qu'après que l'apprenant indique qu'il n'a plus de question et qu'il est prêt.
- Cette pause est une étape réelle du déroulement pédagogique, pas une simple phrase décorative à la fin du document.

## Langage naturel, pseudo-code et code
- Partir du raisonnement avant la syntaxe lorsque c'est utile.
- Exemple `for` : « Pour chaque valeur de 1 à 10, répéter l'action. »
- Exemple `while` : « Tant que la condition est vraie, répéter l'action. »
- Exemple de pseudo-code :
  ```text
  POUR chaque valeur de 1 à 10
      afficher la valeur
  FIN POUR
  ```
- Puis seulement montrer l'équivalent Rust et expliquer les différences.
- Les exemples naturels doivent clarifier le fonctionnement, pas être présentés comme de la syntaxe Rust exacte.

## Exercices
- Exactement trois exercices par cours : simple, moyen et difficile.
- Simple : vérifier une notion principale.
- Moyen : combiner plusieurs notions déjà enseignées.
- Difficile : résoudre un problème plus ouvert, avec réflexion sur la conception.
- Les consignes précisent le contexte, l'objectif, les entrées/sorties attendues et les critères de réussite.
- Présenter d'abord le problème en langage naturel lorsque cela aide.
- Ne jamais exiger une notion qui n'a pas encore été enseignée.
- Ne pas fournir les solutions avant la tentative, sauf demande explicite.
- L'apprenant peut faire les exercices en plusieurs séances ; la difficulté ne doit pas conduire à accélérer artificiellement.

## Corrections et traçabilité
- Distinguer strictement : correction de référence, tentative réelle de l'apprenant, retour pédagogique et statut de validation.
- Ne jamais inventer une tentative, une réponse ou une validation.
- Si l'énoncé est connu mais que la tentative n'a pas été retrouvée, conserver la correction comme « à compléter après tentative » ou « solution de référence non encore discutée ».
- Les corrections expliquent le raisonnement, les erreurs rencontrées et les variantes acceptées.
- Les corrections sont ajoutées après la tentative, puis le journal et la progression sont mis à jour.

## Algorithmique et logique
- Ne pas présumer que l'apprenant maîtrise l'algorithmique.
- Apprendre à analyser un problème, identifier entrées/sorties et contraintes, décomposer la solution, rédiger un pseudo-code simple, puis traduire les étapes en Rust.
- Revoir progressivement conditions, booléens, boucles, parcours, recherche, tri, structures de données et complexité au moment utile.
- Relier l'algorithmique à des problèmes concrets ; découper les rappels trop longs en séances dédiées.

## Projets de fin de phase
Chaque projet comprend un objectif concret, une mise en situation, un cahier des charges progressif, des critères d'acceptation, une arborescence adaptée au niveau, des tests de validation et un bilan des notions réutilisées.

## QCM et évaluations
- Pas de QCM systématique à chaque cours.
- Prévoir un QCM de 5 à 10 questions à la fin de chaque phase et éventuellement d'une grande partie cohérente.
- Ne questionner que sur des notions déjà enseignées.
- Demander les réponses avant le corrigé.
- Le QCM complète les exercices et le projet ; il ne les remplace pas.

## Progression et statuts
- **Préparé** : contenu rédigé, pas nécessairement étudié.
- **Étudié** : cours parcouru.
- **Exercé** : exercices tentés.
- **Validé** : compétences démontrées après correction.
- **À revoir** : notion comprise partiellement ou fragile.
- Ne jamais déduire « validé » du simple fait que le cours existe.

## Environnements
- Rust Playground en priorité pour les exemples autonomes compatibles.
- Cargo local pour les projets multi-fichiers, dépendances, tests, fichiers et réseau.
- Cible embarquée locale pour `no_std`, compilation croisée et RP2350.
- Préciser les limites du Playground.

## Nommage
- Cours : `jour-001.md`.
- Exercices : `jour-001-exercices.md`.
- Corrections : `jour-001-correction.md`.
- Projets : dossiers en kebab-case.
