# Programme de formation Rust

**Période cible : 14 décembre 2026 – 30 novembre 2027**  
**Rythme visé : 20 à 30 minutes par jour**, avec des jours de révision et des pauses possibles.

Ce calendrier est un cadre, pas une course. Si une notion fondamentale n'est pas acquise, on prolonge la phase et on ajuste le contenu suivant.

## Structure d'une séance
- 10 à 15 minutes de cours : explications progressives, vocabulaire, exemples commentés.
- Ajouter, lorsque cela facilite la compréhension, des exemples en langage naturel décrivant une situation et les étapes de raisonnement avant leur traduction éventuelle en pseudo-code ou en Rust.
- À la fin du cours, arrêter le déroulement et demander explicitement si l'apprenant a des questions ou souhaite approfondir un point.
- Répondre aux questions et fournir des explications ou exemples complémentaires si nécessaire. Ne présenter les exercices qu'après cette étape, lorsque l'apprenant indique être prêt.
- Proposer exactement trois exercices : simple (notion du jour), moyen (combinaison de notions déjà vues), difficile (problème plus ouvert).
- Corriger après les tentatives : comprendre les erreurs, améliorer le code et noter les acquis.

Les exercices sont dimensionnés pour tenir dans la séance ou être terminés en plusieurs petites sessions. Les solutions ne sont pas données avant la tentative, sauf demande explicite.

## Organisation documentaire d'une séance
Chaque journée est conservée dans trois fichiers séparés : le cours dans `cours/`, les énoncés dans `exercices/` et la correction dans `corrections/`. Le cours ne doit pas intégrer les énoncés détaillés ni les solutions. Cette séparation permet de ne montrer les exercices qu'après la pause questions et de ne pas exposer les corrections avant les tentatives.

## Les phases
| Phase | Période indicative | Contenu principal | Projet de fin de phase |
|---|---|---|---|
| 1. Fondations | Déc. 2026 – janv. 2027 | Syntaxe, variables, types, fonctions, conditions, boucles, entrées/sorties | Calculatrice en terminal |
| 2. Ownership | Févr. 2027 | Ownership, références, emprunts, String/str, Stack/Heap, Copy/Clone, introduction aux lifetimes | Calculatrice avec historique et mémoire de résultats |
| 3. Modélisation | Mars – avril 2027 | Structs, enums, match, Option, Result, collections, modules, traits, generics, itérateurs | Calculatrice modulaire extensible avec historique et erreurs propres |
| 4. Rust professionnel | Mai – juin 2027 | Cargo, crates, tests, documentation, Clippy, erreurs, fichiers, smart pointers, threads, bases de l'async | Application CLI propre, testée, documentée et configurable |
| 5. Écosystème réseau et données | Juil. – août 2027 | Serde, JSON, Postcard, Tokio, Axum, HTTP, WebSocket, architecture client/serveur | Service de télémétrie avec API et format de message |
| 6. Embarqué et no_std | Sept. 2027 | core/alloc/std, no_std, compilation croisée, HAL, GPIO, UART, SPI, interruptions, Embassy | Programme embarqué sur RP2350 : entrées/sorties et échange de données |
| 7. Application desktop | Oct. 2027 | Tauri, commandes, événements, état, interface frontend/backend, intégration avec un service Rust | Application desktop affichant et pilotant des données |
| 8. Synthèse avancée | Nov. 2027 | Architecture, robustesse, tests, protocoles, intégration embarqué/desktop, performance | Mini-superviseur inspiré d'un système industriel modulaire |

## Détail des objectifs

### Phase 1 — Fondations
- Installer et utiliser Rust Playground.
- Comprendre compilation, exécution et messages du compilateur.
- Utiliser fn, let, mut, constantes et types primitifs.
- Maîtriser opérations, conversions simples, if, match, boucles et fonctions.
- Découvrir les tuples, tableaux et chaînes littérales.
- Saisir des données simples depuis le terminal lorsque l'environnement local sera installé.

**Projet :** calculatrice en terminal avec addition, soustraction, multiplication, division, choix de l'opération et gestion des entrées invalides.

### Phase 2 — Ownership et mémoire
- Comprendre propriété, déplacement (move) et emprunt (borrowing).
- Utiliser références immuables et mutables.
- Distinguer String et &str.
- Comprendre les règles du borrow checker, Copy, Clone et Drop.
- Introduire les durées de vie (lifetimes) à partir de cas concrets.

**Projet :** faire évoluer la calculatrice avec un historique et une mémoire de résultats, en maîtrisant les transferts et emprunts de données.

### Phase 3 — Modélisation et abstraction
- Définir des structs et enums.
- Utiliser Option, Result et match.
- Organiser le code en modules.
- Manipuler Vec, HashMap et les itérateurs.
- Écrire et implémenter des traits.
- Découvrir les fonctions génériques et les closures.

**Projet :** restructurer la calculatrice en plusieurs modules, ajouter des opérations et rendre la gestion des erreurs explicite.

