# Animation du logo

## Contexte

Ce dossier contient l'animation du logo Neural Machines, validée par Arthur. Elle sert à présenter le logo en mouvement (site, présentations, réseaux sociaux) sans modifier le logo lui-même.

## Concept

L'animation montre le pictogramme en réseau (le cube de nœuds et de traits) qui se construit progressivement à partir de points épars. Une fois la forme complète, le nom « Neural Machines » apparaît en fondu et en glissement. L'animation dure environ 2,1 secondes et se termine sur le lockup officiel, c'est-à-dire la combinaison validée du pictogramme et du wordmark.

## Contenu du dossier

| Fichier | Description |
| --- | --- |
| `ef-lockup.html` | Animation interactive autonome (SVG et CSS, sans dépendance externe). Elle se rejoue au clic et propose des contrôles de lecture. |
| `ef-final.png` | Dernier cadre de l'animation : le lockup officiel sur fond sombre. |
| `ef-bande.png` | Planche de neuf cadres clés, de 355 ms à 2100 ms, pour visualiser la progression de l'animation. |
| `ef-lockup.mp4` | Vidéo H.264 1280×720, environ 3,6 s (animation de 2,1 s suivie d'une pause de 1,5 s sur le lockup). Idéale pour les réseaux sociaux et les présentations. |
| `ef-lockup.gif` | Animation GIF 1280×720, environ 3,6 s, même séquence. Lecture automatique dans la plupart des messageries et des outils de documentation, sans son. |
| `ef-lockup.webp` | Animation WebP 1280×720, environ 3,6 s, même séquence. Format léger pour le web moderne. |

Les trois formats animés (`ef-lockup.mp4`, `ef-lockup.gif`, `ef-lockup.webp`) ont été exportés à partir de `ef-lockup.html` à 30 images par seconde. Le dernier cadre correspond au lockup officiel, comme `ef-final.png`. Pour les fichiers de référence du logo et du lockup, voir les dossiers `logos/` et `lockups/`.

## Glossaire

- **Lockup** : assemblage figé du pictogramme et du nom, utilisé tel quel.
- **Cadre** : image fixe correspondant à un instant de l'animation.
- **Bande** : planche de plusieurs cadres présentés côte à côte.
- **SVG** : format vectoriel qui permet d'agrandir le logo sans perte de qualité.
- **GIF** : format d'image animée limité à 256 couleurs, lu partout mais plus lourd pour la qualité obtenue.
- **WebP** : format d'image animée moderne, plus léger que le GIF.
- **MP4** : format vidéo (H.264) lu par la plupart des plateformes et des navigateurs.
