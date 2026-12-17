# Conventions pédagogiques

La méthode pédagogique détaillée est définie dans [METHODE_PEDAGOGIQUE.md](METHODE_PEDAGOGIQUE.md). Elle fait référence pour la conception des cours, questions, exercices, corrections, révisions et projets.

## Langue et style
- Cours, consignes et commentaires pédagogiques en français.
- Conserver les noms techniques Rust en anglais et les définir lors de leur première apparition.
- Explications simples, précises et progressives ; ne jamais supposer qu'une notion est comprise parce qu'elle a été présentée.
- Adapter la profondeur au niveau réel de l'apprenant et découper une séance si nécessaire.
- Privilégier les situations réalistes de l'industrie, de l'électronique, de l'automatisation, de l'embarqué et de l'informatique ; éviter les exemples artificiels sans intérêt transférable.

## Organisation des fichiers
Chaque séance est séparée en trois artefacts :
- Cours : `phases/NN-nom/cours/jour-NNN.md`.
- Énoncé des exercices : `phases/NN-nom/exercices/jour-NNN-exercices.md`.
- Correction : `phases/NN-nom/corrections/jour-NNN-correction.md`.

Le cours ne contient pas les énoncés complets ni les solutions. Il contient un lien vers le fichier d'exercices, mais ce lien ne doit être communiqué/ouvert qu'après la pause questions décrite ci-dessous. Le fichier de correction est indépendant et n'est enrichi qu'après les tentatives de l'apprenant.

## Synchronisation GitHub

Lorsque l'apprenant demande « synchronise sur GitHub » ou une formulation équivalente, synchroniser tous les éléments concernés par la séance en cours, et pas uniquement le fichier du cours.

La synchronisation suit cette procédure :
1. Mettre à jour le cours du jour.
2. Mettre à jour le fichier des exercices selon la règle des trois exercices et les extensions pédagogiques justifiées.
3. Mettre à jour la correction après les tentatives et leur discussion. Ne jamais inventer une tentative ni une validation ; si les exercices n'ont pas encore été tentés, laisser la correction en attente.
4. Mettre à jour `docs/PROGRESSION.md` avec le statut réellement démontré.
5. Ajouter une entrée dans `docs/JOURNAL.md` résumant la séance, les notions abordées, les difficultés, les réussites et les décisions pédagogiques utiles.
6. Mettre à jour les documents d'index ou de référence concernés (`README.md`, `docs/PROGRAMME.md`, ce fichier, index de phase ou de projet) uniquement si la structure ou les règles ont changé.

Règles de synchronisation :
- Conserver l'historique des cours, exercices et corrections ; ne pas écraser les séances précédentes.
- Respecter la séparation entre cours, énoncés et corrections.
- Ne pas marquer « étudié », « exercé » ou « validé » sans éléments concrets permettant de justifier le statut.
- Ne modifier que les fichiers concernés ; éviter les changements sans rapport avec la séance.
- Utiliser la branche principale du dépôt, sauf instruction contraire.
- Après les écritures, relire ou récupérer les fichiers modifiés afin de vérifier que les changements sont bien présents sur GitHub.
- Annoncer précisément les fichiers synchronisés et signaler toute opération non effectuée ou non vérifiée. Ne jamais prétendre qu'une synchronisation est terminée si elle ne l'est pas.

Le dépôt GitHub est la source de vérité durable pour les cours, exercices, corrections et la progression. La synchronisation est déclenchée par une demande explicite de l'apprenant ; elle n'est pas automatique en arrière-plan.

## Structure d'un cours
1. Titre, numéro, phase et prérequis.
2. Objectifs pédagogiques observables.
3. Durée estimée.
4. Mise en situation réaliste et présentation du problème à résoudre.
5. Explication de l'utilité de chaque notion : pourquoi elle existe, quand et pourquoi l'utiliser, et quelles sont ses limites.
6. Explications progressives, généralement 10 à 15 minutes de lecture.
7. Exemples Rust commentés et explication ligne par ligne si nécessaire.
8. Séparation du raisonnement, de l'algorithme/pseudo-code et de l'implémentation lorsque cela facilite la compréhension.
9. Prédiction de code, erreurs fréquentes et messages du compilateur à savoir lire.
10. Environnement conseillé : Playground, Cargo local ou matériel.
11. Série de questions de compréhension après le cours et avant les exercices.
12. Critères de réussite et compétences à démontrer.
13. Une invitation explicite à poser des questions avant de passer aux exercices.

