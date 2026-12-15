# Progression personnelle

Dernière mise à jour : 15 décembre 2026

## État général
- **Objectif :** autonomie avancée en Rust au 30 novembre 2027.
- **Rythme visé :** 20 à 30 minutes par séance.
- **Phase actuelle :** Phase 1 — Fondations.
- **Dernier cours validé :** Jour 006 — Les tableaux et les collections (arrays et Vec).
- **Prochain cours :** Jour 007 — Chaînes de caractères (`String` et `&str`).
- **Contenu du Jour 007 :** cours et énoncés rédigés ; correction en attente des tentatives. Le cours n'est pas marqué comme validé.
- **Statut global :** formation en cours ; six cours validés.

## Phases
| Phase | Statut | Projet de fin de phase |
|---|---|---|
| 1. Fondations | En cours | Calculatrice en terminal |
| 2. Ownership | À commencer | Calculatrice avec historique et mémoire |
| 3. Modélisation | À commencer | Calculatrice modulaire |
| 4. Rust professionnel | À commencer | Application CLI testée et configurable |
| 5. Réseau et crates | À commencer | Service de télémétrie Axum/Postcard |
| 6. Embarqué no_std | À commencer | Programme RP2350 |
| 7. Tauri | À commencer | Application desktop de supervision |
| 8. Synthèse | À commencer | Mini-superviseur intégré |

## Cours
| Cours | Sujet | Statut |
|---|---|---|
| Jour 001 | Découvrir Rust et son cycle de compilation | Validé |
| Jour 002 | Variables et types de données | Validé |
| Jour 003 | Opérateurs et expressions | Validé |
| Jour 004 | Conditions (`if`, `else if`, `else`) | Validé |
| Jour 005 | Boucles (`loop`, `while`, `for`, `break`, `continue`) | Validé |
| Jour 006 | Tableaux (`array`) et collections (`Vec`) | Validé |
| Jour 007 | Chaînes de caractères (`String` et `&str`) | Préparé — à étudier / exercer |

## Compétences acquises
- Identifier `main` comme point d'entrée d'un programme Rust exécutable classique.
- Expliquer le rôle général du compilateur.
- Utiliser la macro `println!` pour afficher du texte.
- Insérer des retours à la ligne avec `\\n`.
- Reconnaître le rôle du point-virgule dans une instruction simple.
- Déclarer des variables avec `let` et distinguer l'immuabilité par défaut de la mutabilité avec `mut`.
- Utiliser des annotations de type pour les entiers (`u8`, `i32`), les flottants (`f32`), les booléens (`bool`) et reconnaître l'inférence de type.
- Afficher des variables avec `println!` et `{}`.
- Utiliser les opérateurs arithmétiques `+`, `-`, `*`, `/` et `%`, et distinguer division entière et division flottante.
- Utiliser les opérateurs de comparaison (`>`, `<`, `>=`, `<=`, `==`, `!=`) qui produisent un booléen.
- Combiner et inverser des conditions avec `&&`, `||` et `!`.
- Construire des branchements avec `if`, `else if` et `else`.
- Enchaîner plusieurs conditions dans une même structure conditionnelle et comprendre que seule la première branche vraie est exécutée.
- Distinguer une chaîne de conditions `if / else if / else` de plusieurs `if` indépendants, qui peuvent tous s'exécuter.
- Combiner plusieurs critères dans une condition avec `&&` (ET) et `||` (OU).
- Utiliser une condition comme expression pour produire une valeur et l'affecter à une variable.
- Comprendre que les différentes branches d'une expression `if` doivent produire des valeurs de types compatibles.
- Utiliser une boucle `for` pour parcourir un intervalle de valeurs.
- Distinguer l'intervalle exclusif `1..10` (de 1 à 9) de l'intervalle inclusif `1..=10` (de 1 à 10).
- Utiliser une boucle `while` qui se répète tant qu'une condition est vraie et modifier une variable de contrôle avec `mut`.
- Utiliser `loop` pour créer une boucle qui se poursuit jusqu'à une instruction d'interruption.
- Utiliser `continue` pour interrompre l'itération actuelle et passer à la suivante.
- Utiliser `break` pour quitter immédiatement une boucle.
- Organiser des conditions dans une boucle pour traiter des cas particuliers avant le traitement normal.
- Déclarer un tableau (`array`) de taille fixe et accéder à ses éléments par indice.
- Comprendre que les indices commencent à 0 et que l'indice 2 désigne le troisième élément.
- Utiliser `len()` pour obtenir le nombre d'éléments d'un tableau ou d'un vecteur.
- Parcourir les éléments d'un tableau avec `for`.
- Modifier les éléments d'un tableau mutable avec `mut` et l'indexation (`temperatures[0] = 22`).
- Créer un vecteur dynamique avec `vec!`.
- Ajouter des éléments à la fin d'un vecteur avec `push()`, y compris depuis une boucle `for`.
- Supprimer le dernier élément avec `pop()` et comprendre que cette méthode ne choisit pas un élément par son numéro de slot.
- Insérer un élément à un indice précis avec `insert()`, en comprenant que les éléments suivants sont décalés.
- Supprimer un élément à un indice précis avec `remove()`.
- Distinguer l'indice d'un élément dans un `Vec` de l'identifiant/numéro physique d'un slot.
- Choisir conceptuellement un tableau fixe pour représenter les huit positions matérielles et un `Vec` pour une liste dont le nombre d'éléments varie.

