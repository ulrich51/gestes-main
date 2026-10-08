# Gestes de la main — contrôle de Mission Control à la caméra

Déplacer, ouvrir et agrandir des tuiles avec les mains, sans trackpad ni voix, à partir de la caméra intégrée du MacBook Pro.
Tout est local : les images ne quittent jamais la machine.

**Page de test : http://localhost:8765/gesture-test.html** (Mission Control doit tourner, Chrome conseillé)

## Gestes (validés sur M1 Pro)

| Geste | Effet |
|---|---|
| Pincer pouce + index et déplacer | déplace la tuile |
| Pincement bref | sélectionne la tuile |
| **Double pincement** (au même endroit, jusqu'à 2 s d'écart, lent ou vif) | ouvre la tuile (sur la page de test : quart de tour) |
| **Deux mains pincées** qui s'écartent ou se rapprochent | agrandit ou réduit la carte visée par la main principale |
| Poing fermé puis main rouverte | l'endroit où la main se rouvre devient le centre de l'écran |

## Où est le code

Le code vit dans le dépôt `mission-control` (servi par son serveur) ; ce dépôt-ci sert de fiche de projet.

| Fichier (`mission-control/web/`) | Rôle |
|---|---|
| `gesture-core.js` | Moteur sans dépendance : filtre One Euro, pincement, poing, double pincement, zoom, recentrage, pointeur virtuel, machine à états |
| `gesture-worker.js` | Worker d'inférence : MediaPipe hors du thread principal |
| `gesture-test.html`, `gesture-test.js` | Page de test : caméra, points de la main, courbe du ratio, calibration, plateau d'essai, rapport de mesure |
| `vendor/fetch-mediapipe.sh` | Télécharge MediaPipe Tasks Vision (bundle ESM et IIFE, WASM) et le modèle `hand_landmarker` (non versionné) |

Première installation : `bash web/vendor/fetch-mediapipe.sh` dans `mission-control`.

## Comment ça marche

```
Caméra 640×480 → createImageBitmap → Worker : MediaPipe Hand Landmarker (21 points/main, GPU ou CPU)
  → page : moteur de gestes (curseur filtré, pincement, poing, double pincement, zoom)
  → pointeur virtuel : PointerEvent synthétiques → le glisser-déposer existant de Mission Control (inchangé)
```

Principes retenus :
- **Curseur** : milieu pouce–index, zone centrale du cadre étirée sur tout l'écran, filtre One Euro.
- **Pincement** : ratio distance pouce–index / taille de la main (mesure mixte 2D+3D), hystérésis 0,30 / 0,48.
- **Mouvement jugé sur la paume**, pas sur le curseur : le milieu pouce–index dérive de ~35 px quand les doigts s'ouvrent.
- **Dépôt précis** : au relâchement, on retire la dérive des doigts (décalage curseur–paume) mais on garde le mouvement réel de la main.
- **Double pincement rapide** : une ouverture brève (hausse nette du ratio sur 2 images, paume immobile) sépare deux pincements vifs qui fusionneraient sinon.
- **Poing** : seuil 1,15 et confirmation sur 3 images (un pincement doigts repliés donne un score ~1,2).
- **Zoom** : la carte visée est celle de la main de contrôle AVANT la 2e main ; le curseur reste sur elle.

## Mesures (M1 Pro 16 Go, Chrome, GPU, 640×480)

| Essai | Inférence moy. / p95 | Saccades page > 50 ms | Détection | Remarque |
|---|---|---|---|---|
| 1 main, dans la page | 18,3 / 24,3 ms | 1 | 30 img/s | référence |
| 2 mains, dans la page | 29–34 / 44–47 ms | 9 à 37 | 25–29 img/s | thread principal saturé |
| **2 mains, worker** | 24–31 / 44–45 ms | **0** | 21–26 img/s | images abandonnées quand le worker est occupé |

- Double pincement : 21 réussis sur 44 pincements brefs (écart médian 908 ms, p95 1,8 s ; 28 ouvertures brèves détectées).
- Dépôt : retard de détection du relâchement p50 159 ms, dérive corrigée p50 16 px / p95 40 px.
- Faux poings : 4 images sur la session après le seuil 1,15 (803 avant).

## Réglages (page de test, mémorisés dans le navigateur)

Mesure du pincement, calibration, inversion gauche/droite, seuil du poing, délai max du double pincement, double pincement rapide, cadence max, 1 ou 2 mains, inférence dans le worker ou dans la page, lissage du curseur.

## Limites connues

- À deux mains le worker plafonne (~30 ms par image) : 21 à 26 img/s de détection. Piste : image plus petite.
- La main détendue (ratio ~0,5) reste proche d'un pincement lâche ; ouvrir franchement la main aide.
- Dépendance externe : MediaPipe (hébergée en local, `vendor/`), alors que le projet vise « zéro dépendance ». Alternative native : Apple Vision.
- Le serveur sert `.mjs` et `.wasm` en `application/octet-stream` : le bundle ESM est publié en `.js`.
- Désactiver les « Réactions » macOS (effets vidéo) : un pouce levé déclencherait des effets.

## Suite

1. Intégrer à l'accueil de Mission Control (tuiles d'accueil seulement) : bouton d'activation, commande vocale Jarvis, survol en surbrillance.
2. Gestes à deux mains supplémentaires, autres vues.
