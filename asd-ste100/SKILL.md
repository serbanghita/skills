---
name: asd-ste100
description: Writing and reviewing technical documentation and technical articles in ASD-STE100 Simplified Technical English (Issue 9, 2025) - the controlled dictionary (875 approved words, one meaning and one part of speech each, plus 1274 unapproved words with their replacements), the technical noun and technical verb escape hatches, the permitted verb forms, active voice, the 20-word procedural and 25-word descriptive sentence limits, six-sentence paragraphs, warning/caution structure, and the word-count rules, with notes for software text (how-tos, installation guides, runbooks, READMEs). Load when the user or the project style guide asks for STE, Simplified Technical English, ASD-STE100, STE100, controlled language, or text for non-native readers or machine translation, or asks to check a text against STE. Do not apply STE to a document that did not ask for it.
---

# ASD-STE100 Simplified Technical English

Contract for writing and checking text against ASD-STE100 Issue 9 (2025-01-15), the
controlled-language standard of the Aerospace, Security and Defence Industries Association
of Europe. STE has two parts: 53 writing rules in 9 sections, and a dictionary that gives
each approved word one meaning and one part of speech. The purpose is a text that a
non-native reader, a translator, or a machine reads in only one way.

The full material is in three files in `references/`. Do not load the dictionary files
whole (they are large). Look words up with a search (see §2).

The public repository of this skill does not contain `references/`. The files are a
transcription of the standard, and ASD does not permit publication of the standard without
its written authority. ASD supplies the standard free of charge at
https://www.asd-ste100.org. Get your copy and make the three files from it. The table
below gives the content of each file, and §2 gives the row format that the searches use.
If the files are not there, the rules in this file continue to apply, but the dictionary
searches of §2 are not possible: tell the user that the word check is not complete.

| File | Content |
|---|---|
| `references/writing-rules.md` | All 53 rules, GR-1 to GR-8, the 22 technical noun categories, the 4 technical verb categories, the word-selection flowchart, the 39 recurring errors, the approved verb list |
| `references/approved-vocabulary.md` | Every approved word: part of speech, permitted forms, approved meaning, example |
| `references/unapproved-replacements.md` | Every listed unapproved word: its approved alternative and a before/after example |

Rule numbers below (for example Rule 3.6) are the rule numbers of the standard. GR-1 to
GR-8 are recommendations of the standard, not rules. Text marked "author convention" is
advice of this skill, not of the standard.

---

## 1. Decide the text type before you write a sentence

Classify each block of text first, because the sentence limit and the permitted verb mood
are different for each type.

| Type | What it is | Sentence limit | Mood |
|---|---|---|---|
| Procedural (Section 5) | Work steps, instructions | 20 words | Imperative |
| Safety instruction (Section 7) | Warnings, cautions | 20 words | Command or condition first, then the risk |
| Descriptive (Section 6) | How a thing is made or operates, general information, reports, brochures, papers | 25 words | NEVER imperative |
| Note (Rule 5.5) | Information inside a procedure | 25 words | NEVER imperative |

A technical article, a README overview and a design description are descriptive writing
(author convention: the standard names reports, brochures and papers). A how-to, an
installation guide and a runbook are procedural writing with descriptive introductions
and notes.

A heading or a title counts as one word and can be an `-ing` technical noun (`Cleaning`,
`Troubleshooting`). Code, commands, file paths and text that the screen shows are quoted
text: NEVER change them, and do not check them against the dictionary (§9).

## 2. Every word passes the word-selection check

A word is permitted only if it is (a) approved in the dictionary, (b) a technical noun, or
(c) a technical verb (Rule 1.1). There is no fourth class. "It is a common English word" is
not a reason to use it. Check each word, including prepositions, conjunctions, modal verbs
and determiners: many of the recurring errors are function words (`since`, `however`,
`may`, `should`, `over`, `under`, `any`, `both`).

The dictionary rows start with the headword in bold, so a search finds an entry with no
need to read the file. The paths are relative to the folder of this skill: run the search
from that folder, or put the folder path before each file name.

```bash
# Exact headword. An UPPERCASE headword is approved. A lowercase headword is not approved
# and the row gives its replacement.
grep -i -n '^| \*\*ensure (' references/approved-vocabulary.md references/unapproved-replacements.md
# No result? Search for one key word in the headword. This finds entries such as
# "such as", "FOR EXAMPLE", "MATT (or MATTE)" and "least (at least)".
grep -i -n -E '^\| \*\*[^*|]*\bcase\b[^*|]*\*\*' references/approved-vocabulary.md references/unapproved-replacements.md
```

