# claudism-pass

A Claude skill that scrubs AI-writing tells out of English drafts and adapts the
result to an international technical readership.

It checks a draft against a banlist of the words, phrases and structures that mark
text as machine-written. It also applies a register that suits readers who are
fluent in English but did not grow up with it: common words, literal statements,
consistent terminology, no idiom.

English only. It does not police German, Czech, French or any other language, and
it stays out of code, diffs, configuration and log output.

## Install

The skill is a directory with a `SKILL.md` at its root. Nothing is compiled and
nothing runs at install time.

**Claude Code**

```bash
git clone https://github.com/mge1512/skill-claudism-pass.git ~/.claude/skills/claudism-pass
```

The target directory has to be `claudism-pass`, matching the skill name, not
`skill-claudism-pass` as the repository is called. Pull in place to update:

```bash
git -C ~/.claude/skills/claudism-pass pull
```

Use `.claude/skills/claudism-pass` inside a repository instead if the skill should
be available in that project only. Start a new session afterwards; `/skills` lists
what was picked up. The layout must be `claudism-pass/SKILL.md`, with no extra
folder in between.

**Claude.ai and the desktop app**

Download `claudism-pass.skill` from the releases page. Click Plugins in the
sidebar, then Add, then Upload plugin, and select the file. In an older sidebar
that shows Customize instead, the path is Customize, Skills, "+", Create skill,
Upload a skill. Anthropic's article describes the upload for a ZIP archive. A
`.skill` file is one, so rename it to `.zip` if the dialog does not accept it.
Code execution must be enabled in the settings. Current steps are at
https://support.claude.com/en/articles/12512180 if the menu has moved.

**Antigravity CLI (`agy`) and the Antigravity IDE**

```bash
# per workspace, recognized by every Antigravity surface
git clone https://github.com/mge1512/skill-claudism-pass.git \
    .agents/skills/claudism-pass

# global
git clone https://github.com/mge1512/skill-claudism-pass.git \
    ~/.gemini/config/skills/claudism-pass
```

Antigravity comes in three flavors (`agy`, the CLI and the IDE) and they do not
search the same global locations. The workspace path is the one all of them agree
on, and it travels with the repository, so prefer it. Run `/skills` in a session
to see which locations the installed version reads; the published
documentation has been behind the binary.

**Gemini CLI**

```bash
git clone https://github.com/mge1512/skill-claudism-pass.git \
    ~/.gemini/skills/claudism-pass
```

Per project, use `.gemini/skills/claudism-pass`. Gemini CLI stopped serving the
free and individual tiers on 2026-06-18; it needs a Gemini Code Assist Standard or
Enterprise license, or a paid API key.

**KIT (Knowledge Inference Tool)**

```bash
git clone https://github.com/mge1512/skill-claudism-pass.git \
    ~/.config/kit/skills/claudism-pass
```

KIT (checked at 0.149.0) finds skills in `~/.config/kit/skills/` and in
`~/.agents/skills/` without any configuration. Inside a project it reads
`.agents/skills/` and `.kit/skills/`, after asking whether you trust the
project. Do not add the skill to a `skill:` list in `~/.kit.yml`: an explicit
list switches this search off, and KIT then loads the listed skills only.
`kit skill list` shows what was found, and `/claudism-pass` in a session starts
the skill by name.

**Mistral**

Mistral takes a skill as a directory. Download `claudism-pass.skill` from the
releases page, extract it with `unzip claudism-pass.skill`, and upload the
`claudism-pass` directory that the command creates. Do not upload the archive
itself or the single-file edition. The single-file edition has no YAML front
matter, so Mistral does not accept it as a skill. The Vibe CLI reads a clone in
`~/.agents/skills/claudism-pass`, or in `.agents/skills/claudism-pass` inside a
project directory that is marked as trusted.

**Anything else that reads SKILL.md**

The skill is a plain directory in the Agent Skills format, so copy it wherever the
agent looks. `.agents/skills/<name>/` is becoming the shared project-level
convention across tools.

**The single-file edition, for tools without a shell**

