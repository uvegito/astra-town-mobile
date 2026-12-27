ASTRA TOWN — WILDLANDS CHRONICLES
Mobile-first 2.5D fantasy survival adventure prototype — V2.3 Iron Pickaxe progression update.

WHAT IS INCLUDED
- Responsive HTML5 Canvas game that runs in modern Android and iOS browsers.
- Installable PWA shell, home-screen icons, offline asset cache and local auto-save.
- Astra Town with an irregular timber wall, three gates, town hall, bank, smithy, homes and walk-in interiors.
- Waterfall, winding river, lake, Greenwild, Frostveil snow region and Sunscar desert.
- Working NPC quests, animated job stations, cats, dogs and butterflies.
- Wood, stone, iron, herbs, crystals, hide, coins and arrow inventory; crafting.
- AI companion Nia who follows, returns home, and assists in combat and gathering.
- Nine dungeon portals, nine monster archetypes, ranged attacks, traps and area attacks.
- XP, levels, 15 skills with 10 ranks each, sword combos, aerial strike, directional dash slash, bow and arcane burst.
- Synthesized sound effects with a mute toggle.
- Export and restore a JSON save backup from the Backpack.
- Craft an Iron Pickaxe upgrade for faster mining and an extra iron reward per iron node.

RUN ON A COMPUTER
1. Extract this folder.
2. Open index.html in a modern browser. For service-worker and PWA behavior, use an HTTPS static host or a local web server.

RUN ON ANDROID / IPHONE
1. Host the entire folder on an HTTPS static website (the ZIP itself is not the app; upload/extract the folder so index.html, manifest.webmanifest, sw.js and the icon PNGs are together).
2. Open the resulting URL in Chrome on Android or Safari on iPhone.
3. Android: Chrome menu > Install app / Add to Home screen.
4. iPhone: Safari Share button > Add to Home Screen.

LOCAL WI-FI TEST (NO PUBLISHING)
On a computer with Python installed, open a terminal in this folder and run:
  python -m http.server 8000 --bind 0.0.0.0
Find the computer's local Wi-Fi IP address, then open http://COMPUTER-IP:8000/ on a phone connected to the same Wi-Fi. This lets you test the game in the phone browser. PWA installation and service workers generally require HTTPS; use an HTTPS host for the install-to-home-screen experience.

CONTROLS
Mobile: left joystick to move; right-side buttons for Attack, Jump, Dash, Bow, Use and Arcane Burst. Top buttons open Pack, Skills, Map and Sound.
Desktop: WASD / arrow keys move, Space jumps, J attacks, K shoots, Shift dashes, E interacts, Q casts Arcane Burst, B opens Backpack, U opens Skills, M opens Map.

SAVING
Level, XP, inventory, equipment, skill ranks, companion state, quest progress and dungeon completions auto-save in the current browser on that device. Clearing browser site data may erase the save. In V2.2, open Pack > Save Backup > Download backup to keep a separate copy. To restore, choose the previously exported JSON backup. Restoring replaces the current save on this device; export the current save first if you want to keep it.

SCOPE NOTE
This is an original 2D/2.5D prototype, not a 3D Palworld clone. Nia is a single-player AI companion, not a networked multiplayer player. This package is a PWA/web project, not a signed Android APK or iOS App Store binary. A native store release and real online multiplayer would require separate platform builds, backend services, accounts and additional production work. All artwork is procedural and original; no external art assets are downloaded.
