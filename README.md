# ReLoq Apple

ReLoq Apple is an iPhone, iPad and Mac app that adds ReLoq C voices to the system, so VoiceOver and Spoken Content (Speak Screen, Speak Selection) can use them. ReLoq C is Karl Eick's speech engine, written in C, that keeps the familiar character of Eloquence; it also runs in NVDA, on Android and as a Windows SAPI5 voice.

It offers 14 languages with 8 voices each, 112 system voices in all. The voices are Reed, Shelley, Bobby, Rocko, Glen, Sandy, Grandma and Grandpa, and each name ends in "(ReLoq)", for example "Reed (ReLoq)", so they are easy to tell apart from Apple's own Eloquence voices.

The languages are English (United States), English (United Kingdom), Spanish (Spain), Spanish (Latin America), French (France), French (Canada), German, Italian, Portuguese (Brazil), Finnish, Greek, Chinese (Mandarin, also offered for Traditional Chinese), Japanese and Korean. Polish is not available, because ReLoq C has no Polish.

## Just want to use it?

Ready to install builds are on the downloads page: https://quintonwilliams.me/reloq-apple/

- iPhone and iPad: [ReLoq-Apple-0.1.7.ipa](https://quintonwilliams.me/reloq-apple/ReLoq-Apple-0.1.7.ipa)
- Mac, Apple Silicon only: [ReLoq-Apple-0.1.7-mac.zip](https://quintonwilliams.me/reloq-apple/ReLoq-Apple-0.1.7-mac.zip)
- AltStore source: `https://quintonwilliams.me/reloq-apple/source.json`

The downloads page lists each file's size and SHA-256.

The community pronunciation dictionary is downloaded straight from its GitHub project (IBMTTSDictionaries), not bundled with the app.

These builds contain engine language data that is not owned by this project. ReLoq C's own notices say parts of its language rules and data are transcribed from IBM's Embedded ViaVoice and from the ETI Eloquence 6.1 language modules Apple ships with its operating systems. That data isn't covered by this project's licence or ReLoq C's, and it will be removed if a rights holder asks. NOTICE has the details.

AltStore, using the source (stays installed, refreshes itself over Wi-Fi, and shows updates):

1. Install AltServer on your Mac or PC from [altstore.io](https://altstore.io/), then use it to put AltStore on your iPhone.
2. In AltStore, go to the Sources screen and tap the plus button.
3. Paste `https://quintonwilliams.me/reloq-apple/source.json` and add it.
4. Open the ReLoq Apple source, tap Free or Get next to ReLoq Apple, and sign in with your Apple ID if asked.
5. Open ReLoq Apple once. Keep AltServer running so AltStore can refresh the app before it expires.

AltStore also installs the IPA directly: download it, then in My Apps tap the plus button and pick the file.

SideStore reads the same source. Add it in SideStore the same way. SideStore refreshes apps on the phone itself, so after its one time setup you don't need a computer to keep ReLoq Apple running.

Sideloadly (quick one time install):

1. Install Sideloadly on your Mac or PC from [sideloadly.io](https://sideloadly.io/).
2. Connect your iPhone with a cable and open Sideloadly.
3. Drag the IPA in, enter your Apple ID, and click Start.
4. On your iPhone, open Settings, then General, then VPN and Device Management, and trust your developer profile.
5. Open ReLoq Apple once.

With a free Apple ID the app stops working after 7 days and has to be reinstalled. A paid Apple Developer account keeps it running for a year.

On the Mac, the download is signed and notarized. Unzip it, put ReLoq Apple in Applications and open it once so macOS picks up the voices. Leave it there, since macOS finds the voices through the app. The Mac app needs an Apple Silicon Mac; it does not run on an Intel Mac.

## Requirements

- iPhone or iPad with iOS 18 or later.
- Mac with Apple silicon and macOS 15 or later.

## Use it as a system voice

Open the app once. Then choose a voice whose name ends in "(ReLoq)":

- VoiceOver on iPhone: Settings, Accessibility, VoiceOver, Speech, Voice.
- VoiceOver on the Mac: VoiceOver Utility, Speech.
- Spoken Content: Settings, Accessibility, Spoken Content, Voices.

On the Mac, keep the app in the Applications folder: the voices live inside it.

## Settings

Changes reach the voice the next time it speaks, except the sample rate (below).

- Language and voice: which of the 112 voices the settings below apply to.
- Voice settings: head size, pitch, pitch range, roughness, breathiness, speed and volume for each voice, with a button to go back to the voice's defaults. A preview with its own speaking rate lets you hear a change before VoiceOver uses it.
- Pronunciation dictionary: an optional community dictionary, off until you switch it on, downloaded straight from its GitHub project rather than bundled with the app. "Dictionary source" picks IBMTTSDictionaries by eigencrow (the default), AltIBMTTSDictionaries by Mohamed00, or Custom, a link to any GitHub repository of .dic files; its latest release is used, with automatic updates daily, weekly or monthly, and "Update now". Each source keeps its own downloaded copy, so switching back to one is instant; "Downloaded dictionaries" lists the copies not in use, each with a Remove button. "Dictionary entries" lists every community entry and lets you add, change or remove your own words, with Listen on each.
- Sample rate: 8 kHz, 11 kHz (the classic sound and the default), 16, 22, 32, 44.1 or 48 kHz. ReLoq C makes the speech at each rate itself; nothing is resampled. VoiceOver takes a new rate only when VoiceOver restarts (see Observations). The preview uses it at once.
- Equalizer: Off, Bright or Custom. Bright is the preset from ReLoq's Android app (treble up 4 dB, bass down 1 dB). Custom shows a Treble slider, from minus 12 to plus 12 dB.
- Mellow mode: ReLoq's mellower sound, a little less energy around 3 to 5 kHz. It is offered at 16 kHz and above, because below that it does nothing.
- Shorten pauses: Never (the default), Only at end of text, or Always. It shortens the pauses ReLoq C adds by itself; a pause the text asks for keeps its length.
- Phrase prediction: pauses in long sentences that have no punctuation. Off by default, as in ReLoq C's NVDA add-on.
- Abbreviation dictionary: on by default, as in ReLoq C itself (its NVDA add-on calls it "Use abbreviation dictionary"). Off reads abbreviations as they are written, so "sec 3" is not "section 3" and "5 in. wide" is not "5 inches wide". Off also turns off the abbreviation entries of the pronunciation dictionary, and titles such as "Dr." and "Mr." are then spelled out.
- Whichever way that is set, a number followed by "Cal" or "cal", as on a food label or in Uber Eats ("$0.00, 0 Cal."), reads as calories in US English: "0 Cal." is "0 calories", never "0 California". "Cal" on its own is left alone.
- Place abbreviations in US English are places only in an address: "Sioux City, IA 51101" reads "Sioux City, Iowa" with the ZIP code digit by digit, and "Los Angeles, Cal." reads California, but elsewhere a state code is not a state ("WI-FI" is not "Wisconsin fi", "TX" is spelled, "Cal. into" is not California). "NY" stays New York anywhere ("NY Times" is the New York Times), as it read with ReLoq C up to 2.3.2. "in." with no number before it is the word "in", "ft." before a name is "featuring", "Ft. Worth" is Fort Worth and "approx." is approximately. Titles, months, "vs." and units after a number read as before.
- Enable backquote voice tags: lets text change the voice with Eloquence-style backquote tags, as NVDA's option does. Off by default.

## Observations

Quinton's, from using it with VoiceOver on his iPhone:

- To me it sounds essentially identical to Eloquence.
- On iOS the sample rate setting makes very little audible difference, even 8 kHz against 16 kHz. In Code Factory's Eloquence for Android, going from 8 to 16 kHz was miles different. I'm not sure how ReLoq's own Android app handles it.
- VoiceOver only picks up a sample rate change after VoiceOver restarts.

Zack's, from using it with VoiceOver on a Mac (ReLoq C 2.4.1, main 8d19445, December 2026):

- The engine sounds really nice, but at 32, 44.1 and 48 kHz some consonants come out unusually clicky, particularly P and T. At 22 kHz they do not, so for now keep the sample rate at 22 kHz or below.

What we measured behind those (on an iPhone and on a Mac; the iPhone's output was sample for sample the Mac's at the same settings):

- The engine's output really is different at 8 and 16 kHz. At 8 kHz it is genuinely band-limited, with nothing above 4 kHz. But ReLoq piles energy just under 4 kHz, about 4 dB more there than at 16 kHz, so 8 kHz does not come out as a dull, telephone-like version of 16 kHz.
- At 16 kHz and above, ReLoq deliberately keeps the 11 kHz sound: it carries the 11 kHz voice over to the wider rate rather than resampling, and adds only weak content above 5.5 kHz.
- Bright adds about 4 dB of top end, from 3 kHz up, and takes under 1 dB off the bass.
- VoiceOver makes one audio unit (the piece of the app that speaks for it) when it starts, and keeps it. The app does not change the rate of an audio unit that is in use, because speech made at another rate would play at the wrong speed. So a rate chosen later reaches VoiceOver only when VoiceOver restarts. A newly made speech synthesizer, such as the app's own preview, uses the new rate straight away. The equalizer and Mellow mode apply to the next thing said, VoiceOver included.
- The clicky P and T above 22 kHz are not new with ReLoq C 2.4.1. A test sentence full of P, T and S ("Peter put the pot on top. Stop, tap, tip, pat, spit. ...") renders sample for sample the same with 2.3.2 (the engine of 0.1.7) and with 8d19445, at every rate from 11 to 48 kHz. The app does not resample at any rate, so the clicks come from the engine's own profiles for the higher rates, which are where a fix belongs.
- Apple's own Eloquence never synthesises at a high rate. Its US English "Reed" through AVSpeechSynthesizer on a Mac (December 2026) arrives at 16 kHz with almost nothing above 5.5 kHz (4 to 5 kHz at -22 dB, 5 to 6 kHz at -42 dB, about -52 dB above): the 11 kHz voice converted to 16 kHz, which macOS then converts to the output device's rate. ReLoq Apple at 11 kHz (or 22 kHz) is the same arrangement, so it loses nothing against Apple's voice by staying there.
- Apple's Eloquence and ReLoq C at 11 kHz have nearly the same spectrum. A 25-second passage, each of Apple's voices through AVSpeechSynthesizer against the ReLoq preset of the same name, long-term average in third-octave bands from 125 Hz to 5 kHz, each normalised to its own total: Reed, Shelley, Rocko and Grandma differ by less than 0.5 dB in every band up to 4 kHz (1.4 dB at most), and Apple has 2.5 to 4 dB less at 5 kHz, the edge of its 11 kHz voice. Grandpa is the same to 1 kHz and Apple's has 1 to 3 dB less from 1.25 to 3.15 kHz; Apple's Sandy is a different voice from ReLoq's preset 6 (up to 14 dB apart). ReLoq is 1.4 to 3 dB louder than Apple's (active level). ReLoq at 22 kHz has 2.5 to 4.4 dB more than Apple's at 3 to 4 kHz. So an equalizer preset that matched Apple's voice would be flat, or darker at the top, never brighter: whatever makes Apple's voice cut through in VoiceOver is not in the samples its synthesizer hands over.
- ReLoq's presets at their own settings already sound like Apple's voices. Against the same passage from Apple's voice (median pitch, and spectral distance over third-octave bands to 4 kHz): Reed 111.4 against 111.9 Hz, 0.17 dB; Shelley 193.4 against 192.8 Hz, 0.44 dB; Rocko 85.5 against 85.1 Hz, 0.27 dB; Grandma 123.9 against 123.1 Hz, 0.23 dB; Grandpa 97.6 against 98.2 Hz, 1.27 dB. Apple's Eddy is ReLoq's Adult Male 3 (Glen: 126.7 against 126.0 Hz, 0.27 dB) and Apple's Flo is Adult Female 2 (Sandy: 256.4 against 258.1 Hz, 0.34 dB); Apple's Sandy is a higher voice (307.7 Hz) that none of the eight matches closely (nearest: Child 1, 298 Hz, 5.7 dB). Moving away from the preset moves away from Apple's: Reed with head size 30 and pitch 60 is at 96.7 Hz, 3.4 dB from Apple's Reed; head size 30 at pitch 65 is 1.1 dB away, pitch 60 at head size 50 3.3 dB. So "sound like Apple's Eloquence" is each voice's own defaults (the voice settings' reset button), at 11 kHz.
- "Retro sound" (December 2026, off by default; Settings, under Sample rate): the sound of the portable note takers that spoke with Eloquence (ETI-Eloquence, later IBM TTS), such as the PAC Mate with JAWS for Pocket PC, the Braille Sense, the BrailleNote and VoiceNote, the Icon and the Braille Plus (AccessWorld's reviews of the PAC Mate and VoiceNote name Eloquence as their synthesizer). The voice is made at a low rate and held up to the sample rate with no smoothing filter, so the mirror images of the voice above its band (aliasing) are heard, as from an unfiltered converter. Controls: Retro rate 6, 8, 11 or 16 kHz (6 kHz is the 8 kHz voice point-sampled with no filter, so its top folds down too); Bit depth 16, 12, 10, 8, 6 or 4 (rounded, no dither); Smoothing 0-100 % (a 4-pole low-pass after the hold, down to 0.42 x the retro rate at 100 %, taking the images 16 dB or more down); Small speaker 0-100 % (bass cut from 150 to 600 Hz and a 3 kHz presence peak up to 6 dB). Measured on the Reed preset at 48 kHz, energy from 5.5 to 24 kHz relative to 0.1 to 4 kHz: normal -35 to -51 dB, retro at 11 kHz -25 to -30 dB, at 8 kHz -21 to -23 dB. It wants Sample rate at 44.1 or 48 kHz: at 22 kHz only the images up to 11 kHz are left, and at 11 kHz macOS's own smooth conversion to the speaker removes them. The engine itself is unchanged, and P and T do not click at these rates. Nothing here is measured from those devices; the settings are a model of their kind of hardware.
- Tried and dropped (December 2026, on a branch, not in this app): an "Apple-style high rates" switch that made the voice at a lower rate (11, 16, 22 or 32 kHz) and converted it up to the chosen rate in the bridge with a windowed-sinc converter. Made at 11 kHz it sounded muffled; made at 22 kHz it was the same 22 kHz voice that the 22 kHz setting already gives (macOS converts that to the device's rate anyway); made at 32 kHz it was bright enough but kept the clicky P and T, because the clicks are in the engine's own 32 kHz and higher profiles, and converting does not remove them. What worked best: Sample rate 22 kHz with Equalizer: Bright (about 4 dB more from 3 kHz up), bright and with no clicks. The real fix for the higher rates belongs in ReLoq C.
- The Android comparison above is Code Factory's Eloquence, a different engine from ReLoq C. How ReLoq's own Android app sounds at 8 and 16 kHz has not been compared; it sets the rate through the same engine parameter as this app.

## Engine fixes for Apple platforms

ReLoq C is used at release 2.4.1 plus the 20 commits after it on its main branch (commit 8d19445), straight from its own repository. Earlier releases of this app carried three fixes for Apple platforms on top of ReLoq C; ReLoq C 2.0 includes all three (Engine/README.md has the details). The two that matter most:

- Silence after many interruptions, ported from openEVV. On Apple systems the engine never gave back the 4 MB of working memory it sets aside for each thread that speaks through it. A host that cut speech off from new threads used up the engine's memory after about 64 of them, and the voice stayed silent until it was restarted. Now that memory is freed when the thread ends.
- A crash in setNonSequential on Apple arm64. One rule function takes a variable number of arguments but is called as if it had fixed ones. Apple's arm64 passes such arguments differently from Android and Linux, so the function read garbage: the iPhone crashed creating its first US English voice, and a build without link-time optimisation gave wrong or refused speech. On Apple arm64 it now takes fixed arguments. Other platforms are unchanged.

The third is a Mac and iPhone version of a small piece of assembly that was written for Linux and Android only. The build script for Apple platforms is in this repository (Engine/apple.mk).

## Building

You need a Mac with Apple silicon, Xcode (built with Xcode 27.2) and [XcodeGen](https://github.com/yonaskolb/XcodeGen).

```
git clone --recurse-submodules https://github.com/Quinton1110/ReLoq-Apple.git
cd ReLoq-Apple
make engine        # builds ReLoq C for iPhone, the simulator and the Mac (a few minutes)
make test          # Mac tests: the C bridge, the SSML parser, the user dictionary, the downloaded dictionaries
xcodegen generate  # writes EloquenceVoices.xcodeproj
```

Then build the `EloquenceVoices` scheme for iPhone or the `EloquenceVoices-macOS` scheme for the Mac, in Xcode or with xcodebuild. To check that it builds without signing:

```
xcodebuild -project EloquenceVoices.xcodeproj -scheme EloquenceVoices -configuration Release \
  -destination 'generic/platform=iOS' CODE_SIGNING_ALLOWED=NO build
xcodebuild -project EloquenceVoices.xcodeproj -scheme EloquenceVoices-macOS -configuration Release \
  -destination 'generic/platform=macOS' CODE_SIGNING_ALLOWED=NO build
```

If you cloned without `--recurse-submodules`, run `git submodule update --init` first. After `make engine`, `make engine-test DICT_DIR=Engine/Reloq-C/data/community` runs the real engine through the bridge on the Mac, using the copy of the community dictionary that ReLoq C carries.

To sign it yourself, change `DEVELOPMENT_TEAM` in project.yml to your team, and change the bundle identifiers (`com.quinton.eloquencevoices` and the two under it) and the app group (in the entitlements files and `Shared/AppGroup.swift`) to ones your team owns. The app and its speech extension share their settings through that app group. A copy installed through AltStore or SideStore is given a different group by them, which the app reads from their `ALTAppGroups` list in its Info.plist. A copy re-signed any other way (Sideloadly, Signulous, or your own build under your team) uses the group its embedded provisioning profile grants. On iPhone and iPad a group is used only if the app can open its storage, so a copy AltStore prepared and something else re-signed still finds its group. A copy signed without any app group it can use cannot share its settings or the dictionary with its voices; the app says so under This build and when a download is tried.

The project, scheme and bundle identifiers still say EloquenceVoices, the app's name before it moved to ReLoq C. They are kept on purpose: an installed copy updates in place and keeps its voice choice and settings.

## Releasing

One command builds and publishes a release: the IPA, the notarized Mac zip, the AltStore / SideStore source and the downloads page.

```
make release VERSION=0.1 NOTES="What's new in this version." DRYRUN=1   # build and show the changes, publish nothing
make release VERSION=0.1 NOTES="What's new in this version."            # the real thing
```

It needs the engine built (`make engine`), and the server and notarization settings in `tools/release.local` (the list is at the top of `tools/release.sh`). It sets the version in `project.yml` and the next build number, builds both apps, reads the version back out of the built apps, adds the new entry to the top of `source.json`, updates the page, backs both up on the server before replacing them, and checks the live source and the IPA download afterwards. The first release starts the source and the page from `tools/release/`. It refuses a version that is already in the source. A dry run only reads the server; add `NOTARIZE=1` to notarize in it too, and `SKIPBUILD=1` to a later release to publish exactly those files. AltStore and SideStore show the update the next time they refresh the source. Commit and push `project.yml` and `README.md` afterwards, so the published source matches the published builds.

The Mac app updates itself with [Sparkle](https://sparkle-project.org) 2: the release also signs the Mac zip with Sparkle's EdDSA key (`SPARKLE_KEY_FILE` in `tools/release.local`; its public half is `SUPublicEDKey` in `App/Info-macOS.plist`) and puts it on top of `appcast.xml` next to the source. The app checks when it is open (at launch when due, then every hour, 6 hours, day or week as chosen under Updates, Update Frequency in the app menu, once a day by default, and from "Check for Updates..." in the app menu); while it is closed, the ReLoq Apple Updates login item inside it checks and posts a notification, which opens the app's update window. Nothing is installed without asking. Both can be turned off in the same Updates submenu. Builds with `EV_SPARKLE_TEST` read a local test feed instead and are refused by the release.

## Credits

- Engine: [ReLoq C](https://github.com/hozosch/Reloq-C) by Karl Eick and ReLoq C contributors, GPL-3.0-or-later.
- [openEVV](https://github.com/Mudb0y/openevv) by Stanislaw Przedzinkowski and contributors, MIT: ReLoq C vendors a copy of it, the silence fix comes from it, and so does the US English text pre-pass this app runs before ReLoq C (Shared/Bridge/ev_marks.inc).
- Community pronunciation dictionary: [IBMTTSDictionaries](https://github.com/eigencrow/IBMTTSDictionaries) by eigencrow and contributors, CC0 (public domain). The app downloads it only when you switch it on.
- Alternative dictionary source: [AltIBMTTSDictionaries](https://github.com/Mohamed00/AltIBMTTSDictionaries) by Mohamed00. It has no licence, so it is not included with or distributed by this app; the app downloads it from GitHub only if you choose it.

## Licence

ReLoq Apple is free software under the GNU General Public License, version 3 or (at your option) any later version. See LICENSE. ReLoq C is GPL as well, and the app ships its licence notices.

Some of the language data compiled into the engine comes from IBM's and Apple's Eloquence and is not covered by any licence here or in ReLoq C. NOTICE explains this. Not affiliated with IBM, Cerence, Nuance, Microsoft or Apple. Eloquence is a trademark of its respective owner.
