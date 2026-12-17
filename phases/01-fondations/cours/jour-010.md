# Jour 010 — Structures (`struct`)

## Objectifs
- Définir un type personnalisé avec des champs nommés et typés.
- Créer plusieurs instances d'une structure.
- Lire les champs avec la notation pointée.
- Afficher une structure avec `#[derive(Debug)]` et `{:#?}`.
- Transmettre une structure à une fonction par emprunt immuable, emprunt mutable ou par valeur.
- Comprendre le premier cas concret de transfert de propriété (*move*).

## 1. Définir une structure

Une `struct` décrit la forme d'une donnée. Elle regroupe plusieurs champs nommés, chacun ayant son propre type.

```rust
#[derive(Debug)]
struct CarteElectronique {
    numero_slot: u32,
    temperature: f32,
    connectee: bool,
}
```

La structure est le modèle ; une instance est une carte concrète créée à partir de ce modèle.

```rust
let carte = CarteElectronique {
    numero_slot: 1,
    temperature: 36.5,
    connectee: true,
};
```

Les champs se lisent avec la notation pointée : `carte.temperature`, `carte.connectee`, etc.

## 2. Afficher une structure avec Debug

L'attribut `#[derive(Debug)]` demande au compilateur de générer automatiquement une implémentation du trait `Debug` pour la structure.

On peut alors écrire :

```rust
println!("{:?}", carte);
println!("{:#?}", carte);
```

La seconde forme affiche une représentation détaillée et indentée. `derive(Debug)` est une macro dérivée ; les macros seront étudiées plus tard.

## 3. Emprunter une structure pour la lire

Une fonction qui ne fait que consulter une carte reçoit généralement une référence immuable :

```rust
fn afficher_carte(carte: &CarteElectronique) {
    println!("Slot : {}", carte.numero_slot);
    println!("Température : {} °C", carte.temperature);
    println!("Connectée : {}", carte.connectee);
}
```

Appel : `afficher_carte(&carte);`

La fonction peut lire la carte, mais n'en prend pas la propriété.

## 4. Emprunter une structure pour la modifier

Pour modifier la carte depuis une fonction, il faut un emprunt mutable :

```rust
fn mettre_a_jour_temperature(carte: &mut CarteElectronique) {
    carte.temperature = 42.0;
}
```

La variable propriétaire doit être déclarée mutable et l'appel doit transmettre une référence mutable :

```rust
let mut carte = CarteElectronique {
    numero_slot: 1,
    temperature: 36.5,
    connectee: true,
};

mettre_a_jour_temperature(&mut carte);
```

Trois éléments ont des rôles distincts :
- `let mut carte` rend la liaison mutable et autorise la création d'un emprunt mutable.
- `carte: &mut CarteElectronique` indique le type de référence attendu par la fonction.
- `&mut carte` crée et transmet cet emprunt lors de l'appel.

Enlever `mut` de la déclaration ne supprime pas la fonction : cela empêche simplement de créer cet emprunt mutable à partir de cette liaison.

## 5. Transmettre une structure par valeur : ownership

Une fonction peut recevoir directement la structure, sans `&` :

```rust
fn diagnostiquer_carte(carte: CarteElectronique) {
    println!("Slot : {}", carte.numero_slot);
}
```

Appel : `diagnostiquer_carte(carte);`

Pour une structure qui n'implémente pas `Copy`, cet appel transfère sa propriété à la fonction (*move*). Après l'appel, le code appelant ne peut plus utiliser cette variable. La fonction devient propriétaire de la valeur reçue.

Si la fonction doit seulement consulter la carte et que le code appelant doit continuer à l'utiliser, il faut préférer `&CarteElectronique`.

## À retenir

| Besoin | Paramètre | Appel | Conséquence |
|---|---|---|---|
| Lire | `&CarteElectronique` | `fonction(&carte)` | Emprunt immuable |
| Modifier | `&mut CarteElectronique` | `fonction(&mut carte)` | Emprunt mutable |
| Transférer la propriété | `CarteElectronique` | `fonction(carte)` | Move si le type n'est pas `Copy` |

## Points à réactiver
- Le rôle de `mut` sur une liaison n'est pas le même que celui de `&mut` dans une signature.
- Une référence ne transfère pas la propriété.
- Un passage par valeur peut rendre la variable d'origine inutilisable après l'appel.
- `#[derive(Debug)]` facilite le débogage ; il ne rend pas une structure copiable.

