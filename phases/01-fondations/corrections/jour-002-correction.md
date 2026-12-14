# Jour 002 — Corrections

Cette correction consigne les tentatives réellement réalisées et les ajustements discutés pendant la séance.

## Exercice 1 — Mon profil avec des variables

### Code proposé par l'apprenant

```rust
let nom = "Alex";
let age: u8 = 30;
let size: f32 = 1.75;
let learn = true;
println!("=== Mon profil ===");
println!("Nom : {}",nom);
println!("Age : {}",age);
println!("taille : {}",size);
println!("Apprendre Rust : {}",learn);
println!("==================");
```

### Bilan

Exercice validé. Les quatre valeurs sont déclarées et affichées. Rust infère correctement le type de `nom` (une référence de chaîne littérale, `&str`) et celui de `learn` (`bool`). Les annotations explicites `u8` et `f32` sont correctes.

Améliorations de style proposées :
- préférer des noms explicites en `snake_case`, par exemple `taille` et `apprend_rust` ;
- respecter les espaces conventionnels autour des arguments de macro ;
- harmoniser les libellés affichés.

Ces améliorations ne remettent pas en cause la validité de l'exercice.

## Exercice 2 — Modifier une variable

### Première tentative

```rust
fn main() {
    let mut temperature: u8 = 20;
    println!("Température initiale : {}", temperature);
    temperature = 25.5;
    println!("Nouvelle température : {}", temperature);
}
```

La déclaration mutable est correcte, mais l'affectation est incompatible : `u8` est un entier non signé, alors que `25.5` est un nombre décimal.

### Correction

```rust
fn main() {
    let mut temperature: f32 = 20.0;

    println!("Température initiale : {}", temperature);
    temperature = 25.5;
    println!("Nouvelle température : {}", temperature);
}
```

L'apprenant a repris le code corrigé et a compris que `mut` autorise la réaffectation, tandis que le type `f32` permet de représenter les valeurs décimales demandées.

**Exercice validé après correction.**

## Exercice 3 — Petit système de supervision

### Code proposé par l'apprenant

```rust
fn main() {
    let mut temperature: f32 = 22.5;
    let pression: f32 = 1.8;
    let mut moteur_actif: bool = true;
    let nombre_capteurs: u8 = 4;

    println!("temperature initiale : {}", temperature);
    println!("pression initiale : {}", pression);
    println!("moteur initiale : {}", moteur_actif);
    println!("nombre de capteur initiales : {}", nombre_capteurs);

    temperature = 28.5;
    moteur_actif = false;

    println!("temperature nouvel état : {}", temperature);
    println!("pression nouvelle etat : {}", pression);
    println!("moteur nouvel état : {}", moteur_actif);
    println!("nombre de capteur nouvel état : {}", nombre_capteurs);
}
```

### Bilan

Exercice validé. Le programme déclare correctement les quatre variables, affiche leur état initial, modifie la température et désactive le moteur, puis affiche le nouvel état.

Le choix de mutabilité est correct :
- `temperature` est mutable, car elle passe de 22.5 à 28.5 ;
- `moteur_actif` est mutable, car il passe de `true` à `false` ;
- `pression` reste immuable ;
- `nombre_capteurs` reste immuable.

Une version de présentation plus lisible peut regrouper les sorties sous des titres et harmoniser les libellés. Ce sont des améliorations de style, pas des corrections de logique.

## Bilan pédagogique

- Exercice 1 : validé.
- Exercice 2 : validé après correction du type `u8` vers `f32`.
- Exercice 3 : validé.
- **Jour 002 : validé le 14 décembre 2026.**

Notions travaillées : déclaration avec `let`, mutabilité avec `mut`, inférence et annotation de type, entiers, flottants, booléens, constantes, affichage de variables et incompatibilité de types.
