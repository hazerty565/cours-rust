# Jour 006 — Correction et bilan

Les extraits ci-dessous sont des solutions de référence. Le journal conserve les résultats des tentatives et expérimentations réellement effectuées.

## Exercice 1 — Températures

\`\`\`rust
fn main() {
    let temperatures = [21.5, 22.0, 20.8, 23.1];

    println!("Troisième mesure : {}", temperatures[2]);
    println!("Nombre de mesures : {}", temperatures.len());

    for temperature in temperatures {
        println!("Mesure : {}", temperature);
    }
}
\`\`\`

L'indice 2 désigne le troisième élément. L'apprenant a correctement utilisé \`temperatures[2]\`, \`len()\` et \`for\`. Exercice validé.

## Exercice 2 — Modifier un tableau

\`\`\`rust
fn main() {
    let mut temperatures = [21.5, 22.0, 20.8, 23.1];

    temperatures[0] = 22.5;
    temperatures[2] = 21.0;

    for temperature in temperatures {
        println!("{}", temperature);
    }
}
\`\`\`

Le tableau doit être mutable pour permettre les affectations. L'apprenant a modifié les indices 0 et 2 puis parcouru le tableau. Exercice validé.

## Exercice 3 — Cartes détectées

\`\`\`rust
fn main() {
    let mut slots_detectes = vec![1, 2, 5];

    slots_detectes.push(6);
    slots_detectes.push(8);

    println!("Nombre de cartes : {}", slots_detectes.len());

    for slot in slots_detectes {
        println!("Slot détecté : {}", slot);
    }
}
\`\`\`

Résultat attendu : \`[1, 2, 5, 6, 8]\`, soit cinq éléments. L'apprenant a réussi cet exercice et a aussi expérimenté de façon autonome les opérations suivantes :

\`\`\`rust
let dernier = slots_detectes.pop();
slots_detectes.remove(2);
slots_detectes.insert(1, 99);
slots_detectes[0] = 42;
\`\`\`

- \`pop()\` retire le dernier élément et renvoie un \`Option\`.
- \`remove(index)\` retire l'élément à l'indice donné.
- \`insert(index, value)\` insère à cet indice et décale les éléments suivants.
- \`vec[index] = value\` remplace la valeur existante sans décaler les éléments.

L'apprenant a corrigé sa compréhension de l'indice 1 après rappel que les indices commencent à zéro. Il a également compris que l'indice d'un \`Vec\` n'est pas le numéro physique du slot OpenVisor.

## Bilan consigné
- Exercice 1 : validé.
- Exercice 2 : validé.
- Exercice 3 : validé.
- Expérimentations complémentaires : \`push\`, \`pop\`, \`remove\`, \`insert\` et remplacement par indice.
- **Jour 006 : validé.**

Notion seulement aperçue, pas encore enseignée : utiliser \`Option\` pour représenter un slot occupé ou vide.
