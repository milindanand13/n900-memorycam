# Progress log

Only verified results are recorded here. Anything unconfirmed is marked as not yet verified.

## 2026-09-29: N900 connected, photos transferred

- **Hosting change.** The Oracle Cloud account is suspended and unavailable. Processing is planned on the Mac first; Gemma 4 26B is installed via Ollama, but Gemma inference and image analysis have not been verified. Qwen3.5 4B passed a short local text inference test. Replacement cloud hosting remains pending; this does not change the course's earlier cloud-node setup assignment.
- **SSH.** Mac → N900 login as root succeeded over a phone hotspot. The first attempt failed because the phone only offers `ssh-rsa` and `ssh-dss` host keys; adding `-o HostKeyAlgorithms=+ssh-rsa` fixed it. The phone runs BusyBox v1.10.2 on `armv7l`.
- **Existing photo transfer.** One photo was copied and its MD5 matched on both ends.
- **Fresh capture.** A new photo was taken on the N900 and transferred: 2576×1936 JPEG, MD5 matched.
- **Phone clock.** The N900 reported January 2009, so the first fresh photo's filename and EXIF date are wrong. The clock appears corrected after a later capture was named `20260929_001.jpg`. The evidence is that later filename; a new direct clock check remains pending. Earlier photo metadata remains unreliable.
- **Debugging with AI.** The first fresh-transfer attempt failed because a path with spaces broke SSH's `ControlPath` option. Codex switched to `ssh -S`, which fixed it.
- **Test archive.** 29 older N900 photos were copied into a private archive; every file's MD5 matched the phone's. They stay out of this repository.
- **Fetch script on the real phone.** The earlier version of `scripts/n900-fetch-photo.sh` connected to the N900 and transferred a photo with a matching checksum, but picked a 2012 photo as "newest" instead of the fresh one because the phone clock was wrong at that capture. The script now fetches the photo that isn't in the local inbox/archive, which was tested against a simulated phone and then verified on the real N900: it found the one new photo (`20260929_001.jpg`), transferred it and the checksums matched.

## 2026-09-29: repository review and documentation corrections

- Shell syntax and Git whitespace checks passed. Ten simulated transfer cases passed: one unknown photo, archive exclusion, paths with spaces, zero or multiple candidates, an explicit filename, checksum mismatch, an existing destination, a missing named photo, an unsafe filename, and an uppercase `.JPG` suffix. Failed transfers preserved existing files and removed temporary files. The simulation used the Mac's `/bin/sh`; this review did not reconnect to the N900.
- Setup now explains the first named transfer and the existing inbox/archive required for automatic selection. Clock and model status distinguish the recorded evidence from pending verification.

At this September 29 stage, Gemma inference, image analysis, matching, photo-pair layout, printing, and automatic upload were not yet verified. The dated entries below record later progress.

## 2026-10-20: visual-matching prototype accepted

- A local CLIP ViT-B/32 experiment ranked 603 unique archive images for each of five preselected N900 query photos. Matching used image features rather than captions, dates, filenames, or folders.
- Offline checks covered score ordering and normalization, invalid features, duplicate/query-copy exclusion, candidate coverage, finite scores, and unchanged source hashes. The photographs, model cache, and detailed comparison evidence remain private and are not part of this repository.
- Milind reviewed the five-query comparison and accepted the pairings as working for this prototype stage. This is qualitative acceptance of that sample, not a general benchmark, proof that CLIP beats a baseline, or a guarantee of a meaningful memory.
- Matching refinements are deferred. The next hardware milestone is two separate physical photo prints after a printer is available.

Still unverified: daily query selection, unattended transfer, a general matching benchmark, printable layout, physical printing, scheduling, and separate detection that Milind and the N900 are home.

## 2026-10-20: repository bootstrap and harness

- Public AI instructions now state the project, verified state, privacy constraints, next milestone, working loop, and limits without depending on files outside this repository.
- `scripts/check.sh` passed in the working repository and in a separate repository-only checkout. It checks required files, shell syntax, whitespace, and the public/private file boundary without photographs.
- An independent fresh AI session read only the public repository, ran the check, and accurately restated the project, completed work, constraints, next milestone, and verification limits after wording corrections.
- This repository check does not reconnect to the N900, rerun private CLIP inference, judge a pairing, or test a printer.

