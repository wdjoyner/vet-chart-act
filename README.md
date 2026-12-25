# Vet CHART Act

**Veterinary Clinical Health Access and Records Transfer Act**

A public discussion draft of proposed United States federal legislation to improve secure, owner-directed access to electronic veterinary clinical records.

**Status:** Draft 2 (December 25, 2026). This is a citizen-led legislative proposal, not an introduced bill or enacted law. The draft is intended for independent review, stakeholder consultation, and possible consideration in the 120th Congress.

## Why this proposal?

When an animal needs specialist or emergency care, its owner may need to collect records from multiple veterinary clinics, diagnostic laboratories, and proprietary portals. Even when records are available as PDF files, a receiving veterinarian or an owner-authorized application may not be able to import the results as structured data. This can complicate continuity of care and contribute to avoidable repeat testing.

The Vet CHART Act proposes a limited federal interoperability baseline for the commercial infrastructure that maintains such records. It draws on the approach of the 21st Century Cures Act in human health care, while recognizing the different legal and clinical circumstances of veterinary medicine.

## What the draft proposes

- Require covered veterinary practice-management software developers and commercial reference laboratories to offer secure, documented, read-only interfaces for owner-directed access and transfer.
- Enable machine-readable access to structured records, including laboratory results with units, reference intervals and provenance; medication and vaccination records; clinical summaries; and other defined information. Provide downloadable documents where structured data are unavailable.
- Prohibit information blocking and fees solely for standard electronic access, while allowing reasonable security and operational exceptions.
- Protect independent veterinary practices from mandates to build APIs, purchase new software, or convert paper records.
- Adapt existing open standards through the National Coordinator for Health Information Technology, in consultation with NIST and USDA, and permit equivalent open standards.
- Provide FTC and state attorney general enforcement without creating a new federal agency.
- Preserve state veterinary law subject to the bill's carefully defined interoperability provisions. The proposal concerns rights of access, copying, and transfer, not ownership of original records.

The draft uses provisional size thresholds and phased implementation: standards at 12 months, large covered entities at 24 months, and other covered entities at 36 months, subject to minimum implementation periods after standards are finalized.

## Documents

| Document | Editable source | Description |
| --- | --- | --- |
| Legislative concept memorandum | [vet-chart-memo.tex](vet-chart-memo.tex) | Policy rationale, design choices, references, and questions for reviewers |
| Proposed federal legislation | [vet-chart-bill.tex](vet-chart-bill.tex) | Seven-section discussion draft in legislative form |

The LaTeX sources are the authoritative editable versions. PDFs can be generated using the instructions below.

## Build the documents

Use a reasonably current TeX Live or MacTeX installation with the New TX, babel, geometry, microtype, enumitem, and hyperref packages installed. The documents use American English, 12-point Times-compatible New TX text, and US letter paper.

```sh
pdflatex -interaction=nonstopmode -halt-on-error vet-chart-memo.tex
pdflatex -interaction=nonstopmode -halt-on-error vet-chart-memo.tex
pdflatex -interaction=nonstopmode -halt-on-error vet-chart-bill.tex
pdflatex -interaction=nonstopmode -halt-on-error vet-chart-bill.tex
```

This produces `vet-chart-memo.pdf` and `vet-chart-bill.pdf`.

## Questions for independent reviewers

Feedback is particularly welcome from veterinarians, veterinary informatics specialists, animal owners, practice-management software developers, diagnostic laboratories, privacy and security specialists, and legislative counsel.

1. **Clinical workflows:** Would the proposed access and clinical-review exceptions adequately accommodate urgent transfers, critical results, and correction of laboratory reports?
2. **Technical feasibility:** Can existing veterinary vocabularies and HL7 FHIR profiles support the proposed minimum dataset, including patient matching and provenance?
3. **Legal design:** Are the federal statutory authority, state-law provisions, enforcement mechanisms, and clinic exemptions sufficiently clear?
4. **Costs and scope:** Are the proposed thresholds and implementation periods realistic? What evidence is available concerning costs and effects on smaller vendors and practices?
5. **Privacy:** Are owner authorization, identity verification, revocation, and safeguards for downstream data use adequate?

Please use [GitHub Issues](https://github.com/wdjoyner/vet-chart-act/issues) for specific questions and proposed changes. Identify the draft and section being discussed and, where possible, provide supporting evidence or replacement language. Do not post identifiable veterinary records or personal information.

## Background and standards

- [21st Century Cures Act](https://www.congress.gov/bill/114th-congress/house-bill/34)
- [HL7 FHIR Patient Animal Extension](https://hl7.org/fhir/extensions/StructureDefinition-patient-animal.html)
- [Veterinary Terminology Services Laboratory / VetSCT](https://vtsl.vetmed.vt.edu/extension/)
- [Association for Veterinary Informatics](https://avinformatics.org/)

These resources inform the proposal; their inclusion does not imply endorsement by their maintainers.

## Draft history and acknowledgments

The initial concept and legislative text were developed with assistance from Neon. Draft 2 was reviewed and revised with ChatGPT under the direction of David Joyner, including revisions to record formats, clinical review holds, security, enforcement, and implementation. The materials are working drafts and require independent human expert review. No congressional sponsorship or organizational endorsement is claimed.

## License

The recommended license is [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/), pending the repository owner's formal adoption. It would permit sharing and adaptation of the project's copyrightable documents with attribution and identification of changes. This recommendation is not itself a license grant and does not affect public-domain material or third-party rights.

## Disclaimer

This repository contains a policy proposal for discussion, not legal or veterinary advice. Proposed effects, cost savings, and implementation feasibility require further evaluation; no official budget estimate or legal review is claimed.
