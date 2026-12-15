# Jour 005 — Les boucles : loop, while et for

- **Phase :** 1 — Fondations
- **Prérequis :** Jours 002 à 004
- **Durée :** 20 à 30 minutes
- **Environnement :** [Rust Playground](https://play.rust-lang.org/)

## Objectifs
Comprendre la répétition, choisir entre \`for\`, \`while\` et \`loop\`, utiliser les intervalles, \`break\` et \`continue\`.

## 1. Pourquoi une boucle ?

Une boucle permet de répéter des instructions sans recopier le même code plusieurs fois.

En langage naturel :
- **for** : « Pour chaque valeur de 1 à 10, afficher cette valeur. »
- **while** : « Tant que la température reste sous le seuil, continuer la surveillance. »
- **loop** : « Répéter indéfiniment jusqu'à ce qu'une instruction décide de sortir. »

## 2. La boucle for

On utilise souvent \`for\` lorsqu'on connaît la série de valeurs à parcourir.

\`\`\`rust
for compteur in 1..=10 {
    println!("{}", compteur);
}
\`\`\`

- \`1..10\` parcourt 1 à 9 : la borne finale est exclue.
- \`1..=10\` parcourt 1 à 10 : la borne finale est incluse.

Pseudo-code :

\`\`\`text
POUR compteur allant de 1 à 10 inclus
    afficher compteur
FIN POUR
\`\`\`

Rust parcourt ici les valeurs de l'intervalle. Il n'est pas nécessaire de déclarer et d'incrémenter soi-même un compteur.

## 3. La boucle while

On utilise \`while\` lorsqu'une répétition dépend d'une condition.

Exemple en langage naturel : « Tant que la température est inférieure à 80 °C, augmenter la simulation de 5 °C et afficher la mesure. Quand le seuil est atteint, afficher une alerte. »

\`\`\`rust
let mut temperature = 60;

while temperature < 80 {
    println!("Température : {} °C", temperature);
    temperature += 5;
}

println!("ALERTE : température maximale atteinte");
\`\`\`

La condition est vérifiée avant chaque passage. Si elle est fausse au départ, le corps de la boucle ne s'exécute pas du tout. Il faut veiller à faire évoluer une donnée utilisée par la condition, sinon la boucle peut ne jamais se terminer.

## 4. La boucle loop

\`loop\` répète son bloc sans condition écrite au début. On prévoit généralement une sortie avec \`break\`.

\`\`\`rust
let mut compteur = 1;

loop {
    println!("Passage {}", compteur);

    if compteur == 5 {
        break;
    }

    compteur += 1;
}
\`\`\`

Cette boucle s'arrête lorsque \`compteur\` atteint 5 et que \`break\` est exécuté.

## 5. break et continue

Ces deux instructions ne font pas la même chose :

- \`break\` quitte immédiatement la boucle.
- \`continue\` abandonne le reste du passage actuel et démarre l'itération suivante.

Exemple de contrôle de production :

\`\`\`rust
for piece in 1..=8 {
    if piece == 4 {
        println!("Pièce {} rejetée", piece);
        continue;
    }

    if piece == 8 {
        println!("Arrêt d'urgence avant traitement");
        break;
    }

    println!("Traitement de la pièce {}", piece);
}
\`\`\`

L'ordre des contrôles est essentiel : le rejet doit être vérifié avant le traitement, sinon la pièce rejetée serait quand même traitée. De même, l'arrêt doit être vérifié avant l'action qu'il doit empêcher.

## 6. Choisir la bonne boucle

| Besoin | Boucle adaptée |
|---|---|
| Parcourir une plage ou les éléments d'une collection | \`for\` |
| Répéter tant qu'une condition est vraie | \`while\` |
| Répéter jusqu'à une sortie décidée dans le bloc | \`loop\` |

## 7. Erreurs fréquentes
- Oublier que \`..\` exclut la borne finale.
- Oublier que \`..=\` inclut la borne finale.
- Ne pas modifier la variable de contrôle d'un \`while\`.
- Placer l'affichage ou le traitement avant un test qui devait empêcher cette action.
- Confondre \`continue\` et \`break\`.

## 8. Avant les exercices
Les exercices séparés sont dans \`../exercices/jour-005-exercices.md\`.

**Pause obligatoire :** as-tu des questions sur les trois types de boucles, les intervalles, l'ordre des instructions, \`continue\` ou \`break\` ? Veux-tu un exemple en langage naturel ou un pseudo-code supplémentaire avant les exercices ?
