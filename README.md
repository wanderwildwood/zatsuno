<img src="screenshots/icon-512.png" width="96" alt="">

# Field Kit

First aid, knots, a compass and an emergency card, all offline. For the [Mudita Kompakt](https://mudita.com/products/kompakt/) and other E Ink devices with Android 12 or later.

| | | | |
|---|---|---|---|
| ![The home screen](screenshots/1-home.png) | ![Disasters](screenshots/2-disasters.png) | ![Earthquake](screenshots/3-earthquake.png) | ![A knot](screenshots/4-knot.png) |

## Features

- **Calling for help:** your position ready to read out or share, and a flashing SOS.
- **First aid:** 36 short pages that open on what to do now.
- **Patient assessment:** guided questions that write a timed note and remind you to recheck.
- **Disasters:** earthquake, tornado, flood, wildfire, winter storm, power outage and supplies.
- **Knots:** a dozen knots and a lashing, drawn step by step.
- **Compass:** magnetic or true north, with your position in several formats.
- **Emergency card:** medical details and contacts, on the lock screen through [Glance](https://github.com/wanderwildwood/hitome) if you like.
- **Search:** across everything, and share any page.

Everything it does, in detail: [the guide](docs/GUIDE.md).

## Good to know

- **It does not replace first-aid training, or a call for help.** In an emergency, call your local emergency number first.
- If you put the emergency card on the lock screen, anyone holding the phone can read it.
- True north needs a position fix; until then the compass offers magnetic only.

## Install

Download [zatsuno.apk](https://github.com/wanderwildwood/zatsuno/releases/latest/download/zatsuno.apk) and open it on the phone. For updates, use [InkWell](https://github.com/kongeskog/inkwell) or [Obtainium](https://github.com/ImranR98/Obtainium).

## Privacy

It has no internet permission. Location is used only while the compass, "Calling for help" or an assessment needs it, and leaves the phone only when you share it. The full list is in the [privacy policy](PRIVACY.md).

## Building

```
./gradlew assembleRelease
```

Without a signing key of your own in `signing/`, the APK comes out unsigned.

## Credits and license

The compass and position code is from [kCompass](https://github.com/ok1cdj/kCompass) by Ondřej Koloničný, OK1CDJ (GPL-3.0). First-aid pages are written from US government, American Heart Association, Red Cross, Wilderness Medical Society and other guidance, [named in the guide](docs/GUIDE.md#where-the-first-aid-pages-come-from) and at the foot of each page. Icons are from Material Symbols (Apache 2.0); QR codes use ZXing (Apache 2.0).

[GPL-3.0-only](LICENSE). Questions and ideas: [Discord](https://discord.gg/UMW8yJg7dQ).