Some tools take documents but can neither extract an archive nor run the
scanner. Examples are Gemini Notebook (formerly NotebookLM) and chat
assistants that only read their knowledge files. They get the single-file
edition, `claudism-pass-single-file.md`: SKILL.md, the references and the
license in one Markdown file. It is attached to each release and built with
`bash scripts/build-single-file.sh > claudism-pass-single-file.md`. Give the
file to the tool as a document (a source in a notebook, a knowledge file in an
assistant). Paste the text under "Custom instructions" in it into the tool's
field for instructions that apply to every chat. In Gemini Notebook, that is
Configure chat, Custom. Without the instructions, the rules apply only when a
question happens to bring them up. Then ask for a Claudism pass and paste the
draft with the request. Other requests get a normal answer, and English
answers follow the rules.

The scanner does not run there, so the pass works by reading. Banned phrases
and leaked chat tokens are found that way; invisible characters and curly
quotes mostly are not. Where the final text must be free of them, run the
scanner on it.

## Use

Write as usual. The skill applies itself when a draft is an English deliverable:
an article, a blog or LinkedIn post, a mail, a README, an abstract, a talk
proposal, slide text, customer-facing material. Short chat replies are left alone.

To run it over text that already exists, say **"Claudism pass"**. Every pass ends
with a short report listing what was found and what replaced it.

Two switches, both resolved the same way: what you say at invocation beats a
marker in the file, which beats detection from the content, which beats the
default.

| Switch | Say | Marker in the file | Default |
| --- | --- | --- | --- |
| Spelling variant | "Claudism pass EU" | `<!-- variant: eu -->` | US |
| First language | "my first language is Czech" | `<!-- l1: cs -->` | none |

US spelling is the default because the identifiers in the same sentence are
already American: `--no-color`, `initialize()`, `text-align: center`. EU spelling
is for EU-facing documents: material about EU regulation, submissions to EU
institutions, public-sector tenders, or a customer who asks for it.

The first-language setting loads a file of the interference that language
produces in English. Supported today: German, Czech (also usable for Slovak and
Polish), Dutch, French, Spanish (also Portuguese), Italian, Greek. Without a
setting, only the shared file applies, which already covers the traps common to
all of them.

Dates, clock and numbers are the same in both variants: `YYYY-MM-DD`, 24-hour
with two-digit hours and the time zone named, decimal point, a space before the
unit. The thousands separator is the exception: EU mode follows the European
Commission's style guide and writes 3 000 with a no-break space, which the
scanner then lists for checking instead of counting. Official Journal
citations keep their published dates (OJ L 119, 4.5.2016) in both modes.

## The scanner

```bash
SKILL_DIR=~/.claude/skills/claudism-pass
bash "$SKILL_DIR/scripts/scan.sh" draft.md
bash "$SKILL_DIR/scripts/scan.sh" --eu --no-l1 tender.md
```

It reports banlist phrases, decorative punctuation and emoji, `---` dividers,
mixed spelling variants, date and unit problems, and second-language
interference. Phrases are matched against whole paragraphs, so hard-wrapped mail
text is scanned correctly. Typographic quotes and apostrophes are folded to
ASCII before the phrase and scaffolding checks, so "Let's" typed with U+2019
still matches; the decorative-punctuation check reports the character itself.

Requirements: bash and grep. GNU grep is used when present, including Homebrew's
`ggrep`. macOS ships the BSD grep, which has neither PCRE (`-P`) nor GNU word
boundaries; the scanner detects this and takes a portable path that produces the
same report, with a coarser emoji match. `brew install grep` restores the full
set. `SCAN_FORCE_POSIX=1` exercises the portable path on a GNU system. The script
only reads; it writes nothing outside `/tmp`.

## Comments in source files

Comments are prose that people read, so the same rules apply to them. `--comments`
runs the checks over the comment text only, leaving code, strings and command
output untouched.

```bash
scan.sh --comments engine/*.go scripts/*.sh
```

The comment text is extracted by `scripts/comments.awk`, a state machine in POSIX
awk: it tracks strings and escapes, so a `//` inside a URL or a `#` inside
`${#var}` is not mistaken for a comment, and a quote inside a comment does not
confuse it. Comment syntax is chosen by file extension. Line numbers survive, so
a hit still points at the right line of the original.

One case needs the grammar of the language, which no lexer has. In JavaScript
and TypeScript a `/` may open a regular expression or divide, and a quote inside
a regex can throw the string tracking off. The scanner warns on those extensions. Where a parser for
the language is available, use it instead.

## Leaked scaffolding

