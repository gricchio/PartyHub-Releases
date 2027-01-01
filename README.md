<p align="center"><img src="images/banner.png" alt="Party Hub" width="640"></p>

# Party Hub™

A party game shelf for Fire TV™, Google TV™ and Android TV™. The TV is the shared screen and everyone's phone is a controller. Up to 8 people scan the code on the TV and play in their phone's browser. There's nothing to install on the phones, and a computer's browser works too.

<p align="center"><img src="images/home.jpg" alt="The Party Hub home screen: a bookcase of game boxes with the players standing on top" width="860"></p>

## What it looks like

| On the TV | |
|---|---|
| <img src="images/little-links.jpg" alt="Little Links: a mini golf hole with a spinning wheel"><br>**Little Links** | <img src="images/ten-pin-night.jpg" alt="Ten Pin Night: a strike with pins flying"><br>**Ten Pin Night** |
| <img src="images/rust-bucket.jpg" alt="Rust Bucket: a ship with fires, a leak and a crew member down"><br>**Rust Bucket** | <img src="images/treasure-dig.jpg" alt="Treasure Dig: loaders digging in a dirt lot"><br>**Treasure Dig** |
| <img src="images/reef-makers.jpg" alt="Reef Makers: four players' colorful reef maps"><br>**Reef Makers** | <img src="images/road-trip.jpg" alt="Road Trip: what each player has packed so far"><br>**Road Trip** |

| On the phones | | |
|---|---|---|
| <img src="images/phone-reef.jpg" alt="Placing a piece in Reef Makers"><br>**Reef Makers** | <img src="images/phone-beacon.jpg" alt="The keeper's secret map in Beacon"><br>**Beacon** | <img src="images/phone-road-trip.jpg" alt="Choosing a card in Road Trip"><br>**Road Trip** |

## The games

33 games so far, as of version 39.

### Work together

| Game | What it is |
|---|---|
| **Rust Bucket** | One old ship. Everyone grab a job. |
| **Factory Rush** | One line. Every phone runs a station. |

### Drive, dodge and dig

| Game | What it is |
|---|---|
| **Little Links** | Mini golf. Pull back and putt. |
| **Ten Pin Night** | Swipe to bowl. Curve it for hook. |
| **Nate’s Dig Site** | Drive a loader. Move some dirt. |
| **Treasure Dig** | Follow the beeps. Dig up the loot. |
| **Tank Yard** | Bounce shots. Knock out your friends. |
| **Hairpin** | Leave a trail. Don’t hit one. |
| **Ballpark** | Guess the number. Two ways to play. |

### Words, drawing and trivia

| Game | What it is |
|---|---|
| **Trivia** | Four answers. Fastest right one wins. |
| **Crystal Caves** | Pick a topic, buzz in, and dig for points. |
| **Tall Tales** | Fake an answer. Fool your friends. |
| **Chess Showdown** | 1v1 or bughouse, with clocks. Your phone is your board. |
| **Crooked Council** | Find the crooks before they run the town. |
| **Rent Day** | Buy the block and collect the rent. |
| **Land Grab** | Conquer the islands, one roll at a time. |
| **Scribble Relay** | Draw it, guess it, pass it on. |
| **No Two Alike** | One-word clues. Matching clues cancel out. |
| **Beacon** | One word from your keeper brings ships home. |
| **Spin & Solve** | Spin, pick letters, solve the phrase. |
| **Top Answers** | Two teams. Guess what’s on the board. |
| **Price Check** | Closest guess without going over wins. |

### Cards, dice and boards

| Game | What it is |
|---|---|
| **Hold’em Night** | Texas hold’em, played in units. |
| **Cribbage** | Peg your way to 121. The TV counts the hands. |
| **Sheepshead** | Pick, bury, call a partner. Queens are the boss. |
| **Yacht Dice** | Five dice, thirteen boxes. |
| **Farkle** | Roll again or bank it? |
| **Liar’s Dice** | Hide your dice. Call the bluff. |
| **Hex Harbor** | Settle, trade and build to 10. |
| **Broadside** | Hide your fleet. Sink everyone else’s. |
| **Lantern Night** | Draft lanterns. Light up your own sky. |
| **Reef Makers** | Everyone draws a secret reef, one card at a time. |
| **Road Trip** | Keep one, pass the rest. Pack the best car. |

