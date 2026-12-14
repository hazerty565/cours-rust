# Jour 001 — Corrections

Cette correction a été rédigée après les tentatives et la discussion avec l'apprenant.

## Exercice 1 — Afficher trois lignes

Deux solutions sont acceptées.

### Solution avec plusieurs appels

```rust
fn main() {
    println!("Bonjour !");
    println!("Je commence à apprendre Rust.");
    println!("Mon premier programme fonctionne.");
}
```

Chaque appel à `println!` affiche son texte puis ajoute automatiquement un retour à la ligne.

### Solution avec `\n`

```rust
fn main() {
    println!("Bonjour !\nJe commence à apprendre Rust.\nMon premier programme fonctionne.");
}
```

Dans une chaîne de caractères, `\n` représente un retour à la ligne.

Les deux solutions produisent le même affichage. La première facilite la modification indépendante de chaque ligne ; la seconde rassemble le texte dans une seule chaîne.

## Exercice 2 — Expliquer le programme

Réponses de l'apprenant, reformulées et précisées :

1. **`fn main()`** : c'est la fonction principale et le point d'entrée du programme. Dans un programme Rust exécutable classique, l'exécution commence par cette fonction.
2. **`println!`** : c'est une macro qui permet d'afficher du texte dans la console, avec un retour à la ligne automatique.
3. **`;`** : il marque la fin de cette instruction. Rust utilise aussi des expressions sans point-virgule dans certains contextes ; cette différence sera étudiée plus tard.

Les trois réponses ont été validées. Une correction orthographique a été signalée : le nom exact est `println!`, et non `printnl!`.

## Exercice 3 — Présenter son profil

### Première tentative

```rust
fn main() {
    println!("=== Mon profil ===\n Langage : Rust\n Objectif : Programmer des applications système\n Niveau : Débutant\n=================");
}
```

Le programme compilait et affichait correctement plusieurs lignes. L'ordre de « Objectif » et « Niveau » était toutefois différent de celui demandé. Il s'agissait d'une différence de présentation, pas d'une erreur de syntaxe.

### Correction finale validée

```rust
fn main() {
    println!("=== Mon profil ===\n Langage : Rust\n Niveau : Débutant\n Objectif : Programmer des applications système\n=================");
}
```

La version finale respecte l'ordre demandé, utilise correctement `\n` et termine l'appel à la macro par un point-virgule.

## Bilan pédagogique

- Exercice 1 : validé.
- Exercice 2 : validé.
- Exercice 3 : validé après correction de l'ordre des lignes.
- **Jour 001 : validé.**

Notions acquises : structure minimale d'un programme, fonction `main`, macro `println!`, retours à la ligne avec `\n` et point-virgule dans une instruction.
