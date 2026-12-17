# Jour 010 — Énoncés des exercices

Les exercices utilisent un contexte de cartes électroniques dans un rack industriel. Environnement conseillé : Rust Playground.

## Exercice 1 — Facile : afficher une carte

Créer une structure `Capteur` ou `CarteElectronique` avec trois champs adaptés au contexte :
- un identifiant ou numéro de slot ;
- une température ;
- un état booléen.

Ajouter `#[derive(Debug)]`, créer une instance et écrire une fonction qui reçoit une référence immuable pour afficher ses champs et sa représentation Debug.

**Compétences visées :** structure, instance, champs, `Debug`, `&T`.

## Exercice 2 — Moyen : mettre à jour une carte

Créer une structure `CarteElectronique` avec :
- `numero_slot: u32` ;
- `temperature: f32` ;
- `connectee: bool`.

Écrire :
- une fonction `afficher_carte` qui reçoit `&CarteElectronique` ;
- une fonction `mettre_a_jour_temperature` qui reçoit `&mut CarteElectronique` et fixe la température à 42.0.

Dans `main`, créer une carte mutable, l'afficher avant et après la mise à jour.

**Compétences visées :** emprunt immuable, emprunt mutable, `let mut`, `&mut`.

## Exercice 3 — Difficile : diagnostiquer plusieurs cartes et observer le move

Créer deux instances de `CarteElectronique`, avec des numéros de slot distincts, des températures différentes et des états de connexion différents.

Écrire :
- `afficher_carte(carte: &CarteElectronique)`, qui consulte et affiche une carte ;
- `diagnostiquer_carte(carte: CarteElectronique)`, qui reçoit la carte par valeur et affiche ses informations ainsi qu'un diagnostic selon `connectee`.

Dans `main` :
1. Afficher les deux cartes par emprunt.
2. Transmettre chacune à `diagnostiquer_carte` par valeur.
3. Essayer de réutiliser les variables après leur transfert et observer l'erreur du compilateur.
4. Commenter les réutilisations après le transfert pour obtenir un programme fonctionnel.

Question de compréhension : si la fonction doit seulement lire la carte et que `main` doit continuer à l'utiliser, quelle signature faut-il choisir ?

**Compétences visées :** ownership, transfert de propriété (*move*), emprunt immuable et lecture d'une erreur de compilation.

