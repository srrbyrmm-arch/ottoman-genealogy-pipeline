# Ottoman Genealogy Pipeline

An open-source research framework and verification pipeline for digitizing, transcribing, and auditing historical Ottoman archival records—with a focus on large-scale genealogy, population registers, and low-resource historical scripts.

## Overview

General-purpose OCR engines and standard LLM prompts frequently hallucinate, skip lines, or misread ligatures and numerals when processing centuries-old Ottoman Turkish, Arabic, and Persian archival scans. **Ottoman Genealogy Pipeline** addresses this gap by combining image preprocessing, structured paleography rules, and reproducible multi-pass verification workflows.

## Target Archival Records

This pipeline is designed to process and cross-reference complex ledger types found across state and institutional archives:

- **Population Registers (*Nüfus Defterleri*)**: Household structures, lineage tracing, and migration notes.
- **Foundation Records (*Vakıf Defterleri*)**: Endowments, trustee lineages, and geographic holdings.
- **Settlement Ledgers (*İskan Defterleri*)**: Resettlement records, tribal affiliations, and village registries.
- **Religious Court & Scholar Registers (*Şer'iyye Sicilleri / Meşihat*)**: Appointment records, transfers (*nakil*), certificates (*şahadet*), and biographical entries.

## Core Methodology

1. **Image Preprocessing & Segmentation**: Preparing scanned manuscript pages for high-accuracy reading of handwritten *Rik'a*, *Nesih*, and *Siyakat* scripts.
2. **Multi-Pass Verification**: Enforcing strict two-pass reading protocols to prevent skipped rows, dropped marginalia, and transcription hallucinations.
3. **Mathematical & Lexicon Auditing**: Cross-checking totals, dates, and *Siyakat* / *Divan* numerals using open-source Python toolkits (such as `siyakat-reader` for lexicon matching and sum auditing).
4. **Cross-Collection Context Anchoring**: Maintaining versioned Markdown context anchors to track lineage links across disparate archives without losing provenance or source citations.

## Roadmap

- [ ] Standardize reproducible Markdown templates for multi-pass archival auditing.
- [ ] Publish open-source Python helpers for automated row/sum consistency checks.
- [ ] Document best practices for integrating agentic browser workflows with state archival catalogs.
- [ ] Release anonymized sample benchmarks for Ottoman *Siyakat* and *Nüfus* transcription accuracy.

## Contributing & Academic Context

This project is actively maintained as part of an ongoing, large-scale archival genealogy research effort in Turkey. Contributions, paleographic rule refinements, and verification scripts from historians, genealogists, and developers are welcome via Issues and Pull Requests.

## License

This project is licensed under the MIT License.
# ottoman-genealogy-pipeline