## Compétences à revoir
- Consolider les priorités opératoires et la distinction entre expressions et instructions (notamment l'effet du point-virgule sur la valeur renvoyée par un bloc).
- Continuer à pratiquer la construction de conditions composées et l'ordre des conditions métier, notamment dans des cas de supervision industrielle.
- Renforcer la distinction entre afficher une valeur avec `println!` et produire une valeur avec une expression `if`.
- Revoir l'ordre d'exécution dans une boucle : les contrôles de rejet ou d'arrêt doivent être placés avant l'action normale lorsqu'ils doivent empêcher cette action.
- Consolider la différence entre `continue` (sauter le reste de l'itération actuelle) et `break` (sortir de la boucle).
- Consolider les indices de `Vec` et la différence entre position dans la collection et numéro de slot physique.
- Approfondir `Option` (`Some` / `None`) et son usage pour représenter un slot vide ou occupé ; cette notion a été évoquée mais n'est pas encore étudiée formellement.
- Revoir le choix entre tableau fixe de huit emplacements et vecteur de cartes détectées ; ne pas confondre ces deux modèles de données.

Au Jour 002, une première affectation a révélé une incompatibilité entre `u8` et le littéral décimal `25.5`. La variable a été redéclarée en `f32`, puis l'exercice a été validé. Réutiliser les choix de types et la mutabilité dans les prochaines séances.

Au Jour 005, l'utilisateur a correctement identifié la différence entre les intervalles `..` et `..=`. Dans l'exercice `while`, le message d'alerte demandé a d'abord été oublié, puis ajouté après la boucle. Dans l'exercice de production, plusieurs essais ont été nécessaires pour placer les contrôles dans le bon ordre : vérifier la pièce défectueuse avant l'affichage du traitement, puis vérifier l'arrêt d'urgence avant le traitement de la pièce concernée. Revoir cette logique avec de petits exemples lors des prochaines séances si nécessaire.

Au Jour 006, les trois exercices ont été réussis. L'utilisateur a correctement accédé à un élément de tableau par indice, utilisé `len()`, parcouru et modifié un tableau, puis créé et modifié un `Vec`. Les expérimentations complémentaires ont porté sur `push()` dans une boucle, `pop()`, `remove()` et `insert()`. Points à consolider : `insert()` et `remove()` utilisent des indices à partir de zéro, et ces indices ne sont pas les numéros physiques des slots OpenVisor. L'utilisateur a d'abord confondu l'insertion à l'indice 1 avec l'ajout en tête du vecteur, puis a corrigé son raisonnement. Il a aussi vérifié que `pop()` retire le dernier élément, tandis que `remove(index)` retire l'élément à l'indice demandé. Le modèle conceptuel des huit slots fixes, pouvant être vides ou occupés, a été compris ; `Option` a été introduit comme aperçu, sans être considéré comme acquis.

## Historique des validations
- **15 décembre 2026 — Jour 006 validé :** cours sur les tableaux (`array`) et les vecteurs (`Vec`). Exercice 1 — températures : accès à la troisième valeur avec `temperatures[2]`, comptage avec `len()` et parcours avec `for` ; validé. Exercice 2 — tableau mutable : modification des premier et troisième éléments, puis parcours/affichage ; validé. Exercice 3 — cartes OpenVisor : création d'un `Vec`, ajout des slots 6 et 8 avec `push()`, comptage avec `len()` et parcours ; validé. Expérimentations complémentaires autonomes : ajout de plusieurs valeurs avec une boucle `for` et `push()`, suppression du dernier élément avec `pop()`, suppression du slot 7 avec `remove(4)`, puis insertion des valeurs 3 et 4 avec `insert()`. L'utilisateur a correctement reconstitué la liste des slots présents. Questions traitées : insertion avec décalage, différence entre remplacement par index et insertion, différence entre `pop()` et `remove()`, et distinction entre indice du vecteur et numéro de slot physique. Application conceptuelle à OpenVisor : les huit positions matérielles sont fixes ; un tableau de huit cases est une représentation adaptée, avec une valeur présente/absente par case (aperçu de `Option`, à étudier plus tard). Difficultés observées : précipitation ponctuelle dans la lecture d'un indice ; confusion initiale entre l'indice 1 et l'insertion en tête ; besoin de clarifier que `pop()` ne cible que le dernier élément. Ces points ont été corrigés pendant les échanges. **Bilan : Jour 006 validé, trois exercices réussis.**
- **15 décembre 2026 — Jour 005 validé :** trois exercices réalisés sur les boucles. Exercice 1 : parcours de 1 à 10 avec `for compteur in 1..=10`, validé après correction de la borne exclusive/inclusive. L'utilisateur a ensuite expliqué correctement la différence entre `1..10` et `1..=10`. Exercice 2 : surveillance d'une température avec `while`, départ à 60 °C et incrément de 5 °C ; le code était correct, mais le message d'alerte après la boucle avait été oublié dans la première tentative, puis ajouté. Exercice 3 : contrôle d'une ligne de production avec `loop`, `continue` et `break` ; l'utilisateur a compris que `continue` passe à l'itération suivante sans arrêter la boucle et que `break` quitte la boucle. Plusieurs corrections guidées ont été nécessaires pour ordonner les tests : rejeter la pièce 4 avant d'afficher son traitement, puis déclencher l'arrêt d'urgence à la pièce 8 avant son traitement. La version finale respecte le résultat attendu. Difficulté principale : raisonner sur l'ordre d'exécution et la portée de `continue`/`break`, plutôt que sur la syntaxe des boucles. **Bilan : Jour 005 validé.**
- **14 décembre 2026 — Jour 004 validé :** trois exercices réalisés sur les conditions. L'utilisateur a correctement utilisé `if` et `else`, puis construit une chaîne conditionnelle avec `else if`. Il a compris la différence entre plusieurs `if` indépendants (plusieurs blocs peuvent s'exécuter) et une chaîne `if / else if / else` (une seule branche est sélectionnée). Il a combiné des conditions avec `&&` et `||`, utilisé la négation booléenne `!`, et terminé un exercice de supervision avec les états arrêt d'urgence, batterie faible, attention température et système normal. L'expression conditionnelle a finalement été affectée à `etat_systeme`, puis affichée séparément avec `println!`. Point à consolider : distinguer une instruction d'affichage d'une expression qui produit une valeur.
- **14 décembre 2026 — Jour 003 validé :** trois exercices réalisés sur les opérateurs arithmétiques, les comparaisons, les booléens et le calcul d'un prix avec réduction. La division entière (`17 / 5 == 3`) a été expliquée correctement. Les opérateurs `&&`, `||` et `!` ont été compris ; une correction de syntaxe a été accompagnée pour l'inversion booléenne et la déclaration des conditions. Le calcul du prix (50 €, réduction de 5 €, total de 45 €) et la comparaison au seuil de 40 € ont été correctement raisonnés. Priorités opératoires et distinction expression/instruction à consolider.
- **14 décembre 2026 — Jour 001 validé :** trois exercices réalisés et corrigés. Le troisième exercice a été ajusté pour respecter l'ordre demandé des lignes.
- **14 décembre 2026 — Jour 002 validé :** trois exercices réalisés. L'exercice 2 a été corrigé après une incompatibilité de type (`u8` utilisé avec `25.5`) ; les exercices 1 et 3 ont été validés. Notions acquises : `let`, `mut`, inférence et annotation de type, entiers, flottants, booléens, constantes et affichage de variables.

## Règle de mise à jour
Mettre ce fichier à jour après une validation réelle. Ne pas marquer une notion, un exercice ou un projet comme acquis sur la seule base de sa lecture.
