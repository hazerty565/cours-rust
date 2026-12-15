# Jour 005 — Correction et bilan

Les exemples sont des solutions de référence cohérentes avec les consignes et le journal de séance.

## Exercice 1 — Compteur de 1 à 10

\`\`\`rust
fn main() {
    for compteur in 1..=10 {
        println!("{}", compteur);
    }
}
\`\`\`

La première tentative utilisait \`1..10\`, qui s'arrête à 9. L'apprenant a corrigé en \`1..=10\` et a expliqué correctement la différence entre borne exclusive et inclusive. Exercice validé.

## Exercice 2 — Surveillance de température

\`\`\`rust
fn main() {
    let mut temperature = 60;

    while temperature < 80 {
        println!("Température : {} °C", temperature);
        temperature += 5;
    }

    println!("ALERTE : température maximale atteinte");
}
\`\`\`

La boucle et sa condition étaient correctes dès la première tentative. Le message final avait été oublié puis ajouté après la boucle. Exercice validé.

## Exercice 3 — Contrôle de production

\`\`\`rust
fn main() {
    let mut piece = 1;

    loop {
        if piece == 4 {
            println!("Pièce {} rejetée", piece);
            piece += 1;
            continue;
        }

        if piece == 8 {
            println!("Arrêt d'urgence avant traitement de la pièce {}", piece);
            break;
        }

        println!("Traitement de la pièce {}", piece);
        piece += 1;
    }
}
\`\`\`

Le contrôle de la pièce défectueuse doit précéder l'affichage du traitement ; \`continue\` évite d'exécuter le reste de cette itération. Le contrôle d'arrêt d'urgence doit lui aussi précéder le traitement de la pièce concernée ; \`break\` quitte alors la boucle.

Plusieurs itérations ont été nécessaires pour placer correctement les tests. Après une explication complémentaire, l'apprenant a réorganisé seul le code.

## Bilan consigné
- Exercice 1 : validé après correction de l'intervalle.
- Exercice 2 : validé après ajout du message final.
- Exercice 3 : validé après travail sur l'ordre des instructions.
- **Jour 005 : validé.**

Point à consolider : prévoir l'ordre d'exécution et distinguer \`continue\` (itération suivante) de \`break\` (sortie de boucle).
