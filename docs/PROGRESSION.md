# Progression personnelle

Dernière mise à jour : 18 décembre 2026

## État général
- **Objectif :** autonomie avancée en Rust au 30 novembre 2027.
- **Rythme visé :** 20 à 30 minutes par séance.
- **Phase actuelle :** Phase 1 — Fondations.
- **Dernier cours validé :** Jour 011 — `impl`, méthodes et récepteur `self`.
- **Prochain cours :** Jour 012 — selon le programme de la Phase 1.
- **Statut global :** formation en cours ; onze cours entièrement validés.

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
| Jour 007 | Chaînes de caractères (`String` et `&str`) | Validé |
| Jour 008 | Fonctions, paramètres et valeurs de retour | Validé |
| Jour 009 | Tuples, tableaux et vecteurs de tuples | Validé |
| Jour 010 | Structures (`struct`), emprunts et ownership | Validé |
| Jour 011 | `impl`, méthodes et récepteur `self` | Validé — trois exercices et diagnostic E0382 interprété |

## Compétences acquises
- Identifier `main` comme point d'entrée d'un programme Rust exécutable classique.
- Expliquer le rôle général du compilateur.
- Utiliser la macro `println!` pour afficher du texte.
- Insérer des retours à la ligne avec `\n`.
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
- Modifier les éléments d'un tableau mutable avec `mut` et l'indexation.
- Créer un vecteur dynamique avec `vec!`.
- Ajouter des éléments à la fin d'un vecteur avec `push()`, y compris depuis une boucle `for`.
- Supprimer le dernier élément avec `pop()` et comprendre que cette méthode ne choisit pas un élément par son numéro de slot.
- Insérer un élément à un indice précis avec `insert()`, en comprenant que les éléments suivants sont décalés.
- Supprimer un élément à un indice précis avec `remove()`.
- Distinguer l'indice d'un élément dans un `Vec` de l'identifiant/numéro physique d'un slot.
- Choisir conceptuellement un tableau fixe pour représenter les huit positions matérielles et un `Vec` pour une liste dont le nombre d'éléments varie.
- Créer une chaîne possédée avec `String::from()` et convertir un `&str` en `String` avec `.to_string()`.
- Distinguer `String` (chaîne possédée, modifiable) et `&str` (vue empruntée sur du texte).
- Ajouter un caractère avec `push(char)` et une tranche de texte avec `push_str(&str)`.
- Lire une chaîne avec `.len()` et rechercher une sous-chaîne avec `.contains()`.
- Passer une chaîne à une fonction par emprunt immuable (`&str`) ou mutable (`&mut String`).
- Comprendre que `&String` peut être utilisé là où une fonction attend `&str`, grâce à la coercition de déréférencement.
- Utiliser une slice `&[String]` pour lire les éléments d'un vecteur sans en prendre possession.
- Utiliser `&mut Vec<String>` pour modifier un vecteur depuis une fonction.
- Parcourir un vecteur avec `.iter()` et obtenir index et élément avec `.enumerate()`.
- Rechercher un élément avec une boucle `for`, une condition `if` et un retour anticipé `return`.
- Comprendre le principe de `.iter().any(...)` pour tester si au moins un élément satisfait une condition.



- Déclarer une fonction avec `fn` et définir des paramètres typés.
- Distinguer les paramètres déclarés dans une fonction des arguments transmis lors de son appel.
- Déclarer un type de retour avec `->` et retourner un résultat de type `i32` ou `bool`.
- Utiliser l'expression finale d'un bloc comme valeur de retour et expliquer l'effet du point-virgule.
- Utiliser `return` pour quitter explicitement une fonction en retournant une valeur.
- Récupérer le résultat d'une fonction dans une variable et le réutiliser dans `main`.
- Séparer la responsabilité d'une fonction de calcul ou de décision de celle qui affiche le résultat.
- Combiner des conditions booléennes avec `&&` pour appliquer plusieurs critères métier.
- Parcourir un tableau de tuples avec `for`, décomposer chaque tuple dans les variables correspondantes et transmettre ces variables comme arguments à une fonction.
- Utiliser le booléen retourné par une fonction dans un branchement `if / else`.

