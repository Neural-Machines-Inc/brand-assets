# Animation du logo

## Contexte

Ce dossier contient l'animation du logo Neural Machines, validée par Arthur. Elle présente le logo en mouvement (site, présentations, réseaux sociaux) sans modifier le logo lui-même.

Le dossier existe en deux variantes de couleur, chacune dans son sous-dossier :

- `white-on-black/` : logo clair sur fond sombre (`#1E1E1E`).
- `black-on-white/` : logo sombre officiel sur fond blanc.

## Concept

L'animation montre le pictogramme en réseau (le cube de nœuds et de traits) qui se construit progressivement à partir de points épars. Une fois la forme complète, le nom « Neural Machines » apparaît en fondu et en glissement. L'animation dure environ 2,1 secondes et se termine sur le lockup officiel, c'est-à-dire la combinaison validée du pictogramme et du wordmark.

Les deux variantes suivent la même séquence et le même tempo. La variante sombre diffère sur deux points : les couleurs, et le lockup final qui reprend le tracé officiel sombre (voir plus bas).

## Contenu du dossier

### `white-on-black/` : logo clair sur fond sombre

| Fichier | Description |
| --- | --- |
| `ef-lockup-white-on-black.html` | Animation interactive autonome (SVG et CSS, sans dépendance externe). Elle se rejoue au clic et propose des contrôles de lecture. |
| `ef-final-white-on-black.png` | Dernier cadre : le lockup officiel clair sur fond sombre, en 1920×1080. |
| `ef-bande-white-on-black.png` | Planche de neuf cadres clés, de 355 ms à 2100 ms. |
| `ef-lockup-white-on-black.mp4` | Vidéo H.264 1280×720, environ 3,6 s (animation de 2,1 s suivie d'une pause de 1,5 s sur le lockup). |
| `ef-lockup-white-on-black.gif` | Animation GIF 1280×720, environ 3,6 s, même séquence. Sans son. |
| `ef-lockup-white-on-black.webp` | Animation WebP 1280×720, environ 3,6 s, même séquence. |

### `black-on-white/` : logo sombre officiel sur fond blanc

| Fichier | Description |
| --- | --- |
| `ef-lockup-black-on-white.html` | Animation interactive autonome, même séquence que la variante claire. |
| `ef-final-black-on-white.png` | Dernier cadre : le lockup sombre officiel sur fond blanc, en 1920×1080. |
| `ef-bande-black-on-white.png` | Planche de neuf cadres clés, de 355 ms à 2100 ms. |
| `ef-lockup-black-on-white.mp4` | Vidéo H.264 1280×720, environ 3,6 s (animation de 2,1 s suivie d'une pause de 1,5 s sur le lockup). |
| `ef-lockup-black-on-white.gif` | Animation GIF 1280×720, environ 3,6 s, même séquence. Sans son. |
| `ef-lockup-black-on-white.webp` | Animation WebP 1280×720, environ 3,6 s, même séquence. |

### Source du lockup sombre

Le lockup sombre de la variante `black-on-white/` est le lockup officiel `lockups/lockup.svg` du dépôt. Ses tracés sont repris tels quels dans le HTML, sans recoloration ni déformation. Le lockup final est affiché à sa taille native, avec seulement une translation de 11 px horizontalement et de 19,5 px verticalement pour le centrage.

Toute la construction, dès la première image, est alignée sur cette géométrie sombre : les nœuds (cercles creux et pleins), les traits et leur révélation suivent les positions réelles du pictogramme officiel. La géométrie de départ de la variante claire étant très légèrement plus grande (environ 1,2 %), la construction est mise à l'échelle uniformément (facteur 0,9885) pour coïncider avec le lockup sombre. Les couleurs (fond blanc, traits `#1E1E1E`) suivent cette version officielle.

Les exports animés ont été produits à partir des HTML à 30 images par seconde. Le dernier cadre de chaque variante correspond au lockup officiel. Pour les fichiers de référence du logo et du lockup, voir les dossiers `logos/` et `lockups/`.

## Glossaire

- **Lockup** : assemblage figé du pictogramme et du nom, utilisé tel quel.
- **Lockup sombre officiel** : version du lockup en tons sombres, fournie dans `lockups/lockup.svg`.
- **Cadre** : image fixe correspondant à un instant de l'animation.
- **Bande** : planche de plusieurs cadres présentés côte à côte.
- **SVG** : format vectoriel qui permet d'agrandir le logo sans perte de qualité.
- **GIF** : format d'image animée limité à 256 couleurs, lu partout mais plus lourd pour la qualité obtenue.
- **WebP** : format d'image animée moderne, plus léger que le GIF.
- **MP4** : format vidéo (H.264) lu par la plupart des plateformes et des navigateurs.
