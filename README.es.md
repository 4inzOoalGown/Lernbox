<div align="center">

<sub>[English](README.en.md) · [Deutsch](README.md) · **Español** · [Français](README.fr.md)</sub>

# Lernbox

**Calcular en lugar de buscar: una caja de herramientas eléctricas según las normas suizas, directamente en el navegador.**

[![Abrir](https://img.shields.io/badge/Abrir-4inzooalgown.github.io%2FLernbox-8b7cf6?style=flat-square)](https://4inzooalgown.github.io/Lernbox/)
[![NIN / SN 411000](https://img.shields.io/badge/NIN-SN%20411000-555?style=flat-square)](#aviso)
[![Licencia: GPL-3.0](https://img.shields.io/badge/licencia-GPL--3.0-lightgrey?style=flat-square)](LICENSE)

<a href="https://4inzooalgown.github.io/Lernbox/"><img src="docs/screenshot.png" alt="Elektro-Toolbox: sección de cable para 5 kW a 400 V, se recomiendan 1,5 mm², comparada con todas las secciones normalizadas" width="820"></a>

</div>

Lernbox es una colección de fórmulas que no deja de crecer. Su pieza central es la **Elektro-Toolbox**, una herramienta de planificación y cálculo para profesionales de la electricidad: introduces los valores y ves el resultado al instante, con el desarrollo del cálculo y una comparación. Sin instalar nada y sin cuenta.

> La herramienta está en alemán y sigue la norma suiza de instalaciones de baja tensión NIN (SN 411000).

## Qué incluye

| Herramienta | Qué calcula |
|---|---|
| **Sección de cable** | Sección según la intensidad admisible y la caída de tensión, todos los métodos de instalación (A1, A2, B1, B2, C, D1, D2, E, F), protección elegida automáticamente o a mano, comparación de todas las secciones normalizadas |
| **Magnetismo** | Fuerza magnetomotriz, intensidad de campo, densidad de flujo, flujo magnético, longitud del hilo de la bobina |
| **Iluminación** | Método del flujo luminoso según EN 12464-1, con una selección de usos de sala |
| **Fórmulas** | Cantidad de calor, resistencia interna, potencia de bomba, coste energético, variación de la resistencia con la temperatura, trigonometría, cada una con tus propios valores |

## Cómo usarla

Abre **[4inzooalgown.github.io/Lernbox](https://4inzooalgown.github.io/Lernbox/)** en el ordenador o en el móvil.

## Aviso

La caja de herramientas trabaja con valores orientativos (aislamiento de PVC, 30 °C de temperatura ambiente, sin agrupamiento). La ejecución debe cumplir la NIN (SN 411000) y el dimensionado lo tiene que revisar una persona cualificada.

## Cómo está hecha

El código está en [`site/`](site/): HTML, CSS y JavaScript puros, sin paso de compilación. Cada vez que cambia algo en `site/`, GitHub Actions publica la página en GitHub Pages. Para probarla en local basta con abrir `site/index.html` en el navegador.

## Licencia

[GPL-3.0](LICENSE). Quien use o modifique este código debe publicar también su propio proyecto como código abierto bajo la GPL-3.0.
