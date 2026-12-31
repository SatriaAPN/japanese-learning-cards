# カタカタ KataKata · katakana cards

A playful flash-card app for learning katakana, hiragana and kanji. It's one HTML page, with no build step and no server.

- **Katakana, hiragana or kanji:** pick one at the top of the home screen. Tap, type, draw and word mode work for all three, and each one keeps its own rows, themes and progress.
- **Three ways to answer:** tap one of 4 choices, type the romaji, or draw. Wrong choices are picked from look-alikes (シ/ツ, ソ/ン, ク/ケ/タ, ぬ/め, ね/れ/わ, さ/ち/き, …) so you can't guess by elimination.
- **Draw mode:** the app shows a sound like "ji" and you draw ジ (or じ) with your finger. Your drawing is checked on the device, with no server: it's compared with each kana's shape, and ゛/゜ are checked separately as the last strokes. If the check gets it wrong, tap "I drew it right" or "Mark it wrong". Stroke direction matters for シ/ツ and ソ/ン.
- **Kanji:** pick a JLPT level, then rows from it. N5 is ready, and N4 and N3 are coming soon. Each level keeps its own row picks and shows its own progress. N5 has 100 kanji from the JLPT N5 lists, in 9 groups (numbers, days, time, people & body, nature, directions, places & things, actions, describing), up to 5 to a row. You're quizzed on what each one means: 山 → mountain, or mountain → 山. Tap one of 4 choices, type the meaning in English (synonyms, plurals and small typos count, like "feet" for 足), or draw the kanji. Wrong choices are look-alikes (日/目/白, 人/入/八, 木/本/休, 小/少, 聞/間, …). After every answer you also see how it's read, kun reading in hiragana then on reading in katakana: 山 = やま · サン. The draw check works like the kana one, comparing your drawing with every N5 kanji; on distorted drawings made from Hiragino Sans, 99% were recognized, and 97–99% with one stroke too many or too few.
- **Kanji words:** 102 N5 words made only from the N5 kanji, in 8 themes (numbers, days, time, people, places, things, verbs, describing), like 日本, 学生, 今日, 食べる and 大きい. Reading a word asks how it's read: you see 日本 (Japan) and tap one of 4 readings or type it, in romaji ("nihon") or kana (にほん). The meaning is shown, so it's clear which reading is meant. Wrong choices include the word read kanji by kanji, like がくこう for 学校 or こんにち for 今日. Typing allows spelling variants: sensei, sensee and sensē all count for せんせい, and a missing long vowel (kyo for きょう) counts but gets a note. Drawing a word shows "にほん · Japan" and you draw only the kanji, one box each; kana parts like the べる in 食べる come filled in. After each answer you see what its kanji mean: 今日 = 今 now · 日 day. Words follow the JLPT level picker too.
- **Word mode (kana):** 346 everyday katakana words in 15 themes (food, fruit & veg, drinks, tech, places, home, travel, sports & fun, clothes, things, animals, people & jobs, work & school, colors, world). You see "piza · pizza 🍕" and draw ピザ, one box per katakana, including ー and small ッャュョァィェォ. Small kana have to be drawn small. Turn on **🙈 pizza only** to hide the spelling and see just the meaning. You draw the word from memory and can tap "show spelling 👀" if you get stuck. Or flip it with **ピザ → pizza**: you see the katakana and type the English meaning, or with **👆 Tap** pick it from 4. The wrong meanings mostly belong to words that look alike (スープ soup: スーツ suit, ソース sauce; はし chopsticks: ほし star, はしる to run), so you have to read the whole word, and if you pick one you see which word it belongs to. Common synonyms (fries/chips, lift/elevator), plurals and small typos all count, and "That's right too, count it ✓" covers the rest. The app remembers an answer you count that way, so it counts next time too, and "Stop counting it" takes it back. This works for kanji meanings and kanji word readings too. **Mix** alternates the two. Hiragana has 280 native words in 14 themes (animals, food, nature, weather, body, people, home, things, places, colors, time, verbs, describing, greetings), mostly from the JLPT N5 vocabulary, like "neko · cat 🐱" → ねこ, with small っゃゅょ. After each answer you see how the word is usually written when that's in kanji (ねこ → 猫, たべる → 食べる), plus a note on spellings that trip people up: the は in こんにちは is read wa, びょういん (hospital) vs びよういん (hair salon), おじいさん vs おじさん. Words spelled the same count any of their meanings, since kana alone can't tell them apart: はし is chopsticks, bridge or edge, and the answer shows each one's kanji, 箸 chopsticks · 橋 bridge · 端 edge. 19 hiragana words have another meaning, like はな (flower, nose), かみ (hair, paper) and はち (bee, eight), and so do 3 katakana words, like バス (bus, bath).
- **Both directions:** カ → ka, ka → カ, or a mix (か → ka and ka → か for hiragana, 木 → tree and tree → 木 for kanji).
- **Pick your rows:** the 46 basic kana plus the 25 voiced ones (ガ, ザ, ダ, バ, パ).
- **∞ Endless rounds:** pick ∞ in "Cards per round" and the round keeps going until you tap 🏁, which shows how it went. The progress bar fills once every 20 cards, and about 5 new cards mix in every 20 cards, like a round of 20.
- **Focuses on what you miss:** cards you get wrong come back later in the same round, and spaced repetition brings them back sooner on the days after. Progress is saved on your device.
- **Spaced repetition:** every card is scheduled with [FSRS-6](https://github.com/open-spaced-repetition), the model behind Anki's scheduler, using its default parameters: single kana and kanji as well as words. Reading and drawing are tracked separately: reading カ (カ → ka, or picking カ for ka) and drawing カ, reading ピザ and drawing ピザ, and the same for kanji and kanji words. FSRS estimates how likely you are to recall each card right now. A round starts with the cards you're about to forget (below 90%), mixes in up to a quarter new ones, and only then reviews early. With nothing left to review or learn, it picks at random, weaker ones more often, so a short round can't be learned by heart. A quick answer counts as Easy and comes back later, except a tapped one: picking from 4 is easier than recalling, so a tap counts as Good at most. A slow one counts as Hard and comes back sooner. Reading a kana word is timed from when the card shows to your tap, or to your first key, since typing speed isn't memory. Once the app has 10 of your right answers for tapping (or typing) katakana (or hiragana) words, it learns your usual time, allowing a little longer for longer words, and grades on a sliding scale instead of fixed 3 s / 12 s cut-offs: your usual time is Good, 2.5 times quicker is Easy, 2.5 times slower is Hard, and in between falls in between (⚡ quick, 👍 a bit quick, 🤔 a bit slow, 🐢 slow). For a word due in 5 days, that puts the next review anywhere from about 12 days (slow) to 28 (quick), with no jump at a cut-off. A 🐢 slow word comes back once more later in the round. Turn on **⏱️ Time count** to see a clock on each word you read, the seconds after each answer (and last time's), and at the end your average time, your slow ones and "Practice my slow ones". Peeking at the spelling counts as not remembering it, so the word comes back later in the round. After each answer the card shows when its next review is due. A single kana or kanji has shorter time limits than a word, since it's quicker to read: a kana is Hard after 6 s and Easy under 2 s, a kanji after 10 s and under 3 s (Easy only when typed or drawn), and a slow one comes back once more later in the round. On Home each kana and kanji is colored by how long you'd remember it, from tricky (under a day) to ★ (3 weeks or more), for drawing it when ✍️ Draw is picked and for reading it otherwise, and a dot marks the ones due. Progress from before FSRS is carried over: old boxes 0–5 start both reading and drawing cautiously, at 0.3 to 12 days, so a kana that had ★ earns it back after a review or two spaced apart.
- **🤓 Nerd mode:** turn it on in Settings (⚙) to see, on the home screen, how cards are picked and graded for the options you've chosen: what FSRS tracks, the time limits, and your own usual time once the app knows it.
- **Works offline** and installs to your home screen like an app.

## Use it on Android

1. Open the GitHub Pages link in Chrome.
2. Tap **Install** in the app's header, or use Chrome's menu ⋮ → **Add to Home screen**.
3. Open it from your home screen. It runs full-screen and works without internet.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app: markup, styles and script |
| `manifest.webmanifest` | App name, colors and icons for "install" |
| `sw.js` | Service worker: offline cache, refreshes in the background |
| `icons/` | App icons |

## Run locally

```bash
python3 -m http.server 8642
```

Then open <http://localhost:8642>. The service worker serves cached files first, so after editing,
reload twice (or use DevTools → Application → "Update on reload").

## Publishing an update

Push to `main` and GitHub Pages redeploys. Installed apps pick up the new version on the next launch.
If you add or rename files that must work offline, add them to `SHELL` in `sw.js` and bump `VERSION`.
