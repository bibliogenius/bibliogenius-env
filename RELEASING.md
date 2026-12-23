# Releasing BiblioGenius

Procédure de release de bout en bout pour l'app (iOS / macOS / Android).
Le site web et le hub ont des cadences de déploiement indépendantes (voir bas de page).

## Prérequis (configuration unique)

fastlane doit être configuré — voir `bibliogenius-app/fastlane/README.md` :
Gemfile, `fastlane/.env`, entrées Keychain (`bg-*`), certificats Apple, profiles.

Important : lancer fastlane **sans** `bundle exec` (ça pollue l'environnement et
casse CocoaPods — détail dans l'en-tête du Fastfile). Les cibles `make ship*`
s'en chargent déjà correctement.

## 0. Intégrer les traductions (Weblate)

Les traductions faites sur Hosted Weblate
(https://hosted.weblate.org/projects/bibliogenius/app/) arrivent sur la branche
`weblate` de `bibliogenius-app`, jamais sur `main`. Elles n'entrent dans l'app
qu'à cette étape, avant le bump : le tag doit contenir les `.po` à jour.

Réglages du composant dont dépend cette procédure : style de fusion « Refonder »
(rebase) et force push activé. La branche `weblate` est ainsi toujours `main`
plus les commits de Weblate, et se fusionne en avance rapide. Ne jamais commiter
à la main sur `weblate` : le prochain envoi de Weblate l'écraserait.

1. Weblate, composant App > Opérations > **Verrouiller** : plus aucune
   traduction ne bouge pendant la préparation.
2. Opérations > Dépôt > **Valider** puis **Envoyer**. Plus aucune unité ne doit
   être en attente. « N commits sortants » reste affiché tant que `main` n'a
   pas repris ces commits : c'est normal.
3. Depuis la racine : `make weblate-sync`. La commande intègre `origin/weblate`
   à `main` en avance rapide, puis passe en revue les entrées que Weblate a
   marquées « à revoir » (`#, fuzzy`) : l'app ne les affiche pas et montre
   l'anglais à la place. Weblate les marque dans toutes les langues dès qu'un
   texte anglais change, même quand la traduction était déjà juste.
   - Les marques prouvées fausses par l'historique (traduction changée dans le
     même commit que l'anglais) sont retirées seules.
   - Les autres sont listées avec l'ancien et le nouveau texte anglais à côté
     de la traduction. Corriger celles qui ne vont plus, puis relancer en
     validant les autres : `make weblate-sync ACCEPT="de it bg:return_book_btn"`
     (une langue entière, ou `langue:clé`).
   - La commande s'arrête tant qu'une marque reste dans une langue proposée par
     l'app. Celles des langues non proposées (ja, ko, zh) sont seulement
     listées : elles signalent le travail aux traducteurs.

   Si l'avance rapide est refusée, `main` a bougé depuis le dernier passage de
   Weblate : Opérations > Dépôt > **Mettre à jour**, puis **Envoyer**, et
   recommencer.
4. La même commande lance les contrôles (`msgfmt`, `dart tools/validate_po.dart`,
   `test/unit/po_parser_test.dart`). Lire ensuite `git diff` puis
   `git diff <tag précédent> -- assets/i18n/` en diagonale : une nouvelle langue
   reste invisible tant qu'elle n'est pas ajoutée à `supportedLocales`
   (`lib/services/translation_service.dart`). Commiter les marques retirées
   (`chore(l10n): clear review marks on translations already up to date`).
5. `git push origin main`.
6. Une fois la version taguée (étape 1), Weblate > Opérations >
   **Déverrouiller**. Le webhook Codeberg lui fait reprendre `main`.

## 0 bis. Avant le tag : recette et notes de version

`make release` pose et pousse le tag : tout ce qui doit y figurer est commité
avant. Une fois le tag poussé, un correctif demande une nouvelle version.

1. **Tests complets**, une fois, sur le code à livrer :

   ```
   (cd bibliogenius && cargo fmt && cargo clippy -- -D warnings && cargo test)
   (cd bibliogenius-app && flutter analyze lib/ && flutter test)
   ```

   Plus `make phpunit` dans `bibliogenius-hub` si le hub a changé. Une
   fonctionnalité qui change le contrat du hub se livre hub d'abord, app ensuite.
2. **Recette manuelle**, selon le type de version (tableau de
   `.agents/instructions/policies.md`) : chaque correctif pour un patch, chaque
   nouveauté sur de vrais appareils pour une mineure, `QA_NON_REGRESSION.md`
   pour une majeure.
3. **Essais en attente** : passer en revue les tickets et recettes marqués
   « à faire avant x.y.z ». Chacun est soit fait, soit reporté par une décision
   explicite.
4. **Notes de version** : écrire `bibliogenius-app/fastlane/release_notes/x.y.z.txt`
   (format : « Notes de version des stores », étape 2), vérifier avec
   `make release-notes V=x.y.z` (`V` est nécessaire tant que `pubspec.yaml`
   porte l'ancienne version), relire, commiter dans `bibliogenius-app`.

## 1. Bumper la version

```
make release V=x.y.z
```

- Met à jour la version dans `bibliogenius/Cargo.toml`, `bibliogenius-app/pubspec.yaml`
  (build number auto-incrémenté) et `README.md`.
- Met à jour `Cargo.lock`.
- Commit + push sur `bibliogenius` et `bibliogenius-app`.
- Pose le tag `vx.y.z` sur `bibliogenius` et `bibliogenius-app`.

Le hub et le site web ne sont pas touchés (cadences indépendantes).

## 2. Builder et uploader les apps

```
make ship
```

Build + signe + upload les 4 plateformes, puis affiche un résumé :

- iOS → TestFlight
- macOS → TestFlight
- Android → Play Console, track `internal`, statut `draft`
- Linux, en dernier → `make build-linux` puis `make ship-linux` : l'AppImage
  est en ligne **tout de suite** sur bibliogenius.org (pas de revue), le snap
  part en `candidate` (voir « Linux desktop » plus bas). Docker doit tourner.

Une seule plateforme : `make ship-ios`, `make ship-mac`, `make ship-android`,
`make build-linux && make ship-linux`.

`make ship` continue même si une plateforme échoue (résumé final), et sort en
erreur si au moins une a échoué. Compter ~30 min pour les 3 plateformes des
stores, plus le build Linux et le build Launchpad. Si seul le snap a échoué,
l'AppImage est déjà en ligne : relancer `make ship-snap`.

### Notes de version des stores

Chaque cible `ship*` commence par `make release-notes`. Le fichier s'écrit avant
le tag (étape 0 bis) :
`bibliogenius-app/fastlane/release_notes/x.y.z.txt` (version de `pubspec.yaml`,
sans suffixe de bêta ni numéro de build), sur le modèle de la version
précédente : un bloc `=== SHORT ===` et un bloc `=== FULL ===`, une balise par
langue (`<fr-FR>…</fr-FR>`). Langues obligatoires : en-US, fr-FR, de-DE,
es-ES, it-IT, pt-BR, tr-TR, bg ; en-GB et es-419 reprennent en-US et es-ES
sauf si on les écrit. Rédaction : texte français, puis brouillon des autres
langues par Claude, relu avant commit. Le fichier est public dès le push.

La cible refuse un fichier absent, une langue manquante ou un texte trop long,
et dit lequel. Où va chaque bloc :

| Store | Bloc | Limite | Envoi |
|---|---|---|---|
| Google Play (10 langues) | SHORT | 500 | `ship-android`, notes de la version du track `internal`, recopiées dans les brouillons beta, 0.8.8 et production ; la fiche n'est jamais touchée |
| App Store, « Nouveautés » (7 langues) | FULL | 4 000 | `ship-ios` / `ship-mac`, avant le build ; crée la version App Store si besoin, ne la soumet pas |
| TestFlight, « What to Test » | SHORT en-US | 4 000 | `ship-ios` / `ship-mac` |
| Microsoft Store (8 langues) | FULL | 1 500 | à la main : `make release-notes-microsoft` copie chaque langue tour à tour, `L=fr` une seule ; texte complet dans `bibliogenius-app/build/release_notes/x.y.z/microsoft-store.txt` |

Côté Apple, le lane s'arrête si une version App Store autre que x.y.z est
ouverte (deliver la renommerait), et n'envoie que les langues déjà présentes
sur la fiche (deliver créerait les autres). Si x.y.z est déjà en vente, les
« Nouveautés » ne sont pas touchées.

Notes corrigées après l'envoi des builds : `make release-notes-push` les
renvoie sans rien rebuilder (App Store, TestFlight du build de `pubspec.yaml`,
release Play du track `internal`, ou d'autres canaux avec
`TRACKS="beta 0.8.8 production"`). Play seul : `make release-notes-push-android`. Les « Nouveautés » ne changent plus une fois
la version en revue ou en vente.

Chaque cible `ship*` exécute aussi `make check-migration` : rejeu de la chaîne
complète de migrations DB sur une **copie** d'une vraie bibliothèque à l'ancien
schéma (`bibliogenius.db` à la racine par défaut, surchargeable via
`REAL_DB=/chemin/vers/base.db`). Une migration qui passe sur une base de dev
propre peut briquer un vrai device (incident 1.1.0-beta : `foreign_key_check`
avortait sur les lignes sentinelles `peer_id = 0` du cache annuaire) — ce
garde-fou bloque l'upload avant. Le fichier source n'est jamais modifié.

Chaque cible `ship*` exécute aussi `make check-release-env` : `bibliogenius-app/.env`
est un asset embarqué dans l'app, et un build release ne l'ignore pas (`HUB_URL`
renseigné = hub utilisé, le repli vers la prod ne joue que si la clé est absente
ou vide). Un `.env` laissé sur staging après une recette partirait donc dans les
stores. La cible refuse de partir si `HUB_URL` vise autre chose que
`https://hub.bibliogenius.org` ; clé absente, commentée ou vide = OK. Elle ne
touche ni `flutter run`, ni `flutter build`, ni `make sideload-apk`.

Note macOS : `make ship-mac` rebuild le backend Rust (~3-5 min). Pour réutiliser
un build Rust existant : `cd bibliogenius-app && fastlane mac upload skip_rust:true`.

## 3. Publier (étapes manuelles dans les consoles)

Les lanes déposent les builds dans les pipelines de staging. Le passage en
production se décide à la main, quand tu es prêt :

- **App Store Connect** (iOS + macOS) : la version et ses « Nouveautés » sont
  déjà en place (voir « Notes de version des stores ») : sélectionner le build
  uploadé, *Submit for Review*.
- **Play Console** (Android) : `make ship-android` dépose le build sur
  `internal`, puis en brouillon, avec ses notes, sur le test ouvert (`beta`), le
  test fermé (`0.8.8`) et la production. Ouvrir chaque brouillon et publier
  ceux qu'on veut : rien ne part sans ce geste. Build déposé avant cette
  étape : `make play-drafts`.
- **Microsoft Store** (Windows) : le tag `v*` lance « Build Windows » sur GitHub ;
  télécharger l'artefact `bibliogenius-msix`, le déposer dans Partner Center
  (soumission > Packages), coller les notes de chaque langue
  (`make release-notes-microsoft`), soumettre. Chaque soumission doit augmenter x.y.z :
  le numéro de build après `+` est ignoré dans la version du paquet.

## Linux desktop (cadence indépendante, auto-hébergé)

Linux n'a pas de fastlane ni de CI ; `make ship` l'inclut en dernier, mais les
cibles restent lançables seules. Le build se fait depuis le
Mac via Docker (émulation `linux/amd64` qemu, lent mais reproductible) et la
distribution est auto-hébergée sur le VPS, derrière une URL stable.

```
make build-linux    # produit dist/BiblioGenius-Linux-x64.AppImage (+ .sha256)
make ship-linux      # rsync (SANS --delete) vers hub-vps:/var/www/bibliogenius.org/downloads/
```

- `make build-linux` construit l'image toolchain `docker/Dockerfile.linux-build`
  (Ubuntu 22.04 LTS, choisie pour la compat glibc), monte les deux repos
  (`bibliogenius` Rust + `bibliogenius-app` Flutter) en siblings, compile le
  backend Rust (`x86_64-unknown-linux-gnu`), lance `flutter build linux
  --release`, injecte le binaire dans `bundle/backend/`, puis emballe le bundle
  dans une **AppImage** via `appimagetool` (un AppDir + AppRun + .desktop +
  icône) et écrit le `.sha256` à côté. Le premier run est long (qemu +
  `flutter precache`) ; l'image est ensuite en cache.
- `make ship-linux` dépose l'AppImage et son `.sha256` via rsync **sans**
  `--delete` (réutilise ton accès SSH `hub-vps`, aucun secret en CI). Crée
  `downloads/` côté serveur au besoin. Il enchaîne ensuite sur `make ship-snap`.
- `make ship-snap` (Snap Store) : snapcraft ne construit pas sur macOS, le
  build se fait donc sur Launchpad (`snapcraft remote-build`, build **public**).
  La cible copie `docker/snap/snapcraft.yaml` seul dans un dépôt git jetable
  (`dist/snap-build/`), y inscrit le SHA256 de `dist/`, et Launchpad télécharge
  l'AppImage publiée en vérifiant cette empreinte. La version vient du bundle
  (`version.json`). Le snap est ensuite envoyé sur le canal `SNAP_CHANNEL`
  (`candidate` par défaut ; `SNAP_CHANNEL=edge make ship-snap` pour un build
  de test). Le passage en `stable` reste manuel, après la recette Linux :
  `snapcraft release bibliogenius <révision> stable` (révision affichée par
  `ship-snap` ou par `snapcraft status bibliogenius`). Si l'étape échoue,
  l'AppImage est déjà en ligne : corriger puis relancer `make ship-snap` seul.
  Prérequis (une fois) : `brew install snapcraft`, autorisation Launchpad au
  premier build, identifiant Store au trousseau macOS sous
  `bg-snapcraft-credentials` (commande dans le commentaire de la cible).

Modèle de dépendances : l'AppImage **ne bundle pas** GTK/X11 ; elle s'appuie sur
les libs système de l'hôte (d'où le build sur Ubuntu 22.04 pour la compat glibc).
On utilise donc `appimagetool` sur un AppDir fait main, pas `linuxdeploy` (qui
embarquerait les libs système et changerait l'empreinte).

Politique de conservation : un seul fichier `BiblioGenius-Linux-x64.AppImage`,
écrasé à chaque release. URL stable, pas de rotation ni d'historique côté serveur.
`downloads/` est dans le `.deployignore` du site, donc le `make deploy` du site
(qui utilise `--delete`) n'efface jamais le binaire.

URLs publiques :
- https://bibliogenius.org/downloads/BiblioGenius-Linux-x64.AppImage
- https://bibliogenius.org/downloads/BiblioGenius-Linux-x64.AppImage.sha256

Liée depuis l'accueil et la page Contribuer du site (`bibliogenius-website/`,
liens FR/EN/ES/DE + templates).

Pour valider l'AppImage sans machine Linux, voir `docker/README.md`
(service `linux-appimage` + `verify_linux.sh`).

Windows est construit par GitHub Actions (`release-windows.yml`) : installeur
`BiblioGenius-Setup.exe` (artefact `bibliogenius-windows`, à reposer sur
bibliogenius.org/downloads/) et paquet Store `bibliogenius-msix`.

## Site web (cadence indépendante)

Le site annonce une version quand les stores la servent, pas quand le tag est
posé : c'est pour ça qu'il n'est pas couplé à `make release`.

```
make changelog            # 1. squelettes pour chaque tag pas encore documenté
                          #    (ou: make changelog V=x.y.z, avant même le tag)
                          # 2. rédiger les puces dans bibliogenius-website/_changelog/fr.md
                          #    et en.md, supprimer le commentaire <!-- changelog-draft -->
make site                 # 3. quand les stores sont en ligne : vérifie que la section
                          #    existe et est rédigée dans chaque langue, écrit
                          #    _build/version.txt, build + rsync vers le VPS
                          #    (V=x.y.z pour publier une autre version que le dernier tag)
```

`make site` refuse de déployer tant qu'une section manque, est vide ou contient
encore le brouillon, dans l'une des langues. Le déploiement seul, sans ce
contrôle : `cd bibliogenius-website && make deploy`.

`make site` publie aussi `app-version.json`, que l'app lit pour annoncer une
nouvelle version (ADR-074). Si un store ne sert pas encore la version au moment
du déploiement, l'indiquer dans `bibliogenius-website/_build/app_versions.json`
(format en tête de `_build/app_version.py`), puis retirer l'entrée une fois le
store à jour.

## Hub (cadence indépendante)

`bibliogenius-hub` se déploie selon son propre cycle. Le couplage avec l'app est
au niveau du **protocole**, pas du numéro de version — non concerné par `make release`.

## Resynchroniser tous les fichiers de version

Cas rare : `make version V=x.y.z` applique le bump de version aux 5 emplacements
(Rust, Flutter, hub `composer.json`, site `version.txt`, README) sans rien
committer. Utile pour un réalignement ponctuel.
