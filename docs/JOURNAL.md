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
- Présentation de la fonction `main`, de la macro `println!`, du point-virgule et du retour à la ligne `\\n`.
- Environnement utilisé : Rust Playground.
- **Exercice 1 :** affichage de trois lignes ; validé. Deux formes équivalentes ont été comparées : plusieurs appels à `println!` et un seul appel utilisant `\\n`.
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

## 14 décembre 2026 — Jour 003 : Opérateurs et expressions
- Étude des opérateurs arithmétiques `+`, `-`, `*`, `/` et `%`, de la division entière et de la division flottante, des priorités opératoires, des comparaisons, des opérateurs logiques `&&`, `||`, `!`, ainsi que des notions d'expression et d'instruction.
- Environnement utilisé : Rust Playground.
- **Exercice 1 — Calculatrice :** validé. Calculs avec `17` et `5` : addition `22`, soustraction `12`, multiplication `85`, division entière `3` et reste `2`. L'utilisateur a correctement expliqué que la division entre entiers supprime la partie décimale.
- **Exercice 2 — Conditions et comparaisons :** validé au niveau des compétences visées. La condition composée avec `&&` et l'inversion booléenne avec `!` ont été codées ; la différence entre ET (`&&`) et OU (`||`) a été expliquée correctement. Une erreur de syntaxe dans l'expression de l'inversion et une affectation de condition ont été corrigées pendant l'accompagnement.
- **Exercice 3 — Calcul du prix :** validé après revue et correction de présentation du code. Calculs attendus : prix avant réduction `50.0`, réduction `5.0`, prix final `45.0`, comparaison `45.0 > 40.0` donnant `true`. L'utilisateur a correctement distingué l'opérateur de comparaison `>` de l'opérateur de soustraction `-`.
- **Bilan : Jour 003 validé.** Les priorités opératoires et la distinction entre expressions et instructions restent à consolider lors des prochaines séances.
- Prochaine séance : Jour 004 — Conditions (`if`, `else if`, `else`).

## 14 décembre 2026 — Jour 004 : Conditions (`if`, `else if`, `else`)
- Étude des branchements conditionnels avec `if`, `else if` et `else`, de l'enchaînement de plusieurs cas, de l'ordre des conditions et de la combinaison de critères avec `&&` et `||`.
- Distinction travaillée entre plusieurs `if` indépendants, qui peuvent tous exécuter leur bloc, et une chaîne `if / else if / else`, dans laquelle seule la première branche vraie est exécutée.
- Rappel de la négation booléenne avec `!` et de la comparaison avec `false`.
- **Exercice 1 — Seuil de température :** validé. Utilisation de `if temperature > 30` avec un `else` pour afficher un état selon le seuil.
- **Exercice 2 — Diagnostic de supervision :** validé. L'utilisateur a construit une condition regroupant surchauffe ou surpression avec `||`, puis un test de défaut d'alimentation avec `!alimentation_ok`, et un état normal par défaut.
- **Exercice 3 — État d'un système industriel :** validé après plusieurs itérations. Règles finales : arrêt d'urgence si température supérieure à 90 ou pression supérieure à 8 ; batterie faible si moteur actif et batterie inférieure ou égale à 20 ; attention température si température supérieure à 70 ; sinon système normal.
- Découverte importante : une structure `if / else if / else` peut être utilisée comme expression et produire une valeur. Cette valeur a été affectée à `etat_systeme`, puis affichée avec `println!("{}", etat_systeme)`.
- Une confusion initiale entre `println!` (macro d'affichage) et une expression qui retourne une valeur a été corrigée. Les branches de l'expression conditionnelle ont été remplacées par des chaînes de caractères littérales compatibles.
- **Bilan : Jour 004 validé.**
- Prochaine séance : Jour 005 — Les boucles (`loop`, `while`, `for`).

## 15 décembre 2026 — Jour 005 : Les boucles
- Étude de `loop`, `while`, `for`, des intervalles `..` et `..=`, et des instructions `break` et `continue`.
- Environnement utilisé : Rust Playground.
- **Exercice 1 — Compteur de 1 à 10 :** première tentative avec `1..10`, qui exclut 10. L'utilisateur a corrigé en `1..=10`. Il a ensuite expliqué correctement, avec ses propres mots, que `1..10` parcourt de 1 à 9 tandis que `1..=10` inclut 10. Exercice validé.
- **Exercice 2 — Surveillance de température :** boucle `while` démarrant à 60 °C et augmentant de 5 °C à chaque passage. La boucle et sa condition étaient correctes dès la première tentative. Le message final `ALERTE : température maximale atteinte` avait été oublié, puis ajouté après la boucle. Exercice validé.
- **Exercice 3 — Contrôle de production :** boucle `loop` avec rejet de la pièce 4 et arrêt d'urgence à la pièce 8. Plusieurs itérations ont été nécessaires pour comprendre l'ordre des instructions. Première difficulté : le message de traitement était affiché avant le contrôle de défaut ; il fallait tester la pièce 4 avant l'affichage et utiliser `continue` pour ignorer le reste de cette itération. Deuxième difficulté : le contrôle d'arrêt d'urgence devait être placé avant l'affichage du traitement de la pièce 8. L'utilisateur a demandé une explication supplémentaire, puis a réussi à réorganiser seul son code.
- Compréhension vérifiée : `continue` n'arrête pas la boucle ; il saute le reste de l'itération actuelle et passe à la suivante. `break` quitte immédiatement la boucle.
- **Bilan : Jour 005 validé.** Difficulté principale à consolider : anticiper l'ordre d'exécution et placer les contrôles avant les actions qu'ils doivent empêcher. La syntaxe de `loop`, `while`, `for`, `break` et `continue` est désormais mise en pratique.
- Prochaine séance : Jour 006 — Les tableaux et les collections (`arrays` et `Vec`).