Copying out of a chat window brings more than prose with it. Citation tokens,
tool-call markers, prompt-format tags and stamped URL parameters survive the
paste and are pure noise, so the scanner always reports them:

```
--- leaked scaffolding and chatbot boilerplate
  line 1   Certainly! Here's      [^(Sure|Certainly|Absolutely|Of course)[!,.] ...]
  line 3   As an AI               [[Aa]s an? (AI|artificial intelligence|...)]
  line 6   contentReference[oaicite
  line 7   utm_source=chatgpt.com
```

These are in `references/artifacts.txt`. Two calibration rules keep them from
firing on honest text: a line-start `Assistant:` counts only when a line-start
`Human:` appears too, since film credits and staff rosters use it; and
self-identification strings convict only outside quotation marks, since an
article quoting a chatbot is a human writing about a machine. Tokens inside code
spans are ignored, so a document that documents these tokens stays clean.

The 2026 families, among them the U+3010 reference brackets of ChatGPT, the
Gemini UI components, the Grok render tags, the Harmony and Gemma prompt
formats and Claude tags without their namespace, come from collections of
leaked system prompts and from Wikipedia's "Signs of AI writing". Most of them
show what a model is told to emit, not what has been seen in pasted text.
`tests/docs/scaffolding.md` has one sample of each, so the patterns are
tested for recall. Tokens outside ASCII are matched in `scripts/scan.sh`, so
`artifacts.txt` stays ASCII.

## Sentence length and terminology

Two notices, neither of which gates a build.

```bash
scan.sh --max-sentence=20 docs/*.md    # 25 is the default; 20 suits procedures
```

Sentence length is the strongest predictor of misreading for a reader who is
fluent in English but did not grow up with it. The default limit is 25 words and
`--max-sentence=20` matches the ASD-STE100 figure for instructions. Counting
ignores what the scanner has already blanked, so code spans and identifiers do
not inflate it.

`references/rotations.txt` lists synonym sets: check/verify/confirm,
run/execute/invoke, folder/directory. English rewards variety in prose and
punishes it in technical writing. A reader parsing a second language stops to ask
whether two words mean two things. Two members of a set in one document gets a
notice rather than a hit, since two members can also name two different
operations.

## Using it as a gate

The scanner is deterministic: character and substring matching, no model in the
loop. That makes it usable in CI.

```bash
scan.sh --gate docs/*.md          # exit 1 if anything unambiguous is found
```

The gate counts banlist phrases, hidden characters, decorative punctuation,
structural tics and interference that is wrong in any register. Loose hits and
false friends never fail a build.

An existing docs tree will fail on day one, so there is a ratchet: a per-file
count that can only go down.

```bash
scan.sh --write-baseline=.claudism-baseline docs/*.md   # record the floor
scan.sh --baseline=.claudism-baseline docs/*.md         # exit 1 on drift
```

It fails when a file gets worse, when a new file is not clean, and when a file
improves without the baseline being updated. The third case forces every
improvement to be recorded.

## What it does not do

The scanner matches literal strings. Several constructions use ordinary words in
a particular arrangement, and those need a person or a model reading the draft:
crowned superlatives with an unusual noun, negative parallelism, announcing an
insight instead of delivering it. `SKILL.md` step 2 lists what to look for.

The language files list known traps. They catch the errors a spelling checker
passes over, because every word in them is spelled correctly.

Detection of a writer's first language is a guess, so the skill reports what it
fixed and never names the language it inferred.

## Layout

The repository root is the skill directory.

```
claudism-pass/
├── SKILL.md                       what Claude reads
├── README.md                      this file
├── references/
│   ├── banlist.md                 the tells, with the reasoning for each
│   ├── patterns.txt               literal phrases the scanner matches
│   ├── patterns-loose.txt         phrases that need a judgment call
│   ├── variant-pairs.txt          US and British spelling pairs
│   └── l1/
│       ├── common.md              traps shared across European languages
│       ├── german.md  czech.md  dutch.md
│       ├── french.md  spanish.md  italian.md  greek.md
│       ├── errors.txt             interference the scanner can match
│       └── false-friends.txt      words that usually mean something else
└── scripts/
    ├── scan.sh                    the mechanical pass
    └── build-single-file.sh       the skill as one Markdown file
```

## Using it with simple-english

