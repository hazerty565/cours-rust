# Jour 011 — Correction et bilan

Cette correction documente les solutions de référence et les résultats effectivement observés pendant la séance. La dernière vérification du move après `archiver()` reste à effectuer dans le Playground.

## Exercice 1 — Construire et consulter un capteur

Solution de référence :

```rust
#[derive(Debug)]
struct Capteur {
    numero: u32,
    temperature: f32,
    actif: bool,
}

impl Capteur {
    fn nouvelle(numero: u32) -> Self {
        Self {
            numero,
            temperature: 20.0,
            actif: false,
        }
    }

    fn afficher(&self) {
        println!("numero : {}", self.numero);
        println!("Température : {} °C", self.temperature);
        println!("actif : {}", self.actif);
    }
}

fn main() {
    let capteur = Capteur::nouvelle(3);
    capteur.afficher();
}
```

**Résultat de la séance : validé.** L'apprenant a créé la structure, la fonction associée `nouvelle`, puis la méthode de consultation `afficher(&self)`. Il a correctement utilisé `Capteur::nouvelle(3)` et l'appel de méthode avec le point.

## Exercice 2 — Piloter et protéger le capteur

Solution de référence :

```rust
impl Capteur {
    fn activer(&mut self) {
        self.actif = true;
    }

    fn modifier_temperature(&mut self, temperature: f32) {
        if temperature >= -40.0 && temperature <= 125.0 {
            self.temperature = temperature;
        } else {
            println!("Température hors limites !");
        }
    }
}
```

La condition vérifie les deux bornes. L'affectation est uniquement dans le bloc `if` : une valeur hors limites ne remplace donc pas la température précédente.

**Résultat de la séance : validé.** L'apprenant a utilisé `&mut self`, compris la vérification d'intervalle et testé une valeur invalide. La température précédente est conservée lorsque la condition est fausse.

## Exercice 3 — Cycle de vie et ownership

### Désactivation idempotente

Solution de référence :

```rust
fn desactiver(&mut self) {
    if self.actif {
        self.actif = false;
        println!("Capteur {} désactivé", self.numero);
    } else {
        println!("Capteur {} déjà désactivé", self.numero);
    }
}
```

L'apprenant a d'abord exploré l'inversion booléenne avec `!self.actif`, puis a compris qu'une commande de désactivation doit imposer `false`. Sa version finale est correcte.

Une bascule inverse l'état à chaque appel. Une commande idempotente impose l'état cible : l'appeler plusieurs fois produit toujours le même état final.

### Méthode qui consomme l'instance

```rust
fn archiver(self) {
    println!("Capteur {} archivé", self.numero);
}
```

Appel :

```rust
capteur.archiver();
```

Le récepteur `self` prend possession de l'instance. Si `Capteur` n'implémente pas `Copy`, l'appel déplace la valeur. Une tentative d'utiliser ensuite `capteur` doit déclencher une erreur de compilation, typiquement E0382 (*use of moved value*).

Exemple de test volontaire :

```rust
capteur.archiver();
capteur.afficher(); // erreur attendue : utilisation après move
```

**État de validation au 18 décembre 2026 : Jour 011 entièrement validé.**
- La méthode `desactiver(&mut self)` a été écrite correctement et son comportement idempotent a été compris.
- La méthode `archiver(self)` a été ajoutée et appelée dans `main`.
- L'apprenant a ensuite appelé `capteur.afficher()` après `capteur.archiver()` et a obtenu le diagnostic E0382.
- Le message indique explicitement que `capteur` a été déplacé lors de l'appel à `archiver()`, car cette méthode prend possession du récepteur `self`.
- L'apprenant a ainsi observé concrètement qu'une instance consommée par une méthode ne peut plus être utilisée via son ancienne variable.

Diagnostic observé dans Rust Playground :
```text
error[E0382]: borrow of moved value: `capteur`
capteur.archiver(); // capteur moved due to this method call
capteur.afficher(); // value borrowed here after move
```
Le type `Capteur` n'implémente pas le trait `Copy`. Les champs `u32`, `f32` et `bool` sont individuellement copiables, mais cela ne rend pas automatiquement la structure entière `Copy`.

**Bilan de validation :** exercices 1, 2 et 3 validés, y compris l'observation du move et l'interprétation de E0382.

## Bilan pédagogique du Jour 011

Notions travaillées :
- `impl Type` pour associer du comportement à une structure ;
- fonction associée et appel avec `Type::fonction()` ;
- `Self` pour désigner le type courant ;
- méthode et appel avec `instance.methode()` ;
- `&self` pour consulter ;
- `&mut self` pour modifier ;
- `self` pour consommer l'instance ;
- validation d'une température avec une condition composée ;
- idempotence d'une commande de désactivation.

Compétences démontrées : les trois exercices sont validés. L'apprenant a interprété le diagnostic E0382 et identifié que `archiver(self)` consomme l'instance.

