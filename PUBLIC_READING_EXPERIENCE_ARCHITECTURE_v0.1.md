# Public reading and exploration experience — v0.1

**Status:** concept and technical direction; no implementation selected.  
**Audience:** public readers, learners, artists, teachers and independent researchers.  
**Content homes:** Studio Art History, Our Forgotten Artists and Pigment Palette Notebook.

## 1. Principle: a fieldbook, not a page-turning PDF

The public experience should be an interactive, source-linked Studio Fieldbook. It can feel like reading an illustrated book, but its content should also invite readers to inspect objects, compare evidence, follow timelines, experiment with colour relationships and move between connected subjects.

The three knowledge repositories remain distinct sources of truth. The Commons is the public gateway and reading environment; it does not become a second competing archive.

## 2. Reading surface

Build an HTML-first, responsive, installable web reading experience. Each chapter remains readable as ordinary structured content even if scripts, network access or advanced media are unavailable.

A companion EPUB 3 export can preserve the reading sequence, navigation, accessible text, image descriptions and static fallbacks. Interactive features that EPUB readers cannot reliably support should link to an optional browser experience rather than make the book unusable. PDF may be offered as a print-oriented derivative, not the canonical content source.

## 3. Distinctive learning interactions

- **Look closer:** zoomable artwork/object view with permitted image sources, captions, material details, source attribution and optional annotation overlays.
- **Follow the thread:** cross-linked timeline connecting artists, works, places, movements, materials and historical events. Every relationship opens its supporting source record.
- **Pigment desk:** a small colour-mixing and palette exploration tool with labelled assumptions. It teaches relationships and visual comparison; it must not pretend to predict real pigment mixtures or material safety.
- **Artist dossier:** a structured life/work view that separates documented facts, attributed interpretations, disputed claims and unknowns. The reader can inspect the evidence trail.
- **Process window:** layered diagrams and short step sequences for techniques and materials, with text alternatives and still images as the default.
- **Field notes:** private reading notes, saved passages and bookmarks stored locally in the reader's browser/device. No account or upload is required for ordinary reading.
- **Source shelf:** bibliography and provenance cards that let readers move from an explanation to the institution, catalogue, archive or original publication behind it.

Interactions are optional enhancements. The article must still make sense without them.

## 4. Shared content model

Use small, interoperable records rather than copying entire source pages between repositories:

- person/artist identity and name variants;
- artwork/object identity and attribution status;
- event, place, period and cultural context;
- material/pigment identity and composition;
- technique/process;
- source record, citation, licence/rights statement and access URL;
- relationship assertions with source, confidence/qualification and editorial note.

Each repository owns its domain records. The Commons reads and cross-links them through stable identifiers and generated indexes. A shared source identifier must never erase the original institution's identifier.

## 5. Reading accessibility and device defaults

- Inherit the device/browser system font and system font scaling.
- Inherit the device's light/dark theme and contrast preferences.
- Do not bundle custom fonts, impose fixed font sizes or introduce a separate theme system.
- Support keyboard navigation, screen readers, visible focus, text alternatives, reduced motion and narrow phone screens.
- Provide captions and transcripts where audio/video is used.
- Keep colour-coded information understandable without colour alone.
- Use semantic HTML and validate exported EPUBs with EPUBCheck before claiming conformance.

## 6. Offline and privacy behaviour

- Cache only the application shell and explicitly licensed/public content selected for offline reading.
- Store personal notes and progress locally by default.
- No account, advertising, analytics, behavioural profiling or silent telemetry.
- No external AI reading service in the baseline reader.
- Never upload a reader's notes, imported files or reading history by default.
- External media is loaded only from identified, permitted sources; a text/source link remains available if the media cannot load.

## 7. Existing GitHub publishing architecture to evaluate

A public candidate has been inspected: gk1966/edu-epub-toolchain. Its Creator and Reader components carry separate MIT licences, while its demonstration educational content is separately CC BY-NC 4.0. The project describes local-first EPUB 3 authoring/reading, accessibility features and interactive/WebGL content.

It is a candidate for a bounded technical and security review, not an adopted dependency. Before reuse, inspect the exact release, all bundled third-party licences, privacy/network behaviour, scripting sandbox, EPUB security model, offline behaviour, accessibility status and maintenance/release process. Do not import its demo content. The optional AI features are not part of the proposed Studio reader. Its custom-font/theme controls should not be carried into our defaults.

Jupyter Book is another possible source-authoring/publishing tool, but it is not itself the distinctive reader experience proposed here. Compare it only if the content-authoring pipeline needs computational or notebook-style material.

## 8. Build sequence

1. Establish shared source/person/object/material identifiers and source-record conventions.
2. Create a static, accessible chapter renderer from repository records.
3. Add the source shelf and cross-repository navigation.
4. Add the artwork viewer and timeline.
5. Add the pigment desk and artist dossier interactions.
6. Add local field notes and offline reading.
7. Export a small EPUB 3 pilot and run accessibility, rights and EPUB validation.
8. Test on phone-sized screens and ordinary browsers before deciding whether any native app is justified.

No external reader code, media, book text or images are copied into Studio Commons until its licence, security and provenance have been checked.
