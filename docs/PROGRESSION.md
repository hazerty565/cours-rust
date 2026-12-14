# Progression personnelle

Dernière mise à jour : 14 décembre 2026

## État général
- **Objectif :** autonomie avancée en Rust au 30 novembre 2027.
- **Rythme visé :** 20 à 30 minutes par jour.
- **Phase actuelle :** Phase 1 — Fondations.
- **Dernier cours validé :** Jour 002 — Variables et types de données.
- **Prochain cours :** Jour 003 — Opérateurs et expressions.
- **Statut global :** formation en cours ; deux cours validés.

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
| Jour 002 | Variables et types de données | Validé |\n| Jour 003 | Opérateurs et expressions | À commencer |

## Compétences acquises
- Identifier `main` comme point d'entrée d'un programme Rust exécutable classique.
- Expliquer le rôle général du compilateur.
- Utiliser la macro `println!` pour afficher du texte.
- Insérer des retours à la ligne avec `\n`.
- Reconnaître le rôle du point-virgule dans une instruction simple.\n- Déclarer des variables avec `let` et distinguer l'immuabilité par défaut de la mutabilité avec `mut`.\n- Utiliser des annotations de type pour les entiers (`u8`, `i32`), les flottants (`f32`), les booléens (`bool`) et reconnaître l'inférence de type.\n- Afficher des variables avec `println!` et `{}`.

## Compétences à revoir
Au Jour 002, une première affectation a révélé une incompatibilité entre `u8` et le littéral décimal `25.5`. La variable a été redéclarée en `f32`, puis l'exercice a été validé. Réutiliser les choix de types et la mutabilité dans les prochaines séances.

## Historique des validations
- **14 décembre 2026 — Jour 001 validé :** trois exercices réalisés et corrigés. Le troisième exercice a été ajusté pour respecter l'ordre demandé des lignes.\n- **14 décembre 2026 — Jour 002 validé :** trois exercices réalisés. L'exercice 2 a été corrigé après une incompatibilité de type (`u8` utilisé avec `25.5`) ; les exercices 1 et 3 ont été validés. Notions acquises : `let`, `mut`, inférence et annotation de type, entiers, flottants, booléens, constantes et affichage de variables.

## Règle de mise à jour
Mettre ce fichier à jour après une validation réelle. Ne pas marquer une notion, un exercice ou un projet comme acquis sur la seule base de sa lecture.
