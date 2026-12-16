# Brick & Botany: cozy classroom revision — testing and sources

Cozy classroom revision prepared December 12, 2026 for the December 17 fifth-grade premiere. This update follows the clarified request for higher desks and stools, lush plants, and interesting grey brick wallpaper in a warm classroom setting.

## Testing result

All 20 focused static checks passed on the final cozy player. The new artwork, content-security policy, identifiers, guide links, and embedded-media parity were checked. All 36 sampled solid-color pairs passed; active text is at least 4.52:1, and the drag symbol is 3.50:1.

The application JavaScript is byte-for-byte identical to the validated baseline. Its earlier 39 of 39 simulated state checks are retained as baseline evidence in `Technical_Checks/baseline_state_results.json`. They were not rerun for this artwork-and-style revision. The three supplied synthetic videos exactly match the originals that previously decoded fully with FFmpeg; media decoding was not repeated.

The new PNG was visually inspected and validated at 1586 × 992 pixels. Both player HTML files contain the exact image bytes, so there is no separate image request.

### Remaining rehearsal

Live browser rendering, native fullscreen, browser video decoding, audible speaker output, and macOS/Safari remain unverified in this environment. Static color measurements do not establish legibility over every image pixel or on the classroom display. Rehearse on the intended Mac, display, and speakers.

## Screening features retained

- Both website entry points, `index.html` and `Poetry_Film_Player.html`, are identical self-contained players.
- The prominent **Start here** button opens an in-page guide. Opening it pauses a playing film or preview while preserving queue and position; closing does not resume automatically.
- The full printable Start Here guide and original PDFs open in separate tabs. Return to the existing player tab to keep its queue.
- **Try 3 demo films** loads the three embedded synthetic films into an empty queue. No file picker or network request is needed. Playback waits for the teacher.
- The demo queue is labelled. Both directions of sample/classroom mixing are blocked until the current demo queue is explicitly cleared.
- The cozy classroom artwork is embedded directly. Its grey brick wallpaper, higher wooden desks and stools, books, lamp light, and three plants follow the revised visual direction.
- No student films are included or uploaded. The optional hosted page must load initially over the internet; the downloaded HTML embeds everything needed for the player and demos.


These are two distinct checks:

- **Application state:** Node VM executed the actual inline player script with explicit DOM and media-event doubles. This checks control logic and cleanup; it does not emulate all browser behavior.
- **Synthetic media:** FFmpeg decoded the complete video/audio streams. This validates the fixtures, not a browser's codecs or the classroom's sound.

### Remaining rehearsal

Live browser rendering, actual file-picker/drag behavior, native media playback, browser fullscreen transitions, audible output, macOS/Safari, and the classroom display/speakers remain unverified. No runnable Chromium binary was available. The supported preview browser denied local `file:` URLs; that restriction was respected. No local-server or alternate-browser workaround was used. Do the included rehearsal on the intended Mac and school-approved browser before Thursday.

## Earlier programmatic state checks on the unchanged script

- PASS: Startup: no queue, holding mode, play/preview disabled
- PASS: Add three media fixtures: natural order, metadata, labels
- PASS: Duplicate and unsupported files do not create extra queue entries
- PASS: Corrupt metadata produces recoverable error without blocking usable files
- PASS: Reorder retains selected and actively playing file identity
- PASS: Queue buttons have labels; move and selection delegation work
- PASS: Audio preview pauses main playback, stops at end, and keeps holding screen
- PASS: Starting main playback stops preview; later selection stops preview
- PASS: Hold and Pause & Notice preserve playhead; resume returns to film
- PASS: End transition marks shown and selects next without autoplay
- PASS: Optional appreciation after ending and last-film end/replay state
- PASS: Active removal detaches before URL revocation; current queue continues
- PASS: Clear queue releases all URLs and resets controls
- PASS: Filename markup remains literal text and does not enter audience labels
- PASS: Simulated media play error gives recovery path and next-film access
- PASS: Simulated gesture denial is retryable without marking film corrupt
- PASS: Presentation fallback state and Escape exit without Fullscreen API
- PASS: No network/storage APIs used through selection, preview, playback, cleanup
- PASS: Space after clicking audience Hold resumes current film
- PASS: Space after main-view Hold follows announced resume instruction
- PASS: Teacher Resume control continues from paused position
- PASS: Presentation makes background inert and restores it on exit
- PASS: Exit presentation pauses active film while preserving position
- PASS: Metadata timeout becomes unverified and permits explicit rehearsal
- PASS: Removing during pending metadata cancels probe and revokes URL
- PASS: Metadata rerender preserves focused queue control
- PASS: Start here opens and closes a guide from the player
- PASS: Start here pauses a running film and preserves queue, selection, and playhead
- PASS: Start here stops an audio preview without removing selected files
- PASS: One click loads three synthetic demo Files without autoplay
- PASS: Guide demo button loads the same local synthetic films
- PASS: Repeated demo activation neither duplicates nor erases the queue
- PASS: Demos cannot replace or mix into an existing classroom-film queue
- PASS: Demo films can reorder, preview, play, remove, clear, and load again
- PASS: Original Choose films control still opens picker and accepts local files
- PASS: Embedded demo File bytes exactly match the tested synthetic originals
- PASS: Demo session clearly labels queue and protects against classroom-file mixing
- PASS: Clearing rehearsal restores the real film picker and removes demo state
- PASS: A demo decoding error gives a retryable message without creating a broken queue

## Static privacy and packaging checks

