# Jour 006 — Tableaux (array) et vecteurs (Vec)

- **Phase :** 1 — Fondations
- **Prérequis :** Jours 001 à 005
- **Durée :** 20 à 30 minutes
- **Environnement :** [Rust Playground](https://play.rust-lang.org/)

## Objectifs
Déclarer un tableau fixe, parcourir ses éléments, comprendre les indices et utiliser un vecteur dynamique.

## 1. Deux besoins différents

Imagine huit emplacements physiques sur une carte électronique :
- leur nombre est fixé à huit ;
- certains emplacements peuvent être occupés, d'autres vides.

À l'inverse, une liste de cartes effectivement détectées peut contenir deux, trois ou huit éléments selon la configuration.

Rust propose notamment :
- le tableau \`array\` : nombre d'éléments fixé dans le type ;
- le vecteur \`Vec<T>\` : collection dont le nombre d'éléments peut évoluer.

## 2. Déclarer un tableau

\`\`\`rust
fn main() {
    let temperatures = [21.5, 22.0, 20.8, 23.1];

    println!("Première mesure : {}", temperatures[0]);
    println!("Nombre de mesures : {}", temperatures.len());
}
\`\`\`

L'indice commence à zéro :
- \`temperatures[0]\` : premier élément ;
- \`temperatures[1]\` : deuxième élément ;
- \`temperatures[2]\` : troisième élément.

La longueur se récupère avec \`len()\`.

Un tableau peut aussi être déclaré avec une répétition :

\`\`\`rust
let valeurs = [0; 8]; // huit éléments, tous initialisés à 0
\`\`\`

## 3. Parcourir les éléments

On peut parcourir les valeurs avec \`for\` :

\`\`\`rust
let temperatures = [21.5, 22.0, 20.8];

for temperature in temperatures {
    println!("Mesure : {}", temperature);
}
\`\`\`

En langage naturel : « Pour chaque température du tableau, afficher la mesure. » Il n'est pas nécessaire de gérer soi-même les indices pour un simple parcours des valeurs.

## 4. Modifier un tableau

Pour modifier ses éléments, le tableau doit être déclaré mutable :

\`\`\`rust
let mut temperatures = [21.5, 22.0, 20.8];

temperatures[0] = 22.5;
temperatures[2] = 21.0;
\`\`\`

La taille du tableau reste fixe : on remplace des valeurs, on n'ajoute pas de nouvel emplacement.

## 5. Créer un Vec

Un vecteur permet d'ajouter et de retirer des éléments.

\`\`\`rust
let mut slots_detectes = vec![1, 2, 5];

slots_detectes.push(6);
slots_detectes.push(8);

println!("Nombre de cartes détectées : {}", slots_detectes.len());
\`\`\`

- \`vec![1, 2, 5]\` crée un vecteur contenant trois valeurs.
- \`push(valeur)\` ajoute à la fin.
- \`len()\` donne le nombre d'éléments présents.

## 6. Retirer, insérer et remplacer

\`\`\`rust
let mut valeurs = vec![1, 2, 5, 6, 8];

let dernier = valeurs.pop(); // retire et renvoie le dernier élément
valeurs.remove(2);           // retire l'élément à l'indice 2
valeurs.insert(1, 99);       // insère à l'indice 1 et décale la suite
valeurs[0] = 42;             // remplace la valeur à l'indice 0
\`\`\`

Différences essentielles :
- \`pop()\` retire le dernier élément ;
- \`remove(index)\` retire l'élément à un indice précis ;
- \`insert(index, value)\` insère une valeur à l'indice et décale les éléments suivants ;
- \`vec[index] = value\` remplace la valeur sans insérer de nouvel élément.

Ces indices sont des positions dans le vecteur, pas des identifiants métier ou des numéros de slot matériel.

## 7. Quel modèle choisir pour huit slots ?

Pour représenter les huit positions physiques, un tableau de huit cases est pertinent. Pour représenter une liste de cartes détectées, un \`Vec\` convient. Attention : l'indice 2 d'un vecteur signifie « troisième élément de la liste », pas nécessairement « slot matériel numéro 3 ».

Un slot vide/occupé pourra être représenté proprement avec \`Option\` (\`Some\` / \`None\`). Cette notion sera étudiée plus tard ; ici, il s'agit seulement d'un aperçu.

## 8. Erreurs fréquentes
- Oublier que les indices commencent à zéro.
- Accéder à un indice hors limites.
- Croire qu'un tableau peut grandir avec \`push()\`.
- Confondre indice dans un \`Vec\` et identifiant physique.
- Confondre insertion (\`insert\`) et remplacement (\`vec[index] = value\`).

## 9. Avant les exercices
Les énoncés séparés sont dans \`../exercices/jour-006-exercices.md\`.

**Pause obligatoire :** as-tu des questions sur les tableaux, les indices, \`Vec\`, \`push\`, \`pop\`, \`insert\` ou \`remove\` ? Souhaites-tu un autre exemple avant les exercices ?
