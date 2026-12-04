# CHANGELOG

All notable changes to Audio Story Studio are documented in this file.

The information is based on retained release folders, release notes, validation records and packaging scripts found within the project.

The packaging scripts confirm release content and instructions for v1.2.1, v1.3.0, v1.3.1 and v1.4.0 through v1.4.3. They package releases but are not the original application source code. Where a release has no separate change record, that is stated rather than inferred.

## [1.5.4]

### Added

- Export a shareable text report from **Review & repair** for flagged passages or passages selected by the user.
- Include passage numbers, timeline positions, intended text, narration inputs and available speech-check results in the report.
- Add optional listening notes to help describe issues heard during review.

## [1.5.3]

### Added

- Import pronunciation tables and audition individual pronunciation entries.
- Reuse a story-specific pronunciation dictionary across episode folders.
- Include a pronunciation guide for *The Earth Protocol*, including its episode 6 names.

## [1.5.2]

The retained release folder carries forward the subtitle timing recovery guidance and earlier pronunciation and review features. A separate change summary for the differences introduced specifically in v1.5.2 is not present in the project records.

## [1.5.1]

### Added and improved

- Load current shared and story pronunciation dictionaries when repairing narration, including jobs created before v1.5.0.
- Find pronunciation matches, apply a dictionary, and save different pronunciation choices for individual occurrences.
- Show context and occurrence choices when validating a manuscript.
- Validate job selection and locate the correct job when it is opened from a nested output folder.
- Improve Windows reviewed export handling by stopping playback, retrying common access errors and protecting previous exports and subtitle runs if publication fails.

### Verification recorded

- 91 automated tests passed on Windows.
- A desktop smoke test covered pronunciation choices, manuscript validation and export behaviour. The release notes describe the limits of the audio checks performed.

## [1.5.0]

### Added

- Introduced the pronunciation dictionary release line, with dictionary guidance and validation material.
- Retained the subtitle timing recovery and review functionality documented in the preceding 1.4.3 release.

## [1.4.3]

### Improved

- Recover subtitle exports when recognised word timestamps are invalid or unusable, using valid recognised segment timings where possible.
- Preserve recognised text and label approximate timing fallbacks for review rather than presenting them as verified word alignment.
- Save subtitle recognition progress so matching completed work can be reused after an interrupted export.
- Produce readable and detailed reports for passages needing subtitle review.
- Preserve existing recordings, source manuscripts, selected takes and listening decisions during subtitle recovery.

## [1.4.2]

### Added and improved

- Add conservative pronunciation handling for the two common pronunciations of “read”, with ambiguous cases flagged for a person to decide.
- Add an optional repair method for short “Yes” replies and checks that protect the expected word count and order.
- Record prepared speech inputs and pronunciation decisions for generated takes.
- Keep pronunciation guidance separate from the original manuscript and subtitle reference text.

## [1.4.1]

### Improved

- Recover failed subtitle translation batches by splitting them into smaller requests, down to individual captions.
- Preserve completed captions and reject responses with missing, extra, duplicated or reordered caption IDs.
- Record validation of a replay of a failed Croatian caption batch. Translation quality still required human review.

## [1.4.0]

### Added

- Add a local subtitle translation workflow with 25 language choices, draft subtitle files and per-caption review reports.
- Add interruption and resume support, response validation and source-preservation checks.
- Add controls for reviewing narration and subtitle-related production outputs.

### Notes

- Translation outputs are drafts and require human review. Structural checks do not establish translation accuracy.

## [1.3.1]

### Improved

- Improve narration retry and review controls, including batch take handling, ordering and protection against accepting an active or unsuitable take.
- Retain voice settings and add pronunciation audit information for retries.
- Improve review feedback and context playback behaviour.

## [1.3.0]

### Added and improved

- Add subtitle grouping and timestamp handling, including comparison of recognised speech with the manuscript.
- Flag missing, extra or repeated words, suspect numbers, low-confidence recognition and invalid timings.
- Preserve British manuscript spelling when speech recognition differs only in spelling.
- Recalculate timing and protect exports when narration is replaced.

## [1.2.1]

### Improved

- Refine review and export feedback, active filename handling and candidate checks tied to the relevant audio and text.

## [1.2.0]

### Initial documented release

- Establish the core Python workflow for generating narration, assembling audio, resuming interrupted jobs and reviewing generated passages.
- Add checks that require current audio and speech review before final export.
- Preserve prior takes and protect existing work when a take is replaced or a review becomes stale.
- Validate WAV metadata and support mono or stereo output, pause handling and chapter assembly.



