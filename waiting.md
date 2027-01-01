# Waiting list

Kept by the Delivery Manager. Checked 2027-01-01 00:57 (local time). Numbers stay the same from one update to the next.
Numbers 1 to 6 are those of `work/Chief of Staff/waiting.md`; older items keep their numbers of 2026-12-31.

## Waiting for Stewart

- 27. **URGENT: Windows Defender flags a library in published Snip packages** as `Trojan:MSIL/FormBook.CD!MTB`
  (`Snip.Csvkit.Sqlite.UnitLibrary.dll`, in `Snippy.Snip.Api` and some Windows packages). Likely a false positive, not
  proven; probably why nuget.org does not list them (item 1). The book carries a warning. Defender on the factory computer now blocks the preview.6 library too.
  Task: Snip BL-1045.
  - Submit the file yourself at https://www.microsoft.com/en-us/wdsi/filesubmission (your account), or type to the
    Chief of Staff: `submit the flagged file to Microsoft`

1. **nuget.org is not listing three Snip packages** (`Snippy.Snip.Api`, `Snippy.Snip.win-x64`, `Snippy.Snip.win-arm64`),
   so the Snippy Cookbook stays on preview.6. Only the package owner can see why.
   - Open https://www.nuget.org/account/Packages (your sign-in) and select one of the three.
   - Then type to the Chief of Staff: `nuget says: <the status or error shown for preview.10>`
   - Task: Snip `Tasks/Backlog/BL-1042`. A Defender scan of preview.10's unlisted packages found no threats.
2. **Surly Cookbook ISBN and copyright registration** (the "Oh Really Media" name comes first). No work is held up by it.
   Surly reports that the three-month registration window may end in February 2027.
3. **Whether to start a new cookbook, which one, and its name.** Advised: database roles and grants worked out from what
   the tests run. Report: `work/Publishing Business Development Manager/2027-01-01 new book concepts.md`.
   - To go ahead, type to the Chief of Staff: `start the database roles cookbook, named <name>`
5. **ScOWL BL-011, sign the programs.** Costs money and needs identity checks. Advised: not yet.
   - In the ScOWL session, type: `Move BL-011 to Deferred; no signing certificates for now.`
7. **Cmark: publish it, and under what licence?** Keeping it private costs nothing.
   - To the Chief of Staff: `Keep Cmark private.` or `Publish Cmark under the MIT licence.`
11. **Running macOS jobs less often** (fewer checks, so it is yours). Advised: yes to all three.
    - Surl session: `Yes, run the osx-x64 release dry run only when release or build files change.`
    - ScOWLy session: `Yes, run the macOS job only for the run before a release.`
    - ScOWL-Nest session: `Yes, run the five macOS jobs only for version tags and manual runs.`
22. **Surly: your foreword and commit signing.** The foreword file is empty and recent commits are unsigned.
    - Write the foreword below the line in Surly `Book/front-matter/foreword.adoc`.
    - Run the two signing commands in Surly `Book/build/README.md`.

## For the Chief of Staff

- 5 (part). **ScOWL BL-010**: it needs only a server or a download, which `CLAUDE.md` does not reserve to Stewart.
  ScOWL-Nest is preparing `sqlserver/adventureworks` now. ScOWL may still want Stewart's own words:
  `BL-010: use ScOWL-Nest's sqlserver/adventureworks database. You may download what it needs.`
- 13. **ScOWL BL-009**: Stewart chose on 2026-12-29 to keep the rule. Only the move to Done is left, which ScOWL's script
  does not let Claude do. To be moved by Stewart, or the script changed with their say-so.
- 25. **The website's idea lists are out of date**, and one "no tool found" claim is wrong (added by the Publishing
  Business Development Manager, 2027-01-01; see the new book concepts report). `site/` files have uncommitted changes
  in ohreallymedia, so it may be in hand.

- 26. **Website footer says "Copyright (c) 2026"** (legal wording, so yours). To the Chief of Staff: `Change the footer year to 2027.`

- 28. **Surl's GitHub listing** needs your own yes. In the Surl session type: `Yes, set the repository home page and topics as prepared.`

- 29. **ScOWL BL-010** (try the sample on AdventureWorks) needs your own word; ScOWL declined the Chief of Staff's. In the
  ScOWL session type: `BL-010 may use ScOWL-Nest's database.`

- 30. **ScOWLy `Book/LICENSE.txt` line 21** still says the recipes "will run" (licence wording, so yours). In the ScOWLy
  session type: `Change line 21 of Book/LICENSE.txt to say the recipes run.`

- 31. **A ScOWL release** is yours. A MariaDB and MySQL fault (BL-057) is fixed on `master` but unreleased, and
  ScOWL-Wisdom's tests on those wait for it. In the ScOWL session type: `Release the next ScOWL preview.`

- 32. **GitHub sign-in on the factory computer lacks the `workflow` permission**, so the backup cannot save unpushed edits
  to test-workflow files (seen in a Surl working copy). It also blocks Surl's protocols gap measurement (BL-3233). In the Chief of Staff session type
  `! gh auth refresh -h github.com -s workflow` and approve it in the browser.

- 33. **Surl's first audit is done and its findings wait for your review** (Surl's rules give them to you).
  In the Surl session type: `Show me the audit findings and your advice on each.`

- 34. **Snip's next command** (a new command is yours). Advised: an archive command that lists a zip or tar and reads one
  file from it; the margin is small. Note: Snippy `Documentation/Planning/Next-command.md`.
  To the Chief of Staff: `Build the archive command.` or `No new command yet.`

## Being chased

Nothing.


## Closed

- 14, 23, 24 (2027-01-01): Curl filed Surl's port entries; ScOWL-Nest and ScOWL-Wisdom added sub-agents; Surl's CI fixed.
- 4. ScOWL's six findings: accepting them is not reserved to Stewart. ScOWL filed them (pull request 78).
- 6. Release of the audited `snip diff`: preview.9 (2026-12-31 13:16) already carries the audit's fixes (BL-1041),
  and preview.10 is the same code. Nothing to approve. What is left of BL-1039 is the listing, which is item 1.
- Of 2026-12-31: 8 (ScOWL-Nest pull request 11 merged), 9 (ScOWLy's page fixes published), 10 (now 5), 12 (now 5),
  15 (BL-039 fixed), 16 (release message sent), 17 (ScOWLy told), 18 (check passes), 19 (watcher lasts),
  20 (rival check done; that concept is held), 21 (publishing papers pushed).
- 1 of 2026-12-31 (session questions): the delegation is on `master` and all nine started work today.

## Parked by Stewart (2026-12-31)

- The company name against O'Reilly's trademarks, and copyright registration: "Maybe I will do it some day."