- Créer un tuple contenant des valeurs de types différents et accéder à ses éléments par position.
- Décomposer un tuple (*destructuring*) dans des variables nommées.
- Distinguer un tuple unique d'une collection de tuples.
- Parcourir un tableau de tuples avec une boucle for et décomposer chaque tuple directement dans la boucle.
- Créer un Vec mutable contenant des tuples et ajouter un élément avec push().
- Combiner une fonction retournant un booléen avec une condition if / else.
- Utiliser || et ! pour exprimer une règle de contrôle qualité.
- Incrémenter des compteurs dans une boucle et afficher le bilan après le parcours.
\n- Définir une structure avec `struct`, créer des instances et accéder aux champs nommés.\n- Utiliser `#[derive(Debug)]` et les formats `{:?}` / `{:#?}` pour inspecter une structure.\n- Écrire une fonction qui reçoit une référence immuable (`&T`) ou mutable (`&mut T`).\n- Distinguer la mutabilité d'une liaison (`let mut`) du type de référence attendu par une fonction (`&mut T`) et de l'emprunt créé à l'appel (`&mut variable`).\n- Comprendre qu'un passage par valeur (`T`) transfère la propriété d'une structure non-`Copy` et interdit sa réutilisation après le move.\n\n- Associer des méthodes et fonctions à une structure avec un bloc `impl Type`.
- Distinguer une fonction associée appelée avec `Type::fonction()` d'une méthode appelée avec `instance.methode()`.
- Utiliser `Self` pour désigner le type actuellement implémenté.
- Écrire une méthode de consultation avec `&self` et une méthode de modification avec `&mut self`.
- Comprendre qu'un récepteur `self` consomme l'instance et peut provoquer un transfert de propriété (*move*) pour un type non-`Copy`.
- Valider une valeur avant affectation avec une condition composée utilisant `&&`.
- Distinguer une commande idempotente qui impose un état (`self.actif = false`) d'une bascule qui inverse cet état (`!self.actif`).

