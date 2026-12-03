# Rafeeq interactive flipbook — supplied source

`index.html` is the teacher/editor flipbook supplied with this project. It opens directly in a browser preview, but to display its page images it expects `pages/p-001.jpg` through `pages/p-105.jpg` alongside it (or embedded `window.RF_PAGE_DATA`). Those page images were **not included** in the supplied files. Teacher mode can import a PDF to prepare page images locally; exporting a student book without page images will fail. YouTube embedding requires an HTTP(S) origin and an embeddable YouTube video; it does not play from a `file://` page.

## Supplied files and data

- `index.html`: Grade 1 teacher/editor source. Activity import/export and student-book export live here. The exported `student-book.html` was not supplied.
- `rafeeq-grade5-with-audio.json.txt`: Grade 5 workbook **activities** (`version`, `book`, `activities`), including answer locations and audio paths. To import it through **استيراد الأنشطة** in Teacher Mode, save a copy with a `.json` extension (the file picker filters for JSON). It is data for a **different book** from the Grade 1 page set currently configured in `index.html`; import only with matching Grade 5 pages.
- `audio-manifest.json.txt`: separate Grade 5 **audio inventory** (`audioCount`, `tracks`, `extraAudio`), with file paths, byte counts and SHA-256 checksums. It is not an activities file and should not be imported as one. The MP3 files under `audio/grade5/` were not supplied here.
- `LISTENING-MAP.md`: human-readable audio-to-exercise and answer reference.
- `backend-prompt.md`: specification/reference document, **not an implemented backend**.

Activities and answers in the editor are kept in browser `localStorage` under `rafeeq.flipbook.*.v1` keys; an exported student book embeds its own activities and pages. Data in one browser/origin is not automatically available on another. No backend, teacher dashboard, or student submission service is configured in this project. No public hosted URL or deployment has been created by this update.

## Focused fix

The existing YouTube window retains its iframe when rendering activities. Its pointer handlers also persist; previously each drag reused the geometry captured when the window was first created. Resizing and then moving could therefore restore the old width/height. The drag/resize start handler now reads the current saved `activity.videoBox`, preserving the latest size across subsequent moves or resizes.

## Remaining work

Provide the correct page images (and audio files if using Grade 5), and the exported student book if it needs separate review. The backend features described in `backend-prompt.md` are not implemented. Browser tests on this supplied source can inspect layout and console output, but cannot validate video playback or manual drag persistence without an embeddable test video, matching page assets and an interaction-capable test environment.
