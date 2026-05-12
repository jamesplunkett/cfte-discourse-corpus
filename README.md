# CFTE Discourse Corpus

A comparative corpus of public discourse from UK central-government bodies ("centre") and community-led alternatives ("edge"), built for the Centre for the Edge research project.

## About the project

The Centre for the Edge (CFTE) is a joint initiative between Kinship Works and the Joseph Rowntree Foundation, co-led by James Plunkett and Sophia Parker. It examines how central-government institutions in the UK relate to innovative alternatives growing at the edges of the public and civic sphere, drawing on DiMaggio and Powell's framework of institutional isomorphism.

This corpus underpins the project's discourse analysis strand: a comparative study of the language, mental models, and assumptions that characterise centre and edge organisations.

## What's in the corpus

Version 2.1, May 2026.

- Around 265 documents
- 57 organisations: roughly 30 centre, 27 edge
- Over one million words in total

The centre sample covers UK central-government departments, regulators, and other public bodies. The edge sample covers community-led, civic, and innovative alternatives operating at the periphery of the public sector.

## Folder structure

```
cfte-discourse-corpus/
├── centre/
│   ├── [organisation]/
│   │   └── CENTRE_NN_NN_*.txt
│   └── ...
├── edge/
│   ├── [organisation]/
│   │   └── EDGE_NN_*.txt
│   └── ...
├── manifest_centre.csv
├── manifest_edge.csv
└── README.md
```

Each organisation has its own subfolder. Documents are stored as plain-text `.txt` files. The two manifest CSVs record provenance for every document, including source URL, retrieval date, word count, and document type.

## Conventions

**Verbatim only.** Every file is the verbatim text of a single source document. Compiled snippets, paraphrased content, and search-result dumps are excluded by design.

**20,000-word truncation.** Documents longer than 20,000 words are truncated at that limit to manage corpus balance. The truncation is noted in the manifest.

**File naming.** Centre files follow the pattern `CENTRE_NN_NN_*.txt` (organisation number, then document number). Edge files follow `EDGE_NN_*.txt`.

## Methodology

The discourse analysis follows a two-stage discipline: raw textual analysis is kept strictly separate from interpretive commentary, and every interpretive claim is tied to specific frequency counts or quotation sets.

Frequency analysis uses word-boundary regex matching with per-10,000-word normalisation. Replication tolerances are ±2 on raw counts and ±0.05 on per-10k rates. The v2.1 analysis was cross-checked against an independent reproduction in a separate AI system, with 237 of 238 frequency terms matching within tolerance.

## Citation

If you use this corpus, please cite:

> Plunkett, J. and Parker, S. (2026). *CFTE Discourse Corpus, v2.1*. Centre for the Edge. https://github.com/jamesplunkett/cfte-discourse-corpus

## Copyright

The corpus is a research artefact compiled from publicly available sources. The text of each document remains the copyright of its original author or publisher. The corpus is shared for academic research, journalism, and policy analysis.

## Contact

James Plunkett, Kinship Works
Sophia Parker, Joseph Rowntree Foundation
