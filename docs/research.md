# Research round: learning evidence and team skills

Input to [`product-design.md`](product-design.md). Compiled December 2026.

**How far to trust this.** A sub-agent did the first pass and could not open
the academic sources directly. The four claims marked ✔ were then checked again
through search results showing the abstract or paper text. Everything else is
**provisional**: based on search excerpts, and should be read in full before
anyone relies on it. Only the GitHub links could be opened from the work
environment, so check the other links when reading further.

## 1. Learning evidence

### Claims the redesign depends on

| Claim | Source | Implication |
|---|---|---|
| ✔ In a Norwegian first-grade natural experiment, introducing letters faster than one a week gave better letter knowledge, word reading and spelling. The lowest performers benefited most. | [Sunde, Furnes & Lundetræ 2020](https://eric.ed.gov/?id=EJ1245690) | Introduce letters in pairs, move on quickly, and keep reviewing. |
| ✔ Across 19 comparisons, the phonics game GraphoGame had no overall effect on word reading (g = −0.02). Studies with high adult interaction averaged about g = 0.48; low interaction about −0.07. | [McTigue et al. 2020](https://eric.ed.gov/?id=EJ1238280) | A phonics game alone may teach very little. Give the adult a small, real role. |
| ✔ In a Norwegian first-year study, most children knew 21 or more uppercase letter sounds when they first decoded words fluently. 11 % read before starting school; 27 % did not by the end of year one. | [Sigmundsson et al., *Breaking the reading code*](https://www.researchgate.net/publication/337199104_Breaking_the_reading_code_Letter_knowledge_when_children_break_the_reading_code_the_first_year_in_school) | Independent reading at 5 is not the norm. Supported word reading can start early; do not promise fluency. |
| ✔ Safari can delete a site's stored data after seven days of Safari use without interaction with the site. Home Screen web apps have their own counter. | [OpenPWA summary of WebKit's policy](https://openpwa.net/reference/storage/safari-seven-day-cap/) | Offer installation and a backup file, or cross-day review is unreliable on iPads. |

The adult-interaction result compares different studies. It does not prove that
adult involvement caused the difference. The Sigmundsson finding is a
correlation, not a required threshold.

### Supporting evidence (provisional)

| Topic | What the excerpts say | Implication |
|---|---|---|
| Phonemic awareness | Teaching it [with letters](https://psycnet.apa.org/psycinfo/2001-07934-002) beats teaching it without. | Blend and segment with visible letters. Rhyme and syllables are optional play. |
| Review | A [2026 classroom meta-analysis](https://eric.ed.gov/?id=EJ1523570) reports gains from retrieval (g = 0.37), spacing (0.20) and interleaving (0.40). | Review across days. No proven interval exists for 5-year-olds, so treat ours as a starting guess. |
| Starting level | [Lesesenteret](https://www.uis.no/nb/nasjonalt-lesesenter/forskning/sporsmal-og-svar-om-bokstavlaering-pa-forste-trinn): most school starters know more than half the letter sounds. | Let children skip what they know. |
| Handwriting | [DigiHand](https://www.hivolda.no/en/node/31348/digihand) studies writing tools in Norwegian first grades. We found no basis for saying paper is always better. | Keep paper writing because *writing* is part of the goal, not as a proven shortcut to reading. |
| Shared reading | A [meta-analysis of dialogic reading](https://www.sciencedirect.com/science/article/pii/S0883035526000340) is positive but varied. | Keep and promote *Les sammen*. |
| Norwegian spelling | *o* is often /uː/ (*sol*); silent letters and double consonants need teaching ([guide](https://snakktrygt.com/en/learn-norwegian/pronunciation/norwegian-pronunciation)). | Mark irregular words and teach patterns after single letters. |
| Touch targets | WCAG 2.2 AA minimum is [24×24 px](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html). | Our 64 px target is a product choice, not a proven preschool optimum. |
| Kindergarten | [Rammeplanen](https://www.udir.no/laring-og-trivsel/rammeplan-for-barnehagen/fagomrader/kommunikasjon-sprak-tekst/) favours playful exploration and dialect diversity. | Keep it play. Never present results as school readiness. |
| Privacy | [Datatilsynet](https://www.datatilsynet.no/personvern-pa-ulike-omrader/kundehandtering-handel-og-medlemskap/digitale-tjenester-og-forbrukeres-personopplysninger/barn-og-unge-forbrukere/) stresses special protection for children. | Stay local, no analytics, no names needed. |

### What we could not establish

- The best letter order for Norwegian. Ours is a design choice.
- Whether a Norwegian version of GraphoGame has been tested for effect.
- An ideal session length, review interval or reward design at this age.
- A ready-made, licensed set of isolated Norwegian letter sounds. [NST](https://data.norge.no/en/datasets/813152f3-a3b7-353f-ba92-e3107208a56f/nst-norwegian-asr-database-16-khz-reorganized)
  (listed as CC0) and [NB Tale](https://www.nb.no/sprakbanken/ressurskatalog/en/oai-nb-no-sbr-31/)
  (licence not checked) are speech recognition data, not teaching sounds.

## 2. Agent skills that could help build the game

These are instruction packages for coding agents. Each `SKILL.md` was confirmed
to exist on 22 December 2026. **None has been installed or run.**

| Skill | Helps with | Watch out for | Verdict |
|---|---|---|---|
| [`playwright-generate-test`](https://github.com/github/awesome-copilot/tree/main/skills/playwright-generate-test) (MIT) | Turning scenarios into browser tests (M8) | Short and generic; tests prove behaviour, not learning | **Try first** |
| [`accessibility`](https://github.com/thedesignproject/agent-skills/tree/main/skills/accessibility) (MIT) | Focus, targets, reduced motion, screen readers | Suggests installing packages; reported error on text-size thresholds, so check WCAG | **Try, with review** |
| [`webapp-testing`](https://github.com/anthropics/skills/tree/main/skills/webapp-testing) (see its `LICENSE.txt`) | Testing static pages, screenshots, console logs | Needs Python; asks you to run bundled scripts, so read them first | Alternative to the first |
| [`frontend-design`](https://github.com/anthropics/skills/tree/main/skills/frontend-design) (see its `LICENSE.txt`) | A distinct look for the new world | Pushes novelty; must not compete with the print | Try for the art pass only |
| [`prd`](https://github.com/github/awesome-copilot/tree/main/skills/prd) (MIT) | Requirement structure | Generic; this work is now done | Skip for now |
| [`agent-pwa-specialist`](https://github.com/travisjneuman/.claude/tree/master/skills/agent-pwa-specialist) (MIT) | Offline support | Suggests build tools, push and analytics, which we reject | Borrow ideas only |
| [`instructional-designer`](https://github.com/NotSyam/instructional-designer) (MIT) | Aligning goals, activities and evidence | Workplace training focus, 1 star | Skip |

Read the skill and its scripts, and pin a commit, before using any of them.

### Gaps: three skills worth writing for this repo

No public skill was found for Norwegian early reading. These matter more than
anything in the table above. Skills should hold **rules and checks**; approved
word lists and answers stay in the content files.

1. **`norsk-lesbarhet`**: checks new content. Inputs: a text and its stage.
   Checks: only taught letters and patterns, irregular sounds marked, natural
   Norwegian, no answer leaked by picture or audio, similar-looking distractors.
   Ends by asking for educator approval, never by granting it.
2. **`lydopptak-kontroll`**: checks recordings. Clean start and end, no added
   vowel (*s*, not *es* or *sə*), dialect, speaker consent, licence, and every
   required file present.
3. **`barnetest`**: runs a playtest. Guardian consent, observation script, no
   names in notes, untaught-word check, one-week follow-up, deletion of notes.
