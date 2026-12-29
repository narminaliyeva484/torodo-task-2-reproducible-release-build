# Task 2: Reproducible Release Build

## 1. Investigating release 2.14.0

### Commands used

```bash
python3 repo/tools/inspect_artifact.py --diff evidence/upload-1/kathavan-api-2.14.0.tar.gz evidence/upload-2/kathavan-api-2.14.0.tar.gz

python3 repo/tools/inspect_artifact.py evidence/upload-1/kathavan-api-2.14.0.tar.gz --against evidence/prod-api-01_release-2.14.0.sha256

python3 repo/tools/inspect_artifact.py evidence/upload-2/kathavan-api-2.14.0.tar.gz --against evidence/prod-api-01_release-2.14.0.sha256
```

### Results

The two uploaded archives have different SHA-256 fingerprints:

- Upload 1: `a24028e9b1588e15362e6880b4878a250357be8dc64ea23181ac9b547e326735`
- Upload 2: `607c90e4d0dad15c25f5fe59b4458882531de9507f266d3e0b1896a15089848f`

The comparison reported `RESULT: DIFFERENT`.

The production checksum comparison showed that all 31 files in upload 2 have matching hashes on the production server. Upload 1 had 28 files with different hashes. The tool reported `NO MATCH` for upload 2 because `.deployed` exists on the server but is not included in the archive. This is a deployment marker, not a missing application file.

**Conclusion: Upload 2, the CI-built artifact, is the one running on prod-api-01.**

## 2. Making the build reproducible

Before making changes, I ran `python build.py` twice. The resulting fingerprints were different:

- First build: `5853d1c319e0bb440828f642ab527f2ddd998187830962a25a48d0882c4197e7`
- Second build: `6047cb3b86f27b3c913e35773707c1b63e9b7d25986cb41f2d916da647a42167`

I identified several sources of variation in `build.py`, including the current timestamp, randomly generated build ID, file ordering, and tar archive modification times.

I made these changes:
- Replaced the randomly generated build ID with the release version.
- Replaced the changing build timestamp with a fixed timestamp.
- Sorted the collected file paths before staging them.
- Normalized tar archive member modification times to zero.

After the changes, I built the artifact twice again. Both builds produced the same SHA-256:

`3ec1170059e97810677b627a618d4cce11ed7b69677f8734d53b08eeed7e6304`

The artifact comparison tool reported `RESULT: IDENTICAL`.

## 3. Explanation

Upload 2 is the artifact running on prod-api-01 because all 31 files inside it have SHA-256 hashes matching the production server. Upload 1 does not match because 28 of its files have different hashes. The extra `.deployed` file on the server is a deployment marker, so it does not change this conclusion. The two original archives differed in their contents and metadata, including timestamps, file order, permissions, ownership information, and generated build information. I found that the build script used changing values such as the current time and a random build ID, which made identical source code produce different artifacts. I also sorted the file list and normalized archive modification times to remove additional sources of variation. After these changes, two consecutive builds on my machine produced exactly the same SHA-256 fingerprint. Reproducible builds matter because they allow developers and operators to verify that an artifact is the expected one and that the same source produces the same release.