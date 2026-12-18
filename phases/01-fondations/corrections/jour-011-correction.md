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

**État de validation au 18 décembre 2026 :**
- La méthode `desactiver(&mut self)` a été écrite correctement et son comportement idempotent a été compris.
- La méthode `archiver(self)` a été ajoutée correctement au code fourni.
- L'appel à `archiver()` est présent dans `main`.
- La tentative de réutilisation après archivage et l'observation du diagnostic du compilateur restent à confirmer. Ne pas considérer cette dernière manipulation comme validée avant le test.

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

Compétences démontrées : exercices 1 et 2 validés ; partie fonctionnelle de l'exercice 3 validée. La dernière expérience de move après `archiver()` reste à tester.

