<div align="center">

<sub>**English** · [Deutsch](README.md) · [Español](README.es.md) · [Français](README.fr.md)</sub>

# Lernbox

**Calculate instead of looking it up: an electrical toolbox built on Swiss standards, right in your browser.**

[![Open](https://img.shields.io/badge/Open%20it-4inzooalgown.github.io%2FLernbox-8b7cf6?style=flat-square)](https://4inzooalgown.github.io/Lernbox/)
[![NIN / SN 411000](https://img.shields.io/badge/NIN-SN%20411000-555?style=flat-square)](#note)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-lightgrey?style=flat-square)](LICENSE)

<a href="https://4inzooalgown.github.io/Lernbox/"><img src="docs/screenshot.png" alt="Elektro-Toolbox: cable cross-section for 5 kW at 400 V, 1.5 mm² recommended, compared with every standard size" width="820"></a>

</div>

Lernbox is a collection of formulas that keeps growing. At its heart is the **Elektro-Toolbox**, a planning and calculation tool for electricians and engineers: enter your values, see the result straight away, with the working and a comparison. Nothing to install, no account.

> The tool itself is in German and follows the Swiss low-voltage installation standard NIN (SN 411000).

## What's inside

| Tool | What it calculates |
|---|---|
| **Cable cross-section** | Cross-section from current-carrying capacity and voltage drop, every installation method (A1, A2, B1, B2, C, D1, D2, E, F), protective device chosen automatically or by hand, comparison of all standard sizes |
| **Magnetism** | Magnetomotive force, field strength, flux density, magnetic flux, coil wire length |
| **Lighting** | Lumen method according to EN 12464-1, with a curated set of room types |
| **Formulas** | Heat quantity, internal resistance, pump power, energy cost, temperature dependence of resistance, trigonometry, each with your own values |

## Use it

Open **[4inzooalgown.github.io/Lernbox](https://4inzooalgown.github.io/Lernbox/)** on your computer or your phone.

## Note

The toolbox uses guide values (PVC insulation, 30 °C ambient, no grouping). The installation itself must follow NIN (SN 411000), and the sizing has to be checked by a qualified person.

## How it's built

The code lives in [`site/`](site/): plain HTML, CSS and JavaScript, no build step. Whenever something in `site/` changes, GitHub Actions publishes the page to GitHub Pages. To try it locally, open `site/index.html` in a browser.

## License

[GPL-3.0](LICENSE). If you use or change this code, your own project has to be released as open source under the GPL-3.0 as well.
