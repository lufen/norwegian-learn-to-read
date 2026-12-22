# Product and design: «Ordene vekker verden»

*The words wake the world.* This is the target design for the app. It replaces
the direction in `app-design-spec.md` and `little-books-design.md`.
See [`product-baseline.md`](product-baseline.md) for what exists today and
[`research.md`](research.md) for evidence.

**Status:** proposal. Nothing here is built yet. Numbers marked † are starting
guesses to tune with real children, not research findings.

## 1. Summary

**End goal, unchanged:** a Norwegian-speaking 5-year-old goes from "knows the
alphabet exists" to "can sound out and write simple, familiar words", through
short self-directed play, without an adult operating the device.

**What changes:** today the app is eight activities on a menu. It becomes **one
short daily trip** through **one world that wakes up when the child reads**.

Five decisions carry the design:

1. **Reading is the controller.** The child reads a word, then acts. The sound
   and picture come *after* the attempt, as the reward.
2. **Letters become words at once.** Two letters, *i* and *s*, make *is* on the
   first day. No waiting for the alphabet.
3. **Real voices or no sound task.** An isolated letter sound is played only
   from a reviewed recording.
4. **Remembering counts, not tapping.** Progress needs success on later days.
5. **The adult gets two good minutes.** Never needed to operate the app, but
   always given something small and real to do.

## 2. Scenarios

**Mia, 5, knows the M in her name.** She opens the app and taps the one big
button. The ice cream from yesterday is asleep. The word *is* stands beside it.
She says "i… s… is!" and taps the ice cream. It wakes up and a voice says "is".
She meets a new letter, builds two words, reads one, and writes it on paper.
"Ferdig for i dag!" She shows dad the paper.

**Jonas, 5½, already knows 20 letters.** On the first day he plays *Vis hva du
kan*. After some quick taps he starts at stage 8 and reads a sentence in his
first session. He does not have to prove S and O again.

**Sara, 5, forgets.** After two weeks away nothing is lost and nobody is sad.
A few things are asleep. The trip is only waking up old friends, and the next
new letter waits until tomorrow.

**Dad, two minutes, at bedtime.** One card says: *«Mia leste **sol** og **ris** i
dag. Be henne lese dem for deg. Hjelp med første lyd hvis hun står fast.»*

## 3. Principles

1. **If it can be solved without looking at the print, it is not reading.**
2. Help is always one tap away, and is never punished.
3. A wrong answer teaches: show, hear, try again.
4. Say what happened, never "mastered" or "can read".
5. Nothing is lost by staying away. No streaks, coins, timers or sad characters.
6. Every session has an ending.
7. Natural Norwegian only, even in the smallest sentence.
8. No accounts, tracking or adverts. Data stays on the device.

## 4. The core loop: «Dagens tur»

About 5–8 minutes†, five steps, always in the same order so a non-reader learns
the routine. Every step can be skipped, and the trip can stop and resume anywhere.

| Step | Child does | Trains | Replaces |
|---|---|---|---|
| **1. Vekk** | Reads up to 3 old words or letters to wake sleeping things | Remembering across days | (new) |
| **2. Ny lyd** | Hears a new sound, sees *S s* together, finds it among 3 | Letter–sound link | Bokstavreisen, first sound, case pairs |
| **3. Bygg** | Builds a word, then changes one letter: *sol → stol* | Segmenting, spelling | Bygg ord, Lytt til ord |
| **4. Les** | Reads a word or sentence with no sound, then acts | Decoding | Les en liten bok |
| **5. Skriv** | Watches the strokes, writes today's word on paper | Writing | Skriv bokstaver |

A trip has at most 2 new letters. If step 1 goes badly, step 2 is dropped that
day and the trip becomes gentle practice.

### 4.1 Les: the key mechanic

```
┌──────────────────────────────┐      ┌──────────────────────────────┐
│                              │      │            ☀️                │
│           s o l              │      │           s o l              │
│                              │  →   │      🔊 «sol!»               │
│    🍦       ☀️       🪑      │      │   Sola står opp i            │
│                              │      │   Min verden                 │
│   👆 lyd for lyd    🔊 hjelp │      │                              │
└──────────────────────────────┘      └──────────────────────────────┘
   1. Read, then choose                  2. Sound and picture follow
                                         (the sun rises in her world)
```