### Phase 4 — Rust professionnel
- Organiser un projet Cargo et choisir des dépendances.
- Écrire tests unitaires et tests d'intégration.
- Documenter les API et utiliser rustfmt/clippy.
- Lire et écrire des fichiers, gérer une configuration.
- Comprendre Box, Rc, Arc, Mutex, threads et canaux.
- Introduire async/await, les runtimes et leurs usages.

**Projet :** livrer une application CLI robuste, configurable, testée et documentée.

### Phase 5 — Réseau, sérialisation et crates
- Utiliser Serde pour JSON.
- Comprendre les formats binaires et découvrir Postcard.
- Comprendre Tokio et les bases de l'asynchronisme.
- Construire des routes et handlers avec Axum.
- Traiter les erreurs HTTP et structurer une API.
- Découvrir les WebSockets et les échanges client/serveur.

**Projet :** service de télémétrie avec API Axum, messages JSON puis binaires lorsque pertinent, et tests des échanges.

### Phase 6 — Embarqué et no_std
- Distinguer std, core et alloc.
- Compiler une bibliothèque ou un programme no_std.
- Comprendre les cibles de compilation et le linker.
- Découvrir les HAL et embedded-hal.
- Utiliser GPIO, UART et SPI.
- Découvrir les interruptions et Embassy.
- Flasher et déboguer un RP2350 depuis un environnement local.

**Projet :** programme sur RP2350 qui pilote une sortie, lit une entrée et échange un message sur une liaison série ou SPI.

### Phase 7 — Tauri et application desktop
- Comprendre l'architecture d'une application Tauri.
- Exposer des commandes Rust au frontend.
- Gérer événements, état et erreurs.
- Séparer interface, logique métier et accès matériel/réseau.
- Relier l'application à un service Axum ou à un périphérique selon le besoin.

**Projet :** application desktop de supervision affichant des mesures et permettant une action contrôlée.

### Phase 8 — Synthèse
- Consolider les choix d'architecture.
- Définir des types et protocoles robustes.
- Tester les composants et les échanges.
- Intégrer Postcard, Axum, Tauri et l'embarqué quand leur emploi est justifié.
- Mesurer et améliorer les performances sans sacrifier la lisibilité.

**Projet :** mini-superviseur modulaire inspiré d'OpenVisor, avec un composant embarqué, un protocole de messages et une interface de supervision.

## Algorithmique et logique de programmation

L'apprentissage de Rust inclut des rappels et des séquences d'algorithmique lorsque les notions rencontrées le justifient. Ne pas supposer que l'apprenant maîtrise déjà l'algorithmique ou la logique de programmation. Reprendre les bases au moment utile : décomposer un problème, identifier les entrées et sorties, écrire des étapes en langage naturel ou en pseudo-code, utiliser conditions et booléens, construire des boucles, parcourir des données, choisir une méthode de résolution et, progressivement, raisonner sur la complexité et les structures de données.

Ces rappels doivent être intégrés au cours Rust concerné ou faire l'objet d'une séance dédiée si le sujet demande davantage de temps. Illustrer les concepts avec des exemples concrets en langage naturel, puis éventuellement en pseudo-code, avant de les traduire en Rust uniquement lorsque les prérequis sont compris. Par exemple : « Pour chaque valeur de 1 à 10, répéter l'action » permet d'introduire l'idée d'une boucle `for` ; « Tant que la valeur cible n'est pas atteinte, continuer » permet d'expliquer le principe d'une boucle `while`. Ces formulations sont des aides à la compréhension, pas la syntaxe exacte du langage. Ne pas ajouter de théorie algorithmique déconnectée des besoins du parcours.

## Évaluations et QCM

Un QCM court est prévu à la fin de chaque phase. Il peut aussi être ajouté à la fin d'une grande partie cohérente du programme lorsqu'il y a suffisamment de notions à vérifier. Il n'y a pas de QCM systématique à la fin de chaque cours quotidien, en particulier au début de la formation.

Le QCM sert à vérifier la compréhension des notions : vocabulaire, règles du langage, lecture de code, prédiction du résultat et compréhension d'erreurs simples. Il est réalisé sans aide dans un premier temps, puis chaque réponse est corrigée et expliquée. Les notions mal comprises donnent lieu à une reprise ciblée ou à des exercices supplémentaires.

Le QCM complète l'évaluation pratique ; il ne la remplace jamais. La validation d'une phase repose sur l'ensemble des éléments : compréhension, exercices, QCM et réalisation du projet de fin de phase. Un bon score au QCM ne suffit donc pas à valider une compétence qui n'est pas démontrée en programmation.

## Règles d'adaptation
- Une phase peut durer plus longtemps si les acquis ne sont pas solides.
- Les projets sont découpés en étapes correspondant aux notions déjà étudiées.
- On distingue ce qui est testable dans Rust Playground, ce qui demande Cargo en local et ce qui exige du matériel.
- Les versions de Rust et des crates seront vérifiées au moment où elles seront étudiées.
- Les crates ne sont pas apprises par cœur : on apprend à lire leur documentation et à construire un petit exemple utile.
