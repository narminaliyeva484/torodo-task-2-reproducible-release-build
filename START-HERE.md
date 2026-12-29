# Start here: Task 2, Reproducible Release Build

This is all you need for your certificate. `README.md` describes the full version. It is optional, for those who want to do more.

## Steps

1. **Read the story.** A team has two files with the same name and the same version, but the content is different. Read the first ten messages in evidence/RELEASE-2.14.0-THREAD.md.
2. **Compare the two files.** Unpack both kathavan-api-2.14.0.tar.gz files from evidence/upload-1 and evidence/upload-2. Which files inside are different? The program repo/tools/artifact_diff.py can help.
3. **Find out which one is live.** The file prod-api-01_release-2.14.0.sha256 has a fingerprint (SHA-256) of each file on the server. Do they fit to upload 1 or to upload 2?
4. **Build it twice.** Go to the folder repo and run python build.py two times. Is the fingerprint of the result the same?
5. **Remove one cause.** Read build.py. Find one thing that changes with each build, for example the time. Repair it and show that this difference is gone.
6. **Explain it.** In 6 to 8 sentences: which upload is live, how do you know it, and why should two builds be exactly the same?

## What you submit

- One public GitHub link with your commands and results, the change in build.py and your explanation

Write this title at the top of your work: **Task 2: Reproducible Release Build**

Paste one link that opens without signing in into Task 2 on your Torodo dashboard. More links go into the note for your reviewer.

## What your reviewer looks for

- The right upload is named, with the fingerprints as proof.
- One cause of the difference is found and repaired.
- The explanation is in the intern's own words.
