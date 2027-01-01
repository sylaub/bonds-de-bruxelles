# Bonds de Bruxelles

Jeu d'arcade 2D à défilement horizontal, style manga. Un lapin gris bondit à travers six quartiers de Bruxelles pour attraper de la nourriture, en évitant les renards.

## Jouer

Ouvrir `index.html` dans un navigateur : le fichier est autonome, sans dépendance ni connexion. Les deux fichiers d'icône ne servent qu'au raccourci d'écran d'accueil.

- **Tracer un trait** : crée une rampe d'encre sur laquelle le lapin court.
- **Toucher l'écran** : saut, puis second saut en l'air.
- **Retomber sur un renard** : 50 points, puis 100, 150 et 200 si l'on enchaîne sans retoucher le sol, le tout multiplié par la série en cours. Se faire mordre coûte une vie sur trois.
- **Mode facile** : une bulle « ! » annonce chaque renard. **Mode normal** : seule la cachette bouge avant l'attaque.

Six chapitres, avec choix du chapitre de départ : la Grand-Place, les Marolles, le canal, les étangs d'Ixelles, le toit du tram et l'Atomium.

Pensé pour iPad (doigt et stylet), jouable aussi sur téléphone et à la souris.

## Modifier

Le code est dans `src/index.src.html`. Après une modification, régénérer le fichier final :

```sh
python3 build.py
```

## Technique

HTML5 Canvas 2D, décors en perspective calculée, Pointer Events, sons et musiques synthétisés avec Web Audio. Même moteur que [Ventre à terre](https://github.com/sylaub/ventre-a-terre).

## Sécurité et vie privée

- Aucune donnée collectée, aucun traceur, aucune connexion vers un autre site. Seuls le record, le mode et le réglage du son sont gardés dans le navigateur.
- Aucune bibliothèque externe.
- Une politique de sécurité du contenu (CSP), calculée par `build.py`, n'autorise que le script et les styles du jeu. Ne pas modifier `index.html` à la main : il ne fonctionnerait plus.

## Droits et licences

- **Code** : © 2026 Syl20, licence MIT (voir `LICENSE`).
- **Portrait du lapin** (`src/lapin.webp`, également intégré dans `index.html` et dans les icônes `apple-touch-icon.png` et `icon-512.png`) : © 2026 Syl20. Tous droits réservés, non couvert par la licence MIT. Pour réutiliser le jeu, remplacez cette image par la vôtre.
- **Police Dela Gothic One** : © 2020 The Dela Gothic Project Authors, SIL Open Font License 1.1 (voir `src/LICENSE-Dela-Gothic-One.txt`).

Jeu réalisé avec l'aide de Claude (Anthropic).
