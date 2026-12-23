# Progress log

A history log. Entries record what was checked when; later entries may supersede earlier ones. Current state is in [README.md](../README.md).

## September 29 to November 3: summary

- **Sept 29.** The N900 connected to the Mac over SSH (it needs `-o HostKeyAlgorithms=+ssh-rsa`). A photo transferred with matching MD5, and a fresh capture too. The phone clock read 2009 at first and was corrected later that day, so early photo dates are unreliable. 29 older N900 photos were copied into a private archive with checksums matching. A spaces-in-path bug broke SSH's `ControlPath`, so the fetch script avoids connection sharing. The fetch script now picks the photo that is not already in the inbox/archive instead of trusting dates. The cloud host was unavailable, so processing moved to the Mac.
- **Oct 20.** A local CLIP ViT-B/32 test ranked 603 portfolio photos for each of five queries. Milind reviewed the pairings and accepted them as a qualitative sample for the prototype, not a benchmark. The repository got its AI instructions and `scripts/check.sh`.
- **Oct 21.** The transfer and matching scripts moved into this repository with offline tests. A review-page bug (CSS braces in a Python format string) was found and fixed.
- **Oct 22 to 25.** `scripts/auto_pull.py` pulls passwordlessly when the phone is home (lock against overlap, three tries before "phone not home"). A launchd job ran it; `scripts/install_autopull.py` upgraded it to a check every 120 seconds. An external Pictures library, filed by ISO week and date, was added; all 132 originals were migrated and independently checksummed on Oct 25.
- **Oct 27 to 29.** A new phone photo copied into Pictures on its own. A 905-image personal pilot and a curated 205-image archive were compared (twelve queries; forty added images changed none of the leading matches). The transfer was hardened against odd filenames and now caches checksums. `scripts/daily_choice.py` was written, then tuned after Milind judged the first picks (dark photos lifted, a small penalty for dark ones, four checked clock fixes).
- **Nov 2.** A separate private print desk and an owner-only online inbox were built (they live outside this repository). The first daily pair printed on its own.

## November 4: daily pair and phone-to-paper

- The local arrival workflow checks the N900 every two minutes while the Mac is awake and logged in, imports photos, picks a daily image, matches an archive partner and queues two photo-only slips. Pairs were confirmed on paper Nov 2 and Nov 4. One pair per New York date, no old-day backlog.
- A Nov 4 pair was delayed because the N900 had dropped off Wi-Fi; reconnecting let it print. The cause of the dropout is unknown.
- iPhone Photos Share Sheet and native camera capture both reached paper through the owner desk.
- Human judgments of daily picks: 24 original examples (18 print, six skip) and five follow-up winners (four print, one skip). Not a general benchmark of memory value.
- The desk now also requires the iPhone to answer on home Wi-Fi before preparing a pair. This is not person identification.
- Verified all 205 active archive files and 1,444 previously imported images; nothing missing or changed.

## November 4: guest site scope

Milind defined three parts: the daily pair, the private owner desk, and a public QR guest site for class presentations and parties. The guest site is a separate surface that reuses the private inbox and the serialized print queue. Its code is not in this repository. It was first deployed with sending closed (that first ChatGPT Sites version was retired Nov 16; the guest site now lives at milindanand.com/memory-cam). A local ZIP preflight tool for a future Google Photos export was prepared; no whole-library export or import was started.

## November 4 (night): follow the Wi-Fi

- New `scripts/lan_find.py` finds a device by MAC address on the Mac's current network (ARP table, then one connect-only sweep of networks up to 1024 addresses). `auto_pull.py --mac` uses it and keeps checking the phone's SSH key under the original hostname (`transfer_photos.py --host-key-alias`).
- Verified live on a phone hotspot: the lookup found the phone and the printer, and a scheduled run logged `transfer ok`.

## November 7: presence check, model comparison

- The nightly pair missed Nov 6 because the home check needed the iPhone to answer a ping, and a sleeping iPhone ignores about half of them. The desk now counts the phone as home when its Wi-Fi hardware address answers.
- Compared CLIP ViT-B/32 (current), CLIP ViT-L/14 and SigLIP base on the 205-photo archive. Blind judging of 12 queries: 10, 9 and 10 rows liked. Same-event test on 143 photos: top-5 hit rates 0.67, 0.69 and 0.60. No clear winner, so CLIP ViT-B/32 stays (fastest).

