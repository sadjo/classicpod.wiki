# Publication sur l'App Store

Le workflow **App Store** (`.github/workflows/appstore.yml`) se lance à chaque étiquette `v*` (ou à la main), une fois
la variable du dépôt `APPSTORE_ENABLED` à `true`.

Étapes : tests → compilation Release avec xtool (macOS) → icône compilée (`Assets.car`) → signature *Apple
Distribution* du kit Spotify puis de l'app → envoi à App Store Connect (TestFlight). La soumission à la relecture se
fait ensuite dans App Store Connect.

## À chaque version

1. Compléter `CHANGELOG.md` (nouveautés, améliorations, corrections) : il sert aussi au texte « Nouveautés » de la
   version dans App Store Connect.
2. Passer `CFBundleShortVersionString` à la nouvelle version, publier, puis lancer le workflow (étiquette `vX.Y`).

## Secrets du dépôt

| Secret | Contenu |
|---|---|
| `APPLE_DIST_CERT_P12`, `APPLE_DIST_CERT_PASSWORD` | certificat *Apple Distribution* (.p12 en base64) et son mot de passe |
| `APPSTORE_PROFILE` | profil de provisionnement App Store (base64) |
| `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_P8` | clé d'API App Store Connect (.p8 en base64) |
| `SPOTIFY_CLIENT_ID` | Client ID de l'app Spotify de l'éditeur |

## Fiche App Store Connect

- URL d'assistance : https://sadjo.github.io/classicpod/fr/assistance.html
- Politique de confidentialité : https://sadjo.github.io/classicpod/fr/confidentialite.html
- Confidentialité de l'app : aucune donnée collectée (voir `ios/Resources/PrivacyInfo.xcprivacy`).
- Chiffrement : exempté (`ITSAppUsesNonExemptEncryption = false`).
