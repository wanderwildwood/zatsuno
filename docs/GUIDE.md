# 雑嚢 zatsunō — Field Kit

First aid, knots and a compass, offline, on one plain home screen. Short first-aid pages you
can read at a glance, pages for floods, storms, fires and quakes, a dozen knots and a lashing
drawn step by step, a compass with your position, and an
"In case of emergency" card. Built for the [Mudita Kompakt](https://mudita.com/products/kompakt/),
and it will install on any Android 12 device.

*Zatsunō* is 雑嚢 — the canvas haversack, the bag you carry odds and ends in.

| | |
|---|---|
| ![The home screen](../screenshots/1-home.png) | ![Disasters](../screenshots/2-disasters.png) |
| ![An earthquake: what to do now](../screenshots/3-earthquake.png) | ![A knot, step by step](../screenshots/4-knot.png) |

## What it does

- **Calling for help.** Your position read off the satellites, ready to read out to a
  dispatcher, with how close it is and how old: decimal, degrees-minutes-seconds and the US
  National Grid (MGRS) reference search and rescue teams work in. Share it as text to
  Messaging or anything else (the same three, a `geo:` address and a map link), or open the
  dialer with 911 or 112 filled in. What to tell the call-taker, and what to do with no
  signal, with a Flash SOS button that blinks the camera flash in Morse until you stop it,
  and a line to Signaling for rescue.
- **Patient assessment.** A second way into the first-aid pages, for when you don't know yet
  what's wrong. It walks the Patient Assessment System as wilderness first aid courses (NOLS,
  WMI, WMA, SOLO) teach it: scene size-up, primary assessment (responsiveness, then X-ABCDE),
  call for help, secondary assessment (chief complaint, head-to-toe exam, vital signs, SAMPLE
  history and OPQRST, focused checks such as BE-FAST), treatment and the evacuation decision,
  and monitoring. Each question is in the course's words with a plain gloss. As you answer,
  the problem list gathers on one screen, the danger pages not yet ruled out stay in view with
  the one question that would settle each, and "not sure" never rules anything out. It writes
  a timed SOAP note as you go, to give as a verbal report or send to Messaging, and reminds you
  to reassess every 15 minutes, or 5 while a danger page is on the problem list. "End
  assessment" asks whether to keep the note or discard it, and starts the next one fresh. The
  reminder comes as a whole screen over the lock screen that stays until answered. It names
  pages; it never says the patient is stable. Several patients can be open at once, each with a
  name and a reminder of their own (the one due first goes off first). A note shows as a QR code
  a crew can scan with a phone (a long note as numbered codes) or saves as a text file wherever
  you choose in the phone's file picker. A deleted or cleared note can be put back for ten minutes.
- **First aid.** Thirty-six short pages: scene size-up and primary assessment, signaling
  for rescue, hands-only CPR, choking, severe bleeding and tourniquets, drowning, anaphylaxis,
  respiratory distress and asthma, chest pain, stroke, shock, seizures, low blood sugar
  (hypoglycemia), poisoning and carbon monoxide, head injury, heat illness, hypothermia,
  altitude illness (AMS, HACE, HAPE), lightning, burns, snakebite, animal bites and rabies,
  allergic reactions, fractures and splinting, frostbite, dehydration, water disinfection,
  sprains and strains, wounds, eye injuries, nosebleeds and dental injuries, ticks, blisters,
  poison ivy, oak and sumac, and a first-aid kit checklist.
  Each opens on what to do now: the warnings and the first steps. The why, when to get care,
  what not to do and the sources wait under More, a tap away. Lightning carries a flash-to-thunder
  counter: tap at the flash and at the thunder, and it says how far that strike was and keeps
  the last few counts so a storm coming closer shows. The kit checklist's points are tick
  boxes, kept on the phone until "Clear ticks" (any page with `checklist: yes` in its header
  works that way, and sent to Memo it goes as a checklist). Each is written for this screen
  from current guidance and names its sources. Where the advice has changed (tourniquets,
  CPR, choking, snakebite) the page says what changed and who says so.
- **Knots.** Overhand, figure-eight, figure-eight loop, bowline, clove hitch, two half hitches,
  taut-line hitch, sheet bend, square knot, prusik, double fisherman's and timber hitch, and a
  square lashing for binding two poles crossed (a splint, a stretcher, a shelter frame). What
  each is for in a line, and each step drawn, the rope's working end marked with an arrow and
  over-and-under shown by a gap in the lower strand.