[simple-english](https://github.com/AminBlg/SimpleEnglish) (MIT, by AminBlg,
checked at 3.0.1) writes plain English in the spirit of ASD-STE100 Simplified
Technical English, the controlled language that aerospace and defense
manufacturers use for maintenance documentation. Plain is its default mode:
simple tenses, one word one meaning, condition before command, and every fact
of the source kept. It sets no limit on sentence length. Strict mode applies
the STE vocabulary and the 53 writing rules of STE Issue 9, and runs only when
you name STE, ASD-STE100 or compliance. The rules cover chat replies as well. A
reply gives the answer first, in prose, and uses a list or a table only for
content that has that form. Bold is banned.

The two do different jobs and compose well. simple-english is constructive and
tells you how to write a sentence. This skill is subtractive and mechanical: a
banlist, a scanner, a gate. simple-english lints too, through plugin hooks that
report to the model. It has no CI gate and no ratchet, and this skill has no
rule catalog. Three things here have no counterpart there: first-language
interference, leaked scaffolding, and the spelling variant switch.

Run simple-english first, because it restructures sentences.
Run the Claudism pass last, because it is the final check and its list is the
longer of the two.

**Use both** on procedural and reference text. READMEs, runbooks, installation
and upgrade procedures, error messages, release notes, incident reports, API
guides, and agent instructions such as `AGENTS.md`.

**Use this one alone** on anything written to persuade or to keep a reader
reading. Blog and LinkedIn posts, conference abstracts and talk proposals,
mails, slide text, customer-facing and marketing prose. The simple-english
skill says the same in its own Limits section: its rules delete persuasion, so
they are not for marketing or brand writing.

**Spelling.** STE rule 1.14 asks for American spelling unless another official
directive says otherwise, and simple-english applies it without that exception.
The EU mode here exists for tenders and submissions to EU institutions. Those
are exactly the procedural documents STE targets, and an EU contracting
authority's style requirement is such a directive. When both apply, the
audience wins over the standard. If STE compliance is contractually required,
say so in the document and let the standard win. There are smaller frictions in
the same direction. simple-english bans "should", "would", semicolons, the
present perfect and an "-ing" verb after a comma. Strict mode also bans
contractions. That is correct in a maintenance manual and stilted in an
abstract.

**Dashes.** simple-english counts a spaced or double hyphen between two
statements as an em dash. The Claudism pass therefore rewrites an em dash as a
comma, a full stop, parentheses or two sentences, and keeps " - " for the rare
aside, so running it last does not bring dashes back.

**If both are installed.** The simple-english plugins for Claude Code and Codex
load its rules through a SessionStart hook at every session start, resume,
clear and compaction, so narrowing a description no longer keeps it out of a
session. In Claude Code, other hooks of the plugin lint written Markdown files
and replies. They pass their hits to the model and never block. State the rule
in the request instead: procedural documentation goes to simple-english first,
everything else starts here. `npx skills add AminBlg/SimpleEnglish` installs
the skill without the hooks.

## Tests

```bash
bash tests/run.sh              # exit 1 on any difference
bash tests/run.sh --update     # re-record after an intended change
```

The suite has 107 cases in ten classes:

- **Pattern validity.** Every expression in every list is compiled. A malformed
  regex matches nothing and reports a file clean. Both forms are checked, since
  the portable path replaces `\b` with `grep -w`, or with a character class
  where a pattern has a boundary on one side only.
- **The lexer**, via `tests/lexer/<lang>.<ext>`, run directly against
  `comments.awk` so a regression there is isolated. `AWK=gawk bash tests/run.sh`
  runs the same cases against another implementation.
- **The scanner**, via `tests/docs/*.md`, each case run twice: once with the
  installed grep and once with `SCAN_FORCE_POSIX=1`, because the portable path
  is a separate implementation. `tests/docs/contractions.md` has each negated or
  contracted phrase in both spellings, since a pattern for "is not just" does
  not match "isn't just".
- **List integrity.** Each reference list must hold at least a floor number of
  entries. A fetch route that truncates a list yields fewer patterns, all of them
  valid, so the compile check passes and the scanner calls files clean.
- **Locale independence.** The report must be byte-identical whichever locale the
  reader's shell sets. Report lines that share a line number are ordered by a
  whole-line comparison, which is collation dependent, so the scanner clears
  `LC_ALL` and pins `LC_COLLATE=C` while leaving `LC_CTYPE` on a UTF-8 locale for
  the `grep -P` ranges.
