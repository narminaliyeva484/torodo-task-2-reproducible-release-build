# Task 2: Reproducible Release Build

> **For your certificate you only need the steps in START-HERE.md.** This file describes the full version. It is optional.

**Field:** DevOps · **Level:** Foundation · **Time:** about 12 hours

**Organisation:** Kathavan Audio Pvt Ltd (fictional), Bhubaneswar, Odisha

## The situation

Kathavan Audio Pvt Ltd (fictional) runs an app for audio stories and podcasts in nine Indian languages. A three-person platform team looks after the servers, the build and the releases.

The main service is `kathavan-api`. A script, `build.py`, packs it into one file, `kathavan-api-<version>.tar.gz`. The servers unpack that file and run it.

On 27 November, release 2.14.0 went wrong in a quiet way. Two different files called `kathavan-api-2.14.0.tar.gz` ended up in the artefact store: one built on a developer's Windows laptop and one built by the Linux CI server. Their SHA-256 hashes are different. Staging showed `"debug": true`. Production did not. Nobody could prove which file was running where.

The platform lead has made a rule: **from 2.15.0 (shipping on 18 December), the same commit must always give exactly the same bytes, on any machine.** Then a published SHA-256 means something. Anyone can rebuild a release and check it.

You will do two things. First, find out which 2.14.0 upload is really in production, using evidence. Second, fix `build.py` so the build is **reproducible**, and prove it on two operating systems.

## What is in this kit

| Path | What it is |
| --- | --- |
| `repo/` | The `kathavan-api` repository at version 2.15.0. Copy everything in it, including the hidden `.github/` folder and `.gitignore`, into your own repository. |
| `repo/build.py` | The release build script. **It is not reproducible.** Fixing it is your main job. |
| `repo/src/kathavan_api/` | The service: a small standard-library web API (catalogue, search, series pages) with templates, CSS, JavaScript, icons, two locale files and a seed catalogue of 60 fictional audio series. You do not need to change it. |
| `repo/tests/test_app.py` | 8 unit tests for the service. They pass. |
| `repo/config/local-overrides.json` | A developer-only settings file. It is listed in `.gitignore`. Look at what it does. |
| `repo/VERSION`, `repo/CHANGELOG.md` | The version number (2.15.0) and the release history with release dates. |
| `repo/.github/workflows/repro.yml` | A GitHub Actions workflow. It builds the artefact on Linux and on Windows, prints both SHA-256 values, and fails if they are different. |
| `repo/tools/inspect_artifact.py` | Looks inside an artefact. Lists every member with its tar header fields, prints one member (`--show`), compares two artefacts (`--diff`) or compares an artefact with a server's file-hash list (`--against`). |
| `repo/tools/verify_repro.py` | Builds the artefact twice, in two different folders, with a different time zone, hash seed and file times, and explains every difference between the two results. |
| `repo/tools/artifact_diff.py` | Shared helper used by the two tools above. |
| `repo/tools/hash_dist.py` | Prints the SHA-256 of `dist/*.tar.gz` in `SHA256SUMS` format. CI uses it. |
| `evidence/upload-1/kathavan-api-2.14.0.tar.gz` | The first 2.14.0 object from the artefact store (uploaded 18:44 IST). |
| `evidence/upload-2/kathavan-api-2.14.0.tar.gz` | The second 2.14.0 object (uploaded 18:51 IST). |
| `evidence/prod-api-01_release-2.14.0.sha256` | `sha256sum` of every file in the 2.14.0 release folder on production server prod-api-01. |
| `evidence/RELEASE-2.14.0-THREAD.md` | The team chat about the 2.14.0 mix-up. |

You need Python 3.9 or newer, Git and a free GitHub account. Use the standard library only. No paid tools. In Windows PowerShell 5, `>` saves files as UTF-16, which GitHub shows badly: use `| Out-File -Encoding utf8 <file>` instead of `> <file>` when you save tool output.

## The release rules for 2.15.0

Your fixed `build.py` must still follow these rules:

1. Output: `dist/kathavan-api-<version>.tar.gz`, a gzip-compressed tar file, with everything inside one top folder, `kathavan-api-<version>/`.
2. Inside the top folder: `VERSION`, `BUILD-INFO.json`, `MANIFEST.json` and the `kathavan_api/` package folder with all its files. **Nothing else.** The servers run `python -m kathavan_api` from inside the release folder, so `kathavan_api/` must sit directly in the top folder (not under `src/`).
3. `BUILD-INFO.json` keeps `name` and `version`, and adds `source_date`: the release date of this version in ISO 8601 form. The date must come from the source code, not from the clock.
4. `MANIFEST.json` is `{"files": {"<path>": "<sha256>", ...}}` for every file in the artefact except `MANIFEST.json` itself. Paths are relative to the top folder and use `/`.
5. Keep the "tidy" step: trailing spaces are removed from `.html`, `.css` and `.js` lines.
6. Do not throw away the useful information about who built it, when, and with which Python. Write it to `dist/build-record.json`, **next to** the artefact, not inside it. Include the artefact's SHA-256 and the git commit (or `null` when there is no git).
7. The build must be reproducible **without** any special environment variable. If `SOURCE_DATE_EPOCH` is set, use it.

## Steps