- **Disasters.** Seven pages of their own, each opening on what to do now: earthquake (Drop,
  Cover, and Hold On), tornado, flood (Turn Around, Don't Drown), wildfire and smoke, winter
  storm (and a car stuck in it), power outage (generators and carbon monoxide, food and
  medicine), and an emergency supply kit to tick off. Written from National Weather Service,
  CDC and NIOSH guidance, and the Earthquake Country Alliance's for earthquakes.
- **Compass.** The heading in degrees and points, magnetic or true north, your position in
  decimal, degrees-minutes-seconds, US National Grid and as a Maidenhead locator, and Freeze to hold the screen
  still while you read or copy it. Open your position in any map app on the phone (Topo
  answers), or share it.
- **In case of emergency.** A card you fill in: name, blood type, allergies, medicines,
  conditions, people to call and a note. Every line is optional. Contacts come from your
  contacts app; medicines can come from Medicine if it is installed. It sits at the top of
  "Calling for help", and on the lock screen through
  [Glance](https://github.com/wanderwildwood/hitome) if you switch that on, with the lines you
  choose.
- **Dark mode** follows the phone's own dark setting, and Home's dark mode switch when Home is
  installed. It has no switch of its own.
- **Search across all of it**, and send any page or knot to Memo or anywhere else as text.
  Select text on a page to reach Define and the other text apps; a "see Shock" on a page opens
  that page.

## What it does not do

- **It does not replace first-aid training, or a call for help.** Every page says so. The pages
  are a reminder for someone who has to act, not a course.
- **No internet.** The app has no internet permission. Location is used only while the compass,
  "Calling for help" or the note is open, and stays on the phone. A note you start stays on the
  phone until you clear it.
- **Assessments stay out of screenshots.** Patient assessments and their notes are left out of
  screenshots and the recent-apps picture, and the keyboard is asked not to learn what is typed
  in them.
- **The emergency card stays on the phone.** It is shown on the lock screen only if you switch
  that on, and then anyone holding the phone can read it without unlocking.
- **True north needs a fix.** The declination depends on where you are, so until there is a
  position the compass offers magnetic only and says so. The declination comes from the
  magnetic model built into Android.

## Where the first-aid pages come from

Each page was written for this app from current guidance: US government sources (MedlinePlus
and other NIH pages, the CDC, the National Park Service, the National Weather Service, DHS's
Stop the Bleed material, 911.gov, the FCC, the FAA's ground-to-air signals, the EPA's
emergency water disinfection and the FDA), the AHA and American Red Cross first-aid
guidelines, the Wilderness Medical Society's practice guidelines, and a few others where they
say it best (the American Dental Association, NASAR, NOLS, the NWCG helicopter guides). The sources are named at the foot of each page. The pages live in `app/src/main/res/raw/aid_*.txt` in a small plain-text markup, so a
translation is a copy of that folder (`raw-de/`, `raw-es/` …) and Android picks the reader's
language.

## The compass

The compass and position code comes from [kCompass](https://github.com/ok1cdj/kCompass) by
Ondřej Koloničný, OK1CDJ, under GPL-3.0: the smoothed heading from the rotation sensor, the
position stream from Android's own location service (no Google services, which the Kompakt
does not have), the coordinate formats and the Maidenhead locator, with its tests.

kCompass reads only the fused rotation-vector sensor, which Android builds from a gyroscope.
Here the heading falls back in turn to the geomagnetic rotation vector, the accelerometer and
magnetometer read directly, and the old orientation sensor, moving on from any that stays
silent for a few seconds. Held nearer upright than flat, it reads where the back of the phone
faces. When the magnetometer reports itself uncalibrated the screen asks for a figure eight,
and when no sensor answers at all it says so rather than leaving the card blank.

## The knot drawings

Drawn by `tools/make-knots.py`, which writes them as vector drawables. Each knot is one rope
written as a few points it passes through, each marked as over, under or neither; the steps are
that rope cut short. Run it with `--sheet DIR` to get every step as an SVG to look at.

## Opening it from another app

Two intents open Field Kit at a page. Neither needs a permission, and neither changes
anything on the phone; they only choose what the screen shows. Back from that page returns to
the app that opened it. On Android 11 and later the calling app needs
`<package android:name="com.wanderwildwood.zatsuno" />` in its `<queries>` to see that Field
Kit is installed, and should offer the link only when it is.

**A first-aid page:** action `com.wanderwildwood.zatsuno.action.FIRST_AID`, with the page's id
as the string extra `com.wanderwildwood.zatsuno.extra.PAGE`. The ids are `scene`, `call`,
`signals`, `cpr`, `choking`, `bleeding`, `drowning`, `anaphylaxis`, `breathing`, `chest`,
`stroke`, `shock`, `seizure`, `sugar`, `poisoning`, `head`, `heat`, `hypothermia`, `altitude`,
`lightning`, `burns`, `snakebite`, `bites`, `allergy`, `fracture`, `frostbite`, `dehydration`,
`water`, `sprain`, `wounds`, `eye`, `nose`, `ticks`, `blisters`, `poisonivy` and `kit`, and the
disaster pages `earthquake`, `tornado`, `flood`, `wildfire`, `winter`, `power` and `supplies`. An id
that is not one of these opens nothing.

```kotlin
Intent("com.wanderwildwood.zatsuno.action.FIRST_AID")
    .setPackage("com.wanderwildwood.zatsuno")
    .putExtra("com.wanderwildwood.zatsuno.extra.PAGE", "heat")
```

**"Calling for help" with a position:** action `com.wanderwildwood.zatsuno.action.CALL_FOR_HELP`,
with the double extras `com.wanderwildwood.zatsuno.extra.LATITUDE` and
`com.wanderwildwood.zatsuno.extra.LONGITUDE` in degrees, and optionally a few words saying
what the point is as the string `com.wanderwildwood.zatsuno.extra.LABEL` (cut at 80
characters). The page shows that position under the label, ready to read out or share, with
a button to use the phone's own instead. Without a position, or with one that is not on the
globe, the page opens with the phone's own.

```kotlin
Intent("com.wanderwildwood.zatsuno.action.CALL_FOR_HELP")
    .setPackage("com.wanderwildwood.zatsuno")
    .putExtra("com.wanderwildwood.zatsuno.extra.LATITUDE", 44.27056)
    .putExtra("com.wanderwildwood.zatsuno.extra.LONGITUDE", -71.30333)
    .putExtra("com.wanderwildwood.zatsuno.extra.LABEL", "Point on the map")
```

**Someone for the emergency card:** action
`com.wanderwildwood.zatsuno.action.ADD_EMERGENCY_CONTACT`, with the string extras
`com.wanderwildwood.zatsuno.extra.NAME` and `com.wanderwildwood.zatsuno.extra.NUMBER` (a
number is needed). This one does change something, so Field Kit shows the name and number
first and adds them to the card's emergency contacts only when **Add** is pressed. A number
already on the card is said so, not added twice. Connections offers it as "Add to emergency
card" on a person's More page.

## Building

```
./gradlew assembleDebug
```

A release build needs a keystore at `signing/signing.keystore` with a matching
`signing/signing.properties`. There is no fallback key in this repository: without one, a
release build comes out unsigned rather than wrongly signed.

## Getting it, and keeping it

Download <https://github.com/wanderwildwood/zatsuno/releases/latest/download/zatsuno.apk> and
sideload it. That address always points at the newest release, and every release publishes a
`.sha256` beside the APK if you would rather check than trust.

For updates without doing this by hand, add this repository to
[Obtainium](https://github.com/ImranR98/Obtainium):

    https://github.com/wanderwildwood/zatsuno

Questions, ideas, or just saying hello: the wander the dev Discord, <https://discord.gg/UMW8yJg7dQ>

## License

GPL-3.0-only. See [LICENSE](../LICENSE).

Copyright (C) 2026 wander wildwood

This program is free software: you can redistribute it and/or modify it under the terms of the
GNU General Public License as published by the Free Software Foundation, version 3.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY;
without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See
the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with this program. If
not, see <https://www.gnu.org/licenses/>.

The compass and position code is from kCompass by Ondřej Koloničný (OK1CDJ), GPL-3.0. Icons are
from Material Symbols, Apache 2.0. QR codes are drawn with ZXing, Apache 2.0.