## 2026-10-21: transfer and matching code moved into this repository

- The batch transfer script and the CLIP matching script were developed outside this repository during October. Both now live here as `scripts/transfer_photos.py` and `scripts/match_archive.py`, with their core logic unchanged (two checks were split into small functions so they can be tested). Paths now point at this repository's ignored `private/` folder, the matching script needs `--query` and `--archive` instead of personal default paths, and the CLIP download is a one-time `--download-model` step.
- Added 13 offline tests in `tests/`, run by `scripts/check.sh`. They cover strict parsing of the phone's file list, never overwriting a photo with a reused name, skipping identical content, image-header checks, ranking order and normalisation, query-copy exclusion, repeatable tie order, rejection of broken features, duplicate counting, and refusing output outside `private/`. Two deliberately broken versions of the code (query copies not excluded; overwriting allowed) made the tests fail, so the tests do detect those faults.
- `scripts/check.sh` passed with all 13 tests. Argument checks were run by hand: a missing archive, output outside `private/`, an invalid host and an inbox outside `private/` are all refused before any work starts.
- Not verified since the move: a real transfer from the N900 and a full CLIP run on real photos with these repository versions. The October 9 transfer and October 20 matching results came from the earlier copies.

## 2026-10-21: repository matcher review-page fix

- Independent verification found that CLIP inference and ranking completed, but review-page generation failed because Python string formatting interpreted the CSS braces as replacement fields. The renderer now keeps the CSS literal, and a focused offline regression test covers the page content.
- `scripts/check.sh` passes with all 14 tests. A repository-version CLIP run against the 29-photo private archive completed with 29 eligible candidates, unchanged source/query hashes, a complete result file, eight preview images and a parsed `review.html` whose image references all resolve.
- This verifies the repository matcher on that private archive. It does not establish a general matching benchmark or new qualitative acceptance. A live N900 transfer with the repository copy and physical printing remain unverified.

## 2026-10-22: passwordless pull when the phone is home

- Added `scripts/auto_pull.py` and a `--key` option on `scripts/transfer_photos.py`. The pull checks that the phone answers on SSH, logs `phone not home` and exits 0 if it does not, otherwise runs the existing checked copy with a dedicated passwordless key. A lock stops overlapping runs.
- Six new offline tests (not home, home, failed transfer, refused arguments or crash, active lock, reachability check); `scripts/check.sh` passes with 20 tests. Disabling the not-home check made a test fail.
- Checked on the real phone over home Wi-Fi with no password and no open connection: the run found 73 images, 73 already present, 0 copied, exit 0; an unreachable host logged `phone not home`, exit 0; a single photo fetched with the key matched the local copy's MD5. The same day a password-session run of `transfer_photos.py` copied 17 new photos with matching checksums.
- Not verified at this point: a scheduled run, a key-only run that copies new photos, behaviour if the phone's address changes, presence of Milind, and the nightly time. The follow-up below covers the scheduler.
- Follow-up, same day: a job started by macOS launchd ran the pull end to end with the key ("transfer ok"), but its first run logged "phone not home" although the phone was reachable seconds later, probably a phone in Wi-Fi power saving missing the first try. The home check now tries three times, ten seconds apart (one new test).
- A nightly launchd job with two retries is now installed on the author's Mac. Two manual launchd runs were observed; the first real overnight run, the Mac waking for it, and the phone staying on Wi-Fi overnight are NOT CHECKED.

## 2026-10-25: arrival-polling upgrade prepared

