# Video-to-Catalog Automation

Engineering case study of a private Python application that converts spoken clothing reviews into product-card images delivered through Telegram.

**This repository contains documentation and synthetic illustrations only.** Commercial implementation, data, trained artifacts and infrastructure configuration are deliberately excluded.

## Overview

SecondHand Factory converts narrated second-hand video reviews into individual Studio White JPEG cards. In v0.2.0, a Telegram operator reviews generated cards, corrects the text or photograph when needed, and approves each card before final delivery.

[Case study and production validation](CASE_STUDY.md) · [Changelog](CHANGELOG.md)

| Workflow | v0.1 baseline | v0.2 Interactive Moderation |
|---|---|---|
| Product cards | Automatically generated and delivered | Presented in sequence with one-click approval, previous-card navigation and final delivery after all cards are approved |
| Attributes | Automatically populated from the video review | Independent brand, size and measurement controls. Measurements support individual or bulk numerical edits while preserving labels and units. The renderer formats the size label automatically. |
| Product photograph | Automatically selected frame | Keep the suggested frame, extract alternatives on demand with FFmpeg, or upload a replacement image |
| State and chat | Persistent processing and delivery progress | Persistent, isolated moderation sessions, restart recovery, stale callback protection and cleanup of completed Telegram prompts and replies |
| Output | Generated JPEG cards | Approved 1080 × 1440 Studio White JPEGs with 30 px timestamps and 36 px category and size text |

The v0.1 column describes the documented automatic-generation baseline. The repository had no published v0.1 tag or GitHub Release.

## Problem

A review can contain several products, informal Russian speech, imperfect audio and frequent handling of clothing. A sharp frame may show a measurement rather than the product. A plausible-looking attribute may belong to the next item. The business goal is one useful, factually supported card per real product.

## Solution

A sequential media-processing pipeline combines timestamped speech recognition, contextual product boundaries, conservative attribute extraction and learned visual frame selection. Unsupported values can remain empty. Local annotation tools and saved intermediate artifacts support evaluation and reproducible diagnosis without repeatedly running expensive stages.

## Architecture

~~~mermaid
flowchart LR
    A["Telegram video intake"] --> B["Persistent job and sequential worker"]
    B --> C["Recognition and visual frame selection"]
    C --> D["Structured fields and draft JPEGs"]
    D --> E["Telegram review and approval"]
    E --> F["Approved JPEG delivery"]
    E <--> G["Persistent moderation state"]
    E --> H["FFmpeg alternatives or uploaded photo"]
    H --> E
~~~

Interactive moderation is a deterministic post-processing layer. It consumes the generated fields and selected frames, then re-renders individual cards when the operator changes them. The moderation and typography updates retain the existing recognition models, segmentation and frame-ranking algorithms. They require no retraining and add no LLM calls during manual moderation. Automatic recognition still runs before review.

Delivery progress is checkpointed. An interrupted final send can repeat the last document. The [original architecture illustration](assets/architecture.svg) documents the historical automatic-generation path.

## Tech Stack

- Python, asyncio, aiogram and aiohttp.
- FFmpeg / ffprobe, faster-whisper and CTranslate2.
- OpenCV, ONNX Runtime, NumPy and scikit-learn.
- Pillow for JPEG rendering; JSON, JSONL and SQLite for local artifacts and annotation workflows.
- HTML, CSS and JavaScript for local labeling tools.
- Linux, systemd and service/resource monitoring for deployment and operations.

This case study does not disclose proprietary model configurations, training parameters or decision rules.

## Key Features

- Telegram video intake, progress reporting and result delivery.
- Persistent job state, restart recovery, timeouts and cleanup.
- Timestamp-aware product segmentation and structured attribute extraction.
- Brand normalization that preserves confidently extracted unknown names.
- Handling of ranges, spoken numbers and explicit corrections.
- Category-aware measurement validation without guessing missing digits.
- Bounded, sequential recognition of short ambiguous audio passages.
- Learned photograph selection and per-product JPEG generation.
- Frame and word-level boundary annotation with autosave, undo and resume.

## Engineering Challenges

**Memory-constrained inference.** Speech and vision stages are scheduled sequentially rather than loading multiple heavyweight instances concurrently.

**Product transitions without complete attributes.** Boundary detection was separated from the availability of measurements or brand information. No private transition rules are published here.

**Conservative extraction.** Dictionary membership is a normalization aid, not a whitelist. Unconfirmed corrections and physically implausible values must not become invented product facts.

**Evaluation leakage.** Dataset splits use whole videos. Reviews later reused for diagnosis are explicitly treated as development evidence, not a new independent benchmark.

**Safe releases.** Releases use backups, idle-queue checks, saved-input control runs and rollback procedures.

## Testing and Evaluation

Saved artifacts cover unit tests, orchestration checks, video-grouped model evaluation, visual review and controlled deployment runs. Frame ranking uses Top-1, Top-3 and mean reciprocal rank (MRR), rather than frame accuracy alone. Segmentation checks distinguish missed items, false splits and boundary displacement. A correct product count alone is insufficient to establish correct cards.

The implementation and evaluation data are private, so the numbers below are a summary of archived internal results, not a publicly reproducible benchmark.

## Results

| Recorded evaluation | Result | Scope and limitation |
|---|---:|---|
| Learned frame selector, Top-1 | 26 / 31 intervals (83.9%) | Three held-out videos at the time; manual GOOD/BAD labels |
| Learned frame selector, Top-3 / MRR | 31 / 31; 0.919 | Interval-level ranking, not end-to-end catalog accuracy |
| OpenCV baseline, Top-1 / Top-3 / MRR | 8 / 31; 18 / 31; 0.479 | Same recorded ranking evaluation |
| Attribute extractor unit tests | 45 passed | Archived checks for the relevant release; not exhaustive coverage |
| Controlled deployed processing run | 9 product cards in 321 seconds | One saved video; no throughput or SLA claim |
| Combined sampled memory peak | 2.19 GiB | Worker, idle bot and local Telegram API; includes page cache |

**Benchmark caveat:** the ranking reviews were subsequently used for diagnostics. One historical annotated interval was later identified as a deferred demonstration rather than an actual sale item. The recorded denominator is retained for transparency; these figures must not be interpreted as a current independent product-level accuracy estimate. Some transcription and field ambiguities remained in the controlled deployment run.

## Demo

![Synthetic product card](assets/synthetic-card.svg)

This illustration uses an invented label, invented measurements and a vector garment. It is not a real input, real inference result or a reproduction of the production card design. No customer media is included. The application is not hosted as a public demo in this repository.

## Project Status

The private application is deployed. Interactive moderation and the final Studio White typography are in production as of December 16, 2026. See the [case study](CASE_STUDY.md) for client feedback, verification and limitations.

### Contribution and AI-assisted development

The project was built using AI-assisted development. My documented contributions include defining requirements and resource constraints, preparing and manually labeling data, designing evaluation and acceptance criteria, reviewing real outputs, deciding between approaches, and authorizing and validating releases. Implementation, debugging and deployment commands were developed with AI assistance. This case study does not claim that every component was independently hand-coded or that model weights were trained from scratch.

### Publication boundaries

This repository publishes documentation and synthetic illustrations. Source code, datasets, model weights, prompts, internal rules, credentials, customer media and operational configuration are excluded. No rights to the private implementation or third-party data are granted by this documentation repository.
