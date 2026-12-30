# HI03H02_L02_S02 — विलोम शब्द (Grade 3 Hindi) — implementation status

**Skill (G3 catalogue):** चित्र/वाक्य की सहायता से विलोम शब्द पहचानता है।
LO `HI03H02_L02` शब्द सेतु. Pedagogy, interaction and misconceptions are carried (labelled) from the old progression file (old code `HI03H02_L01_S02`):
- interaction: drag a word onto its विलोम;
- misconceptions: 'कठिन' → 'किताब' (any unrelated word), 'कठिन' → 'मुश्किल' (a same-meaning word).



## G7: 2 boards, 8 rounds, score (v9 · 2026-12-15)
- **Two boards per round** (the right answer + one look-alike), right answer 4× left / 4× right.
- **8 rounds** (all pairs taught earlier in the lesson):

  | Sign | Right | Other board |
  |---|---|---|
  | अंदर का विलोम | बाहर | भीतर |
  | गरम का विलोम | ठंडा | चाय |
  | नया का विलोम | पुराना | बस्ता |
  | शाम का विलोम | सुबह | रात |
  | ऊपर का विलोम | नीचे | बादल |
  | आगे का विलोम | पीछे | झूला |
  | बंद का विलोम | खुला | दरवाज़ा |
  | रोना का विलोम | हँसना | आँसू |

- **Score («अंक», top-right):** points by where the arrow lands on the right board — yellow centre 10, red 8, blue 6, black 4, white edge 2. A "+N" floats up and the number counts up. A Hint-3 finish earns 0. Wrong board / miss: 0.
- ⚠️ **Flag for the SME:** the kit's design rules say "no score, no timer". The score was added because the user asked for it. The number is not spoken; the intro now says «तीर बीच के जितना पास लगेगा, उतने ज़्यादा अंक मिलेंगे।».
- Progress panel now has 8 small targets.
- **New voice (19 clips):** the new intro, rounds 5–8 (question, hint 2, hint 3, correct), names दरवाज़ा and आँसू. Audio 119/119.
- **Checked in the browser:** centre hit +10, off-centre hit +6, Hint 3 lock → 0 points, all 8 rounds, score 66, आगे on.

## G7: real archery, no tapping (v8 · 2026-12-15)
- **No more tapping.** The child pulls the bow back anywhere on the screen and lets go.
  - Pull down-left to aim right, down-right to aim left.
  - While pulling: Swiftee turns, the string draws back, and **a dotted path with a target mark shows where the arrow will land**. The aimed board lights up.
- **What happens when the arrow lands**
  - Right board: the arrow sticks in the bullseye, the plank turns green ✓, the next round starts.
  - Wrong board: the arrow falls out and the plank turns red ✗ (this counts toward the hints).
  - Between two boards: the arrow just drops. This is **not** counted as a try.
- **Showing the child how:** in round 1 a hand shows the pull once, with the dots aimed between boards so the answer is not given away. The same hand comes back when the child is idle.
- **Hint 3:** the right board glows, the bow and dots lock onto it, and the hand shows. Any pull then hits it. No praise after.
- **Sign text is now short:** «अंदर का विलोम», «गरम का विलोम», «नया का विलोम», «शाम का विलोम».
- **New voice (9 clips):**
  - Intro: «…स्विफ्टी का धनुष पीछे खींचिए। बिंदु दिखाएँगे कि तीर कहाँ लगेगा। सही विलोम वाले निशाने पर तीर छोड़िए।»
  - Each question: «अंदर का विलोम क्या है? धनुष खींचकर उस निशाने पर तीर चलाइए।»
  - Hint 3 lines now end «धनुष खींचकर इस निशाने पर तीर छोड़िए।» (they used to say «टैप»).
- **Checked in the browser:**
  - a real mouse drag hits a board;
  - aiming shows the dots and lights the board;
  - right ✓, wrong ✗, and a miss between boards (not counted);
  - Hint 3 lock;
  - all 4 rounds, then आगे turns on.

## G7 scene redone from your example (v7 · 2026-12-15)
- The screen is now a **full-screen fair scene** like your example: tents, bushes, the stall in the middle.
- The 3 round boards sit on the stall counter, where the bottles were in your example. A word plank sits under each board.
- **Swiftee stands in front of the stall, seen from the back**, with the bow raised. She turns toward the board that was tapped, draws the bow and shoots.
- The heading is in Swiftee's speech bubble. The speaker button is top-left. A progress panel on the right shows 4 small targets that get a ✓.
- On this screen only, the top band is hidden and आगे moves to the bottom-right (it would cover Swiftee in the middle). Other screens are unchanged (checked).
- Swiftee's back view is **drawn in code**: the kit has no back-view picture of her. Send one if you want a real illustration.
- Played again in the browser: wrong shot, right shot, Hint 3 (glow + hand), all 4 rounds, आगे → celebration ✓.