- Nothing is spoken automatically except, the first time, *«Les ordet. Trykk på
  bildet.»* It never names the target.
- No page picture until after the answer.
- Distractors are close in print. Over a few tasks the difference moves between
  the start (*mus/hus*), middle and end (*sol/stol*, *mor/mus*) of the word, so
  the first letter alone is not enough.
- **Help ladder:** (1) tap each letter for its sound, (2) hear the sounds
  slowly joined, (3) hear the word. Help 1 still counts as reading with support;
  help 3 counts as listening.
- **Wrong:** the letters light up one at a time with their sounds, then the
  child tries again with two choices.
- **Sentences ask for an action:** *«Musa tar osten.»* → the child drags the
  cheese to the mouse. The story continues only when the print is understood.

### 4.2 Min verden: the reward

A quiet scene that starts at night. Each word read for the first time puts its
thing there: *sol* brings light, *katt* brings a cat. Tapping a thing shows its
word. When review is due, up to three things† fall asleep, and reading wakes them.

This makes the review schedule part of the story. **Safeguards:** sleeping is
cosy, not sad; things never disappear; no counters of missing things, no
notifications, no random prizes.

### 4.3 For the adult: «To minutter sammen»

After a trip, an optional card names two words to read together and one thing to
say. *Les sammen* moves to the home screen. Each story keeps its talk questions
and ends with retelling in the child's own words.

The card is worded as an invitation. Ignoring it changes nothing for the child.

### 4.4 Home

```
┌──────────────────────────────────┐
│ 🦁                          ⚙️   │
│        [ Min verden, live ]      │
│                                  │
│       ▶  Dagens tur              │
│                                  │
│   👪 Les sammen     🎲 Lek fritt │
└──────────────────────────────────┘
```

Three choices instead of eight. *Lek fritt* holds the sound book (all letters),
rhyme, clapping syllables and every story already read. Each choice speaks its
name on first tap and opens on the second, or straight away once familiar†.

## 5. What is taught, in order

Letters come in pairs. The order was chosen so that each pair gives familiar
words immediately, with vowels early. It is a design choice; no source shows
one best order. Letters are always taught as capital and lowercase together.

| Stage | New | New words, for example | Sentence, for example |
|---|---|---|---|
| 1 | i s | is, si | – |
| 2 | o l | sol, lo | – |
| 3 | a r | ris, rosa, sola | Siri ror |
| 4 | m e | mor, lim, smil, ler | Mor ser Emil |
| 5 | n t | mat, ost, tre | Siri ser en rosa is |
| 6 | u k | mus, ku, lur | Musa ser en ost |
| 7 | b v | bil, bok, rev | Reven sover |
| 8 | f g | gul, fot, gris | Far ser en gris |
| 9 | h d | hus, hest, du | Musa har et hus |
| 10 | p å | pus, båt, måne | Pus er i en båt |
| 11 | j ø | jul, løve, øre | Løven sover |
| 12 | y æ | lys, fly, bær | Emil ser et fly |

**Then patterns, one at a time:** double consonants (*katt, ball*), consonant
groups (*fisk, blomst*), silent letters (*hund, god*), *ng*, then *kj*, *skj*
and *sj*. C, Q, W, X and Z live in the sound book only.

**Honest limits**

- Stages 1–2 are done *together with the app*: it models, the child joins in.
  With so few words, choices prove little, so reading evidence starts at stage 3.
- Every example above uses only letters taught by that stage. That does **not**
  make every sound regular: *o* in *sol* and *mor*, *e* in *er*, *o* in
  *sover* and *d* in *du* versus silent *d* all need review by the educator.
- *o* is taught first with the sound in *sol*. The sound in *sover* is
  introduced openly later: "o kan ha to lyder".
