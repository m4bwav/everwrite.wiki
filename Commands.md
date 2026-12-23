`tells.py` is the checker the skill runs. It lives at `skills/everwrite/scripts/tells.py`, needs Python 3.9 or later and imports only the standard library. The transcripts ran on Windows 11 with Python 3.14 and 3.9, and both printed the same. All of them were run again with 1.8.0 on 2026-12-23.

## Usage

<!-- outputs: skip (usage synopsis) -->
```text
python tells.py [--max-words N] [--allow-dashes] [--wiki] [--extra] [--against ORIGINAL] [--json] [--list] [--fix-hidden] [paths ...]
```

A path is a file, a directory or `-` for stdin. A directory is searched recursively for `.md` and `.txt` files, in sorted order; other files are ignored. Files are read as UTF-8, with a byte order mark allowed.

| Option | What it does |
|---|---|
| `--max-words N` | Flags sentences longer than N words as weak `long-sentence` hits. The default is 30. |
| `--allow-dashes` | Turns off the dash rule, for an author whose own writing uses dashes. |
| `--wiki` | Treats each file name as the page title a GitHub wiki prints, and flags a first heading that repeats it. Files whose names start with `_` (the sidebar and footer) are left out of this rule. |
| `--extra` | Adds two noisy checks for a slow edit: three negatives in a sentence, over ten words before the main verb. |
| `--against ORIGINAL` | Compares the one file given with the text before the rewrite (`-` reads it from stdin) and lists the numbers, names, link targets and code that went missing or came in. |
| `--json` | Prints the hits and the summary as JSON instead of lines. |
| `--list` | Prints every rule with its severity and hint, then the stock-word list, and exits 0. |
| `--fix-hidden` | Rewrites each file without invisible characters, with odd spaces turned into plain ones, then checks it. |
| `-h`, `--help` | Prints the help. |

## Checking a file

