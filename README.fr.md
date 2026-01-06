# Leaflet Environmental Layers (LEL)

[![Gitpod Ready-to-Code](https://img.shields.io/badge/Gitpod-ready--to--code-blue?logo=gitpod)](https://gitpod.io/#https://github.com/publiclab/leaflet-environmental-layers/)
[![npm version](https://badge.fury.io/js/leaflet-environmental-layers.svg)](https://badge.fury.io/js/leaflet-environmental-layers)
[![js-standard-style](https://img.shields.io/badge/code%20style-standard-brightgreen.svg)](http://standardjs.com)
[![Code of Conduct](https://img.shields.io/badge/code-of%20conduct-green.svg)](https://publiclab.org/conduct)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
<a href='https://bower.io/search/'><img src="https://benschwarz.github.io/bower-badges/badge@2x.png" width="130" height="30" alt='Bower Version'></a>

Une extension Leaflet qui regroupe des couches contenant des **données environnementales** provenant de diverses sources.  
Voir cette [page de démonstration](https://publiclab.github.io/leaflet-environmental-layers/example/index.html#lat=43.00&lon=-4.07&zoom=3&layers=Standard) pour un exemple simple d’utilisation.

## Table des matières
1. [Qu’est-ce que LEL ?](#leaflet-environmental-layers-lel)
2. [Installation](#installation)

## Installation

Installez via NPM avec :
```bash
npm install leaflet-environmental-layers
```

## Utilisation

Instanciez un ensemble de couches environnementales avec la fonction L.LayerGroup.EnvironmentalLayers(options) :

```js
L.LayerGroup.EnvironmentalLayers({
  // simpleLayerControl: true,
  addLayersToMap: true,
  include: ['odorreport', 'clouds', 'eonetFiresLayer', 'Unearthing', 'PLpeople'], // n'afficher que ces couches
  // exclude: ['mapknitter', 'clouds'], // couches à exclure (incompatible avec 'include')
  // display: ['eonetFiresLayer'], // couches affichées par défaut (au lieu d'être juste dans le menu)
  hash: true,
  embed: true,
  // hostname: 'votre-domaine-ici'
}).addTo(map);
```

Lorsque vous spécifiez des couches à inclure ou exclure, utilisez leurs noms exacts tels que listés dans le tableau ci-dessous.

[Voir la démo interactive](https://publiclab.github.io/leaflet-environmental-layers/example/)
