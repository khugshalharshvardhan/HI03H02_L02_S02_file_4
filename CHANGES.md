# HI03H02_L02_S02 — changes from the user's edited deck (2026-12-15)

Source: `HI03H02_L02_S02_Built_Review.pptx` (the user replaced every screen 2–15 with a mockup). The deck itself is not changed.
Pictures are cut from the mockups by `_art/cut_from_deck.py`.

| # | Deck slide | Screen | Change |
|---|---|---|---|
| 1 | 3 | Landing (तराजू) | N/C |
| 2 | 4 | Gate tutorial | N/C |
| 3 | 5–10 | T1–T6 poem | New illustrations (girl on the swing) · layout: picture LEFT, big cream text panel RIGHT, much bigger text, pair words orange |
| 4 | 11 | T7 «उल्टे अर्थ वाले शब्द: विलोम शब्द» | 5 new pair pictures (each shows both words) · labels unchanged · rule unchanged |
| 5 | 12 | T8 «विलोम या एक जैसा अर्थ?» | «कठिन — सरल» → **«कठिन — आसान»** (all VO too) · new pictures (hiker) · badges: विलोम red, एक जैसा अर्थ green |
| 6 | 13 | Gate guided | N/C |
| 7 | 14 | G1 | New picture (girl reaching the cloud) · option order **पेड़ / फूल / बादल** · new option pictures · picture on top, options below |
| 8 | 15 | G2 | New picture |
| 9 | 16 | G3 | Heading **«हर शब्द को उसके विलोम शब्द से मिलाइए।»** · line-match: 4 words left (ऊपर, आगे, बंद, अंदर), 4 right (खुला, बाहर, नीचे, पीछे), dots, join with a line · new icons |
| 10 | 17 | G4 | Question **«कविता में शाम को गुड़िया घर चली गई। अब वह झूला कब झूलेगी?»** · order **शाम / रात / सुबह** · new pictures |
| 11 | 18 | G5 | «सरल» → **«आसान»** (options मुश्किल / किताब / आसान) · new picture (classroom) |
| 12 | 19 | G6 | Heading **«हर शब्द को उसके विलोम शब्द से मिलाइए!»** · line-match with NEW pairs: रोना–हँसना, गरम–ठंडा, बाहर–अंदर, नया–पुराना (left रोना, गरम, बाहर, नया · right पुराना, अंदर, हँसना, ठंडा) · new pictures |
| 13 | 20 | Celebration | N/C |

Not asked, so not changed: the landing VO, the gate lines, the poem words.

---

# Round 2 — the user's deck edited again (2026-12-15, saved 16:22)

Source: the same `HI03H02_L02_S02_Built_Review.pptx`, now 22 slides. It was read from a copy and not changed.
New pictures are cut by `_art/cut_from_deck_1622.py`, which writes new files only.

| # | Deck slide | Screen | Change | Done |
|---|---|---|---|---|
| 1 | 3 | Landing | तराजू → **see-saw** (elephant low on the left, ant high on the right), no भारी/हल्का labels. The picture is cut from the mockup (`assets/UI/ss_seesaw.png`). | ✅ |
| 2 | 16–17 | G3 / G4 | **Order swapped:** the शाम recall question now comes first (G3), then the line match ऊपर/आगे/बंद/अंदर (G4). Voice files were renamed with them, so nothing was re-recorded. | ✅ |
| 3 | 18 | G5 | Heading **«सही विलोम शब्द से वाक्य पूरा कीजिए।»**. The sentence «यह सवाल कठिन है, पर वह सवाल ____ है।» moves into its own box under the heading. Options मुश्किल / किताब / आसान ✓ (unchanged). | ✅ |
| 4 | 19 | **New G6** | Same heading · «यह तौलिया गीला है, पर वह तौलिया ____ है।» · towel picture · **सूखा ✓** / गीला / मुलायम | ✅ |
| 5 | 20 | **New G7** | Same heading · «यह फीता लंबा है, पर वह फीता ____ है।» · ribbon picture · मोटा / **छोटा ✓** / लंबा | ✅ |
| 6 | 21 | G8 (was G6) | Line match रोना/गरम/बाहर/नया: N/C | — |
| 7 | — | G9 (was G7) | Archery fair: N/C (not in the deck) | — |
| 8 | 22 | Celebration | N/C | — |

New voice (17 clips): the G5 instruction; prompt, hints and praise for G6 and G7; the six new word names. I wrote the hint wording for G6 and G7; the deck gives only the screen.
Flag: the ribbon picture has a pink pin-cushion and a pink pencil cup. The "no pink" rule is for cut-outs, and this is a full scene picture from your deck, so it was kept.

---

# Round 3 — checked against v7, moved to file-1's UI (2026-12-28)

Source: `HI03H02_L02_S02_Built_Review_v7.pptx` for content, `HI03H05_L02_S01` (file-1) for the UI. The older PPTs were removed.

| Area | Change |
|---|---|
| Content | Words, screen order and options already matched v7. The fixed option order on G1 (पेड़ / फूल / बादल) and G3 (शाम / रात / सुबह) is kept. |
| Pictures | The delivery had no `assets/` folder. All pictures were cut again from the deck mockups and screenshots. |
| Cover | file-1's frame size, title, Swiftee, speaker, rising stars that burst on tap, and round ▶ button that appears after the greeting. |
| Teaching screens | Frame, Swiftee and speaker at file-1's size and position. |
| Buttons | आगे is arrow-only, appears after the voice ends, and pulses. Answer screens G1–G9 move on by themselves after the right answer. |
| Speaker | Grey and locked while the voice plays, on every screen including archery. |
| Gates, reactions, celebration | file-1's Swiftee animations, confetti on right answers. |
| Not changed | The sky look, the poem, the archery scene and its score. |

**Still needed:** 131 of the 135 voice clips are missing (`assets/Audio/`). The text of each is in `_vo_script.json`; the file name is the clip id + `.ogg`. A missing clip plays as a short silence. After adding them, re-time the gate titles (`gate` in the card) and Swiftee's lip-sync on the celebration (`end_anim.bits`); both still use file-1's timings.
