# Android

L'app Android est dans `android/` : **Kotlin + Jetpack Compose**, lecture par **Media3** (ExoPlayer, notification,
écran verrouillé). Elle reprend les écrans, la molette et les connexions de l'app iPhone (Synology Audio Station,
Subsonic / OpenSubsonic, Jellyfin / Emby, Spotify piloté). Android 8.0 (API 26) ou plus récent, cible API 36.

## Organisation

| Module | Contenu |
|---|---|
| `android/core` | Cœur sans interface (Kotlin JVM) : modèle commun, connexions, réglages, index hors ligne ; testé sans téléphone |
| `android/app` | App Compose : molette, écrans, lecteur, pochettes, titres gardés sur le téléphone, feuilles de saisie |
| `android/toolchain` | Images Docker : compilation (JDK 21, SDK Android, Gradle) et émulateur sans fenêtre |

Le cœur est un port du `ClassicPodCore` Swift ; ses tests reprennent ceux de l'iPhone.

## Compiler et tester (Docker, rien à installer sur le poste)

```sh
scripts/android.sh ./gradlew :core:test           # tests du cœur
scripts/android.sh ./gradlew :app:assembleDebug   # APK de développement (paquet me.sadjo.classicpod.dev)
scripts/deployer-android.sh                       # compiler et installer sur le téléphone (USB) ou l'émulateur
scripts/deployer-android.sh 192.168.0.42:5555     # … en Wi-Fi (débogage sans fil déjà appairé)
```

Sans téléphone : `scripts/android-emulateur.sh` démarre un émulateur sans fenêtre dans Docker (KVM requis), puis
`scripts/deployer-android.sh`. Le poste y est joignable à l'adresse `10.0.2.2` (serveur de test local).
`scripts/android-navigateur.sh` fait les deux et diffuse l'écran dans un navigateur du réseau local
([ws-scrcpy](https://github.com/NetrisTV/ws-scrcpy)) : on essaie l'app au doigt depuis un téléphone ou une tablette.

Essais contre de vrais serveurs (ignorés sans variables) :

```sh
SUBSONIC_URL=https://demo.navidrome.org SUBSONIC_USER=demo SUBSONIC_PASS=demo \
  scripts/android.sh ./gradlew :core:test --tests '*ServeursTest*'
```

## Publication sur Google Play

Workflow **Google Play** (`.github/workflows/googleplay.yml`) : à chaque étiquette `v*`, tests, AAB signé avec la clé
d'envoi, envoi sur la piste de test interne. Les secrets et la mise en place (premier envoi manuel, compte de service,
test fermé de 14 jours exigé par Google pour un nouveau compte) sont décrits en tête du workflow.
