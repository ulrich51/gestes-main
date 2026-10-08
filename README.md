# Gestes de la main — contrôle de Mission Control à la caméra

Déplacer, ouvrir, agrandir et parcourir les tuiles avec les mains, sans trackpad ni voix, à partir de la caméra intégrée du MacBook Pro.
Tout est local : les images ne quittent jamais la machine.

- **Dans Mission Control** : bouton **GESTES** dans la barre du haut (à côté du micro Jarvis), ou « Jarvis, active les gestes ».
- **Page de test et de réglage** : http://localhost:8765/gesture-test.html (Mission Control doit tourner, Chrome conseillé).

## Gestes

| Geste | Sur l'accueil | Dans les vues ouvertes et sous-tuiles |
|---|---|---|
| Viser | surligne la tuile | surligne ce qui est cliquable (bouton, lien, carte, ligne…) |
| Pincer pouce + index et déplacer | déplace la tuile (aimantation de la grille) | déplace une carte ou un panneau ; **fait défiler** la page si rien ne se glisse là |
| Pincement bref | sélectionne | sélectionne |
| **Double pincement** (même endroit, jusqu'à 2 s d'écart, lent ou vif) | ouvre la tuile | clique (ouvre une carte, bouton **← RETOUR**, lien…) |
| **Deux mains pincées** qui s'écartent / se rapprochent | agrandit / réduit la tuile visée (×0,6 à ×2, mémorisé) | sans effet |
| Poing fermé puis main rouverte | l'endroit où la main se rouvre devient le centre de l'écran | idem |

La tuile agrandie est celle que visait la main principale **avant** la deuxième main. « Réinitialiser l'accueil » remet les échelles à ×1.

## Utilisation

1. Cliquer sur **GESTES** (barre du haut) et autoriser la caméra, ou dire « Jarvis, active les gestes ».
2. Un anneau-curseur suit la main ; une petite vignette caméra avec le squelette de la main s'affiche en coin (✕ pour la masquer, le suivi continue).
3. Pour couper : recliquer sur le bouton, ou « Jarvis, désactive les gestes » (« coupe le suivi des mains »…). La caméra, LED comprise, s'éteint.

Toujours **éteint au chargement** : la caméra ne démarre jamais sans action explicite. Le suivi se met en pause si l'onglet est masqué.
Désactiver les « Réactions » macOS (effets vidéo), sinon un pouce levé déclenche des effets à l'écran.

## Où est le code

Le code vit dans les dépôts `mission-control` et `jarvis` ; ce dépôt-ci est la fiche de projet (tuile du dashboard, lien vers la page de test).

| Fichier | Rôle |
|---|---|
| `mission-control/web/gesture-core.js` | Moteur sans dépendance : filtre One Euro, pincement, poing, double pincement, zoom, recentrage, pointeur virtuel, machine à états |
| `mission-control/web/gesture-worker.js` | Worker d'inférence : MediaPipe hors du thread principal |
| `mission-control/web/gestures.js` | Intégration à Mission Control : bouton, caméra, curseur, vignette, pointeur sur toute la page, zoom des tuiles |
| `mission-control/web/gesture-test.html`, `gesture-test.js` | Page de test : points de la main, courbe du ratio, calibration, plateau d'essai, rapport de mesure |
| `mission-control/web/vendor/fetch-mediapipe.sh` | Télécharge MediaPipe Tasks Vision (bundles ESM et IIFE, WASM) et le modèle `hand_landmarker` (46 Mo, non versionné) |
| `jarvis/backend/actions.py` | Intention vocale « active / désactive les gestes » |

Première installation : `bash web/vendor/fetch-mediapipe.sh` dans `mission-control`.

## Comment ça marche

```
Caméra 640×480 → createImageBitmap → Worker : MediaPipe Hand Landmarker (21 points/main, GPU ou CPU)
  → page : moteur de gestes (curseur filtré, pincement, poing, double pincement, zoom)
  → pointeur virtuel : événements pointeur ET souris synthétiques → glisser-déposer existant de Mission Control (inchangé)
```

