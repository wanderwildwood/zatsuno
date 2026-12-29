# Privacy

Last updated 29 December 2026.

Field Kit keeps everything on the phone and sends nothing anywhere. It has no internet
permission, so it cannot.

It uses location for two things: the compass's true north, and the position shown on the
compass and on "Calling for help". Location runs only while one of those screens is open (or
the Call for help stage and the SOAP note in "Patient assessment"), and the position is kept only in memory,
except in a note you start. It leaves the phone only when you press Share, to the app you
choose.

"Patient assessment" writes a SOAP note as you answer: your answers, what you write in, the
vital signs and the position, each with its time. It is kept in the app's private storage,
never backed up, until you press "End assessment" and choose to discard it. If you choose "Keep the
note" it stays in the same private storage as the last note, until you delete it or keep another over it.
While an assessment is open the app sets one alarm for the next reassessment, which buzzes (as an
alarm, so it is felt with the app in the background) and shows a notification, and with the screen
off or locked a whole screen that stays until you answer it. The notification can be swiped away;
ending the assessment cancels the alarm and the notification. After a restart or an update the
alarm of an open assessment is set again, which is what the permission to know the phone has
started is for.

The "Patient assessment" screens, the note, the verbal report and the list of patients are marked
secure, so they are left out of screenshots and the Recents picture; the first-aid pages, knots
and compass are not, so they can still be screenshotted. The assessment's write-in lines and vital
signs ask the keyboard not to learn what is typed in them, so a patient's name or condition does
not turn up in its suggestions elsewhere; whether a keyboard honors that is up to the keyboard.

The "In case of emergency" card is kept in the app's private storage and is never backed up by
the app. If you switch on "Show on the lock screen", the lines you choose are handed to Glance
(com.wanderwildwood.hitome) on the same phone, which draws them on the lock screen, where
anyone holding the phone can read them without unlocking it. Field Kit answers no other app
that asks. It is off until you switch it on.

You can have several patients open at once; each is its own file in the same private storage,
and a deleted, discarded or cleared note waits there for ten minutes so it can be put back, then
is removed. "Show as QR code" draws the note on the screen for another phone to scan; nothing is
sent. "Save as a file" hands the text to the phone's own file picker and writes it only where you
choose.

## What it asks for

`app/src/main/AndroidManifest.xml` declares:

```
android.permission.ACCESS_FINE_LOCATION
android.permission.ACCESS_COARSE_LOCATION
android.permission.VIBRATE
android.permission.SCHEDULE_EXACT_ALARM
android.permission.USE_FULL_SCREEN_INTENT
android.permission.RECEIVE_BOOT_COMPLETED
```

The last four are for "Patient assessment": a buzz at the end of a 15-second count, the
reassessment reminder (the exact alarm, and the screen it may show over the lock screen), and
setting that alarm again after a restart. Nothing else. On the lock screen the reminder never
shows a patient's written name: with more than one patient open it says "Patient 2" and so on. Picking an emergency contact uses the phone's own contact picker, which hands
over the one number you pick; Field Kit has no access to your contacts beyond that.

## What it hands to other apps, and only when you press

- Share on a page, a knot, the card, your position or the note: the text, to the app you choose.
- Open in map: a `geo:` address, to your map app.
- Dial: the number, to the dialer, which waits for you to press call.
- Fill in from Medicine: Medicine hands its list to Field Kit, on your say in Medicine.
- Save as a file: the file is named and placed in Cabinet's screens when Cabinet is installed,
  otherwise in the phone's own picker, and Field Kit writes the note there.

When Home is installed, Field Kit reads Home's dark mode switch, a yes or no, so it is light or
dark with the rest of the phone, and sends Home nothing.

## Reading the phone's country

To put 112 or 911 first on "Calling for help", the app reads which country the phone's network
or SIM says it is in, then the language setting. It does not use the number, the location or
any permission, and the answer is not kept or sent.

## In the app: Privacy, Terms and the first-aid disclaimer

About holds the same words as the app's Privacy and Terms, and this: "This is a reference for
first aid, not training and not a substitute for emergency services. In an emergency, call
your local emergency number first."

<!-- shared-about privacy section -->
## Who we are

Field Kit is made by wander wildwood, an independent developer: one person, not a company. wander wildwood is the data controller for anything the app itself handles, and that is very little. Field Kit keeps what you put in it on your phone and sends nothing to the developer, so the developer holds no data about you.

## How to contact us

Write to email@wanderthe.dev about your data, this policy or anything else. The same address is in the app, under About.

## Your rights

If you are in the EU, the EEA or the UK, the GDPR gives you the right to:

- see the personal data held about you (access)
- have it corrected (rectification) or deleted (erasure)
- limit how it is used (restriction)
- object to its use (objection)
- get a copy to take elsewhere (portability)
- withdraw your consent at any time, where something rests on it
- complain to a data protection supervisory authority, for example the one where you live

Similar laws elsewhere, such as the CCPA in California, give you the right to know, delete and correct, and to opt out of the sale or sharing of your data. Nothing from Field Kit is sold or shared.

Since Field Kit keeps what it stores only on your phone, you can exercise most of these rights yourself: end or delete a note in Patient assessment, edit or clear the emergency card, clear the app's data in Android's settings, or uninstall the app, which deletes all of it. For anything you cannot do yourself, write to the address above.
<!-- /shared-about privacy section -->

<!-- shared-about legal section -->
## Legal basis (EU / EEA and UK)

The app gives the developer no personal data, so the developer needs no legal basis for it under the GDPR. What the app does on this phone, it does for you and for your own use.

## How long data is kept

What the app keeps on this phone stays until you delete it, clear the app's data in Android's settings or uninstall the app. Anything saved, shared or synced outside the app stays there until it is removed there.
<!-- /shared-about legal section -->
