# n900-memorycam

A Nokia N900 is a deliberate daily camera for a reflective journal. When the N900 is on the home network, a Mac pulls its photos, picks one from the day, and uses CLIP to find an older photo from my personal archive that looks related. A thermal printer prints the two as separate slips. There is no generated caption or question: the two images are the prompt.

Built for *Small Linux Devices, Large Language Models* (Parsons, Fall 2026). Final presentation: December 9, 2026.

## Status (December 2, 2026)

| Part | State |
| --- | --- |
| Daily pair | Running since Nov 2 (first pair printed on its own). A macOS update on Nov 27 stopped it; fixed Dec 1 with an SSH-key network scan, now `scripts/lan_find.py` (PR #10). Auto-pull retries the phone lookup before calling it not home (PR #9) |
| Printing from the phone | N900 launchers in `n900/direct-print` print directly from the phone; `n900/print-via-mac` is the older Mac-assisted version |
| Private owner desk | Prints a shared phone photo, an archive photo or a camera capture. Runs only on the Mac; not in this repository |
| Guest site | milindanand.com/memory-cam. Guests send a note or photo to the printer; its code is not in this repository |
| Exhibition | 20 pairs (40 slips) printed Dec 1 for the final show; guest and owner printing both confirmed on paper |
| Matching | CLIP ViT-B/32 stays. CLIP ViT-L/14 and SigLIP base were no better on 1,444 photos |
| Camera test | Same scene shot on the N900 and an iPhone (14 pairs): no steady score penalty for the N900, but the archive match changed in 8 of 14 (Dec 9) |

Limits: the Mac must be awake and logged in; N900 reachability stands in for "I am home" and is not person detection; the picks are judged by eye, not benchmarked. A high CLIP score means two images look alike, not that the pair means anything. History: [docs/progress.md](docs/progress.md).

## Checks

```bash
scripts/check.sh
```

Needs only Python 3 and NumPy (`python3 -m pip install numpy`). It checks required files, shell and Python syntax, whitespace, that no private folder or photo is tracked, and runs the 85 offline tests (`python3 -m unittest discover -s tests`). It does not touch the N900, run CLIP on real photos or test a printer.

## Setup

You need a Mac, a Nokia N900 with a root shell and OpenSSH, and both on the same network. Replace `PHONE_IP` with the phone's address.

1. On the N900, install **OpenSSH client and server** from the Application Manager and set a root password. If the catalogue is missing, add `http://maemo.viniciuspaes.com/extras/` (distribution `fremantle`, components `free non-free`).
2. Test the connection. The N900's old SSH server needs one legacy option:
   ```bash
   ssh -o HostKeyAlgorithms=+ssh-rsa root@PHONE_IP
   ```
3. Fetch one named photo into `private/inbox/` (git-ignored; an existing file is never overwritten):
   ```bash
   N900_HOST="PHONE_IP" scripts/n900-fetch-photo.sh 20260929_001.jpg
   ```
   With no filename it transfers only when exactly one phone photo is missing from the inbox and archive (set `MEMORYCAM_INBOX` and `MEMORYCAM_ARCHIVE` if they live elsewhere).

### Copy all new photos

`scripts/transfer_photos.py` copies every phone photo not already in the library, compared by content. Open the SSH connection yourself so the password is typed only in your terminal:

```bash
mkdir -p private/ssh-session && chmod 700 private/ssh-session
ssh -M -S private/ssh-session/control -fN -o HostKeyAlgorithms=+ssh-rsa root@PHONE_IP
python3 scripts/transfer_photos.py --host PHONE_IP
ssh -S private/ssh-session/control -O exit root@PHONE_IP
```

Each photo is checked against the phone's MD5 and its JPEG/PNG header. Nothing is overwritten and nothing is deleted from the phone. Odd filenames are skipped and listed. Receipts go to `private/transfers/`; checksums are cached in `private/md5-cache.json` (delete it to force a full recheck).

### File photos by week and date

`python3 scripts/organize_photos.py` moves Nokia photos into `~/Pictures/Personal/Nokia-N900/` (ISO week folders above daily folders), verifying SHA-256 before replacing old files with links. Dates come from the camera filename. Photos with untrusted dates go under `Date-unverified/`; if the phone clock resets, put the real dates in `CLOCK_FIXES` in `scripts/photo_library.py` and run `organize_photos.py --refile`. Later transfers use the same layout. Use `--library /absolute/path` for another folder outside the repository.

### Pull automatically when the phone is home

`scripts/auto_pull.py` is for a scheduler. If the phone does not answer on SSH it logs `phone not home` and exits 0 (`--strict` exits 3 instead). Otherwise it runs the checked copy with a dedicated passwordless key; one run at a time. Set up the key once:

```sh
ssh-keygen -t rsa -b 3072 -N "" -f ~/.ssh/n900_memorycam
ssh -o HostKeyAlgorithms=+ssh-rsa root@PHONE 'mkdir -p /root/.ssh && cat >> /root/.ssh/authorized_keys && chmod 700 /root/.ssh && chmod 600 /root/.ssh/authorized_keys' < ~/.ssh/n900_memorycam.pub
python3 scripts/auto_pull.py --host PHONE --key ~/.ssh/n900_memorycam
```

The key has no passphrase: keep it on this Mac only. Add `--mac PHONE_WIFI_MAC` to find the phone by hardware address on whatever network the Mac is on; `scripts/lan_find.py MAC PORT` does that lookup alone (networks of 1024 addresses or fewer). Each run adds a line to `private/auto-pull.log`.

To check every 120 seconds instead of nightly, run `python3 scripts/install_autopull.py` from the repository root. It extends an existing macOS launchd job named `com.milind.memorycam.autopull`, saves the old configuration in `private/autopull-setup/`, and restores it if the new job fails to load (`--prepare-only` changes nothing live). The Mac must be on, logged in and awake; a sleeping laptop is not a reliable receiver.

### Find matches in your archive

```bash
python3 -m pip install -r requirements.txt
python3 scripts/match_archive.py --download-model \
  --query private/inbox/20261009_017.jpg --archive /path/to/older/photos
```

The first run downloads CLIP (about 600 MB) into `private/models/`; later runs work offline. The archive is read in place and searched recursively. Results go to `private/matches/`: `result.json` has the ranking and `review.html` shows the closest six matches and one random pick. Features are cached in `private/features/`. Only exact duplicates are removed, so near-identical frames can both rank high.

### Choose the day's photo

```bash
python3 scripts/daily_choice.py --date 2026-10-24
```

A dry run that prints the chosen photo and every candidate. It keeps that day's photos by camera filename, drops near-black, too blurry or near-copy shots, and picks the one CLIP scores as most scene-like. On a day with no photo, it uses the best older photo never chosen. `--record` logs the choice in `private/daily-choice.json` so a photo is never chosen twice. It needs the CLIP tokenizer files in `private/models/clip-tokenizer/`. Its thresholds are untuned first guesses.

## Print from the N900

`n900/direct-print/` has launchers that print the newest photo, or one you pick, straight from the phone; see its README to install. `n900/print-via-mac/` marks the newest photo and lets the Mac print desk print it on its next check.

## Known behaviour

- The N900's clock read 2009 at first; early filenames and dates are unreliable. 14 photos dated 2012 came from the phone's previous owner and were removed (Nov 11).
- Modern macOS SSH refuses the N900's host key without `HostKeyAlgorithms=+ssh-rsa`.
- `scripts/n900-fetch-photo.sh` uses macOS's `md5`, so it runs on macOS only.

## Privacy

Personal photos never go in Git. They live in the configured Pictures library; model caches, receipts and private configuration stay under git-ignored `private/`.

## AI co-authorship

Co-authored with AI models, as the course requires. Models and roles are in [ATTRIBUTION.md](ATTRIBUTION.md): GPT-6.1 Sol and GPT-6 (OpenAI Codex), Claude Opus 5.5 and Claude Sonnet 5.5 (Claude Code), and CLIP ViT-B/32 (local).

## License

[MIT](LICENSE). Chosen because this is a learning project and the course's own materials use MIT too.
