Each version has a tag and a [GitHub release](https://github.com/m4bwav/everwrite/releases). The skill's own `skills/everwrite/CHANGELOG.md` records each change with its reason.

A file that passed an older checker can fail with a newer one only through a new strong rule. Since 1.0.0 those are `stock-lead` (1.5.0), the prompt-echo rules under `residue` (1.6.0), one `page-talk` rule (1.7.0) and a few phrases added in 1.1.0. Everything else that came in is weak and leaves the exit code alone.

## Updating each kind of install

- Claude Code plugin: `/plugin marketplace update everwrite`, then update the plugin from `/plugin`. `/plugin` shows the installed version.
- A linked folder: `git pull` in the clone.
- A copied folder: `git pull`, then copy `skills/everwrite` over the old copy.
- gh: `gh skill update everwrite`. gh compares the tree SHA it stored in the installed `SKILL.md` with the repository's, so it sees changes without a new version number (from `gh skill update --help`; not run).

Local edits to an installed copy are lost on update. The skill asks agents to make its own fixes in the source repository for that reason.

## Version history

| Version | Date | Notes |
|---|---|---|
| 1.8.0 | 2026-12-23 | `--against ORIGINAL` lists what a rewrite lost or added. Weak `contrast-rate` and `disclaimer-rate`, once per file; a single `rather than` counts only in the kinds readers mark as annoying. What a reply that reports on finished work has to hold. |
| 1.7.1 | 2026-12-23 | One weak rule for reports of what was kept unchanged (`while preserving`). |
| 1.7.0 | 2026-12-13 | `page-talk`: a page that narrates itself. |
| 1.6.0 | 2026-12-04 | Prompt echo: prose that narrates the request behind it. |
| 1.5.0 | 2026-11-21 | `pomp`, `legalese`, `light-verb`, `doublet` and `stock-lead`; claim headings and a cold-reader pass. |
| 1.4.0 | 2026-11-20 | `doubled-connective` and `count-mismatch`. |
| 1.3.0 | 2026-11-19 | `wordy` and `announcer`; `--extra` for two noisy checks. |
| 1.2.1 | 2026-11-18 | Guidance on emails and empty modals; the checker is unchanged. |
| 1.2.0 | 2026-11-13 | Readability and audit rules. |
| 1.1.0 | 2026-10-18 | `uniform-rhythm`, `closer` and phrases of newer models; the description covers short emails and messages. |
| 1.0.0 | 2026-09-25 | First public release, with the checker, its self-test, the eval suite and CI. Tagged on 2026-10-05, with `--fix-hidden`, `--wiki` and the rules behind them. |

Before it was published, the skill existed as a single-file skill called write-human (created 2026-08-21) in a hosted skill store. It was renamed everwrite on 2026-09-25. Nothing of write-human was published, so there is nothing to upgrade from.
