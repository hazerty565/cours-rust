# Jour 010 — Correction et bilan

Cette correction présente des versions de référence. Les noms et la mise en forme peuvent différer des tentatives de l'apprenant.

## Exercice 1 — Affichage

```rust
#[derive(Debug)]
struct Capteur {
    identifiant: u32,
    temperature: f32,
    actif: bool,
}

fn afficher_capteur(capteur: &Capteur) {
    println!("Identifiant : {}", capteur.identifiant);
    println!("Température : {} °C", capteur.temperature);
    println!("Actif : {}", capteur.actif);
    println!("{:#?}", capteur);
}

fn main() {
    let capteur_1 = Capteur {
        identifiant: 1,
        temperature: 24.5,
        actif: true,
    };

    afficher_capteur(&capteur_1);
}
```

L'exercice a été réussi. Le nom `afficher_capteur` est plus précis que `afficher_carte` pour une structure `Capteur`.

## Exercice 2 — Mise à jour avec un emprunt mutable

```rust
#[derive(Debug)]
struct CarteElectronique {
    numero_slot: u32,
    temperature: f32,
    connectee: bool,
}

fn mettre_a_jour_temperature(carte: &mut CarteElectronique) {
    carte.temperature = 42.0;
}

fn afficher_carte(carte: &CarteElectronique) {
    println!("Slot : {}", carte.numero_slot);
    println!("Température : {} °C", carte.temperature);
    println!("Connectée : {}", carte.connectee);
    println!("{:#?}", carte);
}

fn main() {
    let mut carte = CarteElectronique {
        numero_slot: 1,
        temperature: 36.5,
        connectee: true,
    };

    afficher_carte(&carte);
    mettre_a_jour_temperature(&mut carte);
    afficher_carte(&carte);
}
```

L'exercice a été réussi. L'appel doit utiliser `&mut carte`, et la liaison doit être déclarée avec `let mut carte`.

## Exercice 3 — Transfert de propriété

Exemple de fonction qui reçoit la structure par valeur :

```rust
fn diagnostiquer_carte(carte: CarteElectronique) {
    println!("Slot : {}", carte.numero_slot);
    println!("Température : {} °C", carte.temperature);
    println!("Connectée : {}", carte.connectee);

    if carte.connectee {
        println!("Carte opérationnelle");
    } else {
        println!("Défaut : carte déconnectée");
    }
}
```

Appeler `diagnostiquer_carte(carte1)` transfère la propriété de `carte1` à la fonction. Si le type ne met pas en œuvre `Copy`, une tentative ultérieure d'utiliser `carte1` dans `main` provoque une erreur de compilation, généralement E0382 (*use of moved value* ou emprunt d'une valeur déplacée).

Après avoir commenté les réutilisations postérieures au transfert, les deux diagnostics s'exécutent correctement. La carte connectée affiche « Carte opérationnelle » ; la carte déconnectée affiche « Défaut : carte déconnectée ».

### Variante : consulter sans prendre la propriété

Si la fonction doit uniquement lire la carte et que l'appelant doit pouvoir la réutiliser, changer la signature en :

```rust
fn diagnostiquer_carte(carte: &CarteElectronique)
```

L'appel devient alors `diagnostiquer_carte(&carte1)`. Il s'agit d'un emprunt immuable, pas d'un transfert de propriété.

## Bilan pédagogique du Jour 010

Trois exercices réalisés et validés :
- Exercice 1 : structure, instance, accès aux champs, `Debug` et référence immuable.
- Exercice 2 : modification d'un champ au travers de `&mut`, avec une liaison `mut`.
- Exercice 3 : passage par valeur, observation du transfert de propriété et identification de la signature `&CarteElectronique` pour un diagnostic en lecture seule.

Points à réactiver dans les prochaines séances :
- distinguer `mut` sur une liaison, `&mut T` dans une signature et `&mut variable` à l'appel ;
- reconnaître qu'un passage par valeur peut déplacer une structure non-`Copy` ;
- choisir entre valeur, référence immuable et référence mutable selon le besoin réel de la fonction.