- **Curseur** : milieu pouce–index, zone centrale du cadre étirée sur tout l'écran, filtre One Euro.
- **Pincement** : ratio distance pouce–index / taille de la main (mesure mixte 2D+3D), hystérésis 0,30 / 0,48.
- **Mouvement jugé sur la paume**, pas sur le curseur : le milieu pouce–index dérive de ~35 px quand les doigts s'ouvrent.
- **Dépôt précis** : au relâchement, on retire la dérive des doigts (décalage curseur–paume) mais on garde le mouvement réel de la main.
- **Double pincement rapide** : une ouverture brève (hausse nette du ratio sur 2 images, paume immobile) sépare deux pincements vifs qui fusionneraient sinon.
- **Poing** : seuil 1,15 et confirmation sur 3 images (un pincement doigts repliés donne un score ~1,2).
- **Glisser ou défiler** : `installDragDelegation` (app.js) référence ses zones dans `window.gestureDragTargets` ; une saisie dessus envoie des événements de glisser, ailleurs elle fait défiler le contenu. Les surfaces à souris (carte du trafic, graphique de trading) reçoivent aussi des événements souris.
- **Cible de survol** : l'élément cliquable déclaré le plus proche, sinon l'ancêtre qui déclare le curseur « main » (le curseur est hérité, le plus profond n'est pas la bonne cible).

## Mesures (M1 Pro 16 Go, Chrome, GPU, 640×480)

| Essai | Inférence moy. / p95 | Saccades page > 50 ms | Détection | Remarque |
|---|---|---|---|---|
| 1 main, dans la page | 18,3 / 24,3 ms | 1 | 30 img/s | référence |
| 2 mains, dans la page | 29–34 / 44–47 ms | 9 à 37 | 25–29 img/s | thread principal saturé |
| **2 mains, worker** | 24–31 / 44–45 ms | **0** | 21–26 img/s | images abandonnées quand le worker est occupé |

- Double pincement : 21 réussis sur 44 pincements brefs (écart médian 908 ms, p95 1,8 s ; 28 ouvertures brèves détectées).
- Dépôt : retard de détection du relâchement p50 159 ms, dérive corrigée p50 16 px / p95 40 px.
- Faux poings : 4 images sur la session après le seuil 1,15 (803 avant).

## Vérifications

- Moteur : 51 vérifications automatiques sur des mains simulées (hystérésis, double pincement lent et rapide, zoom, poing, dépôt, calibration…).
- Intégration (Chrome headless, résultats MediaPipe simulés, vraie page Mission Control) : survol, glissé mémorisé, double pincement qui ouvre une vue, zoom d'une seule tuile mémorisé et remis à ×1, curseur conservé dans une vue ouverte, retour par le bouton RETOUR, défilement, événements souris sur une surface à souris, glissé d'une carte de la vue Projets.
- Voix : « Active les gestes » / « Désactive les gestes » → événement `action: gestures` + confirmation parlée.
- **Non vérifié avec de vraies mains** : le parcours complet dans les vues secondaires, les lecteurs vidéo, la carte du trafic et le graphique de trading.

## Réglages (page de test, mémorisés dans le navigateur et repris par Mission Control)

Mesure du pincement, calibration, inversion gauche/droite, seuil du poing, délai max du double pincement, double pincement rapide, cadence max, 1 ou 2 mains, inférence dans le worker ou dans la page, lissage du curseur.

## Limites connues

- Un double pincement **clique n'importe quel élément**, y compris des boutons d'action (RESCAN…). Seul « ⚡ CLAUDE ICI » a une confirmation, et cette fenêtre native se valide à la souris ou au clavier.
- Les poignées de redimensionnement du globe et de la météo (`setPointerCapture` non protégé) ne répondent pas aux gestes.
- Le zoom ne s'applique qu'aux tuiles d'accueil.
- À deux mains le worker plafonne (~30 ms par image) : 21 à 26 img/s de détection. Piste : image plus petite.
- La main détendue (ratio ~0,5) reste proche d'un pincement lâche ; ouvrir franchement la main aide.
- Dépendance externe : MediaPipe (hébergée en local, `vendor/`), alors que le projet vise « zéro dépendance ». Alternative native : Apple Vision.
- Le serveur sert `.mjs` et `.wasm` en `application/octet-stream` : le bundle ESM est publié en `.js`, le `.wasm` passe par le repli d'Emscripten (message console inoffensif).
- Chrome seulement pour l'instant (Comet non testé).

## Suite possible

1. Zoom des cartes dans les vues secondaires ; gestes à deux mains supplémentaires.
2. Protéger les actions sensibles (confirmation par geste) avant de généraliser le clic.
3. Image plus petite ou autre réglage pour gagner de la cadence à deux mains.
