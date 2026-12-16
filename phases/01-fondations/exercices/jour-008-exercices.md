# Jour 008 — Énoncés des exercices

Environnement conseillé : [Rust Playground](https://play.rust-lang.org/)

**Statut :** les trois exercices ont été réalisés et validés le 16 décembre 2026. Les consignes ci-dessous conservent le niveau et les objectifs de la séance.

## Exercice 1 — Saluer plusieurs personnes (simple)

Écrire une fonction :

```rust
fn salutation(nom: &str)
```

Elle affiche `Bonjour [nom] !`.

Dans `main()`, déclarer trois prénoms de type `&str` et appeler la fonction une fois pour chaque prénom.

**Réussite :** la même fonction est appelée trois fois avec trois arguments différents.

## Exercice 2 — Calculer puis afficher (moyen)

Écrire deux fonctions :

```rust
fn additionner(a: i32, b: i32) -> i32
fn multiplier(a: i32, b: i32) -> i32
```

Chaque fonction doit uniquement calculer et retourner le résultat. Elle ne doit pas afficher elle-même le résultat.

Dans `main()` :
1. déclarer deux nombres : 15 et 25 ;
2. appeler `additionner` et stocker le résultat dans une variable ;
3. afficher ce résultat ;
4. faire de même avec `multiplier`.

Une petite fonction d'affichage supplémentaire est autorisée, mais les fonctions de calcul doivent rester indépendantes de l'affichage.

**Réussite :** les résultats 40 et 375 sont retournés par les fonctions puis affichés depuis `main()`.

## Exercice 3 — Contrôle qualité d'une pièce industrielle (difficile)

Contexte : une pièce sort d'une ligne de production. Elle est acceptée uniquement si elle est fonctionnelle et si sa température ne dépasse pas 80 °C.

Écrire exactement cette fonction :

```rust
fn verifier_piece(id: i32, temperature: f32, fonctionnelle: bool) -> bool
```

Elle retourne :
- `true` si `fonctionnelle` vaut `true` **et** si `temperature <= 80.0` ;
- `false` dans tous les autres cas.

Dans `main()`, tester au minimum ces quatre pièces :

| ID | Température | Fonctionnelle | Résultat attendu |
|---:|---:|---|---|
| 1 | 65.0 °C | true | ACCEPTÉE |
| 2 | 85.0 °C | true | REJETÉE |
| 3 | 60.0 °C | false | REJETÉE |
| 4 | 80.0 °C | true | ACCEPTÉE |

Pour chaque pièce, afficher son identifiant, sa température et son état.

**Contraintes :**
- la décision doit être prise dans `verifier_piece` ;
- `main` exploite le booléen retourné pour afficher l'état ;
- ne pas recopier la règle métier dans `main`.

**Réussite :** les quatre résultats affichés correspondent au tableau.