- Most children are not expected to read fluently at 5. Reaching stage 4–6 with
  joy and wanting more is a good result.

**Example story, stage 6.** Correct Norwegian, only taught letters:

> Musa ser en ost. · Musa tar osten. · Mor ser musa. · Musa er lur. · Mor ler.

### Finding the starting point: «Vis hva du kan»

Optional, under two minutes†. The app asks for letters from different stages,
going up after success and stopping after two misses. The child starts at the
first stage with a gap. It feels like a game and can be left at any time.

## 6. How the app decides what comes next

Each letter, word and pattern has one state. All thresholds are †.

| State | Reached when | Effect |
|---|---|---|
| **Ny** | Introduced | Practised today |
| **Øver** | 3 of the last 4 tries right, without help, among at least 3 choices | The next letters may be introduced |
| **Husker** | Right without help on 2 later days, the second at least 3 days after the first | Reviewed less and less often |

- A miss on a **Husker** item quietly moves it back to **Øver**.
- *Øver* is enough to move on, so pace stays quick; *Husker* runs in parallel.
- Pure guessing among three passes *Øver* about 1 time in 9 per letter for any four tries,
  so *Husker* on later days is the real check. Today, guessing always passes.
- Several very fast wrong taps in a row mean tired or stuck: stop scoring, model
  the answer, offer to finish.
- Reading, building and recognising are recorded separately. Doing well in one
  never counts as another.
- Wrong options come only from letters already met. Stage 1 adds one unscored extra.

## 7. Sound

Sound is the product. It comes before new features.

- **Kit:** about 24 letter sounds, the later patterns, every word, sentence and
  short instruction. One warm voice, one named dialect, approved by a Norwegian
  early-reading educator. Written consent covers web and offline use.
- **Order of recording:** *s i o l a r m e* and the words for stages 1–4 first.
  That is enough to test the whole idea.
- **No reviewed letter sound → no isolated-sound task.** The app uses a whole
  word instead (*«første lyd i is»*).
- **Device voice** is allowed for whole words and instructions only, and only if
  a Norwegian voice exists. Otherwise show the adult a clear message and never
  use a foreign voice.
- Dialects: never tell a child that her pronunciation is wrong.
- Later idea: let a parent record the words in their own voice, stored on the
  device. Letter sounds stay with the reviewed set.

## 8. For adults: the overview

One screen that answers three questions:

1. **Hva øver barnet på?** *«Nye denne uka: m, e. Husker fra før: i, s, o, l.»*
2. **Hva kan jeg gjøre?** One suggestion for tonight.
3. **Er dataene trygge?** Save or load a backup file, install on the home screen,
   delete.

It never shows levels, percentages, comparison with others or predictions.
The adult area opens with a press-and-hold, so a child does not reset by accident.

## 9. Experience rules

- Touch targets at least 64 px with 12 px spacing for child controls.
- One task per screen. No scrolling during a task. One moving thing at a time.
- Child screens are in Norwegian only. Print is large, dark on light, lowercase
  by default, with clearly different *a*, *l*, *I*.
- Every instruction can be heard again. Replays are free.
- Colour is never the only signal. Everything works with keyboard, switch and
  reduced motion. Dragging always has a tap alternative.
- Celebration lasts under 2 seconds and shows the word, not confetti alone.

**Voice:** *«Du leste **sol**.»* · *«Nesten. Hør: s – o – l.»* · *«Ferdig for i
dag. Vil du vise det til noen?»* Avoid *flink*, *feil*, *mestret* and *nivå*.

## 10. Data and technology

Stays a static site: no build step, no server, no accounts.

- **Content as data:** letters, words, stories, stages and recordings in one
  place, each word with sounds, irregularities and approval status.
- **Content check:** a small script fails if a text uses untaught letters, a
  recording is missing, an answer is shown early, or a distractor is untaught.
- **Learning rules as pure functions,** separate from screens, with the date
  passed in so tests can simulate weeks.
- **Saved per profile:** item, skill, state, recent tries (with day and help),
  next review day. Nothing else. No names; the avatar is enough.