1. **Set up.** Create a public GitHub repository, for example `kathavan-api-repro`. Copy everything from `repo/` into it, including `.github/` and `.gitignore`. Make your first commit without changing anything and push it. The `reproducible-build` workflow will run and its `compare` job will fail. That failed run is your "before" evidence. Keep its link.
2. **Investigate 2.14.0.** Use `tools/inspect_artifact.py` on the two uploads: list both, `--show BUILD-INFO.json` for both, `--diff` them, and check each one `--against` the production hash list. Read the chat thread. Write `INVESTIGATION.md` with:
   - which upload is on prod-api-01, with at least three pieces of evidence copied from the tool output;
   - what the one file reported as "only on server" is, and why it is not a problem;
   - why staging showed `"debug": true`: name the file and the lines of code that made it happen;
   - every kind of difference you found between the two uploads, as a list.
3. **Measure.** Run `python tools/verify_repro.py` on the unchanged build. Save the full output as `repro-before.txt` and commit it.
4. **Fix the build, one cause at a time.** Change `build.py`, run `verify_repro.py` again, and commit with a message such as `repro: fixed member order`. Repeat until it prints `RESULT: IDENTICAL`. Expect at least five commits. Follow the release rules above.
5. **Make line endings safe.** Windows checkouts can turn `\n` into `\r\n`. Add a `.gitattributes` file so the repository's text files are always checked out with LF endings. Make your build safe even if a file arrives with CRLF endings.
6. **Add tests.** Create `tests/test_build.py` with at least three tests: (a) two builds in two different temporary folders give the same SHA-256; (b) the artefact contains exactly the files allowed by rule 2 (no `__pycache__`, tests, tools or `config/`); (c) every `MANIFEST.json` path uses `/` and its hash matches the member's content.
7. **Prove it on two systems.** Push. Open the Actions tab. The `reproducible-build` run must be green, and the `compare` job must print `IDENTICAL`. Build locally as well and check that your local hash is the same as CI's. Then run `python tools/hash_dist.py > SHA256SUMS` and commit it. Save the final `verify_repro.py` output as `repro-after.txt`.
8. **Write it up.** Create `REPRODUCIBILITY.md` with one table row per source of difference: what it was, the line in `repro-before.txt` (or the `--diff` output) that showed it, how you fixed it, and a link to the commit. Add a short "How to check a release" section: the exact commands anyone can run to rebuild 2.15.0 and compare it with `SHA256SUMS`.
9. **Update `README.md`.** Add a "Reproducible build" section with the SHA-256 of 2.15.0, a link to the green workflow run, a link to the failed "before" run, and the output of `python tools/inspect_artifact.py dist/kathavan-api-2.15.0.tar.gz` pasted as text.

## Deliverables

One public GitHub repository link. The repository must contain:

- your fixed `build.py` and a `.gitattributes` file;
- `tests/test_build.py` with at least three passing tests;
- `INVESTIGATION.md`, `REPRODUCIBILITY.md`, `repro-before.txt`, `repro-after.txt` and `SHA256SUMS`;
- `README.md` with the "Reproducible build" section described in step 9;
- a commit history that starts with the unchanged starter code and shows the fixes step by step.

## How to submit

Make sure the repository is **public**. Open it in a private browser window to check, and check that the Actions tab is visible. Paste the repository link (for example `https://github.com/your-name/kathavan-api-repro`) into the Task 2 box on your Torodo dashboard. Do not upload files anywhere else. A person reviews every submission within 24 hours.

## Acceptance criteria

Your submission is accepted when all of these are true:

1. The repository is public, has every file listed under Deliverables, and its first commit is the unchanged starter code.
2. The latest `reproducible-build` run on the default branch is green. Both build jobs print the same SHA-256, and it is the value in `SHA256SUMS`.
3. `repro-before.txt` ends with `RESULT: DIFFERENT` and `repro-after.txt` ends with `RESULT: IDENTICAL`. The workflow file does not set `PYTHONHASHSEED`, `SOURCE_DATE_EPOCH` or `TZ`.
4. The artefact listing in `README.md` shows only `VERSION`, `BUILD-INFO.json`, `MANIFEST.json` and `kathavan_api/` files in one top folder. All members share one fixed modification time, one file mode and the same owner fields. There is no `__pycache__`, `tests`, `tools`, `config` or `build.py`.
5. `INVESTIGATION.md` names the upload that is in production, gives at least three pieces of tool evidence, explains the "only on server" file, and traces staging's `"debug": true` to the file and code that caused it.
6. `REPRODUCIBILITY.md` explains at least nine separate sources of difference, each with its fix and a commit link, and `dist/build-record.json` keeps the builder, time and Python version outside the artefact.
7. `tests/test_build.py` has at least three meaningful tests, and they run and pass in the CI workflow.

## Before you submit, check yourself

- Run `python build.py` twice in a row. Same hash? Now clone your repository into a different folder and build there. Same hash?
- Where does your build's timestamp come from? Would it change if you built the same commit next month?
- If one `.py` file arrives with CRLF line endings, does your artefact still have the same bytes?
- What was in the old artefact that a server never needs? Is any of it still there?
- If `SOURCE_DATE_EPOCH` is set, does your build use it? If it is not set, does the build still work?
- Is the "who built it and when" information still kept somewhere?

Data notice: all data is synthetic and created for Torodo. Kathavan Audio, its people, servers, series titles and hashes are fictional.