- Search for the base form: the singular noun and the infinitive verb (`person`, not
  `persons`; `show`, not `shown`). Then make sure that your form is in the forms column.
  A countable noun has a plural unless the entry says differently. Look up a `-ly` adverb
  as its own headword: `highly` and `nearly` are not approved, although `HIGH` and `NEAR`
  are. Make a comparative with `MORE`/`MOST` when the entry lists no other form.
- No result from the two searches means that the word is not in the dictionary (step 4).
- A phrase (`as a result`, `at this time`, `more than`) is usually not a headword. Look up
  each word.

Then apply the flowchart (`writing-rules.md` §10.2):

1. Approved (UPPERCASE), the part of speech in your sentence is the approved one, and the
   meaning is the approved one: use it.
2. Approved, but your sentence uses a different part of speech or meaning: first ask if
   the word is a technical noun or technical verb in this context (§3). `type`, `click`
   and `open` are technical verbs for computer actions, although the dictionary approves
   only `TYPE (n)`, `CLICK (n)` and `OPEN (v)` with a different meaning. If it is not a
   technical word here, NEVER use it that way (Rules 1.2, 1.3). `TEST`, `CHECK` and
   `DAMAGE` are nouns only: write `Do a test of the system`, not `Test the system`.
   `FOLLOW` is "come after, go after", not "obey".
3. Unapproved (lowercase): first ask if the word is a technical noun or technical verb in
   this exact context (Rules 1.6, 1.12). `Enter your password` is correct (computer
   process). `Do not enter the test area` is not: write `go into`. If the word is not a
   technical word here, use the listed alternative. If the alternative has a different
   part of speech, or a word-for-word replacement changes the meaning, write a different
   sentence (Rule 9.1): `need (v)` -> `NECESSARY (adj)` gives `It is necessary to ...`.
4. Not in the dictionary: it is permitted only as a technical noun or technical verb (§3).
   If it is neither, find an approved word or write a different sentence.

The 39 recurring errors (`writing-rules.md` §10.3) are the ones to check first:
`ensure` -> `MAKE SURE`, `perform` -> `DO`, `shall`/`should` -> `MUST` (a requirement),
`may` -> `CAN`, `however` -> `BUT`, `therefore` -> `THUS`, `since` (reason) -> `BECAUSE`,
`main` -> `PRIMARY`, `using` -> `USE`/`WITH`, `check (v)` -> `DO A CHECK OF` or
`MAKE SURE THAT`, `now` -> `AT THIS TIME`, `any` -> omit it.

Meaning traps (Rule 9.2). These words are approved, but with one meaning only:

- `see` is sight only: `Refer to section 3`, not `See section 3`. `Make sure that`, not
  `See if`.
- `turn` is rotation only, not a change of state.
- `above` and `below` are positions only: `more than 20`, `less than 20`.
- `work` is a noun only. `help` is a verb only.

## 3. Technical nouns and technical verbs are the only escape hatch, and they have rules

A word that is not approved MUST fit one of the 22 technical noun categories (Rule 1.5) or
one of the 4 technical verb categories (Rule 1.12) for the subject field of the text. For
software and IT text, the usual ones are technical noun category 19 (computer science, for
example `database`, `firewall`, `token`, `menu`) and technical verb category 2
(computer processes, for example `click`, `enter`, `type`, `scroll`, `paste`, `save`,
`download`, `encrypt`, `update`).

- The word lists of the categories are examples only. A word that fits the definition of a
  category and is usual in your subject field is permitted (`dashboard`, `server`,
  `folder`, `commit`).
- The dictionary wins (Rule 1.12). NEVER use a technical verb if an approved verb says the
  same action accurately: `Erase the file`, not `Delete the file`.
  `Start the server again`, not `Restart the server`. `find`, not `detect`, unless the
  detection is the technical process.
- NEVER make a technical verb from a technical noun when an approved verb and the noun can
  say it (Rules 1.7, 1.12): `Apply grease`, not `Grease`. `Put clamps on the cable`, not
  `Clamp the cable`. NEVER use a technical verb as a noun (Rule 1.13). But one word can be
  a technical noun and a technical verb if it fits a category of each: `Install the
  update`, `Update the software`.
- One item has one name. NEVER alternate technical nouns for the same item for variety
  (Rules 1.11, 9.4). The reader takes a second name to be a second item.
- A term that your company, your industry or the product already uses is the technical
  noun to use (Rule 1.8). When you must select the term, it has a maximum of three words
  (Rules 1.9, 2.1). An official name that is longer is written in full one time, then
  shortened or abbreviated (Rule 2.2). Break a noun cluster with `of`, `for`, `that`.
- Words that the screen shows (button names, menu items, labels) are quoted text
  (category 10). Copy them exactly: `Select "Revoke"`.