## Fair archery game G7 (v6 · 2026-12-15, the user's idea)
After G6 and before the celebration: **G7 · ARCHERY_FAIR** (`engine_local/patch_s02.py`). Deck: **`HI03H02_L02_S02_Built_Review_v3.pptx`**.

**The screen**
- A मेला stall: red-and-white awning, bunting, a wooden counter.
- Swiftee on the left with a bow.
- Three archery boards, each with a word plank.
- A hanging sign with the question.
- 4 round dots.

**How it plays**
- The child taps a board, and Swiftee shoots an arrow on an arc.
- Right board: the arrow lands in the bullseye, the plank turns green ✓, and the next round starts.
- Wrong board: the arrow falls out, the plank turns red ✗, and the board shakes.

**Rounds (right answer · distractors)**

| Sign | Right | Distractors |
|---|---|---|
| ‘अंदर’ का विलोम शब्द क्या है? | बाहर | भीतर (same meaning), पेड़ |
| ‘गरम’ का विलोम शब्द क्या है? | ठंडा | चाय (related), ऊपर |
| ‘नया’ का विलोम शब्द क्या है? | पुराना | बस्ता (related), नीचे |
| ‘शाम’ का विलोम शब्द क्या है? | सुबह | रात (related), झूला |

The right board is in a different position each round.

**Hints (per round)**
- Hint 1: shake + «फिर से सोचिए। उल्टे अर्थ वाला शब्द चुनिए।»
- Hint 2: a spoken clue for that round.
- Hint 3: the right board glows, the others lock, the hand points. No praise after.

**End:** after all 4 rounds, «वाह! आपने सारे निशाने सही लगाए।» plays and आगे turns on.

**Art:** the scene is drawn in code (SVG). Swiftee is the kit's `start_mascot.webp`.

**Voice:** 23 new clips. Voice is now 101/101.

**Picture cache fix:** every `assets/Images/…` link now gets `?v=<md5>`.
- Why: an old cached गरम/ठंडा picture showed in the browser, because the new pictures kept the old file names.
- How: `CARD.image_ver` (build script) plus a small watcher in `inject_train.py`.

**Checked in the browser**
- Round 1: wrong shot ✓, right shot ✓.
- Round 2: three wrong shots → Hint 3 glow + hand ✓.
- Rounds 3 and 4 right ✓.
- All 4 dots go green and आगे turns on ✓.
- Picture links carry `?v=` ✓.

## Your deck edits applied (v5 · 2026-12-15)
Source: your edited `HI03H02_L02_S02_Built_Review.pptx` (left unchanged). Full list: `CHANGES.md`. New deck: **`HI03H02_L02_S02_Built_Review_v2.pptx`**.
- **Pictures:** all 39 pictures are cut from your mockups by `_art/cut_from_deck.py` (re-runnable). The mascot corner on T1–T5 is trimmed or covered with grass from the same picture. Old pictures are in `_quarantine/art_before_deck_*`.
- **Poem T1–T6:** picture on the left, big cream panel with the couplet on the right (`patch_s02.py`).
- **T7:** 5 new pair pictures; no badge on the cards. **T8:** «कठिन — सरल» → «कठिन — आसान» (VO too); the wide hiker pictures; badges red / green.
- **G1:** order पेड़ / फूल / बादल. **G4:** new question «कविता में शाम को गुड़िया घर चली गई। अब वह झूला कब झूलेगी?»; order शाम / रात / सुबह.
  - STORY_QUESTION used to shuffle every time. `inject_train.py` now passes the card's `shuffle:false`.
  - Both screens have a wide picture on top and picture cards below.
- **G2 / G5:** new pictures. G5 «सरल» → «आसान».
- **G3 / G6:** new screen **LINE_MATCH**: words left, their विलोम right, dots, join with a line.
  - Tap a word, then its partner, or drag between them.
  - A right pair draws a green line. A wrong one shakes red.
  - Hints: Hint 1 shake → Hint 2 spoken clue → Hint 3 the partner glows + hand, the others lock, no praise.
  - G3: ऊपर/नीचे · आगे/पीछे · बंद/खुला · अंदर/बाहर. G6: रोना/हँसना · गरम/ठंडा · बाहर/अंदर · नया/पुराना.