- Read the installed launchd job and private logs. An Oct 22 manually triggered launchd run copied five new photos with verified checksums. The Oct 23 unattended overnight run completed with 78 images already present and zero new copies. Later overnight attempts logged the phone unavailable. The job is still installed with only three nightly slots.
- Added `scripts/install_autopull.py` to extend that existing job with a 120-second interval and a login check, retaining its connection settings and nightly slots. It wraps each run in macOS `caffeinate -i` to prevent idle sleep during the check/transfer. Private previews and previous configurations stay outside Git.
- Offline checks cover configuration preservation, repeat installation, refusing the wrong job/too-frequent checks, not interrupting active transfers, restoring the original job after a load failure, and leaving the loaded schedule untouched on a write refusal. The full repository check passes with 26 tests.
- Activation was attempted but the session could not write to the user's LaunchAgents folder (`Operation not permitted`). The installed nightly configuration was left unchanged. The upgrade is prepared, NOT ACTIVE. Run the installer in the user's Terminal to activate it.
- The phone hostname did not resolve during this session. No live transfer, reconnect-arrival test, new unattended photo copy, changed-address test, person-presence detection or printing was verified. The unrelated local matcher edit was preserved. No commit or push.

## 2026-10-25: external photo-library migration prepared

- A subsequent readback confirms the two-minute launchd job is installed and loaded. A new transfer receipt records 98 phone images, 20 newly copied; all 98 saved files were independently rechecked against its checksums and sizes. Whether this particular run followed a deliberate Wi-Fi reconnect was not observed.
- At the author's request, added an external Pictures library organized by ISO week then camera-filename date, with an explicit unverified-date folder for the phone's bad clock. `organize_photos.py` copies and SHA-256-verifies every source before replacing old photo paths with compatibility links, and switches future batch/automatic transfers only after migration. It preserves non-photo files, prevents overwrites, uses the automatic-pull lock, and is safe to rerun.
- The real local inventory contains 132 distinct Nokia photos across the project's camera inbox/archive and an existing Pictures folder: 68 with usable recorded dates, 64 with unreliable dates. Migration was attempted but Pictures writes were denied. No original was moved or replaced and the external-library configuration is not active. A private migration plan was saved; run the organizer in the user's Terminal to finish.
- `scripts/check.sh` passes with 35 tests, including copy-corruption rejection, date/week boundaries, folder-escape refusal, collisions, migration locking, source-path preservation and an end-to-end synthetic transfer that skips migrated content and does not duplicate files on repeat runs. The scheduled job's actual access to Pictures and real external transfer remain unverified. No commit or push; the existing unrelated matcher edit was preserved.

## 2026-10-25: Pictures migration completed

- The author ran the organizer successfully. Independently checked all 132 external originals against their SHA-256 values and sizes, and all 132 compatibility links against their intended destinations. 68 photos use week/date folders and 64 retain unverified dates in their own folder. The external-library setting is active.
- A subsequent automatic job completed with all 98 phone photos already present in the external library and no duplicate downloads. The installed job remains on a 120-second interval with exit code 0. Actual copying of a new photo into Pictures by the scheduled job and a deliberate reconnect test remain unobserved. No code change or new test run was needed for this read-only verification.


## 2026-10-28: automatic import and archive comparison status

- A genuinely new phone photograph was automatically copied into the configured Pictures library on October 27. Its receipt checksum and size were independently checked; later scheduled receipts found it already present. No manual trigger was used for that verification. This establishes automatic import, not controlled reconnect behaviour or exact arrival latency; the Mac must be awake.
- A 905-image personal pilot used twelve supplied queries and the existing local CLIP model. Milind qualitatively accepted the reviewed pairings. Separately, six choices on an earlier local A/B sheet preferred CLIP over random. Those are distinct evidence and do not establish a Google Photos A/B rate or general benchmark.
- A first larger sample prompted an archive-direction correction: everyday photographs should recall past places, activities and people with visible context. A manually curated 165-image pool was expanded by forty eligible images to 205. Two images were excluded before ranking; originals were preserved. Same twelve queries/model; all twelve leading matches stayed unchanged. Old scores reproduced within 1e-7 and integrity checks passed. This does not demonstrate improved leading retrieval. New curated pairings remain unreviewed; no identities or emotional value inferred.
- Daily selection remains unimplemented, and the matcher requires a supplied photo. Printer not ordered as last reported; physical printing, the nightly ritual and separate person-presence checks remain unverified. Next archive step is human review. This update changes local documentation only; no new inference, download, implementation, commit or push. Private images, pairings and source records remain outside the public repository.

## 2026-10-28: audit fixes to the transfer