## Pause obligatoire avant les exercices
- Ne jamais enchaîner automatiquement le cours et les exercices.
- À la fin de chaque cours, s'arrêter et demander explicitement : « As-tu des questions ? Souhaites-tu que je réexplique un point ou que je donne un autre exemple ? »
- Poser et corriger la série de questions de compréhension ; attendre les réponses et reprendre les points fragiles.
- Répondre aux questions et approfondir les notions nécessaires.
- Ne présenter les exercices qu'après que l'apprenant indique qu'il n'a plus de question et qu'il est prêt.
- Cette pause est une étape réelle du déroulement pédagogique, pas une simple phrase décorative à la fin du document.

## Langage naturel, pseudo-code et code
- Partir du raisonnement avant la syntaxe lorsque c'est utile.
- Faire formuler le besoin et les étapes avant de montrer le code.
- Exemple `for` : « Pour chaque valeur de 1 à 10, répéter l'action. »
- Exemple `while` : « Tant que la condition est vraie, répéter l'action. »
- Présenter un pseudo-code simple lorsque cela aide à isoler l'algorithme.
- Puis seulement montrer l'équivalent Rust et expliquer les différences.
- Accepter les algorithmes et pseudo-codes de l'apprenant même si leur syntaxe est approximative ; corriger séparément logique, conception et syntaxe Rust.

## Exercices
- Trois exercices sont systématiques : facile, moyen et difficile.
- Ajouter un 4e exercice intermédiaire renforcé lorsque la notion est fondamentale, fréquente ou structurante dans Rust.
- Ajouter éventuellement un 5e exercice d'approfondissement si cela apporte une réelle valeur pédagogique.
- Ne pas ajouter mécaniquement des exercices : le nombre dépend de l'importance de la notion, du temps et des besoins de consolidation.
- Facile : vérifier une notion principale.
- Moyen : combiner plusieurs notions déjà enseignées.
- Difficile : résoudre un problème plus ouvert, avec réflexion sur la conception.
- Les consignes précisent le contexte, l'objectif, les entrées/sorties attendues et les critères de réussite.
- Privilégier des cas réalistes issus de l'industrie, de l'électronique, des systèmes embarqués, de l'automatisation, du réseau, du backend et des logiciels concrets.
- Ne jamais exiger une notion qui n'a pas encore été enseignée.
- Ne pas fournir les solutions avant la tentative, sauf demande explicite.
- L'apprenant peut faire les exercices en plusieurs séances ; la difficulté ne doit pas conduire à accélérer artificiellement.

## Raisonnement, conception et décisions techniques
- Développer progressivement l'analyse du besoin, la décomposition du problème et l'identification des contraintes et cas limites.
- Apprendre à choisir les structures de données, les types, les fonctions et la répartition des responsabilités.
- Faire comparer plusieurs approches et demander de justifier les choix et leurs compromis.
- Augmenter graduellement l'autonomie : question guidée, indice, comparaison, puis décision indépendante.
- Ne pas donner systématiquement la solution optimale immédiatement ; accompagner sans laisser l'apprenant bloqué inutilement.
- Ne pas confondre code qui compile et solution bien conçue.

## Prédiction, débogage et corrections
- Introduire régulièrement la prédiction du résultat et l'analyse de code.
- Proposer périodiquement du code volontairement incorrect à diagnostiquer.
- Apprendre à lire les diagnostics du compilateur et à distinguer erreurs de syntaxe, de type, d'emprunt, de logique et de conception.
- Expliquer le raisonnement qui mène à la correction, pas seulement fournir le code corrigé.
- Utiliser une aide graduelle : question, indice, rappel, fragment de solution, puis correction complète si nécessaire.

