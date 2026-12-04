# PROJECT HISTORY

This document provides a high-level history of Audio Story Studio based on retained project records, release notes, packaging scripts and supporting documentation.

It focuses on documented milestones and avoids assumptions where historical records are incomplete.

## Audio Story Studio

Audio Story Studio is a Python desktop application and set of production workflows for turning completed story scripts into narrated audio and subtitle assets. It is designed to reduce repetitive work while keeping the user in control of pronunciation, passage selection, listening decisions and final review.

The project has grown through practical use and repeated refinement. The retained project records document development from version 1.2.0 through version 1.5.4. Python packaging scripts provide additional release instructions and feature details for v1.2.1, v1.3.0, v1.3.1 and v1.4.0 through v1.4.3. These scripts help establish what was included in those releases, although they are not the original application source code. The records do not give a reliable original project start date, so this history follows the documented milestones rather than assigning one.

## Development milestones

### Core narration and protected review

The earliest documented release established the main production structure: prepare a script, generate narration in passages, assemble audio, resume interrupted work and review candidate takes. Review decisions were tied to the audio and text being reviewed. Replaced takes and stale exports were handled carefully so that an earlier approval could not automatically carry over to changed audio.

### Subtitle checking and narration repair

The next stage strengthened subtitle and speech review. The application added timed subtitle grouping and checks that compare recognised speech with the intended text. It can flag possible missing, extra or repeated words, number differences, low-confidence recognition and timing problems. Narration retry tools were expanded so alternative takes could be compared while preserving the original voice settings and review context.

### Translation and recovery

A later development strand added local draft subtitle translation with 25 language choices, resumable processing and checks that preserve caption identifiers and ordering. Translation output is treated as a draft for human review. The project also improved recovery from failed batches and subtitle timing errors, preserving completed work and making approximate timing explicit when exact word timings are unavailable.

### Pronunciation controls

Pronunciation support became a major focus in the 1.5 release line. Shared and story-specific dictionaries, occurrence-level choices, manuscript validation and pronunciation previews help address names, homophones and other difficult words. These tools provide speech-generation guidance while keeping the story script and subtitle reference text intact.

For *The Earth Protocol*, a story-specific pronunciation guide was added so names can be previewed and reused across episode folders.

### Review reports

Version 1.5.4 added a way to export a shareable report of flagged or selected passages. The report can include timeline positions, intended text, narration inputs, available speech-check information and listening notes. This makes it easier to record and communicate review findings.

## Current documented version

The latest version represented in the project folder is **Audio Story Studio v1.5.4**. Its documented features include narration generation and repair, subtitle creation and review support, pronunciation dictionaries and previews, subtitle translation drafts, recovery and resume behaviour, and exportable review reports.

The project records also make clear that automated checks have limits. Speech recognition does not prove that pronunciation is correct, a passing structural check does not prove a translation is accurate, and generated narration still requires listening review before it is accepted for production.

## Relationship to Beyond Earth Stories

Audio Story Studio supports the narration and subtitle part of the wider Beyond Earth Stories production workflow. Its audio and subtitle outputs can be used alongside visual planning, AI-generated imagery, video editing in DaVinci Resolve and publication. Those wider activities are related to the project but are not the central function of Audio Story Studio itself.

## Project records

The project folder contains versioned application releases, validation notes, pronunciation guides, subtitle recovery instructions, quick-start documentation and automated test files. The companion [CHANGELOG.md](CHANGELOG.md) summarises documented release changes.


