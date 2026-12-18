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

**L'appel doit lui aussi contenir `&` :**

```rust
afficher_carte(&carte);
```

Pourquoi écrire `&carte` à l'appel ? Parce que la fonction attend une référence (`&CarteElectronique`), et non la carte elle-même. Le symbole `&` signifie ici : « prête cette carte à la fonction pour qu'elle puisse la consulter ».

La fonction peut lire la carte, mais n'en prend pas la propriété. Après l'appel, le code appelant reste propriétaire et peut continuer à utiliser `carte`, ou appeler plusieurs fois `afficher_carte(&carte)`.

## 4. Emprunter une structure pour la modifier

Pour modifier la carte depuis une fonction, il faut un emprunt mutable :

```rust
fn mettre_a_jour_temperature(carte: &mut CarteElectronique) {
    carte.temperature = 42.0;
}
```

**L'appel doit transmettre lui aussi une référence mutable, avec `&mut` :**

```rust
let mut carte = CarteElectronique {
    numero_slot: 1,
    temperature: 36.5,
    connectee: true,
};

mettre_a_jour_temperature(&mut carte);
```

Pourquoi écrire `&mut carte` à l'appel ? Parce que la fonction attend une référence mutable (`&mut CarteElectronique`). On lui prête donc la carte avec l'autorisation de la modifier.

Trois éléments ont des rôles distincts :
- `let mut carte` rend la liaison mutable et autorise la création d'un emprunt mutable.
- `carte: &mut CarteElectronique` indique le type de référence attendu par la fonction.
- `&mut carte` crée et transmet cet emprunt mutable lors de l'appel.

Enlever `mut` de la déclaration ne supprime pas la fonction : cela empêche simplement de créer cet emprunt mutable à partir de cette liaison.

## 5. Transmettre une structure par valeur : ownership

Une fonction peut recevoir directement la structure, sans `&` :

```rust
fn archiver_carte(carte: CarteElectronique) {
    println!("Archivage de la carte : {:#?}", carte);
}
```

Appel :

```rust
archiver_carte(carte);
```

Ici, on ne prête pas la carte : on transmet sa propriété à la fonction. Pour une structure qui n'implémente pas `Copy`, cet appel transfère sa propriété (*move*). Après l'appel, le code appelant ne peut plus utiliser cette variable. La fonction devient propriétaire de la valeur reçue.

À la fin de la fonction, si la valeur n'a pas été retournée ou stockée ailleurs, elle est détruite et ses ressources sont libérées automatiquement.

Si la fonction doit seulement consulter la carte et que le code appelant doit continuer à l'utiliser, il faut préférer `&CarteElectronique`. Si elle doit la modifier sans en prendre la propriété, il faut préférer `&mut CarteElectronique`.

Une fonction peut aussi rendre la propriété en retournant la valeur :

```rust
fn archiver_carte(carte: CarteElectronique) -> CarteElectronique {
    println!("Archivage...");
    carte
}

// Dans main :
carte = archiver_carte(carte);
```

La propriété est alors rendue à l'appelant.

## 6. Comprendre les symboles au moment de l'appel

Il faut regarder **à la fois la signature de la fonction et son appel**. Les deux doivent correspondre.

| Besoin | Paramètre de la fonction | Appel | Conséquence |
|---|---|---|---|
| Lire la carte | `&CarteElectronique` | `fonction(&carte)` | Emprunt immuable : la fonction consulte sans devenir propriétaire. |
| Modifier la carte | `&mut CarteElectronique` | `fonction(&mut carte)` | Emprunt mutable : la fonction peut modifier sans prendre la propriété. |
| Transférer la propriété | `CarteElectronique` | `fonction(carte)` | Move si le type n'est pas `Copy` : la fonction devient propriétaire. |

**Astuce pour lire le code :**
- `&carte` : « je prête la carte pour la consulter ».
- `&mut carte` : « je prête la carte pour la modifier ».
- `carte` sans `&` : « je transmets la valeur ; la propriété peut être déplacée ».

Ne pas confondre :
- `&` et `&mut` dans une signature décrivent le type de référence que la fonction reçoit.
- `&` et `&mut` dans l'appel créent la référence transmise à la fonction.
- `mut` devant le nom dans `let mut carte` rend la liaison mutable ; il ne crée pas à lui seul un emprunt mutable.

## 7. Les règles essentielles des emprunts

- Plusieurs références immuables (`&T`) peuvent coexister.
- Une seule référence mutable (`&mut T`) peut être active à la fois.
- Une référence mutable ne peut pas coexister avec des références immuables actives sur la même donnée.

Ces règles évitent que plusieurs parties du programme modifient une donnée en même temps ou lisent une donnée pendant qu'elle est modifiée. Rust vérifie ces règles à la compilation.

Les durées de vie (*lifetimes*) permettront d'étudier plus précisément combien de temps une référence peut rester valide ; elles seront abordées plus tard.

## À retenir

- Une valeur a un propriétaire à la fois. Sa propriété peut être transférée, puis éventuellement retournée.
- Une référence ne transfère pas la propriété.
- `&T` permet de consulter ; `&mut T` permet de modifier.
- Le symbole utilisé à l'appel doit correspondre au paramètre de la fonction : `&carte`, `&mut carte` ou `carte`.
- Une structure ne devient pas automatiquement `Copy` parce que ses champs sont des types simples. `#[derive(Debug)]` ne la rend pas copiable.
- `mut` sur une liaison et `&mut` pour un emprunt ont des rôles différents.

## 8. Ce que je voudrais que tu retiennes

### `&T`

**Je consulte**

Je regarde une carte sans en prendre la propriété ni la modifier.

### `&mut T`

**Je modifie**

Je prête temporairement un accès exclusif pour modifier une carte.

### `T`

**Je prends possession**

Je reçois la propriété de la carte si son type n'est pas `Copy`.