## Which TVs it works on

One file, `app-39.apk`, covers all of these:

| Works | Doesn't |
|---|---|
| Fire TV sticks, cubes and TVs that run Fire OS | Fire TV models that run Vega OS |
| Google TV and Android TV: Chromecast with Google TV, Google TV Streamer, onn, NVIDIA Shield, and Sony, TCL, Hisense or Philips sets with Google TV | Samsung (Tizen), LG (webOS), Apple TV and Vizio. They can't run Android apps |
| Roku TVs, sticks and boxes, with the separate Roku app below (new, still being tried out) | |
| Android boxes, tablets and phones on Android 7 or newer, with Android System WebView up to date | |

For a TV on the right side, plug in any device from the left side.

## Install

1. Turn on developer options on the TV. Open the About page in its settings and press OK on the build or device name 7 times.
2. In developer options, turn on ADB (or USB or wireless) debugging.
3. On a computer with [ADB](https://developer.android.com/tools/adb): `adb connect <the TV's address>`, then `adb install -r app-39.apk`.

**No computer?** Use a downloader app on the TV and enter `https://github.com/gricchio/PartyHub-Releases/raw/main/PartyHub.apk`. The TV will ask you to allow installs from that app first. Either way, phones and the TV need to be on the same home network.

## Install on Roku

Roku can't run Android apps, so it has its own small app that plays the same games.

1. On the Roku remote, press Home three times, Up twice, then Right, Left, Right, Left, Right. Turn on the installer and choose a password.
2. On a computer on the same Wi-Fi, download `https://github.com/gricchio/PartyHub-Releases/raw/main/PartyHub-Roku.zip`. Don't unzip it.
3. Open the address the Roku showed you in a browser. The user name is `rokudev`.
4. Choose Upload, pick the zip, then Install.

**The first phone or computer to join runs the games for the TV.** Keep its page open. A laptop works best for long nights and 3D games, and the sound comes from that device. When new games come out, Party Hub offers them on its start screen.

## Easier to see, hear and play

- **On the TV:** press up from the top shelf for sound, picture size, less motion and more time to answer. The host can change these from a phone.
- **On phones:** the games work with a keyboard, read their prompts to screen readers, follow the phone's reduced motion setting, and let you turn vibration off.
- **Colors:** each player also has their own icon, and game pieces carry shapes or words as well as colors.

## Updates

The app checks this page by itself. When there's something new, the bar at the bottom of its home screen says so. Press down to reach it, then OK. Nothing installs without someone pressing OK on the TV remote.

The files here are the finished, signed app and game packs. The app ignores anything that wasn't signed with its own key.

## Legal

© 2026 the maker of Party Hub. All rights reserved, except for the open source parts listed in the app under Help, then About and credits.

Party Hub™ is independent. It isn't made, sponsored or approved by any other game or game maker. When the app says a game is "like" another one, that only describes how it plays. Those names, including CATAN®, YAHTZEE®, BATTLESHIP®, SCRABBLE®, Wheel of Fortune®, Family Feud®, The Price Is Right®, Kahoot!®, Wits & Wagers®, Telestrations®, Azul™, Cartographers™, Codenames™, Fibbage™, FTL™, Golf With Your Friends™, Just One™, Overcooked™, Perudo™, Monopoly®, Risk®, Secret Hitler™, Sushi Go!™, TRON™ and Wii™, belong to their owners.

Android™ and Google TV™ are trademarks of Google LLC. Fire TV™ is a trademark of Amazon.com, Inc. or its affiliates. Wi-Fi® is a registered trademark of Wi-Fi Alliance. QR Code is a registered trademark of DENSO WAVE INCORPORATED. Roku is a trademark of Roku, Inc. Samsung, LG, Apple TV, Vizio, NVIDIA Shield, Sony, TCL, Hisense, Philips and onn are named only to say what works.
