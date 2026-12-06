# The Localization Gap in AI Agent Skills Ecosystems: Evidence from Large-Scale Audits and a Case Study of BharatSkills, an India-First Intervention

**Author:** Asad Faizee  
**Affiliation:** Noor Infotech, Malegaon, Maharashtra, India  
**Contact / GitHub:** https://github.com/Faizee-Asad  
**Project Repository:** https://github.com/Faizee-Asad/BharatSkills  
**Date:** December 2026  
**Type:** Preprint / White Paper — for open review on GitHub

---

## Abstract

AI agents are increasingly extended through reusable *skills* — small, structured instruction packages (typically Markdown files) that teach an agent a domain workflow. While the global skills ecosystem has grown to tens of thousands of community-contributed skills, this paper identifies a systematic **localization gap**: skills are overwhelmingly designed for English-speaking, US-centric workflows, leaving major linguistic and regulatory contexts unserved.

Drawing on a secondary audit of approximately 84,700 community agent skills, an analysis of Anthropic's official Small Business plugin (44 skills), and a review of popular open tool collections, we find: (1) zero native Hindi skills in the audited corpus, despite Hindi being the third most spoken language globally with over 600 million speakers; (2) complete absence of India-specific business workflows — Goods and Services Tax (GST), Unified Payments Interface (UPI), WhatsApp Business communication norms, Digital Personal Data Protection (DPDP) Act compliance, and Provident Fund / Employees' State Insurance (PF/ESI) payroll — in official small-business offerings; and (3) absence of India-specific utility workflows (Kruti Dev ↔ Unicode conversion, GATE examination, Indian number formats) in global tool collections.

To address this gap, we present **BharatSkills**, an open-source, India-first skills bundle comprising 35 live skills across business, education, and everyday Indian workflows, authored in English, Hinglish, and Hindi. We describe its design principles, contributor model, and early outcomes, including its first external contribution within two weeks of launch. We argue that localization of agent skills is not translation alone — it requires regulatory, linguistic, and cultural workflow redesign — and we propose a replicable framework for other underserved regions.

**Keywords:** AI agents, agent skills, localization, Hindi, India, LLM, open source, GST, UPI, digital inclusion

---

## 1. Introduction

Large Language Models (LLMs) have shifted from standalone chatbots to *agents* that perform multi-step tasks. A key mechanism enabling this shift is the **skill**: a reusable, human-readable instruction package that encodes domain knowledge, workflow steps, safety rules, and output formats for a specific task.

Skills lower the barrier to contribution — a skill is often a single Markdown file, not a software codebase. In principle, this should democratize who can teach AI systems local knowledge. In practice, this paper shows the opposite has happened so far: the ecosystem reflects the geography of its early contributors.

India presents a critical test case. It has:
- 900M+ internet users, the majority mobile-first and Hindi/Hinglish-preferring in daily communication
- 63M+ micro, small and medium enterprises (MSMEs) operating under GST, UPI, and DPDP — systems with no US equivalent
- A national examination ecosystem (GATE, SSC, UPSC, board exams) with formats unknown to global tools
- Legacy typing systems (Kruti Dev) still required in government work, absent from global converters

If agent skills cannot handle a GST invoice, a UPI payment reminder in Hinglish, or a school fee notice for Indian parents, then AI agents — however powerful — remain foreign tools for a large share of the world's users.

**Research Question:** *To what extent does the current AI agent skills ecosystem serve non-English, non-US workflows, and what design model can close that gap?*

**Contributions of this paper:**
1. A synthesis of audit evidence quantifying the Hindi/India gap in agent skills
2. A taxonomy of three distinct gaps: linguistic, regulatory, and utility
3. BharatSkills as a documented, open-source intervention with replicable design principles
4. A framework for region-first skills bundles for other underserved contexts

---

## 2. Related Work

**Agent skills and tool use.** Recent work on tool-augmented LLMs and agent frameworks has focused on capability benchmarks, safety, and English-language task completion. Localization is rarely a primary evaluation axis.

**LLM multilinguality.** Research on multilingual LLMs shows persistent performance drops for Indic languages compared to English, especially for mixed-script and code-mixed input such as Hinglish (Hindi in Latin script mixed with English) — the de facto written language of urban India on WhatsApp and social media.

**Digital inclusion in India.** Prior ICT4D literature documents that Indian MSMEs adopt technology fastest when it fits existing practices — WhatsApp for business communication, UPI for payments, and vernacular language — rather than requiring behaviour change to a foreign workflow.

This paper sits at the intersection: it applies a localization lens to the *skills layer*, which has received little academic attention compared to the model layer.

---

## 3. Methodology

This is a descriptive and case-study paper based on three sources examined in November–December 2026:

