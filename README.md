# Polaris Doz

**3D Nine Men's Morris (دوز نه‌مهره‌ای)** — a fully offline, single-file, bilingual (English / فارسی) 3D board game against a bot or a friend on the same device, with a free-orbit camera and a polished wooden board. It opens straight into the game (you vs a Normal bot) in the Polaris Mench / Chess design language; match setup and preferences live inside the game.

![Polaris Doz](PREVIEW.png)

![Dark and light themes](PREVIEW-THEMES.png)

## Play

Open `index.html` in any modern browser, or play the live version: [polaris-void.github.io/Polaris-Doz](https://polaris-void.github.io/Polaris-Doz/). No installation, no internet, no account — everything (including the Vazirmatn font) is embedded in the one file. The downloadable single file is in the [V6 release](https://github.com/Polaris-Void/Polaris-Doz/releases/tag/V6).

## Features

- **Modes:** play against 1 bot, or 2-player local multiplayer on one device. Choose your disc finish (classic light wood vs dark wood by default) and who moves first.
- **Bot difficulty:** Easy plays loosely and blunders, Normal plans a few moves ahead, Hard searches deep with real position evaluation (material, mills, mobility, flying). No cheating — the bot sees only the board you see.
- **Bilingual:** English by default, one tap switches to فارسی with full RTL layout. Everything follows the language, including every counter and score (Persian digits ۰۱۲۳… in فارسی, Latin digits in English).
- **Dark & light themes**, remembered between visits, plus a sound toggle (WebAudio effects, no audio files).
- **Full 3D wooden board:** polished wood grain with inlaid cream lines, carved point sockets, the Polaris Doz emblem at the centre of the board, standard turned wooden discs (light vs dark wood) with carved groove rings, side trays whose reserve and captured discs always stay centred and symmetric — discs enter play from the centre of the reserve, trees, clouds and sparkles — all alive with idle animation.
- **Free camera:** drag to orbit, scroll or pinch to zoom, right-drag to pan; the camera button cycles Overview / Top / Side / Close-up, with recenter, fullscreen and game-speed controls in the top bar.
- **Guided play:** glowing legal points, selected-pawn lift, red pulse on removable pawns, golden mill glow, hop / fly / capture animations, undo against the bot, turn log and a running score.
- **Responsive & smooth:** phone, tablet and desktop layouts with Android-stable viewport handling, capped pixel ratio, adaptive quality and shadows; tap or click to play, `U` undoes.
- **Private by design:** zero network requests, no tracking; only language/theme/sound preferences and the match score are stored locally.

## Rules

Each player has **9 pawns** on the classic 24-point board: 3 concentric squares joined by side lines and corner diagonals.

- **Placing:** take turns placing one pawn on any empty point until all 18 pawns are on the board.
- **Mill (doz):** 3 of your pawns on one line — including the diagonal corner lines — let you immediately remove one opponent pawn.
- **Protected pawns:** a pawn inside an opponent mill can only be removed when every opponent pawn is in a mill.
- **Moving:** after placing, move one pawn per turn to a neighbouring empty point along a line.
- **Flying:** with exactly 3 pawns left, you may move a pawn to any empty point.
- **Winning:** reduce the opponent to fewer than 3 pawns, or leave them with no legal move.
- **Draw:** 60 half-moves after placement without a capture is a draw; the counter is shown under the board.

Tip: a double mill — opening and closing the same mill — lets you capture again and again.

## License

Apache License 2.0 — see [LICENSE](LICENSE). The embedded Vazirmatn font is used under the SIL Open Font License 1.1.
