# Case 002: Is this file really what its name says?

**Analyst:** Sri Shyam Srinivasakumar
**Date:** 28 December 2026
**System:** MacBook Pro, macOS, Terminal (zsh)
**Type:** Practice case. I used my own test files. This is not real evidence.

## 1. Question

Can a file hide what it really is by changing its name? How can an examiner find the real file type?

## 2. Evidence

| File | What it is | SHA-256 (original) |
| :-- | :-- | :-- |
| `document.pdf` | A one-page PDF, copied from my Case 001 files | `fa9ae8d3167cc3417c00123671a093845174fcc195109c491f62cae447253bce` |
| `picture.png` | A PNG test picture, 960 x 600 pixels, made for this practice | `2b4299885158569b7a9d2113f7887098e14fa955b9a2d1cd63ba5b34e9f1941e` |

Both files were hashed before any test. The PDF hash is the same as in Case 001, so it is the same file.

## 3. Steps

1. Made three folders: `Original`, `working-copy` and `notes`.
2. Put the 2 evidence files in `Original`.
3. Hashed the originals with `shasum -a 256 *` and saved the codes in `notes/hashes-original.txt`.
4. Copied both files into `working-copy`. All tests used only the copies.
5. Disguised the copies by renaming them: `picture.png` became `picture.txt`, and `document.pdf` became `document.jpg`.
6. Ran `file *` to ask the computer what each file really is.
7. Ran `xxd -l 8` on each file to read its first 8 bytes (the file signature).
8. Hashed the disguised copies again and compared them with the original codes.

## 4. Findings

**What the files really are**

| Disguised name | What the name says | What `file` says | First 8 bytes (hex) | Meaning |
| :-- | :-- | :-- | :-- | :-- |
| `picture.txt` | Text file | PNG image data, 960 x 600 | `89 50 4E 47 0D 0A 1A 0A` | `.PNG` |
| `document.jpg` | JPEG picture | PDF document, version 1.3, 1 page | `25 50 44 46 2D 31 2E 33` | `%PDF-1.3` |

**Hash check**

| Name | SHA-256 | State |
| :-- | :-- | :-- |
| `document.pdf` | `fa9ae8d3167cc3417c00123671a093845174fcc195109c491f62cae447253bce` | Original |
| `document.jpg` | `fa9ae8d3167cc3417c00123671a093845174fcc195109c491f62cae447253bce` | Disguised copy |
| `picture.png` | `2b4299885158569b7a9d2113f7887098e14fa955b9a2d1cd63ba5b34e9f1941e` | Original |
| `picture.txt` | `2b4299885158569b7a9d2113f7887098e14fa955b9a2d1cd63ba5b34e9f1941e` | Disguised copy |

Both pairs match exactly.

## 5. Conclusion

- A file name is only a label. It can be changed in seconds and it does not prove what is inside.
- The file signature (the first bytes) shows the real type. A PNG starts with `89 50 4E 47`. A PDF starts with `25 50 44 46`.
- Renaming does not change the content, so the SHA-256 hash stayed the same. The hash shows the file is the same. The signature shows what it is.
- This matters in real cases, because someone can rename a file to hide it.

## 6. Limits

- I used only 2 small files that I chose for practice.
- I only read the first 8 bytes of each file. Some formats share a signature (for example, Office files and ZIP files both start with `PK`), so a signature is a strong clue, not the final answer.
- I did not hash the `Original` folder a second time at the end. I only worked on the copies.
- I made one slip: I renamed the `working-copy` folder to `picture` by mistake for about 2 minutes, then renamed it back. The files inside were not changed, and the hash check afterwards matched.

## 7. Chain-of-custody log

| Date and time (about) | Action | Result |
| :-- | :-- | :-- |
| 27 Dec, 11:45 PM | Created the 3 folders (one folder name had a typo and I fixed it at about 11:47 PM) | Done |
| 27 Dec, by 11:59 PM | Put `document.pdf` in `Original` | Done |
| 28 Dec, 12:12 AM | Put `picture.png` in `Original` | Done |
| 28 Dec, 12:14 AM | Hashed both originals | 2 codes saved in `notes/hashes-original.txt` at about 12:16 AM |
| 28 Dec, 12:17 AM | Copied both files into `working-copy` | Done |
| 28 Dec, 12:20 AM | Renamed the copy `picture.png` to `picture.txt` | Done |
| 28 Dec, 12:20 AM | Folder `working-copy` was renamed to `picture` by mistake | Renamed back at about 12:22 AM, files not changed |
| 28 Dec, 12:23 AM | Renamed the copy `document.pdf` to `document.jpg` | Done |
| 28 Dec, 12:25 AM | Ran `file *` | Real types found |
| 28 Dec, 12:27 AM | Read first bytes with `xxd` and hashed the copies | Signatures read, hashes match |
| 28 Dec, 12:29 AM | Saved proof screenshot | `case002-proof.png` |
