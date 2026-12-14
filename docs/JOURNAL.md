# Journal des séances

Ce journal conserve les séances réellement suivies et les décisions pédagogiques utiles.

## 14 décembre 2026 — Préparation du parcours
- Création du dépôt et de sa structure documentaire.
- Définition d'un parcours progressif en huit phases.
- Décision : une séance comprend un cours de 10 à 15 minutes et trois exercices de difficulté croissante.
- Décision : un projet concret est réalisé à la fin de chaque phase.
- Aucun cours ni exercice encore validé à cette étape.

## 14 décembre 2026 — Jour 001 : Découvrir Rust et son cycle de compilation
- Découverte du langage Rust, de ses domaines d'utilisation et du principe de compilation.
- Présentation de la fonction `main`, de la macro `println!`, du point-virgule et du retour à la ligne `\n`.
- Environnement utilisé : Rust Playground.
- **Exercice 1 :** affichage de trois lignes ; validé. Deux formes équivalentes ont été comparées : plusieurs appels à `println!` et un seul appel utilisant `\n`.
- **Exercice 2 :** explication de `main`, `println!` et du point-virgule ; trois réponses validées. Correction de l'orthographe du nom `println!`.
- **Exercice 3 :** programme d'affichage d'un profil ; première tentative fonctionnelle, puis ordre des lignes corrigé conformément à l'énoncé.
- **Bilan : Jour 001 validé.**
- Prochaine séance : Jour 002 — Variables et types de données.

Les prochaines entrées préciseront le numéro du cours, les exercices tentés, les points à revoir et les validations obtenues.


## 14 décembre 2026 — Jour 002 : Variables et types de données
- Étude de la déclaration avec `let`, de l'immuabilité par défaut et de la mutabilité avec `mut`.
- Présentation des types entiers (`u8`, `i32` et familles associées), flottants (`f32`, `f64`), booléens (`bool`) et caractères (`char`), ainsi que des constantes (`const`).
- Présentation de l'inférence et de l'annotation de type, et de l'affichage avec `println!` et `{}`.
- Environnement utilisé : Rust Playground.
- **Exercice 1 — Profil :** validé. Variables de prénom, âge `u8`, taille `f32` et booléen déclarées et affichées. Améliorations de nommage et de mise en forme proposées.
- **Exercice 2 — Température mutable :** première tentative avec `u8` incompatible avec la valeur décimale `25.5`. Correction en `f32`, puis exercice validé. L'utilisation de `mut` a été comprise.
- **Exercice 3 — Système de supervision :** validé. Quatre variables déclarées ; seules la température et l'état du moteur sont mutables, car elles sont réaffectées.
- **Bilan : Jour 002 validé.**
- Prochaine séance : Jour 003 — Opérateurs et expressions.