1. **Secondary audit synthesis:** A published audit of ~84,700 community agent skills (and a rescan of 61,650 skills) that classified skills by language and domain. We report its headline finding for Hindi and verify its plausibility against public skill collections.
2. **Primary product analysis:** Manual review of (a) Anthropic's official Small Business plugin skill list (44 skills), checking for presence/absence of GST, UPI, WhatsApp Business, DPDP, and PF/ESI workflows; and (b) a popular open-source tool collection (~86 tools, 41,000+ GitHub stars), checking for Indian utilities.
3. **Case study:** Documentation of BharatSkills from its public GitHub repository — skill count, categories, contributor history, and issue/PR records — all independently verifiable at github.com/Faizee-Asad/BharatSkills.

*Limitation on sources is discussed in Section 8. All BharatSkills claims in Section 6 are drawn from public, timestamped GitHub records.*

---

## 4. Findings: Three Gaps

### 4.1 The Linguistic Gap

In the audited corpus of ~84,700 skills, **zero skills were native Hindi skills**. A rescan of 61,650 skills produced the same result: Hindi = 0.

This is not a claim that no skill can *output* Hindi when prompted. It is a claim about design intent: no skill was authored *for* Hindi-first workflows — Hindi instructions, Hindi output templates, Devanagari handling, and Hinglish code-mixing as the default, not an afterthought.

### 4.2 The Regulatory / Business Gap

Anthropic's Small Business plugin offers 44 skills covering payroll, tax preparation, and invoice chasing — all modelled on US systems.

| Indian workflow | Present in official SMB plugin? |
|---|---|
| GST invoice (CGST/SGST vs IGST logic) | No |
| UPI payment follow-up | No |
| WhatsApp Business messaging norms | No |
| DPDP Act 2023 privacy basics | No |
| PF / ESI / Professional Tax payroll | No |

The gap is structural: CGST+SGST (intra-state) vs IGST (inter-state) is a decision rule with no US analogue. A translated US sales-tax skill would produce a *wrong* Indian invoice.

### 4.3 The Utility Gap

Global tool collections excel at generic developer utilities (JSON formatting, image conversion) but omit Indian utilities that millions use daily: Kruti Dev ↔ Unicode conversion for government typing, GATE score calculation, Indian numbering (lakh/crore) and exam formats. The author's own tools site, UtilzyHub, built these precisely because users searched for them and global collections did not offer them.

**Summary:** The gap is not one missing skill. It is three layers — language, regulation, and everyday utility — missing simultaneously for the same population.

---

## 5. Intervention: BharatSkills — Design

BharatSkills (launched 19 November 2026, MIT licensed) was designed as a direct response, following the proven structure of successful skill bundles (one niche, many small SKILL.md files, a public "missing skills" priority list to invite contributors).

### 5.1 Design Principles

1. **Workflow-first, not translation-first.** Each skill encodes the Indian decision rules (e.g., GST place-of-supply logic, PF/ESI components) before language choice.
2. **Hinglish as a first-class language.** Skills offer English, Hinglish, and Hindi templates where the real user conversation happens — notably for WhatsApp and payment reminders.
3. **No-code contribution.** A skill is one Markdown file with a template and a worked example. A teacher, CA, or shopkeeper can contribute without programming.
4. **Worked examples with verified numbers.** Example: a ₹20,000 service at 18% GST — intra-state: CGST ₹1,800 + SGST ₹1,800 = ₹23,600 total; inter-state: IGST ₹3,600 = ₹23,600 total. Same tax, different split — the exact confusion Indian freelancers face.
5. **Safety by scope.** Skills give process guidance (e.g., DPDP basics, exam planning) and explicitly avoid regulated advice beyond their scope.

### 5.2 Coverage (as of 6 December 2026)

35 live skills, including: `gst-invoice-helper`, `gst-registration-helper`, `upi-payment-followup`, `whatsapp-business-writer`, `salary-slip-india`, `school-fee-reminder`, `hindi-typing-helper`, `exam-planner-india`, `income-tax-basics-india`, `epf-uan-helper`, `scholarship-finder-india`, `thesis-synopsis-helper`, `research-paper-helper`, `final-year-project-helper`, and others across business, school, college/research, and daily-life categories. Full catalog: github.com/Faizee-Asad/BharatSkills

---

## 6. Early Outcomes

Within approximately two weeks of launch:

- **35 skills live**, each validated for structure and scanned for personal data before publication
- **First external contributor:** On 4 December 2026, contributor *pkray2012* had Pull Request #16 merged — worked examples for car-loan and home-loan prepayment in `loan-emi-helper` — verified independently for numerical accuracy before merge. This validates the no-code, example-first contributor model.
- **Discoverability listings:** Listed via PR to community skill collections (e.g., Sagargupta16/awesome-skills PR #55, open at time of writing) and a suggestion issue to ComposioHQ/awesome-claude-skills (#2541), illustrating both the routes and the barriers (that repository restricts PRs to collaborators) for regional bundles to enter global indexes.
- **Open contributor pipeline:** 6 good-first-issues remain open, including regional language translations (Marathi UPI templates; Bengali/Tamil/Telugu WhatsApp templates) — the gap reproducing itself as an invitation.

These are early, small-N outcomes. Their value is as *existence proof*: the demand and the contributor supply both exist when the invitation is written in the local context.

---

## 7. Discussion

**Localization is redesign.** The GST example shows why machine translation of a US skill fails: the underlying tax logic differs. Region-first skills must be authored from the local workflow outward.

**The skills layer is the cheapest inclusion lever.** Retraining a model for Hinglish is expensive. Writing a Hinglish skill is free and can be done by the community that needs it — if ecosystems index, list, and reward such contributions. Currently, listing barriers (contributor-count thresholds, collaborator-only PRs) disproportionately affect new regional projects.

**A replicable pattern.** The same three-gap audit (language / regulation / utility) can be run for other contexts — e.g., Bahasa Indonesia, Swahili, or Brazilian Portuguese (Nota Fiscal, Pix) — and the same bundle design applied. BharatSkills is offered as a template, not only an India project.

---

## 8. Limitations

1. This paper relies in part on a secondary audit; the underlying audit dataset was not re-run in full by the author. The Hindi = 0 finding should be replicated on a public, versioned dataset.
2. BharatSkills outcomes are early (single external contributor at time of writing) and cannot yet support claims about long-term adoption or user task success.
3. No controlled user study has yet measured whether BharatSkills skills improve task accuracy over a base LLM prompted in English. This is the most important next evaluation.
4. The author is the creator of BharatSkills — a clear conflict of interest, mitigated here by restricting outcome claims to public, verifiable GitHub records.

---

## 9. Future Work

1. **Replication audit:** Publish a versioned, open dataset classifying 10,000+ public skills by language, region, and regulatory system.
2. **Task-accuracy evaluation:** Compare base LLM vs LLM + BharatSkills skill on 50 Indian tasks (GST invoices, salary slips, Hindi notices), scored by Indian domain reviewers (CAs, teachers).
3. **Regional language expansion:** Complete Marathi, Bengali, Tamil, and Telugu template sets through community contribution.
4. **Cross-region replication:** Partner with maintainers in one additional region to launch a sister bundle and compare contributor uptake.

---

## 10. Conclusion

The AI agent skills ecosystem, for all its growth, has a localization gap that is measurable, layered, and consequential: zero native Hindi skills in a large audit, no Indian regulatory workflows in official small-business offerings, and no Indian utilities in global collections. BharatSkills demonstrates that a single maintainer from a Tier-3 Indian city, using only Markdown and open-source collaboration, can begin closing that gap — and that contributors will come when the work is framed in their context. Closing the gap at scale will require ecosystems to treat regional skills as first-class citizens in indexing, listing, and evaluation.

---

## References

[1] BharatSkills Repository. github.com/Faizee-Asad/BharatSkills (accessed December 2026).  
[2] Anthropic. Small Business Plugin — skill list (44 skills), official documentation (accessed November 2026).  
[3] Community Agent Skills Audit (~84,700 skills; rescan 61,650 skills), September 2026 — as cited in BharatSkills Blueprint, November 2026. *Replication dataset proposed in Future Work.*  
[4] CorentinTh/it-tools. github.com/CorentinTh/it-tools (accessed November 2026).  
[5] Government of India. Digital Personal Data Protection Act, 2023.  
[6] Government of India. Goods and Services Tax — CGST/SGST/IGST framework, GST Council.  
[7] National Payments Corporation of India. Unified Payments Interface (UPI) product overview.  
[8] elementalsouls/Claude-BugHunter. github.com/elementalsouls/Claude-BugHunter — structural model for skill bundles (accessed November 2026).

*Note for reviewers: References [3] is the paper's weakest link by design transparency — see Limitations. Comments and replication help are welcome via GitHub Issues on the BharatSkills repository.*

---

## Appendix A: How to Cite This Paper

> Faizee, A. (2026). *The Localization Gap in AI Agent Skills Ecosystems: Evidence from Large-Scale Audits and a Case Study of BharatSkills, an India-First Intervention.* Preprint, GitHub. https://github.com/Faizee-Asad/BharatSkills

## Appendix B: Reproducibility

All BharatSkills skills, contributor records, PRs (#16, #55) and issues (#2541 and good-first-issues) cited here are public on GitHub and can be verified without contacting the author.