- **Voice:** 15 clips re-recorded (the changed lines and the new words आसान, रोना, हँसना, नया, पुराना). Voice 78/78.
- **Checked in the browser (G3):** tap pair ✓, drag pair ✓, wrong pair shakes and counts ✓, Hint 3 glow + hand ✓, all 4 joined → आगे turns on ✓. No missing files.
- **Not checked by hand:** G6 (same screen code as G3, captured only).
- **G3 and G6 both use अंदर — बाहर:** your deck does it this way. Each screen has its own pictures (ball/box, cat/box).

## What was asked (the user, 2026-12-14)
Build this skill with the same flow as the Grade 2 lesson HI02H05_L02_S02 «आइए जोड़ी मिलाएँ» (https://hindi-game-gender-identify.vercel.app/): first a poem or story, then all the modules built the same way. Pictures: **placeholder art for now** (the user's choice); the user will send real pictures through the PPT.

## Story, not poem (the user, 2026-12-14, v2)
The first build opened with a poem «नदी किनारे». The user asked to change the flow to a **story**. Now: «हाथी और चींटी» — an elephant and an ant who are opposite in everything and still friends. Each of the 7 screens has two short sentences carrying one opposite pair. The pictures, the teaching screens and the guided screens are unchanged; every «कविता» became «कहानी». The poem build's script and clips are in `_quarantine/` (`build_skill.pre_story.py`, quarantined VO, `review_shots_poem/`).

## Theme and landing (the user, 2026-12-14, v3)
- **No jungle.** A simple light theme: pale sky behind, two soft clouds, a light-green ground strip below; sky-blue prompt band, tutorial frame and option borders; the start screen is sky over green hills. (`CARD.look = "sky"`; S04's jungle code is still in the copied engine but never switches on.)
- **Landing = a balance scale (तराजू).** The ant sits on the right pan; the elephant drops in from above onto the left pan, the beam tips (with a small overshoot) and the ant's side goes up; then «भारी» (elephant) and «हल्का» (ant) appear under the pans. Tap the scale to replay. Reduced-motion: shown finished. `?tz=end` = finished pose, for the review capture only.
- Sprites `assets/UI/tz_haathi.png`, `tz_cheenti.png` are placeholder cut-outs (`_art/tarazu_sprites.py`). `jungle_bg.png` and `landing_pair.png` moved to `_quarantine/ui_jungle/`.

## Poem «झूला» (the user, 2026-12-14, v4)
The user found the story «हाथी और चींटी» meaningless (just sentences in a row) and asked for 5 stories + 5 poems in chat; they picked the poem **«झूला»** and asked for everything to follow it. Each couplet carries one pair and the poem has a small arc (slow → fast, scared eyes shut → open, evening home → swing again in the morning). Art for it: `_art/jhula_art.py` (placeholders). The story-era pictures are in `_quarantine/images_unused_after_jhula/`.

## Flow (15 screens + 2 gates)
| # | Screen | Type | What happens |
|---|---|---|---|
| T1–T6 | poem «झूला» | STORY_SCENE | One couplet per screen, its pair words in bold orange: धीरे-धीरे/तेज़ी · आगे/पीछे · ऊपर/नीचे · बंद/खुलीं · शाम/सुबह. Watch only. |
| T7 | उल्टे अर्थ वाले शब्द: विलोम शब्द | NAAM_MEET | The 5 pairs from the poem + the rule «जिन शब्दों के अर्थ एक-दूसरे से उल्टे होते हैं, उन्हें विलोम शब्द कहते हैं।» |
| T8 | विलोम या एक जैसा अर्थ? | NAAM_MEET | कठिन — सरल (विलोम) vs कठिन — मुश्किल (same meaning, NOT विलोम): the misconception, taught before it is tested. |
| G1 | «कविता में गुड़िया ऊपर जाकर क्या छूती है?» | STORY_QUESTION | Picture cards फूल (the नीचे answer) · बादल ✓ · पेड़. |
| G2 | «‘धीरे’ का विलोम शब्द चुनिए।» | VAKYA_CHUN | धीमे (same meaning) · तेज़ ✓ · रस्सी (unrelated). |
| G3 | हर शब्द को उसके विलोम पर रखिए | MATCH_GENDER_PAIRS (neutral drag) | ऊपर→नीचे · आगे→पीछे · बंद→खुला (pairs from the poem). |
| G4 | «कविता में शाम को गुड़िया घर चली। वह फिर कब झूला झूलेगी?» | STORY_QUESTION | शाम · रात · सुबह ✓. |
| G5 | «यह सवाल कठिन है, पर वह सवाल ____ है।» | VAKYA_CHUN | मुश्किल · किताब · सरल ✓ — the catalogue's two misconceptions as distractors, inside a sentence. |
| G6 | नए शब्द: हर शब्द को उसके विलोम पर रखिए | MATCH_GENDER_PAIRS | NEW pairs ठंडा→गरम · अंदर→बाहर · खुश→दुखी. |
| CEL | celebration | | |

Gates: tutorial «चलिए, शुरू करें!» · guided «वाह! कविता में हमने उल्टे अर्थ वाले कई शब्द सुने। अब इनकी जोड़ियाँ बनाते हैं। चलिए, साथ में करें!» (ties back to the poem, as Grade 2 does).
Hints on every guided screen: shake → spoken clue → the answer glows, others lock, hand; no praise after Hint 3.
Gesture ledger: tap a picture 2 · tap a word 2 · drag-to-match 2. Picks = 4/6 = **67 %** (a little over the 60 % guide); the two drag screens are the curriculum's own interaction.
Independent round: the developer's job (not designed here).

## Engine
- `engine_local/` is a copy of S04's engine; its jungle look is OFF (look "sky", see above). `inject_train.py` re-labelled for this lesson.
- `engine_local/patch_s02.py` (hooked from `patch_moti.py`): story word highlight, the two sentences on two lines, one word size on the T8/T9 cards, a smaller recall picture, bigger match cards with 40px words.
- Clip addresses carry a `?v=` fingerprint (from S04) so re-recorded voice is never served from cache.

## Old voice heard on some screens — fixed (2026-12-14)
The user heard earlier versions' voice on some screens. Cause: the engine loads voice with `fetch(…, {cache:"force-cache"})`, and most screens build `assets/Audio/<id>.ogg` themselves (only `clip()` carried the `?v=` fingerprint). Clip names were reused across the poem → story → poem versions, so the browser kept playing its saved copy. Fix (`engine_local/inject_train.py`): every voice load (the Web Audio fetch + both `<audio>` fallbacks) goes through `__avUrl()`, which adds `?v=<md5>` from `CARD.audio_ver`. All 76 clips were also re-recorded from the current text (old files in `_quarantine/vo_before_full_rerecord/`). Checked in the browser: 76/76 voice requests carry `?v=`.

## Assets
- **Pictures: ALL PLACEHOLDERS** drawn in code by `_art/placeholder_art.py` (7 scenes + 17 cards + landing pair). No text in pictures. Replace through the PPT.
- **Voice: 76/76 clips**, edge-tts hi-IN-SwaraNeural (−8 %). All new → ear-check all of them, especially the 6 poem lines (42 clips re-recorded for «झूला»; 76 in all).
- Gate guided VO: kit clip / Swara as built.

## Checked in the browser (2026-12-14)
- Landing (boards भारी / हल्का, elephant + ant), poem screens with highlight (re-captured after «झूला»), T8 आगे unlocks after the teaching.
- G1 right answer → moves on; G2 wrong «धीमे» then «तेज़» → आगे unlocks; G3 real drags of all three pairs → moves on to G4.
- All 17 pages captured (`_review_shots/`); no overflow seen.
- Not yet driven by hand: G4–G6 hints in full (same modules as G1–G3).

## Review deck
`HI03H02_L02_S02_Built_Review.pptx` — DRAFT notes per screen (`_make_notes.py`).

## v10 — the user's deck edited again (2026-12-15, 16:22) → `HI03H02_L02_S02_Built_Review_v7.pptx`
- Landing is now a **see-saw** cut from the mockup (`landing_hero.kind = "seesaw"`, `renderSeesawLanding` in `engine_local/patch_s02.py`). The old तराजू code stays but is unused.
- New order: G1 recall · G2 pick · **G3 शाम recall · G4 line match** · G5/G6/G7 sentence screens · G8 line match · G9 archery · celebration (18 screens).
- VAKYA_CHUN takes an optional `data.sentence`, shown in its own box under the heading. A wrapper in patch_s02.py does this; the S04 module is not changed. With a sentence, the picture frame takes the picture's own shape so it isn't cropped.
- Voice 135/135 (17 new, Swara edge-tts; **ear-check them**). Old G3/G4/G6/G7 clips were renamed to their new ids; copies are in `_quarantine/audio_pre_renumber_1622/`.
- Checked in the browser: landing see-saw; screen order; G5/G6/G7 sentence boxes and pictures; G7 wrong «मोटा» → ✗ + shake, right «छोटा» → ✓. All 19 pages re-captured.