- Audit found two ways the two-minute check could fail or waste effort. (1) One phone file with an unusual name made the whole run fail; such files are now skipped and reported. (2) Each check made the phone checksum every photo and the Mac rehash the whole library; both sides now remember checksums (name, size and date on the phone; size and modified time on the Mac), and a check with nothing new writes no receipt.
- Added tests for the skip, the remembered checksums, the fallback to the old full checksum when the phone's listing is not understood, and a corrupted download leaving no photo. `scripts/check.sh` passes with 44 tests.
- NOT verified on the real phone: the phone was unreachable. The first live run rebuilds the phone cache with one full checksum pass; check `private/auto-pull.log` and the next receipt.

## 2026-10-28: daily photo choice written

- Added `scripts/daily_choice.py` and `tests/test_daily_choice.py`. Rule: that day's photos by camera-filename date; drop too dark, too blurry or near-copy shots; pick the most scene-like by a CLIP prompt score. All-unusable days still use the best photo. A day with no photo uses the best usable older library photo that was never chosen; `--record` keeps a ledger so no photo repeats and a repeated run returns the same photo. Dry-run prints candidates and saves nothing.
- `scripts/check.sh` passes with 57 tests, offline with synthetic data. Removing the all-unusable fallback made the new tests fail. A dry run on three real dates (13 photos, one dark photo, no photo) ran with the local model and cached features.
- NOT verified: that the chosen photos are good ones (no one has judged them), the tuning of the blur, brightness and near-copy limits and the scene prompts, the `--record` ledger on a real night, and any scheduled or unattended run. Nothing was printed.

## 2026-10-29: daily photo choice tuned after review

- Milind judged the first picks: one was a tight close-up, one too dark. Dark photos are now lifted before CLIP scores them, a dark photo loses up to 0.03 score (none at mean grey 70 or above), and the hard too-dark cutoff fell from 15 to 8. A small `CLOCK_FIXES` list in `scripts/daily_choice.py` lets four checked wrong-clock filename dates count as their real day without moving any file.
- `scripts/check.sh` passes with 64 tests; switching each new rule off makes its test fail. Real dry runs: three days unchanged, and the first no-photo stand-in changed from a dark night photo to a lit group photo.
- NOT done: the close-up problem (a tight crop of a few people still scores well; a penalty is on hold), any judgement of the picks beyond these, the `--record` ledger on a real night, and any unattended run. Nothing was printed.


## 2026-11-02: separate manual printing desk and private phone inbox

- Built a separate local printing draft with a dark workspace and white receipt, immediate owner-only random Nokia/personal printing, upload/camera inputs, manual caption/date and thermal preview. It reuses the tuned photo preparation, density, cut and cooldown. The nightly selector, matcher and transfer service were unchanged.
- Recovered the exact earlier crossed-photo exclusions and applied content checks across scan, random selection, preview, upload and queued jobs. Originals were preserved. No blanket old-date or unknown-date deletion.
- Owner archives, thumbnails, random images, pairing data and queue are protected on the server. Visitors can prepare only their own session's photo; public printing remains disabled and printer ownership for public release is undecided.
- Deployed a separate owner-private authenticated inbox with durable image storage. Deliberately shared phone photos can wait while the Mac is unavailable. A login service starts the Mac desk; local jobs survive restart. Failures before printer commands retry, while possible partial output pauses and never replays automatically.
- 22 desk tests and six inbox tests pass. A live hosted synthetic image persisted without a connected consumer, imported once into an isolated preview-only worker and was removed after a final acknowledgement. No physical print was generated by that test. Dark layout checks passed at desktop, tablet and phone widths.
- Signed credential-free Share Sheet template prepared. Installed iPhone execution, camera capture, paper appearance, physical Mac power-off/login and the full nightly two-slip ritual remain unverified. No photo, credential, private host address or desk runtime file is included in this public repository.


## 2026-11-04: daily pair and phone-to-paper verified

