# Paper Bride at Midnight — Folk-Horror Escape Room

![make.fun](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)
![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/yxy192567-dev/paper-bride-escape/rank.svg)
![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/yxy192567-dev/paper-bride-escape/reward.svg)

Bounty: [Make the best escape room game on make.fun](https://make.fun/bounty/best-escape-room-game-20261221-1600)

A complete, original Chinese folk-horror escape-room game made for the
make.fun bounty "Make the best escape room game"
(best-escape-room-game-20261221-1600).

## Play

Open `game/index.html` in a desktop browser. No network requests, no build
step, no external files: scenes are CSS/SVG, and the music and sound effects
are synthesized with WebAudio (pentatonic drone, temple chime, night watch
drum).

On the Hungry Ghost Festival you return to your grandfather's ancestral house
in western Hunan — and the door seals itself behind you, tied with red string
to an eyeless paper face. His note says: walk all eight places by the old
rules before midnight, or the paper figures will keep you here to be married.

Explore 8 connected areas — Ancestral Hall, Paper Effigy Workshop, Wedding
Chamber, Mourning Hall, Well Courtyard, Earth God Temple, Genealogy Loft and
the Memorial Arch Gate — solving 9 knowledge puzzles drawn from Chinese folk
custom, with only fragmentary clues in the house: ordering the solar terms,
the five elements' generating cycle by effigy colour, the Six Rites of
marriage, the Five Grades of mourning dress, earthly branches matched to
zodiac animals, deities matched to their offices, Later-Heaven bagua
directions, three sexagenary-cycle questions, and the Four Symbols'
directions. Chinese terms are kept with English glosses.

Items (tinder tube, cinnabar brush, red string, well hook, peachwood talisman,
bagua mirror…) must be selected from your inventory before use and are used
across rooms. Sequence/matching puzzles are judged as a whole and never say
which part is wrong. Scoring starts at 1000 — mistakes −40, each of only 3
vague hints −150, every minute −5 — with a graded ending, journal log,
restart, and a victory screen with time, mistakes and score.

## Hand-in

`node main.ts` (Node 22+) copies `game/` and `screenshots/` to `/output`
(or `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` with the vendored
make.fun library in `vendor/makefun-game.ts` (copied unchanged from the
official kit). MIT `LICENSE`.
