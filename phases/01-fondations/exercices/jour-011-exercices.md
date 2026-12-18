# Jour 011 — Énoncés des exercices

Contexte commun : un capteur intégré à une carte électronique d'un système de supervision. Environnement conseillé : Rust Playground.

Les exercices sont à réaliser après le cours et après le temps réservé aux questions.

## Exercice 1 — Facile : construire et consulter un capteur

Créer une structure :

```rust
struct Capteur {
    numero: u32,
    temperature: f32,
    actif: bool,
}
```

Dans un bloc `impl Capteur` :

1. Écrire une fonction associée `nouvelle(numero: u32) -> Self`.
2. Initialiser la température à `20.0` et l'état `actif` à `false`.
3. Écrire une méthode `afficher(&self)` qui affiche les trois champs.
4. Dans `main`, créer le capteur numéro 3 avec `Capteur::nouvelle(3)`, puis afficher ses informations.

**Compétences visées :** `struct`, `impl`, fonction associée, `Self`, `::`, méthode et `&self`.

## Exercice 2 — Moyen : piloter et protéger le capteur

Reprendre le capteur de l'exercice 1 et ajouter :

1. `activer(&mut self)` : passer l'état actif à `true`.
2. `modifier_temperature(&mut self, temperature: f32)` : accepter uniquement les températures comprises entre `-40.0` et `125.0`, bornes incluses. Si la valeur est invalide, afficher un message et conserver l'ancienne température.
3. Dans `main`, activer le capteur, lui transmettre une température valide, puis afficher son état.

Tester aussi une température invalide, par exemple `-50.0`, et vérifier que la valeur précédente n'est pas remplacée.

**Compétences visées :** `&mut self`, conditions composées avec `&&`, validation d'une donnée avant affectation.

## Exercice 3 — Difficile : cycle de vie et ownership

Ajouter deux méthodes :

1. `desactiver(&mut self)` : si le capteur est actif, le désactiver en affectant `false`. S'il est déjà désactivé, afficher qu'il l'est déjà. La méthode ne doit jamais réactiver le capteur.
2. `archiver(self)` : afficher que le capteur est archivé. Le récepteur `self` doit consommer l'instance.

Dans `main` :

1. Activer le capteur.
2. Le désactiver.
3. Le désactiver une deuxième fois et vérifier que son état reste `false`.
4. Afficher ses informations.
5. Appeler `capteur.archiver()`.
6. Essayer ensuite d'appeler `capteur.afficher()` et observer l'erreur de compilation liée à la valeur déplacée.

**Questions de compréhension :**
- Pourquoi `desactiver` doit-elle affecter `false` plutôt qu'inverser le booléen ?
- Pourquoi `archiver(self)` empêche-t-elle de réutiliser l'ancienne variable ?
- Quel récepteur choisir pour une méthode qui doit seulement consulter le capteur ?

**Compétences visées :** cycle de vie d'une instance, idempotence, choix du récepteur, ownership et lecture d'un diagnostic de move.

