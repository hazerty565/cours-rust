# Jour 008 — Fonctions : paramètres, arguments et valeurs de retour

- **Phase :** 1 — Fondations
- **Prérequis :** Jours 001 à 007
- **Durée :** 20 à 30 minutes
- **Environnement :** [Rust Playground](https://play.rust-lang.org/)

## Objectifs pédagogiques

À la fin de cette séance, savoir :
- déclarer une fonction avec `fn` ;
- définir des paramètres typés et transmettre des arguments lors d'un appel ;
- déclarer un type de retour avec `->` ;
- distinguer une expression d'une instruction terminée par un point-virgule ;
- retourner une valeur avec l'expression finale ou avec `return` ;
- séparer le calcul, la décision et l'affichage dans des fonctions distinctes.

## 1. Pourquoi créer des fonctions ?

Une fonction regroupe une tâche précise sous un nom. Au lieu de recopier plusieurs fois les mêmes instructions, on écrit la tâche une fois et on l'appelle chaque fois que nécessaire.

Exemple : une fonction qui salue une personne.

```rust
fn saluer() {
    println!("Bonjour !");
}

fn main() {
    saluer();
    saluer();
}
```

- `fn` indique la déclaration d'une fonction.
- `saluer` est son nom.
- Les parenthèses contiennent les paramètres éventuels.
- Les accolades délimitent le corps de la fonction.
- `main` est le point d'entrée du programme ; elle appelle ici `saluer` deux fois.

Une fonction peut appeler une autre fonction. Cela permet de découper un programme en tâches plus petites et plus faciles à comprendre.

## 2. Paramètres et arguments

Une fonction peut recevoir des informations pour adapter son travail.

```rust
fn saluer(nom: &str) {
    println!("Bonjour {} !", nom);
}

fn main() {
    saluer("Julien");
    saluer("Albert");
}
```

Dans la déclaration, `nom: &str` est un **paramètre** : il précise le nom et le type de la donnée attendue. Lors de l'appel, `"Julien"` et `"Albert"` sont des **arguments** : ce sont les valeurs réellement transmises.

Une fonction peut recevoir plusieurs paramètres :

```rust
fn afficher_temperature(capteur: &str, temperature: f32) {
    println!("{} : {} °C", capteur, temperature);
}

fn main() {
    afficher_temperature("Cuve A", 65.5);
}
```

L'ordre et les types des arguments doivent correspondre à ceux des paramètres déclarés.

## 3. Retourner une valeur avec `->`

Jusqu'ici, les fonctions affichaient directement un message. Mais une fonction peut aussi calculer une valeur et la transmettre à son appelant.

```rust
fn additionner(a: i32, b: i32) -> i32 {
    a + b
}

fn main() {
    let resultat = additionner(15, 25);
    println!("Résultat : {}", resultat);
}
```

- `-> i32` annonce que la fonction retourne un entier de type `i32`.
- `a + b` est l'expression finale du bloc : sa valeur devient le résultat de la fonction.
- L'appelant récupère ce résultat dans `resultat`.

Le type annoncé après `->` doit correspondre au type de la valeur retournée.

## 4. Expression, instruction et point-virgule

C'est une distinction essentielle en Rust.

Une **expression** produit une valeur. Une **instruction** réalise une action et ne fournit pas cette valeur au bloc appelant.

```rust
fn additionner(a: i32, b: i32) -> i32 {
    a + b
}
```

La dernière ligne n'a pas de point-virgule : `a + b` est l'expression finale et fournit le résultat.

Avec un point-virgule :

```rust
fn additionner(a: i32, b: i32) -> i32 {
    a + b;
}
```

Cette version ne convient pas : le point-virgule transforme l'expression en instruction et le bloc ne retourne plus le `i32` attendu. Le compilateur signale alors une incompatibilité de type (le bloc sans valeur renvoie `()`, appelé *unit*).

Règle pratique : dans une fonction qui doit retourner une valeur, l'expression finale est souvent écrite sans point-virgule.

## 5. Utiliser `return`

Le mot-clé `return` permet de retourner une valeur explicitement et de quitter immédiatement la fonction.

```rust
fn verifier_age(age: u8) -> bool {
    if age >= 18 {
        return true;
    }

    false
}
```

Ici, si l'âge est supérieur ou égal à 18, `return true` termine immédiatement la fonction. Sinon, l'expression finale `false` fournit le résultat.

Pour un simple choix booléen, on peut aussi écrire directement une expression de comparaison :

```rust
fn est_majeur(age: u8) -> bool {
    age >= 18
}
```

Il n'est pas nécessaire d'ajouter un `if / else` lorsque la condition elle-même produit déjà le booléen voulu.

## 6. Combiner les fonctions et les conditions

Une fonction peut utiliser les notions déjà étudiées : paramètres, types, comparaisons et opérateurs logiques.

```rust
fn temperature_autorisee(temperature: f32) -> bool {
    temperature <= 80.0
}

fn main() {
    let temperature = 75.0;
    let autorisee = temperature_autorisee(temperature);

    if autorisee {
        println!("Température acceptable");
    } else {
        println!("Température trop élevée");
    }
}
```

La fonction décide si la température respecte le seuil. `main` utilise le booléen retourné pour choisir le message.

Pour combiner deux conditions, l'opérateur `&&` signifie ET : les deux conditions doivent être vraies.

```rust
fn piece_acceptee(temperature: f32, fonctionnelle: bool) -> bool {
    temperature <= 80.0 && fonctionnelle
}
```

La fonction retourne `true` uniquement si la température est au plus égale à 80 °C **et** si la pièce est fonctionnelle.

## 7. Séparer les responsabilités

Dans un programme lisible, chaque fonction doit avoir une responsabilité claire :
- une fonction calcule ;
- une fonction vérifie une règle ;
- une fonction affiche un résultat ;
- `main` organise les appels.

Par exemple, une fonction de calcul n'a pas besoin d'afficher elle-même le résultat. Elle peut retourner un nombre ; l'appelant choisit ensuite quoi en faire.

Cette séparation rend les fonctions réutilisables : le résultat d'un calcul peut être affiché, comparé, enregistré ou transmis à une autre fonction.

## 8. Erreurs fréquentes

- Oublier un argument lors de l'appel d'une fonction.
- Transmettre un seul tuple alors que la fonction attend plusieurs arguments distincts.
- Confondre le nom d'un paramètre dans la déclaration et la valeur argument lors de l'appel.
- Oublier le type de retour après `->`.
- Ajouter un point-virgule à l'expression finale qui devait fournir le résultat.
- Afficher dans une fonction alors que l'objectif est de retourner une valeur.
- Déclarer une variable dans un bloc intérieur puis essayer de l'utiliser en dehors de ce bloc : une variable n'est accessible que dans sa portée (*scope*).
- Utiliser `=` au lieu de `==` pour comparer ; pour un booléen, on peut souvent écrire directement `if resultat`.

## 9. Environnement et critères de réussite

Utiliser [Rust Playground](https://play.rust-lang.org/) pour les fonctions autonomes de cette séance.

La séance est réussie si l'apprenant sait écrire une fonction avec paramètres et retour, l'appeler avec les bons arguments, récupérer le résultat, et expliquer pourquoi l'expression finale ne porte pas de point-virgule.

## 10. Avant les exercices

Les trois énoncés sont conservés séparément dans `../exercices/jour-008-exercices.md`.

**Pause obligatoire :** as-tu des questions sur les fonctions, les paramètres, les arguments, le retour `->` ou la différence entre expression et instruction ? Souhaites-tu que je réexplique un point ou que je donne un autre exemple ?