- All player artwork, CSS, JavaScript, and the three synthetic demo movies are embedded in one HTML file.
- No automatically requested external assets, uploads, telemetry, remote fonts, or libraries. Guide and original-material links navigate only when chosen.
- No fetch, XHR, WebSocket, sendBeacon, localStorage, sessionStorage, IndexedDB, cookies, camera, microphone, screen capture, or recording calls.
- No student-information or appreciation-response form. Filenames appear only in the teacher queue/inspector; audience labels use film numbers.
- Content security policy blocks connections, forms, frames, workers, and embedded objects; media is restricted to local blob URLs.
- Filename strings use textContent rather than HTML insertion.
- Classroom films are read only when selected or dropped into the page. They are not uploaded or embedded in the HTML. Only the three supplied synthetic demos are embedded.
- Queue references last only while the tab is open; closing or refreshing clears them. Original movies remain untouched.
- The browser/operating system may maintain its own recent-file information; those settings are outside this page.
- Original classroom PDFs were copied byte for byte. No appreciation cards were recreated.
- This update was prepared locally. No repository writes, deployments, or messages were performed.

## Synthetic movies

| File | Picture | Audio | Duration |
| --- | --- | --- | --- |
| 01_Demo_Landscape_With_Tone.mp4 | 960 x 540, moving marker | Soft 440 Hz tone, AAC stereo | 8 seconds |
| 02_Demo_Portrait_With_Tone.mp4 | 540 x 960, moving marker | Soft 660 Hz tone, AAC stereo | 8 seconds |
| 03_Demo_Quiet_Film.mp4 | 960 x 540, moving marker | No audio stream | 8 seconds |

All video streams are H.264 Baseline / yuv420p with MP4 fast-start metadata. Every clip is visibly labeled as synthetic. They contain only generated type, shapes, motion, and test tones; no children, recordings, or student work.

## Existing materials and design

The backdrop was revised with built-in image generation into a cozy classroom. The original PNG and full editing prompt are in `Artwork`. `DESIGN_NOTES.md` records the choices. The Conservatory references below document the original player framework.

- `Existing_Materials/iMovie_Studio_Filmmaker_Edition.pdf`: page 7 for listening and sound balance; page 8 for exporting and the teacher's sharing handoff. Unchanged original.
- `Existing_Materials/Poetry_Appreciation_Print_Set.pdf`: page 2 for the December 17 film cards; page 3 for A moment that stayed; page 4 for the optional filmmaker reflection. Unchanged version 2 of the completed set.
- [Fifth Grade Conservatory](https://github.com/tanyaclarepearson-droid/fifth-grade-conservatory/blob/main/site/index.html): existing warm-paper, forest-green, brass, serif design and conservatory artwork. Read-only source access.
- Source index blob: `45e619e706b7bc13403ea8b3f2b5df47149577b6`.
- Source conservatory.css blob: `8b26f603fa51184a32beac55d25a216f67d8dfda`.
- Source arrival-conservatory.webp blob: `3728db4fb7fe73d87d738a16b257f72198d0aa05`.

## Official workflow sources

Checked December 12, 2026. The player does not load these URLs; they are documentation references.

1. [MVSD Tech in Education](https://www.mvschools.org/tech). Lists Google Workspace, managed K-5 iPads, teacher MacBooks, and AppleTV classroom displays. It does not certify every class's enabled apps or this newly made local player. Use the class's existing approved transfer method.
2. [Apple: Share or export your iMovie video](https://support.apple.com/en-us/102371).
3. [Google Classroom: Turn in an assignment on iPad](https://support.google.com/edu/classroom/answer/6020285?co=GENIE.Platform%3DiOS&hl=en).
4. [Google Drive: Share and manage access](https://support.google.com/drive/answer/7166529?hl=en). Restricted access and parent-folder inheritance.
5. [Google Drive: Download a file](https://support.google.com/drive/answer/2423534?co=GENIE.Platform%3DDesktop&hl=en).
6. [Apple: Open and play a file in QuickTime](https://support.apple.com/en-ca/guide/quicktime-player/qtp6cee0761b/mac).
7. [Apple: QuickTime full screen](https://support.apple.com/en-ca/guide/quicktime-player/qtp31dfa136d/mac).
8. [Apple: Quick Look](https://support.apple.com/guide/mac-help/mh14119/mac).
9. [Apple: Convert MOV to MP4](https://support.apple.com/en-us/120755).
10. [Apple: HEIF/HEVC and compatible export](https://support.apple.com/en-ca/116944).

## Build identity

- `index.html` and `Poetry_Film_Player.html`: SHA-256 `2dfb014f22e77ff9f216b06d0c4a99f9f0966184ed6e518146e2fb178aae704e`.
- `Existing_Materials/Poetry_Appreciation_Print_Set.pdf`: SHA-256 `4c482885d7d172d6cfdb3c20539b5690e79b09247e3c63069121f80436ab0c5f`.
- `Existing_Materials/iMovie_Studio_Filmmaker_Edition.pdf`: SHA-256 `07f8d7bf2379f86ddcda2f32d62b8daeb0fb34179f8c25e593e30acafe937656`.
- Inline JavaScript SHA-256: `7682a5c7b16eba745b88f502939943c56cab35c24651b7a722d1a1ebba72ae34`.

## Optional technical reproduction

The classroom user does not need Node or FFmpeg. For a developer reviewing the package, `Technical_Checks/state_harness.cjs` is the explicit non-browser simulator, with its supporting metadata and saved results. With Node 20 or newer installed, run `node Technical_Checks/state_harness.cjs` from the package folder. It runs against the shipped HTML. It is not a replacement for a browser rehearsal.