- **One count per character.** Each special character is owned by one check:
  invisible ones by the hidden-character check, visible ones by decorative
  punctuation. `tests/docs/typography.md` holds every character in both sets
  and runs on both grep paths, so the lists cannot drift apart again.
  Recorded output carries no trailing whitespace, since editors and
  `git apply --whitespace=fix` strip it and a golden file depending on it
  would fail for no reason.
- **Fail loudly.** A missing `comments.awk` or `sentences.awk` makes the scanner
  exit 2. Without the check, awk prints nothing for a missing program, and an
  empty result reads as a clean file.
- **The ratchet**, in all three drift directions plus a stale lexicon stamp.
- **The variant switch and comments mode**, including the two-flip threshold and
  the rule that a marker inside a code span does not count.
- **The single-file edition.** The build must contain the last line of every
  file it copies and no YAML front matter. The custom instructions must stay
  within 5,000 characters.

The division-before-a-line-comment fixture exists because the obvious one,
`a / b / c`, blanks identically whether the slash is read as division or as a
regular expression. Every case here was checked by breaking the code it covers
and confirming the suite fails.

## Contributing

The banlist and the language files are meant to grow.

To add a tell, put an entry in `references/banlist.md` with a short reason and a
plainer replacement, and add the literal phrase to `references/patterns.txt` if a
regular expression can catch it without drowning the output in false positives.
Anything that needs judgment goes in `patterns-loose.txt` instead.

To add a first language, follow the layout of `references/l1/german.md`: a false
friends table, a structure section, and a register note. Add the row to the table
in `SKILL.md`, and add anything mechanically checkable to `references/l1/errors.txt`.
Keep the file short enough that someone reads it to the end.

To add a language that is not European, check the assumption behind `common.md`
first. It is built around false friends and article systems, which does not
describe Japanese, Chinese or Korean interference. Those need article and number
use, topic-comment structure, and politeness calibration instead.

## Repository

https://github.com/mge1512/skill-claudism-pass

## Detection

`references/detection.md` covers the other direction: what changes when the same
lists are used to judge whether a text was machine-written rather than to clean
it up. It covers the grades of evidence, density thresholds, and why style alone
cannot name a model.

## Installing it intact

Use `git clone`, or download the `.skill` from a release and verify it against
the `SHA256SUMS` attached to the same release. Two failure modes are known, both
observed in the field:

- Some agent runtimes rewrite fetched text: one inserts a newline every 2000
  characters and truncates at about 32000. A mangled pattern list does not crash
  the scanner, it just matches less, so the damage is silent. Verify, or clone.
- `references/artifacts.txt` lists prompt-format tags and citation tokens, so it
  reads like an injection payload and some content filters quarantine it. Fetch
  it through the GitHub contents API in base64 form, or clone. Tag patterns
  write their first letter as a bracket class (`<[i]nvoke`), which matches the
  same text and keeps the literal tag out of the file. Obfuscating more than
  that would defeat the reason everything here is plain text. Where the file is
  blocked, the leaked-scaffolding check goes missing without saying so.

## Source and license

`references/banlist.md` is the Claudisms banlist from https://claudisms.ai/
(Markdown at https://claudisms.ai/claudisms.md), kept by Wes Pomeroy in
https://github.com/wespomeroyny/claudisms and released into the public domain
under CC0 1.0. The article behind the list is "Your Name Is Still on It"
(https://wespomeroy.com/writing/writing-with-ai-in-your-own-voice/). The local
copy records the date it was taken; the upstream list changes, so re-fetch it
now and then. Entries caught in review are added locally.

Everything else here - the skill, the scanner, the pattern lists, the language
files - is dedicated to the public domain under the same terms. See `LICENSE`.

Authors: Matthias Georg Eckermann (mge1512), with Claude (Anthropic) as co-author.

The leaked-scaffolding list, the chatbot-register patterns, the detection notes
and several corrections to the variant pairs and the invisible-character list
come from the Lolly project (Andy Fitzsimon, SUSE), contributed under CC0 1.0.
The 2026 additions to the scaffolding list come from public collections of
leaked system prompts and from Wikipedia's "Signs of AI writing"; the header
of `references/artifacts.txt` names them.

CC0 removes the obligation to give credit. Credit is given here anyway, and anyone
reusing this is asked, not required, to do the same.
