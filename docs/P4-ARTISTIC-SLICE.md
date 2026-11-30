# P4 · Cour d’automne

P4 est une expérience de développement Three.js 0.187.0. Le jeu Phaser, ses données, le témoin P3, les références graphiques historiques et les huit barrières du Harness V2 restent ceux du dépôt. La cour et les personnages sont fictifs. Leur usage institutionnel dépend des revues Q8.

## Périmètre et sources

Le travail part de `3efa2b852cdcd004ff34117fd29962706de954b8`, alors commun à `main` et `origin/main`. `python tools/artistic-slice/verify-brief.py <package.zip>` vérifie le manifeste fourni et les cinq PNG, dimensions comprises. ART-01 fixe la composition, les deux planches individuelles ART-02 priment sur la synthèse, la cinquième image décrit l’ancien prototype. Les PNG restent des références du brief. Le modèle architectural authentique ART-03 et les droits associés restent à établir. [Manifeste du brief](../experiments/artistic-slice/art/references.json)

| Livrable | Source et contrôle |
| --- | --- |
| Cour 3D | 17 maillages sémantiques exportés et 51 205 triangles. Brique, pavés, écorce et ardoise avec couleurs et normales intégrées. [Source et provenance](../experiments/artistic-slice/art/CAMPUS.md) |
| Avatar et Antoine | 52 638 et 52 634 triangles, deux morphologies, six clips chacun, 19 articulations par personnage. Le portrait est rendu depuis le modèle d’Antoine. [Sources et licence CC0 1.0](../experiments/artistic-slice/art/CHARACTER-SOURCES.md) |
| Chaîne d’assets | Blender 4.3.2, scripts reproductibles, export glTF 2.0, puis compression Meshopt et vérification Khronos. [SHA-256, dimensions des textures et clips](../experiments/artistic-slice/art/manifest.json) |
| Parcours | Déplacements clavier/tactile, caméra suiveuse, carte fixe, collisions, trois interactions et chemin sans moteur. Le carnet et le comparateur sont partagés avec le prototype et le stockage P4 est isolé. [Guide et commandes](../experiments/artistic-slice/README.md) |
| Données | 16 offres Parcoursup 2026 issues du catalogue contrôlé. La provenance champ par champ et les valeurs absentes sont affichées dans le comparateur. [Registre des sources](SOURCES.md#catalogue-parcoursup) |

Les trois scènes éditables s’ouvrent dans Blender avec leurs textures. Les exports bruts, le portrait et les trois paquets GLB conditionnés ont été reproduits à l’octet près. À cadrage fixe de 1 280 × 720, l’écart absolu moyen entre le rendu des exports bruts et celui des paquets Web est de 0,025 % de l’échelle RGB. 1 910 pixels sur 921 600 présentent au moins un canal dont l’écart dépasse 4 sur 255. Les prises et les mesures sont conservées dans les preuves de livraison.

## Comparaison avec les planches

| Point | Interprétation de la tranche et écart résiduel |
| --- | --- |
| Composition ART-01 | Cadrage derrière l’avatar, Antoine proche du centre et portail dans l’axe. Les frondaisons de premier plan, les ailes de briques et la perspective encadrent l’allée. Sur mobile, l’angle portrait privilégie les deux personnages et la destination. |
| Lumière et matières | Clé chaude, lumière de ciel froide, ombre des arbres et relief des joints. La cour conserve un pavage mat, des vitrages simples et une végétation stylisée. Le décor ne comprend pas les reflets de pluie, le nombre de figurants ni la densité de matière du concept. |
| Identités ART-02 | Avatar bordeaux, capuche claire, pantalon sombre. Antoine porte un blouson marine, une capuche grise et un pantalon beige. Les visages, coiffures, morphologies et sacs sont distincts. La tranche utilise des gestes animés. Les expressions faciales et la finesse des textiles du concept ne sont pas atteintes. |
| Informations de jeu | HUD translucide à accent jaune, mission, progression, carte et raccourcis. Le mode mobile ajoute les commandes directionnelles. Les étiquettes existent en HTML et le parcours textuel donne accès au même contenu. |
| Mouvement | Clips de marche et course sur place, vitesse du monde calibrée sur le déplacement du pied d’appui, transition entre clips, suivi amorti de caméra et option de mouvement réduit. Le contact de semelle est approximatif et aucun IK sur décor n’est calculé en temps réel. |

## Recette fonctionnelle et sécurité

La révision de code et d’actifs testée est `91caad3dd46ceb078d2e072a5f1e5e2c9eed2313`. Les profils locaux utilisent Node 24.22.3, Chromium 156.0.8078.79 sous Linux et ANGLE SwiftShader sur deux vCPU et 8 Gio. Les mises en situation utilisent des réponses et notes synthétiques.

| Contrôle | Résultat |
| --- | --- |
| Historique et référence | Q1 à Q7 réussies. Le Harness V2 retrouve 28 tests unitaires, 9 scénarios Chromium, 6 autotests du harness et cinq comparaisons historiques à zéro pixel différent. [GitHub Actions sur le commit de code](https://github.com/darksathili-jpg/Watteau-horizon/actions/runs/45930003385) |
| Assets | Trois GLB contrôlés avec Khronos avant et après conditionnement. Zéro erreur de structure et 29 avertissements relatifs aux tangentes générées au rendu, dont 13 pour la cour et 8 par personnage. Les tests Chromium confirment le décodage Meshopt et la présence des textures. |
| Moteur | Quatre tests unitaires de déplacement et six scénarios Chromium réussis. Les traces montrent les cinq clips du joueur et les clips d’attente et de dialogue d’Antoine. Les trois interactions sont rejouées au clavier. La commande tactile est maintenue jusqu’au premier échange sur le profil mobile émulé. La course est accessible au clavier. |
| Accessibilité | Zéro violation axe sur cinq vues. Focus à l’ouverture et à la fermeture, commandes clavier, préférence de réduction, repli après GLB illisible et parcours sans moteur exercés. Le comparateur tient dans une fenêtre de 320 pixels CSS. Un essai CDP au zoom visuel de 200 % confirme le retour du focus après fermeture du dialogue sans moteur. |
| Données locales | Enregistrement, rechargement, export et effacement du carnet testés. La progression et les réflexions reprennent après rechargement. L’avatar repart du point d’entrée de la cour. L’effacement P4 conserve la clé du jeu historique. |
| Sécurité | Aucun secret détecté dans le périmètre du scanner Harness, aucune vulnérabilité signalée par les audits npm du jeu historique et de P4. Les requêtes HTTP observées dans les six scénarios sont des lectures de l’origine locale. La CSP P4 autorise les objets `blob:` pour les textures en mémoire et le WebAssembly de Meshopt. |

Le précontrôle a identifié un double chargement de React ainsi qu’un blocage des textures locales par la CSP. Vite déduplique les modules React et la politique P4 autorise les URL d’objets en mémoire. Le premier essai intégré a aussi montré un arrêt en retrait irrégulier devant Antoine, lié à la taille des sous-pas bloqués. Le correctif résout la fraction parcourable de chaque sous-pas. Le navigateur s’arrête à `z = −1,30981 m` pour un bord théorique à `−1,31 m`. Le test unitaire rejoue le contact avec six tailles de pas.

Le contrôle du mouvement échantillonne 91 poses par clip Blender. La pénétration maximale des semelles échantillonnées est de 7,7 mm en marche et de 6,8 mm en course. Les tests activent les clips et contrôlent la caméra, les transitions et les collisions. Les irrégularités de contact et le glissement pendant les transitions demandent un examen visuel sur matériel cible. [Rapport de contact](../experiments/artistic-slice/art/character-contact.json)

## Mesures de performance

Le serveur de recette sert le même paquet gzip sur les deux profils. Les cinq démarrages ouvrent chacun un contexte de navigateur avec cache désactivé. La disponibilité est le premier rendu signalé avec les commandes prêtes. Le transfert maximal inclut les corps HTTP encodés et les en-têtes comptés par Chromium. La série de cadence conserve les intervalles des callbacks de rendu pendant une fenêtre demandée de 60 secondes. L’enregistrement vidéo s’exécute à part.

| Profil | Disponibilité médiane et seuil | Transfert maximal et seuil | Intervalle p95 et seuil |
| --- | ---: | ---: | ---: |
| Bureau 1 440 × 960 | 1 077 / 2 500 ms · PASS | 2 734 109 / 3 145 728 octets · PASS | 1 933,3 / 25 ms · **FAIL** |
| Mobile émulé 390 × 844 | 822,6 / 3 500 ms · PASS | 2 734 109 / 3 145 728 octets · PASS | 499,9 / 40 ms · **FAIL** |

Le trajet de bureau a enregistré 54 intervalles sur 59,88 s. Le trajet mobile en a enregistré 151 sur 59,68 s. La première campagne, archivée à part, avait aussi dépassé les deux seuils de cadence. Les dix chargements finaux ont terminé sans erreur réseau ou de page. Ces observations caractérisent le rendu logiciel de la machine de recette. Les performances sur GPU et appareils physiques cibles restent à mesurer.

Le profil artistique ressort en **FAIL** sur la cadence. La démonstration Three.js reste disponible pour la revue de développement et Phaser reste le moteur du prototype. La position de départ, les actifs et le niveau de détail de cette tranche sont conservés dans le paquet de prévisualisation. [Résultats structurés](../evidence/p4/receipt.json)

## Captures de recette

- [Cadrage de bureau 16:9](../evidence/p4/00-cadrage-16-9.png)
- [Vue mobile émulée](../evidence/p4/05-campus-mobile.png)
- [Première interaction et portrait d’Antoine](../evidence/p4/02-dialogue-ordinateur.png)

Deux vidéos Chromium de 30,44 s et 19,04 s montrent la marche et le premier dialogue, sur ordinateur et mobile émulé. Les traces des six scénarios et les séries de performance brutes accompagnent l’archive de preuves.

## Diffusion

Le paquet P4 est une prévisualisation statique de développement. Aucun déploiement P4 public ni diffusion élèves n’a été effectué. Les pièces ART-03, la revue artistique, l’accessibilité manuelle avec lecteur d’écran et les mesures sur ordinateur du lycée, Android et iOS réels restent à fournir. Q8 attend les six attestations authentiques liées à la révision pour les droits, l’accessibilité, les appareils cibles, le catalogue et les licences, la confidentialité et l’autorisation institutionnelle. La sélection du moteur et la recette artistique finale demeurent ouvertes.
