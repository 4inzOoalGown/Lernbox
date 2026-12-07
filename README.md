<div align="center">

<sub>[English](README.en.md) · **Deutsch** · [Español](README.es.md) · [Français](README.fr.md)</sub>

# Lernbox

**Rechnen statt nachschlagen: eine Elektro-Toolbox nach Schweizer Normen, direkt im Browser.**

[![Öffnen](https://img.shields.io/badge/Jetzt%20%C3%B6ffnen-4inzooalgown.github.io%2FLernbox-8b7cf6?style=flat-square)](https://4inzooalgown.github.io/Lernbox/)
[![NIN / SN 411000](https://img.shields.io/badge/NIN-SN%20411000-555?style=flat-square)](#hinweis)
[![Lizenz: GPL-3.0](https://img.shields.io/badge/Lizenz-GPL--3.0-lightgrey?style=flat-square)](LICENSE)

<a href="https://4inzooalgown.github.io/Lernbox/"><img src="docs/screenshot.png" alt="Elektro-Toolbox: Kabelquerschnitt für 5 kW an 400 V, empfohlen 1.5 mm², mit Vergleich aller Normquerschnitte" width="820"></a>

</div>

Die Lernbox ist eine Formelsammlung, die ständig wächst. Herzstück ist die **Elektro-Toolbox**, ein Planungs- und Rechenwerkzeug für Elektro-Fachleute: Werte eingeben, Ergebnis sofort sehen, mit Rechenweg und Vergleich. Nichts zu installieren, kein Konto.

## Was drin ist

| Werkzeug | Was es rechnet |
|---|---|
| **Kabelquerschnitt** | Querschnitt nach Strombelastbarkeit und Spannungsfall, alle Verlegearten (A1, A2, B1, B2, C, D1, D2, E, F), Absicherung automatisch oder frei wählbar, Vergleich aller Normquerschnitte |
| **Magnetismus** | Durchflutung, Feldstärke, Flussdichte, magnetischer Fluss, Länge des Spulendrahts |
| **Beleuchtung** | Lichtstromverfahren nach EN 12464-1 mit ausgewählten Raumnutzungen |
| **Formelsammlung** | Wärmemenge, Innenwiderstand, Pumpleistung, Energiekosten, Temperaturabhängigkeit des Widerstands, Trigonometrie, jeweils mit eigenen Werten |

## Benutzen

Einfach **[4inzooalgown.github.io/Lernbox](https://4inzooalgown.github.io/Lernbox/)** öffnen, auf dem PC oder auf dem Handy.

## Hinweis

Die Toolbox rechnet mit Richtwerten (PVC-isoliert, 30 °C Umgebung, ohne Häufung). Für die Ausführung gilt die NIN (SN 411000), die Bemessung prüft eine Fachperson.

## Aufbau

Der Code liegt in [`site/`](site/): reines HTML, CSS und JavaScript, ohne Build-Schritt. Sobald sich etwas in `site/` ändert, veröffentlicht GitHub Actions die Seite automatisch auf GitHub Pages. Zum Ausprobieren reicht es, `site/index.html` im Browser zu öffnen.

## Lizenz

[GPL-3.0](LICENSE). Wer diesen Code verwendet oder verändert, muss das eigene Projekt ebenfalls unter der GPL-3.0 quelloffen weitergeben.
