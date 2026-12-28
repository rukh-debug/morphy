# Morphy

Personal Morphe patches repository for **Waze** (`com.waze`), **YouTube Music** (`com.google.android.apps.youtube.music`), and future custom Android app patches.

## Add to Morphe

**One tap** (open on the phone that runs Morphe Manager):
[**Add to Morphe**](https://morphe.software/add-source?github=rukh-debug/morphy)

**Manually:** Morphe Manager -> patch sources **+** -> **Remote** -> paste
`https://github.com/rukh-debug/morphy`

> GPLv3. Not affiliated with Waze or Google.

## Patches

<!-- PATCHES_START EXPANDED -->
> **[v1.0.0](https://github.com/rukh-debug/morphy/releases/tag/v1.0.0)**&nbsp;&nbsp;•&nbsp;&nbsp;`main`&nbsp;&nbsp;•&nbsp;&nbsp;16 patches total
<details open>
<summary>📦 Waze&nbsp;&nbsp;•&nbsp;&nbsp;15 patches</summary>
<br>

**🎯 Supported versions:**

| 5.29.0.0 | 5.28.4.900 |
| :---: | :---: |

| 💊&nbsp;Patch | 📜&nbsp;Description | ⚙️&nbsp;Options |
|----------|----------------|-----------|
| **Any audio app as a Waze audio partner** | Adds a music app of your choice to Waze's audio player, even though it does not ship Waze's SDK. It only needs a media browser service, like Android Auto. | • Audio app package name<br>• Audio app name |
| **Auto zoom** | Keeps your auto-zoom choice from being reset. | • Auto-zoom mode |
| **Brief voice guidance** | Shorter spoken directions. |  |
| **Cameras & hazards** | Shows every camera and road hazard, with switches for the extra kinds. | • Average-speed zones<br>• Camera chime below the limit<br>• The other camera types<br>• Crosswalk hazards |
| **Car trip screen text** | Adds arrival time and time left to the car trip bar. |  |
| **Enable police & enforcement alerts** | Turns police and enforcement alerts on. |  |
| **Lane guidance** | Shows lane guidance, including straight-ahead hints. |  |
| **Live drive sharing** | Adds the hidden share-your-drive link. |  |
| **Remove ads** | Removes ads. | • Block beacon popups |
| **Save current spot on Android Auto** | Adds a one-tap star button on the Android Auto map to bookmark your current location and street address straight into Waze Saved Places while driving. | • Bookmark name prefix<br>• If all 4 map slots are used |
| **Speed limits** | Sign always shown, limit-drop warnings, reporting and sign style. | • Sign always shown<br>• Limit-drop warnings<br>• Report the speed limit<br>• Sign style |
| **Speedometer & limit sign** | Size of the speedometer and limit sign, and keeps them on screen. | • Always show speedometer<br>• Speedometer size<br>• Speed limit sign size |
| **Traffic meter** | Shows the traffic meter on the car screen. |  |
| **YouTube Music as a Waze audio partner** | Lets Morphe YouTube Music and stock YouTube Music play through Waze's audio player. |  |
| **rukhOS Car DJ car-screen alerts** | Shows passenger access approval requests directly inside Waze on Android Auto using Waze's native two-button countdown Alert card (Cancel by default on timeout). | • Allowed companion package<br>• Optional bridge token |

</details>

<details open>
<summary>📦 YouTube Music&nbsp;&nbsp;•&nbsp;&nbsp;1 patch</summary>
<br>

**🎯 Supported versions:**

| 9.35.54 |
| :---: |

| 💊&nbsp;Patch | 📜&nbsp;Description | ⚙️&nbsp;Options |
|----------|----------------|-----------|
| **rukhOS Car DJ queue bridge** | Allows rukhOS to insert passenger tracks at the front of YouTube Music's live queue in FIFO order, remove passenger tracks, and read live Now Playing + Up Next snapshots via local IPC. | • Allowed companion package<br>• Optional bridge token |

</details>

<!-- PATCHES_END -->

## Building locally

- `./gradlew buildAndroid` -> builds `patches/build/libs/patches-*.mpp`
- `./gradlew clean generatePatchesList` -> rebuilds the bundle and updates `patches-list.json`

## License & Credits

Licensed under [GNU General Public License v3.0](LICENSE). Upstream patch attributions live in [CREDITS.md](CREDITS.md).
