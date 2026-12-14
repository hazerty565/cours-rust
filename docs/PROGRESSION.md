# Progression personnelle

Dernière mise à jour : 14 décembre 2026

## État général
- **Objectif :** autonomie avancée en Rust au 30 novembre 2027.
- **Rythme visé :** 20 à 30 minutes par jour.
- **Phase actuelle :** Phase 1 — Fondations.
- **Dernier cours validé :** Jour 004 — Conditions (`if`, `else if`, `else`).
- **Prochain cours :** Jour 005 — Les boucles (`loop`, `while`, `for`).
- **Statut global :** formation en cours ; quatre cours validés.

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

## Compétences à revoir
- Consolider les priorités opératoires et la distinction entre expressions et instructions (notamment l'effet du point-virgule sur la valeur renvoyée par un bloc).
- Continuer à pratiquer la construction de conditions composées et l'ordre des priorités métier, notamment dans des cas de supervision industrielle.
- Renforcer la distinction entre afficher une valeur avec `println!` et produire une valeur avec une expression `if`.

Au Jour 002, une première affectation a révélé une incompatibilité entre `u8` et le littéral décimal `25.5`. La variable a été redéclarée en `f32`, puis l'exercice a été validé. Réutiliser les choix de types et la mutabilité dans les prochaines séances.

## Historique des validations
- **14 décembre 2026 — Jour 004 validé :** trois exercices réalisés sur les conditions. L'utilisateur a correctement utilisé `if` et `else`, puis construit une chaîne conditionnelle avec `else if`. Il a compris la différence entre plusieurs `if` indépendants (plusieurs blocs peuvent s'exécuter) et une chaîne `if / else if / else` (une seule branche est sélectionnée). Il a combiné des conditions avec `&&` et `||`, utilisé la négation booléenne `!`, et terminé un exercice de supervision avec les états arrêt d'urgence, batterie faible, attention température et système normal. L'expression conditionnelle a finalement été affectée à `etat_systeme`, puis affichée séparément avec `println!`. Point à consolider : distinguer une instruction d'affichage d'une expression qui produit une valeur.
- **14 décembre 2026 — Jour 003 validé :** trois exercices réalisés sur les opérateurs arithmétiques, les comparaisons, les booléens et le calcul d'un prix avec réduction. La division entière (`17 / 5 == 3`) a été expliquée correctement. Les opérateurs `&&`, `||` et `!` ont été compris ; une correction de syntaxe a été accompagnée pour l'inversion booléenne et la déclaration des conditions. Le calcul du prix (50 €, réduction de 5 €, total de 45 €) et la comparaison au seuil de 40 € ont été correctement raisonnés. Priorités opératoires et distinction expression/instruction à consolider.
- **14 décembre 2026 — Jour 001 validé :** trois exercices réalisés et corrigés. Le troisième exercice a été ajusté pour respecter l'ordre demandé des lignes.
- **14 décembre 2026 — Jour 002 validé :** trois exercices réalisés. L'exercice 2 a été corrigé après une incompatibilité de type (`u8` utilisé avec `25.5`) ; les exercices 1 et 3 ont été validés. Notions acquises : `let`, `mut`, inférence et annotation de type, entiers, flottants, booléens, constantes et affichage de variables.

## Règle de mise à jour
Mettre ce fichier à jour après une validation réelle. Ne pas marquer une notion, un exercice ou un projet comme acquis sur la seule base de sa lecture.
