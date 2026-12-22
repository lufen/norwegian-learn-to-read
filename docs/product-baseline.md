# Product baseline and review

What the app does today, and an honest review of it. The rebuilt design that
responds to this review is in [`product-design.md`](product-design.md); the
evidence is in [`research.md`](research.md).

**Basis:** all source files at commit `2444ee5`, plus a script over the content
in `js/data.js`. The app was not played in a browser for this review, and no
child or educator has tested it. Findings are about what the code does.

## 1. The scenario behind the app

> Five-year-old Mia speaks Norwegian, recognises the M in her name, and cannot
> read. She picks up the family tablet while dad cooks. She should be able to
> start by herself, play for a few minutes, and stop happily. Over weeks, she
> goes from "letters exist" to sounding out *sol* and writing it herself.

**End goal (unchanged in the redesign):** a Norwegian-speaking 5-year-old goes
from "knows the alphabet exists" to "can sound out and write simple, familiar
words", through short self-directed play, without an adult operating the device.
Adults are invited, not required.

## 2. Full feature set today

| Feature | What the child does | What is saved | What it is evidence of |
|---|---|---|---|
| **Home** (`app.js`) | Picks from 8 activity buttons, plus up to 2 suggestions | Last page, suggestion history | – |
| **Bokstaver og lyder** (`alphabet.js`) | Taps any of 29 letters, hears it, sees example words | "I practised" taps | Self-report |
| **Bokstavreisen** (`journey.js`) | Hears a sound, taps the letter. Starts with S, O; each letter needs 3 correct; then 2 more unlock | Unlocked letters, score 0–3 | Recognition of capitals, with guessing |
| **Skriv bokstaver** (`handwriting.js`) | Watches animated capital strokes, writes on paper | "I wrote it" taps | Self-report |
| **Les en liten bok** (`reading.js`) | 11 books, 49 pages. Finds the spoken word or its picture; books unlock in sequence | Page completion, word counts with/without help | Matching speech to print or picture |
| **Les sammen** (in `reading.js`) | Child and adult take turns on 5 story books, with talk prompts | Nothing, by design | – |
| **Lytt til ord** (`spelling.js`) | Looks at spelling groups, hears the word | "I tried" taps | Self-report |
| **Bygg ord** (`writing.js`) | Hears a word, taps letter tiles in order; wrong taps are rejected | Completions with/without help | Supported spelling |
| **Lek med lyder og bilder** (`challenges.js`) | First sound, rhyme, syllables, upper/lower case pairs, picture order | Rounds, recent support, difficulty | Listening skills |
| **Short rounds** (`practice-session.js`) | Up to 5 tasks, then a calm stop-or-continue choice | – | – |
| **Profiles** (`profiles.js`) | Picks an avatar; siblings are kept separate | Profile list | – |
| **For voksne** (`settings-menu.js`, `progress-page.js`) | Adult sees practice overview, text size, font, speech rate, reset | Settings | – |
| **Audio** (`audio.js`, `sound-button.js`) | Tap to hear, everywhere. Reviewed recordings are supported, but none exist | – | – |

**Foundations worth keeping:** static site with no accounts or tracking, one
shared audio path, safe cancellation when switching profile, calm stopping
points, no streaks or timers, non-typing input, honest progress wording, and
the unscored *Les sammen* mode.

## 3. Review findings

### Critical: these undermine the end goal

**C1. The books do not require reading.** The question is spoken automatically
and names the target word (`reading.js:209`, `:502`, `:521`, `:534`). The word
is also printed on the page in 40 of 49 pages, and on 39 of those 40 the answer
picture is on the page too. The other nine pages end a book by asking for a new
word that is not in the text, but the prompt says that word aloud as well.
A child can finish every book by listening and matching shapes. Yet a word
match without extra help is stored as `independent`.