## November 9: importer reliability

- Added an opt-in strict auto-pull result so callers that need a completed import can tell the phone was unavailable. The scheduled default still exits quietly when the phone is away.
- Phone checksums are refreshed for camera filenames dated today or yesterday, including overnight captures. An offline test replaced a photo without changing its listing and verified that both versions survived.

## November 11: decisions and larger model test

- The usual-plus-improbable daily pair was tested offline and rejected as too random; it never ran live. The Nov 9 overnight slip was confirmed on paper.
- Repeated the same-event test on 1,444 photos (1,095 queries). Top-five hit rates: CLIP ViT-B/32 0.28, CLIP ViT-L/14 0.28, SigLIP base 0.27, with overlapping 95% intervals and no paired-bootstrap gap bigger than luck. CLIP ViT-B/32 stays.
- All models scored far lower than on 205 photos (0.6 to 0.7): a bigger library has more look-alikes, so small-library numbers flatter every model.
- The 14 N900 photos dated 2012 were the previous owner's, not clock errors; removed Nov 11 with the owner's approval.

## November 28: phone launcher print fix

- The N900 "Print photo" app failed at home with "print failed" while the same script over SSH worked. The saved-printer-address file on the phone was root-owned, so the app (running as `user`) could not save a new address after the printer changed networks. Ownership fixed; the save is now non-fatal. The launcher then printed a slip on paper. Details in `n900/direct-print/README.md`.
- The home-screen launchers "Print latest" and "Pick to print" print directly from the phone (`n900/direct-print`).

## November 27 to December 2: daily pairs stop, then return

- Nov 27: a macOS update hid the network table from the desk's Python, so daily pairs stopped.
- Nov 29: auto-pull logged "phone not home" on every other run while the phone answered SSH. The lookup now tries 3 times, 10 s apart, before giving up (PR #9). 3 new tests fail on the old code; 85 repository tests pass. One live run logged `transfer ok`, then 17 of 17 scheduled runs over 40 minutes did too. The cause of the single misses is unknown.
- Nov 30: camera click sounds were silenced on the phone by a script that is not in this repository yet.
- Dec 1: fixed by falling back to the SSH-key scan, now shared in `scripts/lan_find.py` (PR #10, merged Dec 2). A daily pair fired at 21:03. 20 exhibition pairs (40 slips) were printed for the final show; guest printing and owner printing were both confirmed on paper.

## December 9: faster photo picker on the phone

- The N900 "Print photo" grid stuttered for close to a minute: it decoded every photo (about 200 ms each on the phone) to make its thumbnail. It now loads the gallery's own small copies with GTK's image loader: all 264 thumbnails in 2.1 s on the phone. A photo without a gallery copy still uses the old decode (tested, about 200 ms). Rotated photos were checked to show upright. The grid now hides while the photo prints.
- Observed on the phone: the new picker opened for 8 s with no errors. Not yet checked: scrolling by hand and a real print from this version.

## December 9: does the camera change the pick?

- 26 scenes Milind shot on both the N900 and his iPhone (owner-confirmed pairs; 14 with an iPhone photo, 12 with a frame from an iPhone video) went through the live nightly code: the `daily_choice.py` scene score and the archive match, CLIP ViT-B/32. Same-day photos and near copies were left out of the matches. Nothing was printed.
- 14 photo pairs: the N900 scored lower in 8, median difference -0.002, so no steady penalty. Single scenes moved by up to 0.04; on a real day the top two photos are 0.003 to 0.004 apart, so the camera alone can change the pick. The archive match was the same for both cameras in 6 of 14. The one very dark N900 shot lost the most.
- 12 video-frame pairs: the N900 scored higher in 11 and shared the match in 1. Weak evidence: a video frame is not a photo.
- Side finding: every match came from the larger personal library, never the curated 205-photo archive, and some were only days old.
- Limits: small sample (11 N900 photos, pairs share photos), one model, matches not judged by eye.

## December 23: two error-handling fixes

- `scripts/transfer_photos.py` records a failed photo in the receipt (`failed`), carries on with the rest and exits 1. If the connection is lost (ssh exit 255 or a timeout), it stops copying and records the remaining new photos as not attempted. Checked offline for both cases; not tried with the phone.
- `n900/direct-print/print_latest.py` no longer reports "print failed" when only the last-print time file cannot be written after a print. Not tried on the phone.
