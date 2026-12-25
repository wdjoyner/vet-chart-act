# Vet CHART Act

**Veterinary Clinical Health Access and Records Transfer Act**

A public discussion draft of proposed United States federal legislation to improve secure, owner-directed access to electronic veterinary clinical records for companion animals.

**Status:** Draft 3 (December 25, 2026). This is a citizen-led legislative proposal, not an introduced bill or enacted law. The draft is intended for independent review, stakeholder consultation, and possible consideration in the 120th Congress.

## Why this proposal?

When an animal needs specialist or emergency care, its owner may need to collect records from multiple veterinary clinics, diagnostic laboratories, and proprietary portals. Even when records are available as PDF files, a receiving veterinarian or an owner-authorized application may not be able to import the results as structured data. This can complicate continuity of care and contribute to avoidable repeat testing.

The Vet CHART Act proposes a limited federal interoperability baseline for the commercial infrastructure that maintains such records. It draws on the approach of the 21st Century Cures Act in human health care, while recognizing the different legal and clinical circumstances of veterinary medicine.

## What the draft proposes

- Give an animal owner an express federal right to obtain an electronic copy of, and direct the transfer of, existing electronic records about that owner's companion animal held by a covered entity. The right is to a copy; ownership of original records is unchanged.
- Require covered veterinary practice-management software developers and for-profit reference laboratories to offer secure, documented, read-only interfaces for owner-directed access and transfer.
- Enable machine-readable access to structured records, including laboratory results with units, reference intervals and provenance; medication and vaccination records; clinical summaries; and other defined information. Provide downloadable documents where structured data are unavailable.
- Limit the first phase to dogs, cats, and other animals kept primarily for companionship. Livestock, research animals, and official, regulatory, or forensic testing are excluded; coverage may later be extended by rule.
- Prohibit information blocking and fees solely for standard electronic access, with exceptions for security, disputes over authority, legal restrictions and investigations, a time-limited clinical review hold, payment holds where State law expressly permits them, and temporary outages.
- Protect veterinary practices from mandates to build APIs, purchase new software, convert paper records, or open locally installed systems to the network. Practices have one narrow duty, enforceable without penalties: not to instruct a vendor to switch off required access.
- Direct the National Coordinator for Health Information Technology, in consultation with NIST, USDA, and the FTC, to adopt a core data set, an API profile, and an identity and authorization framework from existing open standards, and to publish a free conformance test suite.
- Provide FTC and state attorney general enforcement without creating a new federal agency or a private right of action. Government and academic laboratories are outside the bill.

The draft uses provisional size thresholds and phased implementation: standards at 24 months, large covered entities at 36 months, and other covered entities at 48 months, subject to minimum implementation periods after standards are finalized.

## What changed in Draft 3

Draft 3 responds to an independent referee review of Draft 2. In brief:

- **Scope** narrowed to companion animals, with official and forensic testing excluded.
- **Federal right of access** stated expressly, so laboratory and vendor duties no longer depend on State rules written for veterinarians.
- **Who must act** clarified for hosted and locally installed products, with a narrow noninterference duty for practices.
- **Identity and matching** given a federal framework, a good-faith reliance protection, and a fallback for laboratory results that cannot be matched to an owner.
- **Coverage and enforcement** aligned: nonprofit academic and government laboratories excluded; the safe harbor tied to a published test suite.
- **Exceptions** added for investigations and State-permitted payment holds; notice made a separate duty.
- **Schedule** lengthened (standards 12 to 24 months; compliance 24/36 to 36/48 months), with a report to Congress on delay and an authorization of appropriations.

The memorandum's "Changes in Draft 3" section gives more detail and identifies the changes that are open policy choices.

## Documents

| Document | Editable source | Description |
| --- | --- | --- |
| Legislative concept memorandum | [vet-chart-memo.tex](vet-chart-memo.tex) | Policy rationale, section-by-section outline, changes in Draft 3, references, and questions for reviewers |
| Proposed federal legislation | [vet-chart-bill.tex](vet-chart-bill.tex) | Seven-section discussion draft in legislative form |

The LaTeX sources are the authoritative editable versions. PDFs can be generated using the instructions below.

## Build the documents

Use a reasonably current TeX Live or MacTeX installation with the New TX (`newtx`), babel, geometry, microtype, enumitem, and hyperref packages installed. The documents use American English, 12-point Times-compatible New TX text, and US letter paper.

```sh
pdflatex -interaction=nonstopmode -halt-on-error vet-chart-memo.tex
pdflatex -interaction=nonstopmode -halt-on-error vet-chart-memo.tex
pdflatex -interaction=nonstopmode -halt-on-error vet-chart-bill.tex
pdflatex -interaction=nonstopmode -halt-on-error vet-chart-bill.tex
```

This produces `vet-chart-memo.pdf` and `vet-chart-bill.pdf`.

## Questions for independent reviewers

Feedback is particularly welcome from veterinarians, veterinary informatics specialists, animal owners, practice-management software developers, diagnostic laboratories, privacy and security specialists, and legislative counsel.

1. **Clinical workflows:** Would the clinical review hold (released by the ordering veterinarian, or after 72 hours at most) and the urgent-care carve-out work in practice? Which result categories should be eligible for advance holds?
2. **Practice duties:** Is the noninterference duty, with a 30-day cure period and no penalties, workable for practices? Is the export function for locally installed products useful?
3. **Technical feasibility:** Can existing veterinary vocabularies and HL7 FHIR profiles support the proposed minimum dataset, including owner and animal matching and provenance?
4. **Legal design:** Is the express federal right to a copy, and its limited displacement of State law and contract terms, sound? Is the National Coordinator the right agency?
5. **Costs and scope:** Are the thresholds and the 24/36/48-month schedule realistic? Does excluding government and academic laboratories leave a material gap? What evidence is available on costs and on duplicative testing?
6. **Privacy:** Are identity verification, 12-month renewable authorization, revocation, and the limits on recipients adequate, particularly for insurers and applications?

Please use [GitHub Issues](https://github.com/wdjoyner/vet-chart-act/issues) for specific questions and proposed changes. Identify the draft and section being discussed and, where possible, provide supporting evidence or replacement language. Do not post identifiable veterinary records or personal information.

## Background and standards

- [21st Century Cures Act](https://www.congress.gov/bill/114th-congress/house-bill/34)
- [HL7 FHIR Patient Animal Extension](https://hl7.org/fhir/extensions/StructureDefinition-patient-animal.html)
- [Veterinary Terminology Services Laboratory / VetSCT](https://vtsl.vetmed.vt.edu/extension/)
- [Association for Veterinary Informatics](https://avinformatics.org/)

These resources inform the proposal; their inclusion does not imply endorsement by their maintainers.

## Draft history and acknowledgments

The initial concept and legislative text were developed with assistance from Neon. Draft 2 was reviewed and revised with ChatGPT under the direction of David Joyner, including revisions to record formats, clinical review holds, security, enforcement, and implementation. Draft 3 was refereed and revised with Claude, including changes to scope, the right of access, identity verification, practice duties, enforcement, and the implementation schedule. The materials are working drafts and require independent human expert review. No congressional sponsorship or organizational endorsement is claimed.

## License

The recommended license is [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/), pending the repository owner's formal adoption. It would permit sharing and adaptation of the project's copyrightable documents with attribution and identification of changes. This recommendation is not itself a license grant and does not affect public-domain material or third-party rights.

## Disclaimer

This repository contains a policy proposal for discussion, not legal or veterinary advice. Proposed effects, cost savings, and implementation feasibility require further evaluation; no official budget estimate or legal review is claimed.
