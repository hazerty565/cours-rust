# Jour 004 — Correction et bilan

Cette correction rassemble les règles métier consignées dans le journal et des solutions de référence. Elle ne prétend pas reproduire mot pour mot le code de l'apprenant.

## Exercice 1 — Seuil de température

\`\`\`rust
fn main() {
    let temperature = 32.0;

    if temperature > 30.0 {
        println!("Surchauffe");
    } else {
        println!("Température normale");
    }
}
\`\`\`

L'exercice a été validé.

## Exercice 2 — Diagnostic de supervision

\`\`\`rust
fn main() {
    let temperature = 95.0;
    let pression = 4.0;
    let alimentation_ok = false;

    if temperature > 90.0 || pression > 8.0 {
        println!("ALERTE");
    } else if !alimentation_ok {
        println!("DÉFAUT ALIMENTATION");
    } else {
        println!("NORMAL");
    }
}
\`\`\`

Le journal indique que l'apprenant a construit la condition d'alerte avec \`||\`, puis le test de défaut avec \`!alimentation_ok\`. L'exercice a été validé.

## Exercice 3 — État d'un système industriel

\`\`\`rust
fn main() {
    let temperature = 75.0;
    let pression = 2.0;
    let moteur_actif = true;
    let batterie = 15;

    let etat_systeme = if temperature > 90.0 || pression > 8.0 {
        "Arrêt d'urgence"
    } else if moteur_actif && batterie <= 20 {
        "Batterie faible"
    } else if temperature > 70.0 {
        "Attention température"
    } else {
        "Système normal"
    };

    println!("État : {}", etat_systeme);
}
\`\`\`

Priorité impérative : arrêt d'urgence, puis batterie faible, puis attention température, puis état normal. L'apprenant a terminé cet exercice après plusieurs itérations et a compris qu'un \`if / else if / else\` peut produire une valeur affectée à \`etat_systeme\`, affichée ensuite séparément avec \`println!\`.

## Bilan consigné
- Exercice 1 : validé.
- Exercice 2 : validé.
- Exercice 3 : validé après plusieurs itérations.
- **Jour 004 : validé.**

Point à consolider : distinguer une macro d'affichage d'une expression conditionnelle qui produit une valeur.