- No slang or jargon as a technical noun (Rule 1.10). The standard's example:
  `do not brick the router` -> `do not set the router to OFF`. `spin up`, `nuke`, `repo`
  and `config` are the same type of error.
- American English spelling unless a project directive tells you differently, but quoted
  text stays as it is (Rule 1.14).

Keep a glossary of each technical noun and technical verb that you admit, with its
category (Rules 1.5 and 1.12 tell you to select technical nouns and technical verbs for
your company glossary or terminology database). The glossary makes the
selection reviewable and keeps a long document consistent.

## 4. Verbs: permitted forms, active voice, no -ing

- ONLY these forms (Rule 3.2): infinitive, imperative, simple present, simple past, simple
  future, and the past participle used as an adjective. NEVER present perfect, past perfect
  or a progressive tense (`has adjusted`, `had adjusted`, `is adjusting`).
- NEVER build verb chains with auxiliaries (Rule 3.4): `must be adjusted` -> `Adjust`.
  `can be adjusted` -> `You can adjust`.
- Active voice (Rule 3.6). Procedures use only the active voice. Descriptive text can use
  the passive only when the agent is not known. To convert: make the agent the subject,
  use the imperative, or use `you`/`we` as the subject. NEVER invent an agent.
- A past participle after `BE`, `BECOME` or `STAY` that shows a condition is an adjective,
  not the passive (Rule 3.3): `Make sure that the valve is closed`,
  `If shims are installed, remove them`. It is permitted only if the dictionary lists that
  participle. If the sentence tells who or what does the action (`is saved by the system`),
  it is passive.
- The `-ing` form of a verb is permitted ONLY as a technical noun or inside one
  (`Troubleshooting`, `switching relay`), and in the small number of dictionary words that
  end in `-ing` (Rule 3.5). No `when you are doing`, no `before starting`.
- Use only the verb forms that the dictionary lists (Rules 1.4, 3.1). Sixteen verbs are
  marked "No other verb forms" (for example `BE`, `GO`, `COME`, `GET`, `HAVE`, `PUT`,
  `STAY`): no `been`, `being`, `gone`, `gotten`, and `HAVE` is never an auxiliary.
  `COULD` is NEVER used to show possibility. Use `CAN`.
- Prefer a verb to a noun for the action (Rule 3.7): `Before you remove` is clearer than
  `Before the removal of`. The two are STE, so a review reports this as an improvement,
  not as an error.
- NEVER make a phrasal verb from approved words (Rule 9.3): not `put out the fire`. Use
  only the multi-word verbs that are dictionary entries (`COME ON`, `GO OFF`, `MAKE SURE`,
  `PUT ON`).

## 5. Sentences

- One topic in each descriptive sentence, one instruction in each procedural sentence
  (Rules 4.1, 5.2). Two actions go in one sentence only if they occur at the same time.
- NEVER omit words to make a sentence shorter, and no contractions (Rule 4.2). Keep the
  articles, the subject and the verb: `If shims are installed, remove them`, not
  `If installed, remove`.
- Use `the`, `a`, `an`, `this`, `these` before a noun when applicable (Rule 4.5). No
  article in a general statement (`Solvents can cause damage to paint`) and none before a
  noun that has an alphanumeric identifier (`Tag circuit breaker 36L7`).
- Complex text becomes a vertical list (Rule 4.3): a lead-in sentence that ends with a
  colon, one level only, each item starts with a capital letter. An item that is a full
  sentence ends with a period, and the last item always ends with a period. No commas or
  semicolons at the end of items. Procedural and descriptive items are never mixed. In a
  safety list, repeat `DO NOT` in each item.
- Connect related sentences with connecting words such as `AND`, `BUT`, `THEN`, `THUS`,
  `AS A RESULT`, `AT THE SAME TIME` (Rule 4.4).
- NEVER use a semicolon (Rule 8.1). Write two sentences.
- Recommendations (GR, not rules): keep `that` after `make sure`, `show`, `recommend`
  (GR-1). Keep the primary action as the verb: `Seal the opening with tool TS9867`, not
  `Use tool TS9867 to seal the opening` (GR-2). If `it`, `they` or `this` can refer to two
  things, repeat the noun (GR-3, GR-4). Do not use `e.g.`, `i.e.`, `etc.` (GR-6). `he`
  and `she` are not permitted (GR-7). They are not in the dictionary, so report them under
  Rule 1.1.

## 6. Procedures

- Maximum 20 words in each sentence (Rule 5.1).
- Imperative form (Rule 5.3). No `you must` before a command unless the instruction is
  very important for safety or gives an important condition.
- Condition first, then a comma, then the command (Rule 5.4):
  `When the light comes on, set the switch to NORMAL.` The reader must know the condition
  before the action.
