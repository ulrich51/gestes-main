# Gestes de la main — contrôle de Mission Control à la caméra

Déplacer et cliquer des tuiles avec la main, sans trackpad ni voix, à partir de la caméra intégrée du MacBook Pro.
Tout est local : les images ne quittent jamais la machine.

**Page de test : http://localhost:8765/gesture-test.html** (Mission Control doit tourner, Chrome conseillé)

## Où est le code

Le code vit dans le dépôt `mission-control` (servi par son serveur) ; ce dépôt-ci sert de fiche de projet.

| Fichier (`mission-control/web/`) | Rôle |
|---|---|
| `gesture-core.js` | Moteur sans dépendance : filtre One Euro, pincement, poing, recentrage, pointeur virtuel, machine à états |
| `gesture-test.html`, `gesture-test.js` | Page de test : caméra, points de la main, courbe du ratio, calibration, plateau d'essai, rapport de mesure |
| `vendor/fetch-mediapipe.sh` | Télécharge MediaPipe Tasks Vision et le modèle `hand_landmarker` dans `vendor/mediapipe/` (46 Mo, non versionné) |

Première installation : `bash web/vendor/fetch-mediapipe.sh` dans `mission-control`.

## Comment ça marche

```
Caméra 640×480 @ 30 img/s → MediaPipe Hand Landmarker (21 points/main, WASM + WebGL)
  → moteur de gestes : curseur filtré, pincement, poing
  → pointeur virtuel : PointerEvent synthétiques
  → le glisser-déposer existant de Mission Control (inchangé)
```

- **Curseur** : milieu pouce–index, zone centrale du cadre étirée sur tout l'écran, filtre One Euro.
- **Saisir** : pincer pouce et index (ratio distance pouce–index / taille de la main, mesure mixte 2D+3D, hystérésis). Pincement bref sans bouger = clic.
- **Poing** : ferme le poing puis rouvre la main : l'endroit où la main se rouvre devient le centre de l'écran. Le pincement est ignoré pendant le poing.
- **Dépôt précis** : au relâchement, la tuile est posée sur le dernier point où les doigts étaient encore serrés (le milieu pouce–index dérive quand ils s'écartent).
- **Une main aujourd'hui, deux demain** : chaque main est suivie séparément (clé gauche/droite), une seule pilote.

## Réglages (page de test, mémorisés dans le navigateur)

- **Mesure du pincement** : mixte (défaut), 3D ou 2D.
- **Calibrer le pincement** : 2 s main ouverte puis 2 s main pincée, déduit les seuils.
- **Inverser gauche/droite** : le sens des libellés dépend du flux caméra ; vérifier avec l'étoile ★.
- Lissage du curseur (« Lissage min », « Réactivité »), main de contrôle, GPU ou CPU, 1 ou 2 mains.

## Mesures (M1 Pro 16 Go, Chrome, GPU, 640×480)

| Essai | Inférence moy. / p95 | Saccades > 50 ms | Mémoire JS | Pincement |
|---|---|---|---|---|
| 1 (version initiale) | 19,4 / 28 ms | 2 (382 ms, au démarrage) | 55 Mo | cycles non comptabilisés |
| 2 (poing, mesure mixte) | 19,3 / 24,6 ms | 2 (319 ms) | 56 Mo | 39 changements = 18 glissés + 1 clic |
| 3 (dépôt rembobiné) | 18,3 / 24,3 ms | 1 (284 ms) | 58 Mo | main détectée dans 96 % des images |

- Détection : 30 img/s, à la cadence de la caméra.
- Ratio pouce–index : main ouverte p50 0,53 (p05 0,44, p95 0,86) ; main pincée p50 0,25 (p05 0,17, p95 0,45). Seuils actuels : 0,30 (saisir) et 0,48 (relâcher).
- Relâchement (essai 3) : retard de détection p50 226 ms, dérive corrigée p50 35 px / p95 57 px.
- L'inférence tourne sur le thread principal : ~19 ms toutes les 33 ms.

## Limites connues

- **Thread principal** : sur l'accueil de Mission Control (animations, globe), le suivi pourrait faire saccader l'interface → Web Worker ou 20 img/s.
- **Séparation main ouverte / pincée étroite** : la main détendue (ratio ~0,5) est proche d'un pincement lâche (~0,3–0,45). Ouvrir franchement la main (ratio ~0,9) donne de meilleurs résultats.
- **Retard de relâchement** (p50 226 ms) : proche de la fenêtre de rembobinage (250 ms) ; à surveiller si un déplacement rapide juste avant le lâcher est rattrapé à tort.
- **Dépendance externe** : MediaPipe est la seule dépendance, hébergée en local (`vendor/`), alors que le projet vise « zéro dépendance ». Alternative native possible : Apple Vision (`VNDetectHumanHandPoseRequest`) via un outil Swift.
- Le serveur sert `.mjs` et `.wasm` en `application/octet-stream` : le bundle est donc publié en `.js`, et le `.wasm` passe par le repli d'Emscripten (message console sans gravité).
- Désactiver les « Réactions » macOS (effets vidéo) : un pouce levé déclencherait des effets.

## Suite possible

1. Intégrer à l'accueil de Mission Control (tuiles seules) : bouton d'activation à côté du micro Jarvis, commande vocale « active les gestes », survol en surbrillance. Touche plusieurs fichiers : passer par le mode Plan.
2. Web Worker pour l'inférence.
3. Gestes à deux mains (zoom, défilement).