- The separate local arrival workflow is enabled. It checks N900 SSH reachability every two minutes while the Mac is awake/logged in, imports photos, chooses a daily image or unused older stand-in and matches an archive partner. Two separate photo-only slips were physically confirmed November 2 and November 4. One pair is reserved per New York date, with no old-day backlog.
- A November 4 pair was delayed because the N900 had dropped off Wi-Fi. Reconnection allowed the normal pair to print. The dropout cause is unresolved; reachability remains a device-presence proxy, not proof that a person is home. Controlled sleep/wake and arrival timing are not verified.
- Real iPhone Photos Share Sheet submission reached paper, including a queued job printing after the Mac returned home. Credential rotation was completed, old access rejected and replacement phone access verified. Owner-only access preserved.
- Native iPhone camera capture and upload were verified, followed by exactly one new camera print job marked sent and owner-confirmed physical output. The browser initially offered visitor preview; owner pairing enabled printing. Opening the pairing link cleared the selection, requiring a new capture. Mirroring pointer automation remains unreliable; owner taps completed the test.
- Human judgments cover the original 24 examples (18 print, six skip) and five followup winners (four print, one underexposed skip). An offline replay exposed remaining unsuitable selections. Live selection rules were not changed; these judgments are not a general benchmark of memory value.
- Latest private software evidence records 30 desk tests, seven inbox tests and JavaScript request-flow/syntax checks. Reliability fixes cover stale pair reservations, terminal image cleanup retries, random-photo date overrides and shortcut URL/result bindings. These private suites were not rerun for this documentation update.
- This update publishes documentation only. Private photos, host addresses, credentials, runtime data, website and unpublished implementation commits are excluded. Remaining: controlled sleep/arrival and power-off/login checks, selection quality, full-library coverage, person detection and final demonstration documentation. Public visitor printing is not enabled.


## 2026-11-04: active-code audit and iPhone home check

- Audited the active desk, private inbox, shortcut, queue, daily reservation, transfer/library and matching paths for the single-owner prototype. Reproduced and fixed two defects locally: losing a status response after successful submission could create a duplicate request on retry; an unexpected inbox response without a job ID could stop the worker. Both fixes have regressions that fail on the earlier code.
- Fresh checks pass: 33 private Python desk tests, nine JavaScript/inbox tests, and 64 local core tests. The unpublished local core branch has additional checks beyond the public checkout. No physical test print was submitted.
- Added a second device-presence gate at the owner's request: the iPhone must respond on home Wi-Fi and match its saved network identity before daily preparation and reservation. Locked-phone response with Mirroring closed was observed. A controlled Wi-Fi off/on check returned absent then present, with no additional print. A sleeping or readdressed phone may defer printing. This is not person identification.
- Verified all 205 active archive files and 1,444 distinct previously imported images; no missing or changed records. Only 205 imports participate in the active curated archive. Eventual goal is the entire Google Photos collection via a private export/import path; no whole-library export or expansion was performed.
- Mirroring's black camera preview is a documented Apple limitation. Coordinate taps still fail in the automation layer after rebinding and authentication; internal cause unresolved. No account/security reset was performed. Implementation, private identities and audit evidence remain local.


## November 4: three-part scope and guest website build

Milind defined three parts: daily N900/archive journaling pair (core thesis), private owner print desk, and a polished public QR guest note/library/camera website for class presentations and parties. Chose a separate guest surface with the existing private inbox and serialized queue. This supersedes earlier uncertainty about whether guests may send to the owner's printer.

Built a dedicated guest-site package outside this public checkout. Twelve isolated tests pass; Worker build and artifact validation pass; final three-width Taste inspection has zero failures and three documented warnings. Task-specific Taste authorization and saved Chrome design references are recorded in the guest package. Native guest phone capture, live guest-to-paper delivery, QR scans and destination-network rehearsal remain unverified. No live print, private owner service change or public implementation upload in this docs update. See [the project plan](project-plan.md).


## November 4: consolidated next work

Consolidated the guest-site and active-code work into one plan. A focused guest release review found no new blocker; all twelve isolated guest checks, build and artifact validation pass. A separate local ZIP preflight tool now inventories export metadata without extraction or account access. Synthetic checks cover multipart counts, byte totals, unsafe paths, symlinks, encrypted records and malformed archives, and verify that member payloads are never opened. No whole-library export or import has started. Archive caching must be adapted before expanding active matching. Guest paper acceptance and controlled sleep/arrival remain owner-present checks.