- A step can have a second sentence when a limit or a result follows the action
  (Rule 5.2): `Make a copy of the new key. The dashboard shows the key one time only.`
- A note gives information only (Rule 5.5). NEVER put an instruction, a limit, a tolerance
  or a hazard in a note. Test: delete all the notes. If the reader cannot do the procedure
  correctly, move that information into the step that needs it, or into a safety
  instruction if it prevents damage or injury. Then do the test again.

## 7. Descriptive text and articles

- Maximum 25 words in each sentence (Rule 6.3). Maximum six sentences in each paragraph
  (Rule 6.6).
- Each paragraph has one topic and starts with its topic sentence (Rules 6.4, 6.5). Test:
  the topic sentences alone, read in sequence, are an accurate summary of the document.
- Give information gradually (Rule 6.1) and repeat the same key words to connect sentences
  and paragraphs (Rule 6.2). NEVER change a key term for a synonym for style.
- No imperative verbs. A requirement or a limit can use `must` or `can` with a subject
  (`You must replace the key at regular intervals`). A sequence of actions for the reader
  is a procedure: move it to a numbered list of steps (author convention).

## 8. Safety instructions

- `WARNING` = risk of injury or death. `CAUTION` = risk of damage to objects. If the two
  risks exist, it is a `WARNING` (Rule 7.1). A project can use other words or symbols, but
  Rules 7.1 to 7.3 apply to them too.
- Start with a clear command or condition (Rule 7.2), then give the risk or the result
  (Rule 7.3): `DO NOT SWALLOW THE SOLVENT. SOLVENTS ARE POISONOUS AND CAN CAUSE INJURY OR DEATH.`
- NEVER start with an abstract statement, and NEVER give the command with no reason.
- Author convention for software: loss of data, a security exposure or a loss of service
  is a `CAUTION`, unless a person can be hurt. Use the signal word of the project style
  guide if it has one.

## 9. Word count is defined, not estimated

When you check the 20-word and 25-word limits, count these as ONE word each
(Rules 8.6, 8.7): a number, a number with its unit (`20 kg`), an abbreviation, an
alphanumeric identifier, quoted text, a title or heading, text on a label, a proper noun
(person, group, organization, geopolitical entity), and a hyphenated word.

- Inline code, commands, file paths and UI labels are quoted text: one word each (author
  convention for code, commands and paths; the standard names text on labels and displays).
- Text in parentheses counts as one word in its sentence. It is also a sentence of its own
  that must obey the limit (Rule 8.5).
- Do not count the numbers of steps and paragraphs.
- The colon of a vertical list ends the sentence for the count, and each list item is
  counted as its own sentence (Rule 8.4).
- NEVER connect unrelated words with hyphens to decrease the count. A hyphenated group has
  a maximum of three words (Rule 2.2).

Example: `Remove the safety pin (10).` has 5 words.

## 10. Workflow

Writing:

1. Classify each block (§1). Make the glossary of technical nouns and verbs (§3).
2. Write the draft with the rules of §4 to §8.
3. Do the word check (§2) on every word that is not in the glossary.
4. Count the words of each sentence (§9) and the sentences of each paragraph.
5. Read only the topic sentences (§7), and delete the notes (§6), as tests.

Reviewing: report each finding as `quoted text` - rule number - corrected text. For a
vocabulary finding, give Rule 1.1, 1.2, 1.3 or 9.2 and the dictionary headword. Mark a GR
finding as a recommendation. NEVER report "not STE" with no rule number. If a correction
needs a different sentence construction, give the full new sentence.

## 11. Limits of a compliance claim

These are author conventions, except where a rule or page of the standard is given.

- NEVER say that a text "is STE compliant" unless every word passed §2 and every sentence
  passed §4 to §9. A GR does not decide the claim. ASD does not certify a text, so the
  claim is your own assessment: say what you checked. If you did only the structure rules,
  say "STE writing rules applied, vocabulary not fully checked".
- STE does not control formatting, abbreviations, units or general English grammar. It is
  used together with the style guide of the project, not as a replacement (General
  Introduction of the standard).
- STE is for technical documentation. That includes legal and regulatory text (technical
  noun category 21, technical verb category 4). Do not apply it to fiction or to
  promotional text that does not give information. In speech the rules can help, but the
  result is not an STE document.
- When a rule and accuracy are in conflict, accuracy wins. Rewrite until the sentence is
  accurate and conforms. If no sentence that conforms is accurate, keep the accurate
  sentence and record it as a deviation with the rule number.
- The references are a transcription of the standard, checked against its text. When an
  entry looks incorrect or a decision is important, the published ASD-STE100 Issue 9
  document is the authority.