## Compétences à revoir
- Consolider les priorités opératoires et la distinction entre expressions et instructions (notamment l'effet du point-virgule sur la valeur renvoyée par un bloc).
- Continuer à pratiquer la construction de conditions composées et l'ordre des conditions métier, notamment dans des cas de supervision industrielle.
- Renforcer la distinction entre afficher une valeur avec `println!` et produire une valeur avec une expression `if`.
- Revoir l'ordre d'exécution dans une boucle : les contrôles de rejet ou d'arrêt doivent être placés avant l'action normale lorsqu'ils doivent empêcher cette action.
- Consolider la différence entre `continue` (sauter le reste de l'itération actuelle) et `break` (sortir de la boucle).
- Consolider les indices de `Vec` et la différence entre position dans la collection et numéro de slot physique.
- Approfondir `Option` (`Some` / `None`) et son usage pour représenter un slot vide ou occupé ; cette notion a été évoquée mais n'est pas encore étudiée formellement.
- Revoir le choix entre tableau fixe de huit emplacements et vecteur de cartes détectées ; ne pas confondre ces deux modèles de données.
- Réactiver régulièrement les règles d'emprunt et la différence entre `String`, `&str`, `&String`, `&[String]` et `&mut Vec<String>`.
- Continuer à pratiquer les retours anticipés dans une boucle de recherche : ne retourner `true` que si la condition est satisfaite, puis retourner `false` après la boucle si aucune correspondance n'existe.
- Consolider la transformation d'un `&str` en `String` avant de l'ajouter à un `Vec<String>` avec `push()`.

## Observations pédagogiques

Au Jour 008, les trois exercices sur les fonctions ont été validés. L'exercice 3 a demandé plusieurs itérations : la difficulté principale était de comprendre qu'un élément du tableau était un tuple de trois valeurs et qu'il fallait le décomposer avant d'appeler une fonction attendant trois arguments. L'apprenant a finalement utilisé `for (id, temperature, fonctionnelle) in pieces`, transmis les trois variables à `verifier_piece` et combiné le seuil de température avec l'état fonctionnel grâce à `&&`. Réactiver le passage d'arguments, la décomposition des tuples, la séparation calcul/affichage et l'expression finale sans point-virgule.

## Observations pédagogiques
Au Jour 002, une première affectation a révélé une incompatibilité entre `u8` et le littéral décimal `25.5`. La variable a été redéclarée en `f32`, puis l'exercice a été validé.

Au Jour 005, l'utilisateur a correctement identifié la différence entre les intervalles `..` et `..=`. Dans l'exercice `while`, le message d'alerte après la boucle a d'abord été oublié, puis ajouté. Dans l'exercice de production, plusieurs essais ont été nécessaires pour placer les contrôles dans le bon ordre : vérifier la pièce défectueuse avant l'affichage du traitement, puis vérifier l'arrêt d'urgence avant le traitement de la pièce concernée.

Au Jour 006, les trois exercices ont été réussis. Les expérimentations complémentaires ont porté sur `push()` dans une boucle, `pop()`, `remove()` et `insert()`. Points à consolider : indices à partir de zéro et distinction entre indice du vecteur et numéro physique des slots OpenVisor.

Au Jour 007, les trois exercices ont été validés, mais l'exercice de gestionnaire de messages a demandé un guidage étape par étape. Les principales difficultés ont porté sur l'utilisation effective du résultat de `.contains()`, le placement de `return true` à l'intérieur d'une condition, la conversion du paramètre `&str` en `String` avant `.push()`, et la mutabilité du vecteur. L'utilisateur a corrigé ces points et produit le programme final fonctionnel. Le mini-QCM de consolidation a été réussi avec 3/3. Prévoir des rappels espacés plutôt que considérer toutes ces notions comme définitivement automatisées.

## Historique des validations
- **17 décembre 2026 — Jour 010 validé :** trois exercices réussis sur les structures, les emprunts et le transfert de propriété. Exercice 1 : structure de capteur, champs nommés, affichage avec `Debug` et fonction recevant `&Capteur`. Exercice 2 : carte électronique, consultation avec `&CarteElectronique` et mise à jour de température avec `&mut CarteElectronique` ; correction de l'appel pour transmettre `&mut carte`. Exercice 3 : diagnostic de deux cartes par valeur ; les réutilisations après transfert ont été commentées, et l'apprenant a observé le fonctionnement des diagnostics. Il a correctement identifié `&CarteElectronique` comme signature à choisir pour un diagnostic en lecture seule qui ne prend pas la propriété. À réactiver : distinction entre `let mut`, `&mut T` et `&mut variable`, ainsi que les erreurs liées à une valeur déplacée.
- **17 décembre 2026 — Jour 009 validé :** trois exercices réussis sur les tuples, les tableaux de tuples et les vecteurs de tuples. Exercice 1 : tuple (42, 68.5, true), décomposé en id, temperature et fonctionnelle. Exercice 2 : tableau de cinq machines parcouru avec for ; alertes pour les machines 2, 3 et 4, OK pour les machines 1 et 5. Exercice 3 : Vec mutable de quatre machines, ajout de la quatrième avec push(), fonction est_conforme(temperature, fonctionnelle), décomposition dans la boucle, affichage des états, incrémentation de deux compteurs et bilan final (2 conformes, 2 en défaut). Difficultés observées : emplacement de la décomposition, comparaison flottant/entier, rappel des sorties attendues, position des compteurs et du bilan. Les trois exercices sont validés. Struct a été évoquée en aperçu seulement et n'est pas considérée comme acquise.
- **16 décembre 2026 — Jour 008 validé :** trois exercices réussis sur les fonctions. Exercice 1 : fonction `salutation(nom: &str)` appelée trois fois avec trois prénoms. Exercice 2 : fonctions `additionner` et `multiplier` retournant un `i32`, résultats récupérés puis affichés séparément ; une fonction d'affichage auxiliaire a été utilisée. Exercice 3 : fonction `verifier_piece(id, temperature, fonctionnelle) -> bool`, tableau de quatre tuples parcouru avec `for`, décomposition des trois valeurs, transmission des arguments et affichage selon le booléen retourné. Résultats corrects : pièces 1 et 4 acceptées, pièces 2 et 3 rejetées. Difficulté notable : comprendre le passage d'un tuple à trois paramètres ; réussite obtenue après explication de la décomposition `for (id, temperature, fonctionnelle) in pieces`. La condition finale est `temperature <= 80.0 && fonctionnelle`. Points à réactiver : paramètres/arguments, tuple destructuring, séparation calcul/affichage, portée des variables, point-virgule sur l'expression finale. Le paramètre `id` de la fonction finale est inutilisé et peut déclencher un avertissement, sans invalider l'exercice.

- **15 décembre 2026 — Jour 007 validé :** trois exercices réussis sur `String` / `&str`, emprunts et gestionnaire de messages. L'exercice 3 a nécessité plusieurs corrections guidées, mais l'utilisateur a finalement écrit une recherche correcte avec `for`, `if` et `return`, puis une fonction d'ajout générique avec `push(message.to_string())`. Il a correctement utilisé `let mut` pour modifier le vecteur et passé les arguments attendus. Mini-QCM : 3/3. Points à réactiver : emprunts, retours anticipés, conversion `&str` vers `String`, slices et itérateurs.
- **15 décembre 2026 — Jour 006 validé :** cours sur les tableaux (`array`) et les vecteurs (`Vec`). Exercice 1 — températures : accès à la troisième valeur avec `temperatures[2]`, comptage avec `len()` et parcours avec `for` ; validé. Exercice 2 — tableau mutable : modification des premier et troisième éléments, puis parcours/affichage ; validé. Exercice 3 — cartes OpenVisor : création d'un `Vec`, ajout des slots 6 et 8 avec `push()`, comptage avec `len()` et parcours ; validé. Expérimentations complémentaires autonomes : ajout de plusieurs valeurs avec une boucle `for` et `push()`, suppression du dernier élément avec `pop()`, suppression du slot 7 avec `remove(4)`, puis insertion des valeurs 3 et 4 avec `insert()`. Questions traitées : insertion avec décalage, différence entre remplacement par index et insertion, différence entre `pop()` et `remove()`, et distinction entre indice du vecteur et numéro de slot physique. **Bilan : Jour 006 validé, trois exercices réussis.**
- **15 décembre 2026 — Jour 005 validé :** trois exercices réalisés sur les boucles. Exercice 1 : parcours de 1 à 10 avec `for compteur in 1..=10`, validé après correction de la borne exclusive/inclusive. Exercice 2 : surveillance d'une température avec `while`, départ à 60 °C et incrément de 5 °C ; message d'alerte ajouté après la boucle. Exercice 3 : contrôle d'une ligne de production avec `loop`, `continue` et `break` ; l'utilisateur a compris leur différence et corrigé l'ordre des contrôles. **Bilan : Jour 005 validé.**
- **14 décembre 2026 — Jour 004 validé :** trois exercices réalisés sur les conditions. Utilisation de `if`, `else`, `else if`, `&&`, `||` et `!`. Compréhension de la différence entre plusieurs `if` indépendants et une chaîne conditionnelle. Expression conditionnelle affectée à `etat_systeme`.
- **14 décembre 2026 — Jour 003 validé :** trois exercices réalisés sur les opérateurs arithmétiques, les comparaisons, les booléens et le calcul d'un prix avec réduction. La division entière (`17 / 5 == 3`) a été expliquée correctement.
- **14 décembre 2026 — Jour 001 validé :** trois exercices réalisés et corrigés. Le troisième exercice a été ajusté pour respecter l'ordre demandé des lignes.
- **14 décembre 2026 — Jour 002 validé :** trois exercices réalisés. L'exercice 2 a été corrigé après une incompatibilité de type (`u8` utilisé avec `25.5`) ; les exercices 1 et 3 ont été validés. Notions acquises : `let`, `mut`, inférence et annotation de type, entiers, flottants, booléens, constantes et affichage de variables.

## Règle de mise à jour
Mettre ce fichier à jour après une validation réelle. Ne pas marquer une notion, un exercice ou un projet comme acquis sur la seule base de sa lecture.


## Observations pédagogiques — Jour 009
Au Jour 009, les trois exercices ont été validés. Exercice 1 : création d'un tuple unique puis décomposition en trois variables. L'apprenant avait d'abord proposé une collection et une boucle, solution valide mais inutilement complexe pour un seul élément ; il a ensuite choisi la forme directe. Exercice 2 : parcours d'un tableau de cinq tuples, avec alerte si température supérieure à 80 °C ou machine non fonctionnelle. Une première décomposition portait sur le tableau au lieu de chaque tuple ; elle a été déplacée dans la boucle. Une erreur de comparaison entre flottant et entier a été corrigée en utilisant 80.0. Exercice 3 : création d'un Vec mutable, ajout avec push(), fonction est_conforme, parcours avec décomposition, compteurs conformes/défauts et bilan après la boucle. Le code final est correct. La version courte de la fonction, qui retourne directement temperature <= 80.0 && fonctionnelle, a été présentée comme amélioration idiomatique après validation.


## Observations pédagogiques — Jour 010
Les trois exercices sur les structures ont été validés. L'apprenant a produit seul une fonction d'affichage utilisant `&Capteur`, puis une fonction de mise à jour avec `&mut CarteElectronique`. La principale difficulté de l'exercice 2 était l'appel avec `&carte` au lieu de `&mut carte`, ce qui a permis de clarifier les trois rôles de `mut`. Dans l'exercice 3, il a d'abord testé le diagnostic par valeur, puis commenté les réutilisations après transfert et observé que le diagnostic continuait de fonctionner. Il a correctement répondu que la signature `&CarteElectronique` convient si la fonction doit lire sans prendre la propriété. À réactiver : choix du mode de passage et diagnostics de valeur déplacée.


## Observations pédagogiques — Jour 011
L'apprenant a correctement répondu au checkpoint sur `&self`, `&mut self`, `self` et les fonctions associées. Les exercices 1 et 2 ont été validés. Dans l'exercice 3, plusieurs essais ont permis de distinguer une commande de désactivation idempotente d'une bascule booléenne. La méthode finale `desactiver(&mut self)` est correcte. La méthode `archiver(self)` et son appel ont été ajoutés, mais la tentative d'utilisation de l'ancienne variable après le move n'a pas encore été testée. Le Jour 011 est désormais entièrement validé : l'apprenant a compilé le test après `archiver(self)`, observé E0382 (*borrow of moved value*) et compris que la méthode consomme l'instance. Les trois exercices sont validés.


## Validation finale — Jour 011 — 18 décembre 2026
Le test d'ownership a été effectué dans Rust Playground. Après `capteur.archiver()`, l'appel `capteur.afficher()` déclenche E0382 (*borrow of moved value*). Le diagnostic précise que le récepteur `self` de `archiver` déplace la valeur et que `Capteur` n'implémente pas `Copy`. L'apprenant a fourni le message complet et la cause est identifiée. **Jour 011 entièrement validé : exercices 1, 2 et 3.**