The guest build was subsequently deployed, and the owner explicitly approved public access. Anonymous landing and event-status checks pass with sending closed: [Memorycam guest site](https://memorycam-guestbook.milind-anand.chatgpt.site). Guest-route physical acceptance remains open. The eventual preferred address is milindanand.com/memorycam; no domain routing was changed.

## November 4 (night): follow the Wi-Fi
- New `scripts/lan_find.py`: finds a device by MAC address on the Mac's current network (ARP table, then one connect-only sweep of networks up to 1024 addresses). `auto_pull.py --mac` uses it and keeps checking the phone's SSH key under the original hostname (`transfer_photos.py --host-key-alias`). 74 repository tests pass (7 new).
- Verified live on a phone hotspot: the lookup found the phone and the printer, and a scheduled auto_pull run logged `transfer ok`. Not yet verified on a third network.

## November 7: presence check, model comparison
- The nightly pair missed Nov 6 because the home check needed the iPhone to answer a ping, and a sleeping iPhone ignores about half of them. The private desk now counts the phone as home when its Wi-Fi hardware address answers on the network. Not yet seen on a real night.
- Compared CLIP ViT-B/32 (current), CLIP ViT-L/14 and SigLIP base on the 205-photo archive. Blind judging of 12 queries: 10, 9 and 10 rows liked. Automatic same-event test on 143 photos: top-5 hit rates 0.67, 0.69 and 0.60. No clear winner, so CLIP ViT-B/32 stays (fastest).

## November 9: importer reliability

- Added an opt-in strict auto-pull result so callers that require a completed import can distinguish an unavailable phone. The scheduled default still exits quietly when the phone is away.
- Refresh phone checksums for camera filenames dated today or yesterday, including overnight captures. An offline test replaced a photo without changing its listing and verified that both versions survived. The public repository checks passed (76 tests). No live phone run or service change.

## November 11: decisions
- The usual-plus-improbable daily pair was tested offline and rejected as too random. It never ran live; the daily output stays the usual pair only.
- The Nov 9 overnight slip was confirmed on paper.
- Next: a real guest-site print test (Nov 12), a larger-sample model comparison, a test of whether the N900 camera changes what CLIP finds memorable, and the V2 direction (text and journaling prompts alongside photos, concept work, hosting).

## November 11: larger model test
- Repeated the same-event test on 1,444 photos (1,095 queries) for CLIP ViT-B/32, CLIP ViT-L/14 and SigLIP base. Top-five hit rates 0.28, 0.28 and 0.27 with overlapping 95% intervals; a paired bootstrap found no gap bigger than luck. CLIP ViT-B/32 stays (fastest).
- All models scored far lower than on 205 photos (0.6 to 0.7): a bigger library has more look-alikes, so small-library numbers flatter every model. Next: judge 40 blind disagreement rows by eye.
- The 14 N900 photos dated 2012 are real Cape Town photos from before this N900's current use, not clock errors. They stay excluded; the date and season score stays off.

## November 28: phone launcher print fix
- The N900 "Print photo" app failed at home with "print failed" while the same script over SSH worked. The saved-printer-address file on the phone was root-owned, so the app (running as `user`) could not save the new address after the printer changed networks. Ownership fixed; the save is now non-fatal. The launcher printed a slip on paper afterwards. Details in `n900/direct-print/README.md`.

## November 29: auto-pull retries a missed lookup
- At home the scheduled auto-pull logged "phone not home" on every other run (Nov 29, 17:57 to 18:06 UTC) while the phone answered SSH. macOS hides the ARP table from the job's Python, so each run relied on one SSH-key scan; a miss fell back to a hostname the home router never resolves. The lookup now tries 3 times, 10 s apart, before giving up, and the log says "after 3 network lookups". 3 new tests fail on the old code; 85 repository tests pass. One live run logged `transfer ok`, then 17 of 17 scheduled runs over 40 minutes did too (runs had also been clean for 15 minutes before the change, so this does not prove the fix). The cause of the single misses is unknown (the phone answered in under 1 s in 45 probes); long blocks of misses may be real absences or the open Wi-Fi dropout.
