# Compiler et tester

L'app est un **paquet Swift** (iOS 17, SwiftUI) compilé avec [xtool](https://github.com/xtool-org/xtool),
sous **Linux** ou **macOS** : pas besoin de Xcode pour développer.

## Prérequis

- Docker (le script construit une image avec Swift et xtool) ;
- le SDK iOS extrait de `Xcode.xip` (une fois) ;
- un compte Apple (gratuit ou développeur) pour signer et installer sur un iPhone.

```sh
scripts/xtool.sh setup                  # une fois : compte Apple et SDK iOS
scripts/xtool.sh dev build              # compiler
scripts/xtool.sh dev                    # compiler, signer et installer sur l'iPhone (USB ou Wi-Fi)
```

En Wi-Fi, l'iPhone est joint par [netmuxd](https://github.com/jkcoxson/netmuxd) : `scripts/netmuxd-install.sh`.

## Tests du cœur

Le cœur (`ClassicPodCore`) ne dépend ni de UIKit ni de SwiftUI : il se teste sous Linux, sans iPhone.

```sh
cd ios && swift test
```

Les tests utilisent [Swift Testing](https://github.com/swiftlang/swift-testing). Ils tournent aussi à chaque envoi
sur GitHub (workflow **Tests**, Swift 6.1).

Essais contre de vrais serveurs (facultatifs) : variables `SUBSONIC_URL`, `SUBSONIC_USER`, `SUBSONIC_PASS`,
`JELLYFIN_URL`, `JELLYFIN_USER`, `JELLYFIN_PASS`.

## Spotify en développement

Le *Client ID* de l'app Spotify de l'éditeur est injecté à la publication (secret `SPOTIFY_CLIENT_ID`). Sans lui,
l'app demande le Client ID d'une app créée sur [developer.spotify.com](https://developer.spotify.com/dashboard) :
Redirect URI `classicpod://spotify`, API *Web API* et *iOS*, bundle iOS de votre build.
