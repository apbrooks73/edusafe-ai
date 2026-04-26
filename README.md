# EduSafe AI — School AI Tool Compliance Checker

A free Claude skill that checks AI vendor privacy policies against the data protection regulations that apply to your school.

Paste a vendor's privacy policy (URL or document). Get a traffic-light verdict in minutes.

**🟢 GREEN** — Safe to approve  
**🟡 AMBER** — Issues to resolve before deployment  
**🔴 RED** — Do not deploy without remediation

---

## Regulations covered

| Region | Frameworks checked |
|---|---|
| UK | UK GDPR + ICO Children's Code |
| EU | EU GDPR + EU AI Act (high-risk education category) |
| US | COPPA (under-13) + FERPA + CCPA (California) |
| Australia | Privacy Act 1988 + Australian Privacy Principles |
| Global | EU GDPR as baseline |

---

## How to use

This is a [Claude Code](https://claude.ai/code) skill. To run it:

1. Install Claude Code
2. Load the skill: copy the contents of `edusafe-compliance-checker.md` into your Claude session
3. Follow the setup prompts — declare your school's region, student age range, and use type
4. Paste a vendor privacy policy URL or document text
5. Receive your verdict

---

## What it checks

**UK GDPR:** Lawful basis, data retention periods, right to erasure, data transfers, third-party sharing, special category data

**ICO Children's Code:** Standards 1 (best interests), 4 (data minimisation), 9 (geolocation), 10 (parental controls), 12 (profiling), 13 (nudge techniques)

**EU AI Act:** High-risk classification for student assessment tools (August 2026 deadline)

**COPPA:** Verifiable parental consent, no behavioural advertising to under-13s

**FERPA:** School-authorised purpose only, vendor data use restrictions

**CCPA:** Opt-out of sale/sharing, California privacy rights

**Australian Privacy Principles:** APPs 1, 3, 5, 6, 8, 11

---

## Output

**Summary** (always shown): Traffic-light verdict + 3–5 plain-English findings + single recommended action

**Full report** (on request): Per-framework evidence table with exact quotes from the policy, regulatory citations, and numbered recommended actions

---

## Need more than a tool?

If your school or MAT needs a full shadow AI audit, DPO briefing, or local AI deployment — [Insight Advisory UK](https://insightadvisory.uk) offers compliance consultancy from £3,000.

📧 hello@insightadvisory.uk

---

## Disclaimer

EduSafe AI provides compliance guidance, not legal advice. Consult your legal team for formal opinions.

---

*Built by [Insight Advisory UK](https://insightadvisory.uk)*
