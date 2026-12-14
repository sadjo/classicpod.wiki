# Organisation du code

| Dossier | Contenu |
|---|---|
| `ios/Sources/ClassicPodCore` | Le cœur, testable sous Linux : modèle commun, protocole `MusicSource`, connexions, réglages, index hors ligne |
| `ios/Sources/ClassicPod` | L'app SwiftUI : molette, écrans, lecteur, carrousel, Spotify, hors ligne, aide |
| `ios/Tests` | Tests du cœur |
| `ios/Resources` | `Info.plist`, icône, manifeste de confidentialité |
| `docs/` | Site et mode d'emploi (GitHub Pages) |
| `.github/` | Workflows (tests, App Store) et formulaires de tickets |

## Le cœur

- **`Library.swift`** : modèle commun (`Track`, `AlbumItem`, `ArtistItem`, `PlaylistItem`, `ItemID`, `CoverRef`) et
  protocole **`MusicSource`** (artistes, albums, titres, playlists, recherche, flux, pochettes). L'app ne connaît que ce
  protocole : chaque service a son adaptateur.
- **Adaptateurs** : `AudioStationSource` (+ `AudioStationClient`), `SubsonicSource`, `JellyfinSource`, `SpotifySource`
  (API web, PKCE, sans secret).
- **`Offline.swift`** : index des titres gardés sur l'iPhone (titres seuls, albums, playlists, fichiers partagés).
- **`Settings.swift`** : réglages, décodage tolérant (un réglage ajouté prend sa valeur par défaut).

## L'app

- **`AppModel`** : pile d'écrans pilotée par la molette (`scroll`, `select`, `menu`, `longPress`), connexions.
- **`Screens`, `Favorites`, `OfflineScreens`, `Guide`, `Support`** : les écrans, construits comme des listes de
  `MenuItem` (titre, sous-titre, action, action maintenue).
- **`Views`, `ClickWheel`, `Carousel`** : l'affichage ; **`Theme`**, **`MenuIcons`** : couleurs et pictogrammes dessinés.
- **`Player`** : lecture locale (AVPlayer) ; **`RemotePlayback`** + **`SpotifyRemote`** : lecture confiée à l'app
  Spotify (API web pour la file, kit iOS App Remote pour le pilotage direct).
- **`OfflineStore`** : téléchargements « Sur l'iPhone ».
- **`Connections`, `Health`, `DataCache`** : connexions, état des services, cache des listes.

Les secrets (sessions, jetons, mots de passe) sont rangés dans le trousseau d'iOS (`Keychain.swift`), jamais dans les
réglages.
