# Revision history — Vet CHART Act

The current memorandum explains the proposal without requiring knowledge of earlier drafts. This file records substantive changes and remaining policy choices. These are citizen-led discussion drafts, not introduced legislation.

## Draft 5 — December 26, 2026

Response to Claude's referee report on Draft 4, which examined the expanded FTC jurisdiction, State enforcement, sovereign immunity, and the laboratory matching requirements. All findings are accepted.

| Referee finding | Response and location in bill |
| --- | --- |
| Public practices were bound by a duty that no one could enforce | Section 5(g)(4) binds State, local, and public-university practices to the practice duties and excludes federal and Tribal practices. Section 6(d)(3) gives enforcement to the FTC alone, by injunction, against the responsible officer where the practice is an arm of a State. |
| "Governmental sovereign immunity is not waived" used the wrong concept | The two savings sentences are replaced by section 6(f), which separately addresses federal immunity (not waived), State immunity from suit by persons other than the United States (not abrogated), and Tribal immunity (not abrogated). |
| The laboratory fallback for unmatched results could swallow the access right | The fallback moves from section 5(a)(5) to a new exception, section 5(d)(6), so the documentation and notice duties of sections 5(d) and 5(e) apply. A request for review must be resolved within a period set by rule, at most 10 business days. Section 4(a)(3)(D) requires measurable matching requirements; section 5(a)(5)(F) requires large laboratories to publish claim statistics. |
| Owner-claim tokens depended on practices that had no duty to issue them | Section 5(a)(4)(D) requires covered software to generate a credential for each electronic laboratory order and print it by default on client paperwork. Section 5(g)(2) extends the noninterference duty to laboratories and to credentials. |
| Nonprofit jurisdiction citation and laboratory definition | Section 6(a)(3) uses the conventional formula for organizations not organized for profit. Section 3(3)(A) follows the FTC Act wording. |
| Insurance: investigative authority | Section 6(a)(4) also addresses any limit in section 6 of the FTC Act on the Commission's authority over the business of insurance. |
| Order-only practice enforcement conflicted with penalties for violating an FTC order | Section 6(d)(1) specifies a district court injunction, excludes penalties under sections 5(l) and 5(m) and other monetary relief, and preserves the court's power to enforce its own order. |
| Cure period allowed repeated refusals | Section 6(d)(2) removes the cure period for a repeat violation of the same duty within 24 months and requires State notices to be copied to the FTC. |
| State enforcement lacked standard provisions and allowed stacked penalties | Section 6(b) now covers implementing regulations, preserves State investigative powers, provides venue and service of process, bars State actions after a final FTC judgment, requires courts to account for penalties already paid, permits other authorized State officials to sue, and pays recovered penalties to the State. |
| Conforming intermediary undefined; intermediaries could charge fees | Sections 4(a)(3)(E) and 5(a)(5)(B) define the term, require public attestation and a written agreement to observe sections 5(b), 5(c), and 5(f), and forbid access fees by the intermediary. |
| Structured delivery to the practice was ambiguous | Sections 5(a)(5)(E) and 5(d)(6)(A) refer to the laboratory's ordinary delivery to the practice and do not require redelivery in the new format. |
| Scope of a verified claim | Section 5(a)(5)(D) sets a default (same animal, same ordering practice's account); section 4(a)(3)(C) requires a means of linking records across practices. |
| Credential security | Section 4(a)(3)(A) and (B): bound to one claimant on first use, limited in duration, and rebuttable. |
| Owner data collected for verification | Section 5(f)(6) limits its use and prohibits marketing or solicitation. |

Other changes: the laboratory matching fallback no longer appears in section 5(a)(5); section 7(b)(7) covers conforming intermediaries and section 5(f)(6); section 6(a) is renumbered, so the limited rulemaking paragraph is now section 6(a)(5). The memorandum and README are conformed to the bill.

Later addition to Draft 5: the memorandum gains Figure 1, a diagram of the institutional roles under the Act (standards bodies, enforcers, State licensing boards, and the congressional committees that typically oversee each federal agency). It is placed at the end of the section-by-section outline and conformed to the Draft 5 bill text. The memorandum now needs TikZ to build.

Policy decisions for review. These are new choices made in this draft, not settled conclusions:

- Binding State, local, and public-university practices at all, and excluding federal and Tribal practices.
- The 10-business-day ceiling, the 24-month repeat rule, and payment of State-recovered penalties to the State are provisional.
- The credential duty on software developers is more prescriptive than the rest of the bill and should be tested with developers and practices.
- The text of section 6 of the FTC Act on the business of insurance was not independently checked; counsel should confirm that section 6(a)(4) is needed and correctly framed.
- The marketing limit on verification information may not fully answer veterinary concerns about laboratories acquiring direct client relationships.

## Draft 4 — December 26, 2026

Response to Neon's independent AI referee report on Draft 3. All six recommendations are accepted, with related refinements.

| Referee point | Response and location in bill |
| --- | --- |
| FTC jurisdiction over nonprofit practices and recipients, and insurance-related conduct | Section 6(a)(2) expressly addresses the FTC Act's private-nonprofit jurisdiction limitation only for sections 5(f)(4) and 5(g)(2). It separately addresses McCarran-Ferguson (15 U.S.C. 1012(b)) for recipient misrepresentation by insurers; sections 6(a)(2) and 6(b)(1) preserve sovereign immunity and the practice remedy limits. No general federal regulation of insurance is created. |
| Cure-period notice | Section 6(d) specifies notice from the Commission or a State attorney general and measures 30 days from receipt. No civil penalties for practice violations of section 5(g)(2). |
| Congressional reporting | Section 4(d) names five committees, adding House Agriculture and Senate Commerce and Agriculture. This does not establish formal committee referral. |
| Unmatched laboratory orders | Sections 4(a)(3) and 5(a)(5) require secure owner-claim procedures and a means to request resolution of failed matches, even when orders lack owner contact details. An accession number alone cannot establish authority. Structured delivery to the ordering practice remains a fallback after reasonable matching procedures. |
| Local export fees | Section 5(g)(2) applies State limits for copies (including lower electronic-copy limits) and reasonable direct cost as an independent ceiling if no State limit exists. Existing prohibitions on charges remain effective. |
| Scope and supported software | Section 3(7)(B) expressly excludes raw diagnostic imaging files and working notes outside the enumerated data, while preserving reports and covered summaries. Section 5(a)(4)(B) defines supported products to include products still commercially licensed, technically supported, or receiving security updates. |

Additional correction: section 7(b)(7) expressly ties the practice and recipient duties and associated enforcement to the applicable covered entity's compliance date. This closes an ambiguity because the preceding dates apply only to covered entities. The memorandum and README are conformed to the bill; the historical section is moved here.

Policy decisions for review: the limited private-nonprofit and insurance jurisdiction extensions are deliberate proposed changes to federal law, not descriptions of existing FTC authority. The draft does not waive governmental sovereign immunity or resolve all enforcement issues involving public teaching hospitals. The direct-cost fee ceiling and required lab claim process go beyond the referee's minimum wording. Counsel should review these decisions, the scope of State enforcement, and the interaction with State insurance and privacy laws. Technical reviewers should test secure low-friction matching when a lab has no owner contact information.

## Draft 3 — December 25, 2026

Responded to independent AI referee review of Draft 2.

- Scope limited to companion animals, with a rulemaking path to extend coverage; official, regulatory, and forensic testing excluded.
- Express federal owner right to a copy, so lab and vendor obligations do not depend on State rules written for veterinarians.
- Deployment duties distinguished for hosted and locally installed products; narrow, penalty-free practice duties.
- Federal identity and authorization framework, good-faith reliance protection, and a defined fallback for unmatched laboratory results.
- Government and academic labs excluded; safe harbor tied to a published test suite; recipient misrepresentation prohibited.
- Exceptions for investigations and State-permitted payment holds; clinical review hold ends on an observable event; notice made a separate duty.
- Standards deadline extended from 12 to 24 months, compliance dates moved to 36 and 48 months, congressional delay reporting and authorization of appropriations.

Policy choices identified for consultation included the federal right against State-law defaults, practice duties, and the 12-month authorization limit as applied to insurers.

## Draft 2 — December 25, 2026

ChatGPT reviewed and revised Neon's initial proposal under the direction of David Joyner.

- Adopted the Vet CHART Act name.
- Distinguished rights of access, copying, and transfer from ownership of original veterinary records.
- Added structured laboratory context and electronic document downloads where structured data are unavailable.
- Added urgent-care safeguards to clinical review holds and scoped, revocable authorization and security requirements.
- Corrected a definition cross-reference, qualified the FTC penalty discussion, added aggregation of commonly controlled entities, and removed unsupported claims of near-zero federal cost.
- Prepared self-contained LaTeX sources.

## Draft 1

Neon prepared the initial legislative concept memorandum and seven-section bill outline, adapting the human-health interoperability model for veterinary software developers and reference laboratories.

## Continuing review

No CBO estimate, market-tested coverage thresholds, comprehensive downstream privacy regime, formal legislative counsel review, congressional sponsorship, or organizational endorsement is claimed. See the current memorandum for policy and technical questions.