Each hit is one line, `file:line: severity category: 'match' (hint)`, followed by a summary line. With `draft.md` from [Home](Home#the-smallest-example):

```console
$ python skills/everwrite/scripts/tells.py draft.md
draft.md:3: strong inflation: 'marks a pivotal shift' (state the fact)
draft.md:3: strong residue: 'excited to announce' (say it directly)
draft.md:3: weak vocabulary: 'pivotal' (plain word or cut; never swap for another listed word)
draft.md:4: strong contrast: "It's not just faster, it's" (state the second half directly)
draft.md:4: strong residue: 'Let me know if' (delete the chat wrapper)
tells: 4 strong, 1 weak, 28 words, 1 file(s)
$ echo $?
1
```

The word count covers prose only: headings, tables, code and skipped regions are not counted.

## Checking a folder

With `docs/draft.md` (the same draft), `docs/notes.txt` (the fixed version) and `docs/data.json`:

```console
$ python skills/everwrite/scripts/tells.py docs
docs\draft.md:3: strong inflation: 'marks a pivotal shift' (state the fact)
docs\draft.md:3: strong residue: 'excited to announce' (say it directly)
docs\draft.md:3: weak vocabulary: 'pivotal' (plain word or cut; never swap for another listed word)
docs\draft.md:4: strong contrast: "It's not just faster, it's" (state the second half directly)
docs\draft.md:4: strong residue: 'Let me know if' (delete the chat wrapper)
tells: 4 strong, 1 weak, 47 words, 2 file(s)
```

Two files were checked; the JSON file was skipped. This run was on Windows, so the path prints with a backslash. On macOS and Linux it would print `docs/draft.md` (not tested).

## Reading stdin

```console
$ echo "Great question! Here's a quick overview." | python skills/everwrite/scripts/tells.py -
<stdin>:1: strong residue: 'Great question' (delete the praise)
<stdin>:1: strong residue: "Here's a quick overview" (start with the content)
tells: 2 strong, 0 weak, 6 words, 1 file(s)
```

## --json

The same hits as objects, with the summary in its own key:

```console
$ python skills/everwrite/scripts/tells.py --json draft.md
{
 "hits": [
  {
   "line": 3,
   "severity": "strong",
   "category": "inflation",
   "match": "marks a pivotal shift",
   "hint": "state the fact",
   "file": "draft.md"
  },
  {
   "line": 3,
   "severity": "strong",
   "category": "residue",
   "match": "excited to announce",
   "hint": "say it directly",
   "file": "draft.md"
  },
  {
   "line": 3,
   "severity": "weak",
   "category": "vocabulary",
   "match": "pivotal",
   "hint": "plain word or cut; never swap for another listed word",
   "file": "draft.md"
  },
  {
   "line": 4,
   "severity": "strong",
   "category": "contrast",
   "match": "It's not just faster, it's",
   "hint": "state the second half directly",
   "file": "draft.md"
  },
  {
   "line": 4,
   "severity": "strong",
   "category": "residue",
   "match": "Let me know if",
   "hint": "delete the chat wrapper",
   "file": "draft.md"
  }
 ],
 "summary": {
  "strong": 4,
  "weak": 1,
  "words": 28,
  "files": 1
 }
}
```

The exit code follows the same rule as the text output. Each `match` is cut to 70 characters.

## --wiki

A GitHub wiki prints the file name as the page title, so a page `Getting-Started.md` that opens with `# Getting started` shows the title twice. The plain check passes it; `--wiki` does not:

```console
$ python skills/everwrite/scripts/tells.py Getting-Started.md
tells: 0 strong, 0 weak, 7 words, 1 file(s)
$ python skills/everwrite/scripts/tells.py --wiki Getting-Started.md
Getting-Started.md:1: strong repeated-heading: 'Getting started' (the host already prints the page title; start with the first paragraph)
tells: 1 strong, 0 weak, 7 words, 1 file(s)
```

The title is the file name without its extension, with hyphens read as spaces, compared word for word and ignoring case. A page named `Home` that opens with the project's name passes.

## --fix-hidden

`note.md` here holds a zero-width space and a no-break space:

```console
$ python skills/everwrite/scripts/tells.py note.md
note.md:1: strong hidden-char: 'U+200B ZERO WIDTH SPACE' (invisible character: delete it (--fix-hidden))
note.md:1: weak odd-space: 'U+00A0 NO-BREAK SPACE' (plain space unless the typography needs it (--fix-hidden))
tells: 1 strong, 1 weak, 10 words, 1 file(s)
$ python skills/everwrite/scripts/tells.py --fix-hidden note.md
fixed note.md: 2 invisible character(s) or odd space(s)
tells: 0 strong, 0 weak, 10 words, 1 file(s)
```

The file is rewritten in place, so keep it under version control or make a copy first. A file that is not valid UTF-8 is left unchanged with a message. `--fix-hidden` cannot read stdin.

## --allow-dashes

```console
$ python skills/everwrite/scripts/tells.py note.md
note.md:1: strong dash: '—' (use a period, comma, colon or parentheses)
tells: 1 strong, 0 weak, 9 words, 1 file(s)
$ python skills/everwrite/scripts/tells.py --allow-dashes note.md
tells: 0 strong, 0 weak, 9 words, 1 file(s)
```

## --max-words

`note.md` here is a single sentence of 37 words:

```console
$ python skills/everwrite/scripts/tells.py note.md
note.md:1: weak long-sentence: '37 words: This sentence keeps going with one claus' (split it; one idea per sentence)
tells: 0 strong, 1 weak, 37 words, 1 file(s)
$ python skills/everwrite/scripts/tells.py --max-words 40 note.md
tells: 0 strong, 0 weak, 37 words, 1 file(s)
```

## --against

`old.md` is the text before a rewrite, `new.md` the rewrite:

```console
$ python skills/everwrite/scripts/tells.py new.md --against old.md
new.md:3: weak fact-added: 'https://example.com/guides' (code and links stay exactly as they are: not in the original)
new.md:3: weak fact-added: 'parse(path)' (code and links stay exactly as they are: not in the original)
old.md:3: weak fact-lost: '40 in: n 2.0 parses files up to 40 MB about twice as fast a' (in the original only: put it back, or say why it went)
old.md:3: weak fact-lost: 'MB' (in the original only: put it back, or say why it went)
old.md:3: weak fact-lost: 'Reyes' (in the original only: put it back, or say why it went)
old.md:3: weak fact-lost: 'parse(path, strict=True)' (code and links stay exactly as they are: in the original only)
tells: 0 strong, 0 weak, 18 words, 1 file(s)
against old.md: 2 fact-added, 4 fact-lost, 0 short-form; 26 words, before 37
```

The hits are weak, so the exit code stays that of the prose check. The comparison asks one thing: does this number, name, link or piece of code stand anywhere in the other text? So it can miss a small number that was changed. In a test on 759 texts, one number raised by one was named for 27% of single digits, 70% of two-digit numbers and 84% of longer ones. The new value stood somewhere else in the others. Signs, units, currencies and numbers written as words are not compared, and neither are names with a single capital in headings and tables. It says nothing about a lost `may`, `only` or `unless`; the skill asks the agent to look for those itself.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | No strong hits. Weak hits may still be listed. Also the code for `--list` and `--help`. |
| 1 | At least one strong hit. |
| 2 | Bad input: no path given, a path that does not exist, `--fix-hidden` with stdin, `--against` without exactly one file and one other text, or an option argparse rejects. |

```console
$ python skills/everwrite/scripts/tells.py
usage: tells.py [-h] [--max-words MAX_WORDS] [--allow-dashes] [--wiki]
                [--extra] [--against ORIGINAL] [--json] [--list]
                [--fix-hidden]
                [paths ...]
$ echo $?
2
$ python skills/everwrite/scripts/tells.py nothere.md
tells: no such file: nothere.md
$ echo $?
2
```

## Where each message goes

Hits, the summary line, the JSON, the `fixed` lines and `--list` go to standard output. The usage line and the `no such file`, `not UTF-8` and stdin messages go to standard error, so a run with standard error discarded prints nothing and still exits 2:

```console
$ python skills/everwrite/scripts/tells.py nothere.md 2>/dev/null
$ echo $?
2
```

Output is written as UTF-8 whatever the console's code page. Piped through a Windows PowerShell cmdlet, it can still show dashes as odd characters; see the [FAQ](FAQ#powershell-shows-odd-characters-where-the-dashes-are).
