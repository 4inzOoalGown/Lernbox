<div align="center">

<sub>[English](README.en.md) · [Deutsch](README.md) · [Español](README.es.md) · **Français**</sub>

# Lernbox

**Calculer plutôt que chercher : une boîte à outils électrique selon les normes suisses, directement dans le navigateur.**

[![Ouvrir](https://img.shields.io/badge/Ouvrir-4inzooalgown.github.io%2FLernbox-8b7cf6?style=flat-square)](https://4inzooalgown.github.io/Lernbox/)
[![NIN / SN 411000](https://img.shields.io/badge/NIN-SN%20411000-555?style=flat-square)](#remarque)
[![Licence : GPL-3.0](https://img.shields.io/badge/licence-GPL--3.0-lightgrey?style=flat-square)](LICENSE)

<a href="https://4inzooalgown.github.io/Lernbox/"><img src="docs/screenshot.png" alt="Elektro-Toolbox : section de câble pour 5 kW sous 400 V, 1,5 mm² recommandé, comparé à toutes les sections normalisées" width="820"></a>

</div>

Lernbox est un recueil de formules qui s'enrichit sans cesse. Son cœur est l'**Elektro-Toolbox**, un outil de planification et de calcul pour les professionnels de l'électricité : on saisit ses valeurs et le résultat s'affiche aussitôt, avec le détail du calcul et une comparaison. Rien à installer, pas de compte.

> L'outil est en allemand et suit la norme suisse sur les installations à basse tension NIBT (SN 411000).

## Ce qu'il contient

| Outil | Ce qu'il calcule |
|---|---|
| **Section de câble** | Section selon le courant admissible et la chute de tension, tous les modes de pose (A1, A2, B1, B2, C, D1, D2, E, F), protection choisie automatiquement ou à la main, comparaison de toutes les sections normalisées |
| **Magnétisme** | Force magnétomotrice, champ magnétique, induction, flux magnétique, longueur du fil de bobine |
| **Éclairage** | Méthode du flux lumineux selon EN 12464-1, avec une sélection d'usages de locaux |
| **Formules** | Quantité de chaleur, résistance interne, puissance de pompe, coût de l'énergie, variation de la résistance avec la température, trigonométrie, chaque fois avec vos propres valeurs |

## Utilisation

Ouvrez **[4inzooalgown.github.io/Lernbox](https://4inzooalgown.github.io/Lernbox/)** sur votre ordinateur ou votre téléphone.

## Remarque

La boîte à outils travaille avec des valeurs indicatives (isolation PVC, 30 °C ambiants, sans groupement). L'exécution doit respecter la NIBT (SN 411000) et le dimensionnement doit être vérifié par une personne qualifiée.

## Construction

Le code se trouve dans [`site/`](site/) : du HTML, du CSS et du JavaScript purs, sans étape de build. Dès que quelque chose change dans `site/`, GitHub Actions publie la page sur GitHub Pages. Pour l'essayer en local, il suffit d'ouvrir `site/index.html` dans un navigateur.

## Licence

[GPL-3.0](LICENSE). Quiconque utilise ou modifie ce code doit lui aussi publier son propre projet en open source sous la GPL-3.0.