**C2. Letter sounds are not trustworthy.** `NORWEGIAN_RECORDINGS` is empty
(`data.js:130`), so every letter uses the device voice. The app itself tells
the child the voice "can say letter names" (`challenges.js:313`), in the exact
game that depends on the sound. If the device has no Norwegian voice, the text
is still spoken with whatever voice is the default (`audio.js:224`).

**C3. Letters are practised in capitals; reading is in lowercase.** The Journey
shows only capitals (`journey.js:172`) and the stroke guide only draws capitals
(`letter-strokes.js:2`). Books and word tiles are mostly lowercase. The only
bridge is one optional challenge. *a/A*, *g/G* and *r/R* look nothing alike to
a beginner.

**C4. Reading comes very late.** *sol* needs only 4 letters, but the first book
needs 14, which is at least 36 correct Journey answers after the start. Later books need
16–24. Books are not in letter order either: book 7 (*Mus og ost*, 18 letters)
needs fewer letters than book 4 (*Katt*, 24).

**C5. Guessing counts as learning.** A Journey score goes up when right and
never down when wrong (`journey.js:250`), starting with two options, so random
tapping eventually passes every letter.

**C6. Nothing is reviewed across days.** Journey scores have no dates. A letter
met three times in one minute looks the same as one remembered a week later.

### Major: these limit who benefits

**M1. A menu, not a path.** The child must choose between 8 activities that do
not hand over to each other. Letters learned in one do not decide what comes
next in another.

**M2. Everyone starts at S and O.** A child who already knows 20 letters needs
the same 87 correct answers as a beginner.

**M3. The books are not natural Norwegian.** *Katt sover*, *Mus ser ost* and
*Hund er glad* lack the articles or endings any 5-year-old would use. Correct
language helps the child check whether what she read makes sense.

**M4. Small amount of text.** All 11 books total 110 running words and 39
different words. The "transfer" words are fair tests in spelling, but the
prompt says the word aloud, so they do not test decoding.

**M5. English in the child's game.** *"Finish the book before"*, *"Level 2:
Simple words"*, *"Player 1"* and word translations such as *"car"* appear in
the UI.

**M6. The adult has no clear role.** Outside *Les sammen*, the adult gets
counts but not "here is what to do for two minutes tonight".

**M7. Progress can disappear.** Everything is in `localStorage`, with no backup.
Safari can clear it after seven days of browser use without a visit to the site.

**M8. No automated tests.** Nothing checks the content or the learning rules.

### Minor

- Tile distractors come from all 29 letters, so *q* or *x* gives the answer away
  to a child who only knows eight.
- *Finn første lyd* always uses the same five pictures, whatever has been taught.
- Picture stories test event order, not literacy.
- Two of the eight progress cards show data from an older version.

## 4. Verdict per feature

| Feature | Verdict | Why |
|---|---|---|
| Bokstavreisen, Skriv bokstaver, Lytt til ord, Bygg ord | **Merge** into one path | They are steps of one lesson, not separate games |
| Little Books | **Rebuild** | Right idea; must require reading (C1, C4, M3) |
| Les sammen | **Keep and promote** | Strongest link to adult support |
| Bokstaver og lyder | **Keep** as a free-play sound book | Good reference, no scoring needed |
| First sound, upper/lower case pairs | **Move into the path** | They directly support decoding |
| Rhyme, syllables | **Keep as optional play** | Enjoyable; weaker link to decoding |
| Picture stories | **Retire**, reuse in *Les sammen* as retelling | Off goal as a scored game |
| Profiles, short rounds, audio engine | **Keep** | Solid foundations |
| Progress page | **Rebuild** for one adult action | M6 |

## 5. Where the older docs are out of date

[`app-design-spec.md`](app-design-spec.md) and
[`little-books-design.md`](little-books-design.md) are kept as history. These
statements in them no longer match the code:

| Document says | Code does |
|---|---|
| Journey starts with 2 random letters, unlocks at random | Fixed order from S, O |
| A wrong answer lowers a learned letter's score | Scores never fall |
| Write Words means typing | Tapping tiles |
| Little Books speaks nothing before the first attempt | Speaks the question, including the answer word |