- **Moving old progress:** keep the old storage keys. Letters at 3/3 start as
  *Øver*, never *Husker*. Old book results are not counted as reading.
- **Tests:** built-in `node --test` for rules and content; a few browser tests
  for a full trip, stop and resume, profile switch and missing sound. They run
  before deployment.
- **Offline and installable,** plus the backup file, to protect against cleared
  browser storage.

## 11. How we know it works

Without tracking, evidence comes from watching children. Before broad work, visit
**5–8 children aged 5** with guardian consent, twice, about two weeks apart.
The numbers are decision limits for a small test†, not proof of effect.

| Question | Check | Go if |
|---|---|---|
| Can she start alone? | Opens and finishes a trip without help from an adult | 4 of 5 children |
| Does she read, not guess? | Reads aloud 6 **unseen** words made of taught letters, away from the app | Clearly more words at visit 2 for most |
| Does she remember? | Letter sounds from visit 1, asked again at visit 2 | At least 7 of 10 on average |
| Can she write? | Writes 3 taught words on paper | At least 1 more than at visit 1 for most |
| Does she want to? | Stops calmly; asks to play again | No child in tears; most say yes |

A child who scores well in the app but cannot read the unseen words means the
**game** failed, not the child.

## 12. Roadmap

Each slice is useful on its own. Later slices depend on earlier ones.

| Slice | Contents | Done when |
|---|---|---|
| **0. Honest today** | In the current app: hide the page picture until answered; stop speaking the target in word questions; show both letter cases; make scores fall after a miss; remove English from child screens; fix unnatural sentences | No book question can be answered from sound or picture alone |
| **1. Real sound** | Recording kit for stages 1–4, educator approval | Every sound in stages 1–4 is reviewed and present |
| **2. The engine** | Content data, content check, learning rules, tests, moving old progress | A simulated month behaves as §6 says |
| **3. One real trip** | *Dagens tur* for stages 1–4, *Vis hva du kan*, simple *Min verden* | A full trip works without text or adult |
| **⛔ Test with children** | §11 | Go, change or stop |
| **4. The whole path** | Stages 5–12, stories, adult card, *Les sammen* on home; old menu removed | Every text passes the check and educator review |
| **5. Safe and offline** | Install, offline, backup | Works in flight mode; progress survives a restore |
| **6. Patterns** | Double consonants, groups, silent letters, *kj/skj/sj* | As slice 4 |

Slice 1 has the longest wait because it depends on other people, so **start it
first**, alongside slice 0.

**Not doing:** speech recognition, AI-generated stories, accounts, cloud sync,
leaderboards, streaks, notifications, more minigames, Nynorsk (for now).

## 13. What was challenged

| Assumption | Position now |
|---|---|
| More activities means more learning | One connected path beats eight good islands |
| Learn letters first, then read | Read from the first pair of letters |
| "No adult needed" is a strength | It is a requirement for *operating* the app. Similar games did little on average without adult involvement, so the adult gets a small role |
| Better software fixes the sound | Only a human recording does |
| A free menu respects the child | Too many choices for a non-reader; free play is kept, one tap away |
| Finishing books shows reading | Only unseen words, read without sound, come close |

**The strongest arguments against this design**

- *A fixed trip may feel like school.* → Every step can be skipped, and free play
  is always there. Watch for it in the test.
- *Silent reading may be too hard early.* → The help ladder, modelled stages 1–2,
  and two choices after a miss.
- *Sleeping things may create guilt.* → Limit of three, no loss. Remove the idea
  if any child is upset.
- *Without recordings, nothing works.* → True, and also true today. Test this
  first with eight sounds.

## 14. Decisions needed

| # | Decision | Recommendation |
|---|---|---|
| 1 | Who records and who approves the sounds? | One speaker plus a paid first-grade reading teacher |
| 2 | Which dialect first? | Standard East Norwegian, stated openly |
| 3 | Replace the menu, or offer the trip beside it? | Beside it until the child test, then replace |
| 4 | Is *Min verden* worth its art cost? | Start with emoji; invest only after the test |
