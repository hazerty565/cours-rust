# Jour 002 — Variables et types de données

- **Phase :** 1 — Fondations
- **Prérequis :** Jour 001 — Découvrir Rust et son cycle de compilation
- **Durée estimée :** 20 à 30 minutes
- **Environnement :** [Rust Playground](https://play.rust-lang.org/)

## Objectifs pédagogiques

À la fin de cette séance, savoir :
- déclarer une variable avec `let` ;
- distinguer une variable immuable d'une variable mutable avec `mut` ;
- reconnaître les types de base `u8`, `i32`, `f32`, `f64`, `bool` et `char` ;
- annoter explicitement le type d'une variable ;
- déclarer une constante avec `const` ;
- afficher des variables avec `println!` et les espaces réservés `{}`.

## 1. Déclarer une variable

Le mot-clé `let` permet de déclarer une variable :

```rust
fn main() {
    let age = 30;
    println!("J'ai {} ans.", age);
}
```

Rust peut généralement déduire le type à partir de la valeur et du contexte. Pour un entier sans autre indication, le type par défaut est généralement `i32`.

## 2. Immutabilité et mutabilité

Une variable déclarée avec `let` est immuable par défaut : sa valeur ne peut pas être réaffectée.

```rust
let age = 30;
// age = 31; // erreur : variable immuable
```

Pour autoriser une réaffectation, ajouter `mut` :

```rust
let mut age = 30;
age = 31;
println!("Âge : {}", age);
```

Privilégier `let` par défaut et n'utiliser `mut` que lorsqu'une modification est nécessaire. Cette règle rend les changements d'état plus explicites.

## 3. Les types numériques

### Entiers

Les entiers signés commencent par `i` et peuvent être négatifs ou positifs. Les entiers non signés commencent par `u` et ne représentent pas de valeurs négatives.

| Type | Taille | Valeurs |
|---|---:|---|
| `i8` | 8 bits | -128 à 127 |
| `i16` | 16 bits | -32 768 à 32 767 |
| `i32` | 32 bits | entier signé 32 bits |
| `i64` | 64 bits | entier signé 64 bits |
| `u8` | 8 bits | 0 à 255 |
| `u16` | 16 bits | 0 à 65 535 |
| `u32` | 32 bits | entier non signé 32 bits |
| `u64` | 64 bits | entier non signé 64 bits |
| `usize` | dépend de la plateforme | entier non signé utilisé notamment pour les tailles et indices |

Exemple :

```rust
let temperature_entier: i32 = -5;
let nombre_capteurs: u8 = 4;
```

Choisir un type doit tenir compte des valeurs possibles et des opérations prévues, pas seulement de la valeur actuelle.

### Nombres à virgule flottante

- `f32` : flottant de précision simple.
- `f64` : flottant de précision double ; c'est le type flottant par défaut lorsque le contexte ne précise pas autrement.

```rust
let temperature: f32 = 21.5;
let mesure: f64 = 19.99;
```

Les littéraux décimaux Rust utilisent un point.

## 4. Booléens et caractères

Un booléen (`bool`) possède deux valeurs : `true` et `false`.

```rust
let moteur_actif: bool = true;
let alarme_active: bool = false;
```

Le type `char` représente une valeur Unicode unique et s'écrit avec des apostrophes simples :

```rust
let initiale: char = 'A';
let symbole: char = '€';
```

Ne pas confondre `'A'` (un `char`) et `"A"` (une chaîne de caractères).

## 5. Annotation et inférence de type

On peut laisser Rust inférer le type :

```rust
let age = 30;
```

Ou l'indiquer explicitement avec `:` :

```rust
let age: u8 = 30;
let temperature: f32 = 18.5;
let actif: bool = true;
```

La forme générale est :

```rust
let nom_variable: Type = valeur;
```

Une affectation ultérieure doit respecter le type déclaré. Une variable `u8` ne peut pas recevoir directement `25.5`, car ce littéral décimal est un flottant. Il faut choisir un type adapté, par exemple `f32`, dès la déclaration.

## 6. Constantes

Une constante se déclare avec `const`. Son type doit toujours être indiqué et sa valeur ne peut pas être modifiée.

```rust
const TAUX_TVA: f64 = 0.20;

fn main() {
    let prix: f64 = 100.0;
    let prix_ttc = prix * (1.0 + TAUX_TVA);
    println!("Prix TTC : {}", prix_ttc);
}
```

Par convention, les noms de constantes utilisent des majuscules et des underscores. Une constante doit être initialisée avec une expression constante connue à la compilation.

## 7. Afficher plusieurs variables

Les accolades `{}` dans une chaîne de format sont remplacées par les valeurs fournies, dans l'ordre :

```rust
fn main() {
    let nom = "Alex";
    let age = 30;
    let actif = true;

    println!("Nom : {}, âge : {}, actif : {}", nom, age, actif);
}
```

## 8. Erreurs fréquentes

- Réaffecter une variable immuable : ajouter `mut` si la modification est voulue.
- Affecter une valeur incompatible avec le type déclaré : choisir le type approprié ou effectuer une conversion explicite lorsque cela a du sens.
- Utiliser un entier non signé pour une valeur qui peut être négative : choisir un type signé.
- Oublier l'annotation de type d'une constante : `const` exige un type explicite.

## 9. Exercices

Réaliser les exercices dans Rust Playground. Les corrections détaillées sont conservées dans le fichier de corrections après les tentatives.

### Exercice 1 — Mon profil avec des variables (simple)

Déclarer quatre variables :
- `nom` : une chaîne contenant un prénom ;
- `age` : un entier non signé (`u8`) ;
- `taille` : un nombre décimal (`f32`) ;
- `apprend_rust` : un booléen (`bool`).

Afficher les quatre informations avec `println!`.

Exemple de sortie :

```text
=== Mon profil ===
Nom : Alex
Age : 30
Taille : 1.75
Apprend Rust : true
==================
```

**Réussite :** les quatre variables sont déclarées avec les types demandés, les valeurs sont affichées et le programme compile.

### Exercice 2 — Modifier une variable (moyen)

Déclarer une variable `temperature` de type `f32`, initialisée à `20.0`. Afficher sa valeur, la modifier à `25.5`, puis afficher la nouvelle valeur.

**Réussite :** utiliser `mut` et conserver le même type lors de la réaffectation.

### Exercice 3 — Petit système de supervision (difficile)

Déclarer les variables suivantes :

| Variable | Type | Valeur initiale |
|---|---|---:|
| `temperature` | `f32` | 22.5 |
| `pression` | `f32` | 1.8 |
| `moteur_actif` | `bool` | `true` |
| `nombre_capteurs` | `u8` | 4 |

Afficher l'état initial, modifier la température à `28.5`, désactiver le moteur avec `false`, puis afficher le nouvel état.

Répondre également à la question : quelles variables doivent être déclarées avec `mut`, et pourquoi ?

**Réussite :** le programme compile, les états initial et final sont affichés, et le choix des variables mutables est expliqué.

## Critères de validation du cours

La séance est validée lorsque l'apprenant sait :
- déclarer des variables avec `let` ;
- expliquer l'immuabilité par défaut et utiliser `mut` ;
- choisir et annoter les types de base abordés ;
- reconnaître une incompatibilité de type lors d'une affectation ;
- afficher les valeurs avec `println!` et `{}` ;
- distinguer une variable d'une constante.## Pause avant les exercices

Les trois énoncés sont conservés séparément dans `../exercices/jour-002-exercices.md`.

**Pause obligatoire :** as-tu des questions sur les notions de ce cours ? Souhaites-tu une explication ou un exemple supplémentaire ? Les exercices ne seront proposés qu'après cette étape, lorsque tu seras prêt.

## Critères de validation du cours

La séance est validée lorsque l'apprenant sait :
- déclarer des variables avec `let` ;
- expliquer l'immuabilité par défaut et utiliser `mut` ;
- choisir et annoter les types de base abordés ;
- reconnaître une incompatibilité de type lors d'une affectation ;
- afficher les valeurs avec `println!` et `{}` ;
- distinguer une variable d'une constante.