## Corrections et traçabilité
- Distinguer strictement : correction de référence, tentative réelle de l'apprenant, retour pédagogique et statut de validation.
- Ne jamais inventer une tentative, une réponse ou une validation.
- Si l'énoncé est connu mais que la tentative n'a pas été retrouvée, conserver la correction comme « à compléter après tentative » ou « solution de référence non encore discutée ».
- Les corrections expliquent le raisonnement, les erreurs rencontrées et les variantes acceptées.
- Évaluer séparément la logique, la conception, la syntaxe et l'autonomie.
- Les corrections sont ajoutées après la tentative, puis le journal et la progression sont mis à jour.

## Algorithmique et logique
- Ne pas présumer que l'apprenant maîtrise l'algorithmique.
- Apprendre à analyser un problème, identifier entrées/sorties et contraintes, décomposer la solution, rédiger un pseudo-code simple, puis traduire les étapes en Rust.
- Revoir progressivement conditions, booléens, boucles, parcours, recherche, tri, structures de données et complexité au moment utile.
- Relier l'algorithmique à des problèmes concrets ; découper les rappels trop longs en séances dédiées.
- Utiliser le langage naturel et le pseudo-code comme étapes de raisonnement, sans les confondre avec la syntaxe du langage.

## Révisions et réutilisation
- Réutiliser les notions dans les séances suivantes, les exercices de synthèse et les projets.
- Programmer des rappels espacés indicatifs (par exemple J+1, J+3, J+7 et J+30), adaptés au rythme et aux difficultés observées.
- Réactiver les notions fragiles dans de nouveaux contextes plutôt que refaire systématiquement le même exercice.

## Projets de fin de phase
Chaque projet comprend un objectif concret, une mise en situation, un cahier des charges progressif, des choix de conception à justifier, des critères d'acceptation, une arborescence adaptée au niveau, des tests de validation et un bilan des notions réutilisées.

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
- Décrire si utile le niveau de compétence : découverte, compréhension, autonomie ou maîtrise avancée. Ces niveaux ne remplacent pas les statuts du dépôt.

## Environnements et habitudes professionnelles
- Rust Playground en priorité pour les exemples autonomes compatibles.
- Cargo local pour les projets multi-fichiers, dépendances, tests, fichiers et réseau.
- Cible embarquée locale pour `no_std`, compilation croisée et RP2350.
- Introduire progressivement documentation officielle, Cargo, rustfmt, Clippy, tests, documentation du code et Git.
- Préciser les limites du Playground.

## Nommage
- Cours : `jour-001.md`.
- Exercices : `jour-001-exercices.md`.
- Corrections : `jour-001-correction.md`.
- Projets : dossiers en kebab-case.


## Lecture, compréhension, conception et production
- Distinguer explicitement les capacités à lire du code, à l'expliquer, à concevoir une solution et à produire une implémentation Rust.
- Ne pas considérer la lecture ou la compréhension d'un exemple comme une preuve de capacité à concevoir ou à coder sans modèle.
- Évaluer séparément la logique algorithmique et la maîtrise de la syntaxe : un pseudo-code pertinent reste une réussite de raisonnement même s'il n'est pas du Rust valide.
- Faire travailler régulièrement la conception avant l'implémentation : besoin, entrées/sorties, contraintes, étapes, choix d'approche, cas limites et vérification.
- Prévoir des problèmes à résoudre d'abord en français, en schéma ou en pseudo-code, sans demander de Rust immédiatement.
- Faire expliquer pourquoi une condition, une boucle, un parcours, une recherche ou une structure de données est adaptée au problème ; ne pas seulement demander de les utiliser.
- Progression de l'autonomie : stratégie montrée, stratégie guidée, indices limités, puis problème nouveau à concevoir seul.
- Dans les bilans, suivre distinctement lecture, compréhension, conception algorithmique et production de code. Ne pas déduire automatiquement le niveau de l'une à partir d'une autre.
