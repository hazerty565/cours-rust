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

## 14 décembre 2026 — Jour 004 : Conditions (`if`, `else if`, `else`)
- Étude des branchements conditionnels avec `if`, `else if` et `else`, de l'enchaînement de plusieurs cas, de l'ordre des conditions et de la combinaison de critères avec `&&` et `||`.
- Distinction travaillée entre plusieurs `if` indépendants, qui peuvent tous exécuter leur bloc, et une chaîne `if / else if / else`, dans laquelle seule la première branche vraie est exécutée.
- Rappel de la négation booléenne avec `!` et de la comparaison avec `false`.
- **Exercice 1 — Seuil de température :** validé. Utilisation de `if temperature > 30` avec un `else` pour afficher un état selon le seuil.
- **Exercice 2 — Diagnostic de supervision :** validé. L'utilisateur a construit une condition regroupant surchauffe ou surpression avec `||`, puis un test de défaut d'alimentation avec `!alimentation_ok`, et un état normal par défaut.
- **Exercice 3 — État d'un système industriel :** validé après plusieurs itérations. Règles finales : arrêt d'urgence si température supérieure à 90 ou pression supérieure à 8 ; batterie faible si moteur actif et batterie inférieure ou égale à 20 ; attention température si température supérieure à 70 ; sinon système normal.
- Découverte importante : une structure `if / else if / else` peut être utilisée comme expression et produire une valeur. Cette valeur a été affectée à `etat_systeme`, puis affichée avec `println!`.
- Une confusion initiale entre `println!` (macro d'affichage) et une expression qui retourne une valeur a été corrigée. Les branches de l'expression conditionnelle ont été remplacées par des chaînes de caractères littérales compatibles.
- **Bilan : Jour 004 validé.**

## 15 décembre 2026 — Jour 005 : Les boucles
- Étude de `loop`, `while`, `for`, des intervalles `..` et `..=`, et des instructions `break` et `continue`.
- Environnement utilisé : Rust Playground.
- **Exercice 1 — Compteur de 1 à 10 :** première tentative avec `1..10`, qui exclut 10. L'utilisateur a corrigé en `1..=10`. Il a ensuite expliqué correctement, avec ses propres mots, que `1..10` parcourt de 1 à 9 tandis que `1..=10` inclut 10. Exercice validé.
- **Exercice 2 — Surveillance de température :** boucle `while` démarrant à 60 °C et augmentant de 5 °C à chaque passage. La boucle et sa condition étaient correctes dès la première tentative. Le message final `ALERTE : température maximale atteinte` avait été oublié, puis ajouté après la boucle. Exercice validé.
- **Exercice 3 — Contrôle de production :** boucle `loop` avec rejet de la pièce 4 et arrêt d'urgence à la pièce 8. Plusieurs itérations ont été nécessaires pour comprendre l'ordre des instructions. Première difficulté : le message de traitement était affiché avant le contrôle de défaut ; il fallait tester la pièce 4 avant l'affichage et utiliser `continue` pour ignorer le reste de cette itération. Deuxième difficulté : le contrôle d'arrêt d'urgence devait être placé avant l'affichage du traitement de la pièce 8. L'utilisateur a demandé une explication supplémentaire, puis a réussi à réorganiser seul son code.
- Compréhension vérifiée : `continue` n'arrête pas la boucle ; il saute le reste de l'itération actuelle et passe à la suivante. `break` quitte immédiatement la boucle.
- **Bilan : Jour 005 validé.** Difficulté principale à consolider : anticiper l'ordre d'exécution et placer les contrôles avant les actions qu'ils doivent empêcher. La syntaxe de `loop`, `while`, `for`, `break` et `continue` est désormais mise en pratique.

## 15 décembre 2026 — Jour 006 : Tableaux (`array`) et collections (`Vec`)
- Étude des tableaux de taille fixe et des vecteurs dynamiques : déclaration, indexation à partir de zéro, `len()`, parcours avec `for`, modification d'un tableau mutable, création d'un `Vec`, ajout avec `push()` et suppression avec `pop()`.
- Exemples contextualisés avec les températures de capteurs et les huit slots matériels d'OpenVisor.
- **Exercice 1 — Températures :** validé. L'utilisateur a affiché la troisième température avec `temperatures[2]`, obtenu le nombre de mesures avec `len()` et parcouru le tableau avec `for`.
- **Exercice 2 — Modification d'un tableau :** validé. L'utilisateur a déclaré le tableau avec `mut`, modifié les indices 0 et 2, puis affiché toutes les températures. Petite amélioration de lisibilité proposée : employer `temperature` au singulier comme variable de boucle plutôt que réutiliser `temperatures`.
- **Exercice 3 — Cartes détectées :** validé. L'utilisateur a créé `vec![1, 2, 5]`, ajouté les slots 6 et 8 avec `push()`, affiché `len()` et parcouru les cartes avec `for`.
- **Expérimentations complémentaires :** l'utilisateur a construit une boucle `for slot in 6..=8` qui ajoute plusieurs éléments avec `push()`. Il a testé `pop()` (retrait du dernier élément), puis `remove(4)` pour supprimer l'élément situé à l'indice 4 (dans son exemple, la valeur/slot 7). Il a ensuite utilisé `insert(2, 3)` et `insert(3, 4)` pour reconstruire une liste ordonnée. Résultat final de l'expérimentation : `[1, 2, 3, 4, 5, 6, 8]`.
- **Questions et notions clarifiées :** `insert(index, valeur)` insère à l'indice indiqué et décale les éléments suivants ; `vec[index] = valeur` remplace sans insérer ; `pop()` retire uniquement le dernier élément ; `remove(index)` retire l'élément à un indice précis. L'utilisateur a d'abord répondu trop rapidement à une question sur `insert(1, 99)`, puis a corrigé son raisonnement après rappel que les indices commencent à zéro.
- **Application OpenVisor :** compréhension acquise du fait que les huit slots physiques sont fixes, même si certains sont vides. Un tableau de huit positions est un modèle pertinent pour conserver l'identité physique des slots. Un `Vec` peut représenter une liste variable de cartes détectées, mais son indice ne doit pas être confondu avec le numéro physique du slot. `Option` (`Some` / `None`) a été aperçu comme solution possible pour représenter un slot occupé ou vide ; ce sujet reste à étudier formellement.
- **Points à consolider :** prendre le temps de lire l'indice demandé ; distinguer position dans le vecteur et numéro de slot matériel ; bien choisir entre `pop()` et `remove()` selon l'élément à supprimer. L'utilisateur a compris ces distinctions au fil des exemples.
- **Bilan : Jour 006 validé — trois exercices réussis, avec expérimentations complémentaires autonomes.**
- Prochaine séance : Jour 007 — Chaînes de caractères (`String` et `&str`).

## 15 décembre 2026 — Jour 007 : Chaînes de caractères (`String` et `&str`)
- Étude de `String` (chaîne possédée, modifiable et allouée dynamiquement) et de `&str` (vue empruntée sur du texte), de la conversion avec `String::from()` et `.to_string()`, de `push()`, `push_str()`, `.len()`, `.contains()`, des emprunts `&` et `&mut`, des slices `&[String]` et du parcours de `Vec<String>`.
- **Exercice 1 — Manipuler une chaîne :** validé. Création d'une `String` mutable, ajout de texte avec `push_str()`, affichage de sa longueur et recherche avec `.contains()`. Distinction entre `push(char)` et `push_str(&str)` comprise.
- **Exercice 2 — Fonctions et emprunts :** validé. Fonction de lecture recevant `&str`, fonction de modification recevant `&mut String`. L'utilisateur a compris que l'emprunt permet de conserver la propriété de la chaîne et que les emprunts immuable et mutable ont lieu successivement.
- **Exercice 3 — Mini gestionnaire de messages :** validé. Création d'un `Vec<String>`, affichage avec `&[String]` et `.iter().enumerate()`, recherche d'un mot-clé avec une boucle `for`, `if` et `return true`, puis ajout d'un message avec `&mut Vec<String>`, `push()` et `.to_string()`. Le programme final ajoute « Développement système avec Rust », affiche les quatre messages et recherche « Rust » avec succès.
- **Difficultés observées :** l'exercice 3 a nécessité plusieurs corrections guidées. Pour la recherche, l'utilisateur évaluait d'abord `.contains()` sans utiliser son résultat, puis retournait `true` dès le premier élément sans vérifier la condition. Après explication du rôle de `if` et du retour anticipé, il a écrit seul une boucle correcte. Pour l'ajout, il a identifié `.push()` mais a dû corriger le placement de `.to_string()`, utiliser le paramètre `message` au lieu d'une chaîne codée en dur, déclarer le vecteur avec `mut` et transmettre les deux arguments attendus.
- **Comparaison complémentaire :** la recherche a aussi été présentée avec `.iter().any(|message| message.contains(mot_cle))`. L'utilisateur a demandé à la réécrire avec une boucle `for`, ce qu'il a réussi après accompagnement.
- **Consolidation :** mini-QCM final réussi avec 3 réponses correctes sur 3, portant sur `&[String]`, la portée de `return true` et la nécessité de `mut` pour modifier le vecteur.
- **Bilan : Jour 007 validé — trois exercices réussis.** La séance a demandé un guidage plus progressif ; les notions ont été intégrées dans le programme final. À réactiver dans les prochaines séances : ownership et emprunts, `String` / `&str`, mutabilité, slices et méthodes d'itérateurs.
- Prochaine séance : Jour 008, conformément au programme de la Phase 1.

## Synchronisation documentaire du dépôt — 15 décembre 2026
- Reconstitution et mise en cohérence des ressources de la Phase 1 à partir des séances réellement consignées dans ce journal.
- Ajout des cours des Jours 003 à 007 et des fichiers d'énoncés séparés pour les Jours 001 à 007.
- Ajout des corrections des Jours 003 à 006 à partir des résultats consignés ; les exemples de code sont identifiés comme solutions de référence lorsqu'ils ne reproduisent pas mot pour mot les tentatives originales.
- Conservation des corrections existantes des Jours 001 et 002.
- Le Jour 007 est désormais documenté et validé après réalisation des trois exercices ; sa correction complète est disponible dans `phases/01-fondations/corrections/jour-007-correction.md`.
- Réorganisation des conventions : le cours, les énoncés et les corrections sont trois fichiers distincts. Chaque cours se termine par une pause obligatoire demandant si l'apprenant a des questions avant de présenter les exercices.
- Les exemples en langage naturel et le pseudo-code sont privilégiés lorsqu'ils facilitent la compréhension, notamment pour expliquer `for` et `while`.


## 16 décembre 2026 — Jour 008 : Fonctions, paramètres et valeurs de retour
- Étude des déclarations de fonctions avec `fn`, des paramètres typés, des arguments transmis à l'appel, des types de retour avec `->`, de l'expression finale sans point-virgule et de l'utilisation de `return`.
- Travail sur la distinction entre calcul/prise de décision et affichage : une fonction peut retourner une valeur, tandis que `main` ou une fonction dédiée décide de l'afficher.
- Environnement utilisé : Rust Playground.
- **Exercice 1 — Saluer plusieurs personnes :** validé. L'apprenant a d'abord écrit une fonction correcte mais ne l'a appelée qu'une fois. Il a ensuite ajouté trois variables `&str` et trois appels avec des prénoms différents. **Exercice 1 validé.**
- **Exercice 2 — Calculer puis afficher :** validé. Première version : les fonctions retournaient bien les résultats mais effectuaient aussi l'affichage et les résultats n'étaient pas récupérés dans `main`. Après clarification, l'apprenant a séparé `additionner`, `multiplier` et une fonction d'affichage, stocké les valeurs retournées et réutilisé les deux variables d'entrée. Résultats corrects : 40 et 375. La convention de nommage recommandée est `afficher` en `snake_case` plutôt que `Afficher`. **Exercice 2 validé.**
- **Exercice 3 — Contrôle qualité industriel :** validé après plusieurs tentatives guidées. L'apprenant a choisi spontanément un tableau de tuples et une boucle `for` pour tester quatre pièces. La principale difficulté a été de transmettre les trois informations du tuple à une fonction attendant trois paramètres. Après explication de la décomposition, il a écrit `for (id, temperature, fonctionnelle) in pieces`, puis l'appel `verifier_piece(id, temperature, fonctionnelle)`. Il a corrigé une comparaison initialement inversée et ajouté le contrôle `fonctionnelle` avec `&&`. La fonction finale retourne `temperature <= 80.0 && fonctionnelle`. Les quatre états affichés sont corrects : pièce 1 acceptée, pièce 2 rejetée, pièce 3 rejetée, pièce 4 acceptée.
- **Compétences démontrées :** déclarer et appeler des fonctions ; transmettre plusieurs arguments typés ; retourner un `i32` et un `bool` ; récupérer une valeur retournée ; distinguer affichage et calcul ; utiliser `&&` ; parcourir un tableau de tuples, décomposer les tuples et transmettre les valeurs à une fonction ; exploiter un booléen dans `if / else`.
- **Points à réactiver :** paramètres et arguments, décomposition de tuples dans une boucle, portée des variables, expression finale et point-virgule, séparation des responsabilités et conventions de nommage Rust. Le paramètre `id` est conservé dans la signature demandée mais n'est pas utilisé dans le corps de `verifier_piece`, ce qui peut générer un avertissement.
- **Bilan : Jour 008 validé — trois exercices réussis.** La difficulté de transmission des données a été résolue par l'apprenant avec un guidage progressif ; prévoir des rappels espacés.
- Prochaine séance : Jour 009, conformément au programme de la Phase 1.

## Synchronisation documentaire du dépôt — 16 décembre 2026
- Ajout des trois fichiers distincts du Jour 008 : cours, énoncés et correction.
- Mise à jour de l'index de la Phase 1 et du README principal pour inclure le Jour 008.
- Mise à jour de `docs/PROGRESSION.md` : huit cours validés, Jour 008 comme dernier cours validé et Jour 009 comme prochaine séance.
- Ajout des compétences démontrées et des difficultés pédagogiques observées, sans considérer les notions à réactiver comme définitivement automatisées.


## 17 décembre 2026 — Jour 009 : Tuples, tableaux et vecteurs de tuples
- Étude des tuples, de leur accès par position, de la décomposition (*destructuring*), des tableaux et Vec contenant des tuples, du parcours avec for, des conditions composées, des fonctions booléennes et des compteurs.
- Environnement utilisé : Rust Playground.
- **Exercice 1 — Une machine :** validé. L'apprenant a d'abord proposé un tableau contenant un tuple et une boucle, solution fonctionnelle mais plus complexe que nécessaire pour une seule machine. Il a ensuite écrit un tuple unique, l'a décomposé en id, temperature et fonctionnelle, puis a affiché les trois valeurs.
- **Exercice 2 — Parc de cinq machines :** validé. L'apprenant a d'abord essayé de décomposer le tableau comme un tuple unique. Après accompagnement, il a placé la décomposition dans la boucle for. La condition d'alerte utilise temperature > 80.0 || !fonctionnelle. Une erreur de comparaison entre flottant et entier a été corrigée avec le suffixe décimal .0. L'apprenant a remarqué que 80. est également une notation flottante valide.
- **Exercice 3 — Supervision d'un parc dynamique :** validé. Création d'un Vec mutable de trois tuples, ajout de la quatrième machine avec push(), fonction est_conforme(temperature: f64, fonctionnelle: bool) -> bool, deux compteurs mutables, parcours et décomposition dans la boucle, affichage de OK/DEFAUT et bilan après la boucle. Résultat confirmé : deux machines conformes et deux en défaut.
- **Amélioration idiomatique :** après validation, la fonction est_conforme a été simplifiée en retournant directement temperature <= 80.0 && fonctionnelle. Le code initial avec if/else était correct ; la simplification évite seulement une structure conditionnelle redondante.
- **Compétences démontrées :** tuple, décomposition, tableau et Vec de tuples, push(), for, conditions || et !, fonction booléenne, compteurs et affichage d'un bilan après une boucle.
- **Points à réactiver :** distinguer tuple et collection ; décomposer chaque élément dans la boucle ; comparer des flottants avec des flottants ; se rappeler où placer les compteurs et le bilan.
- **Aperçu seulement :** struct a été présentée pour montrer l'intérêt de champs nommés, mais n'a pas été enseignée ni évaluée.
- **Bilan : Jour 009 validé — trois exercices réussis.** Prochaine séance : Jour 010, conformément au programme de la Phase 1.

## Synchronisation documentaire du dépôt — 17 décembre 2026
- Création des trois artefacts du Jour 009 : cours, énoncés et correction.
- Mise à jour de l'index de la Phase 1 et du README principal.
- Mise à jour de la progression : neuf cours validés, Jour 009 comme dernier cours validé et Jour 010 comme prochaine séance.
- La Phase 1 reste en cours. Aucun projet de phase, QCM de phase ou jalon ultérieur n'a été marqué comme validé.


## 17 décembre 2026 — Jour 010 : Structures (`struct`), emprunts et ownership
- Étude des structures comme types personnalisés composés de champs nommés et typés ; création d'instances, accès aux champs avec la notation pointée et affichage avec `#[derive(Debug)]` / `{:#?}`.
- Travail sur les trois modes de transmission à une fonction : par référence immuable (`&T`), par référence mutable (`&mut T`) et par valeur (`T`).
- **Exercice 1 — Afficher un capteur :** validé. Création de `Capteur` avec identifiant, température et état actif. Fonction d'affichage recevant `&Capteur`, affichage des champs et de la structure avec Debug. Le code final est correct.
- **Exercice 2 — Mettre à jour une carte :** validé. Création de `CarteElectronique` avec numéro de slot, température et état de connexion. Fonction de lecture avec `&CarteElectronique` et fonction de mise à jour avec `&mut CarteElectronique`. L'appel a été corrigé de `&carte` vers `&mut carte`. L'utilisateur a correctement distingué la mutabilité de la liaison (`let mut carte`), le type de paramètre (`&mut CarteElectronique`) et la création de l'emprunt à l'appel (`&mut carte`).
- **Exercice 3 — Diagnostiquer deux cartes :** validé. Deux instances distinctes ont été créées et affichées par emprunt. La fonction de diagnostic a été déclarée avec un paramètre par valeur (`CarteElectronique`) et appelée sans `&`, ce qui transfère la propriété. L'utilisateur a constaté que les diagnostics fonctionnaient après avoir commenté les réutilisations des variables déplacées. Il a ensuite correctement identifié `&CarteElectronique` comme signature à employer si le diagnostic doit seulement lire la carte sans en prendre la propriété. La variante empruntée a été identifiée conceptuellement ; le programme final testé était la version par valeur.
- **Compétences démontrées :** définir et instancier une structure ; lire ses champs ; utiliser `Debug` ; écrire des fonctions qui empruntent ou modifient une structure ; comprendre le rôle de `mut` ; reconnaître un transfert de propriété et l'impossibilité de réutiliser une valeur déplacée.
- **Points à réactiver :** distinguer précisément les trois formes de passage ; lire les diagnostics du compilateur liés à une valeur déplacée (E0382) ; ne pas confondre le paramètre de fonction et la mutabilité de la variable appelante. Les notions d'ownership et d'emprunt devront être approfondies avec les structures contenant des données non-Copy, notamment `String` et les collections.
- **Bilan : Jour 010 validé — trois exercices réussis.** Prochaine séance : Jour 011, conformément au programme de la Phase 1.

## Synchronisation documentaire du dépôt — 17 décembre 2026
- Ajout des trois fichiers du Jour 010 : cours, énoncés des exercices et correction.
- Mise à jour de l'index de la Phase 1 et du README principal.
- Mise à jour de la progression : dix cours validés ; Jour 010 comme dernier cours validé et Jour 011 comme prochaine séance.
- La Phase 1 reste en cours. Aucun projet de phase ni QCM de phase n'a été marqué comme validé.


## 18 décembre 2026 — Jour 011 : `impl`, méthodes et récepteur `self`
- Étude de `impl Type`, des fonctions associées et des méthodes, de la différence entre les appels `Type::fonction()` et `instance.methode()`, ainsi que de `Self`.
- Travail sur les trois formes de récepteur : `&self` pour consulter, `&mut self` pour modifier et `self` pour prendre possession de l'instance.
- Exemples contextualisés avec une structure `Capteur` contenant `numero: u32`, `temperature: f32` et `actif: bool`.
- **Checkpoint de compréhension :** réponses correctes sur la distinction entre `&self` et `&mut self`, le transfert de propriété avec `self`, et la fonction associée `nouvelle()` appelée avec `Capteur::nouvelle(3)`.
- **Exercice 1 — Construire et consulter un capteur :** validé. L'apprenant a créé `Capteur`, la fonction associée `nouvelle(numero) -> Self` et la méthode `afficher(&self)`. Il a créé une instance avec `Capteur::nouvelle(3)`, puis l'a affichée.
- **Exercice 2 — Modifier et protéger le capteur :** validé. La méthode `modifier_temperature(&mut self, temperature: f32)` vérifie que la valeur est comprise entre -40.0 et 125.0 inclus. L'essai avec -50.0 a montré que l'affectation n'a pas lieu et que la température précédente (20 °C) est conservée.
- **Exercice 3 — Cycle de vie :** la méthode `desactiver(&mut self)` a été corrigée et finalement écrite correctement. Elle impose `self.actif = false` lorsque le capteur est actif et signale le cas où il est déjà désactivé. L'apprenant a compris pourquoi `!self.actif` serait une bascule et non une commande de désactivation idempotente.
- **Manipulation ownership :** l'apprenant a ajouté correctement `archiver(self)` et l'appel `capteur.archiver()` dans `main`. Le test consistant à réutiliser `capteur` après cet appel pour observer l'erreur de valeur déplacée reste à effectuer ; cette dernière manipulation n'est donc pas encore validée.
- **Compétences démontrées :** associer des méthodes à une structure, construire une instance avec une fonction associée, consulter et modifier l'instance, appliquer une règle métier avant affectation et concevoir une commande idempotente.
- **Bilan provisoire :** exercices 1 et 2 validés ; comportement de désactivation validé ; dernière observation du move après `archiver(self)` en attente. Le Jour 011 ne sera déclaré entièrement validé qu'après cette vérification.
- Prochaine étape : ajouter temporairement `capteur.afficher()` après `capteur.archiver()`, compiler et interpréter le diagnostic du compilateur.

## Synchronisation documentaire du dépôt — 18 décembre 2026
- Ajout des trois fichiers du Jour 011 : cours, énoncés des exercices et correction/bilan provisoire.
- Mise à jour de l'index de la Phase 1, du README principal et de la progression personnelle.
- Le statut reste volontairement « en cours » tant que le test d'utilisation après move n'a pas été observé.
