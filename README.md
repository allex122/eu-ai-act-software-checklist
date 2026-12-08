# EU AI Act Software Compliance Checklist & Sector Dataset (Regulation 2024/1689)

Open dataset and developer checklist mapping **55 AI software use cases** to statutory risk tiers, enforcement dates, obligations, exemptions, and Article 99 administrative fine ceilings under **Regulation (EU) 2024/1689** (the European Union Artificial Intelligence Act).

Live interactive tool: [https://aiactcheck.site/](https://aiactcheck.site/)
Full 55-sector index: [https://aiactcheck.site/check/](https://aiactcheck.site/check/)
Regulatory glossary (24 terms): [https://aiactcheck.site/glossary/](https://aiactcheck.site/glossary/)

---

## Included Files

- `eu-ai-act-software-sectors.json`: Machine-readable JSON catalog of all 55 software sectors (`slug`, `name`, `tier`, `articleRef`, `deadline`, `maxFine`, `summary`, `keyRequirements`, `exemptions`, `recommendedActionPlan`, `url`).

## Statutory Enforcement Timeline (Regulation (EU) 2024/1689)

| Milestone Date | Scope | Maximum Penalty Reference (Article 99) |
|---|---|---|
| February 2, 2025 | Prohibited AI practices (Article 5) & AI literacy (Article 4) | Up to EUR 35M or 7% global turnover |
| August 2, 2025 | General-Purpose AI (GPAI) obligations & governance (Articles 51-55) | Up to EUR 15M or 3% global turnover |
| August 2, 2026 | General application: Annex III High-Risk AI & Article 50 Transparency | Up to EUR 15M or 3% (High Risk) / EUR 7.5M or 1.5% (Transparency) |
| August 2, 2027 | High-risk AI embedded in Annex I regulated products | Up to EUR 15M or 3% global turnover |

## Quick Self-Assessment Matrix

| Risk Tier | Primary Legal Anchor | Typical Software Examples | Self-Assessment Badge |
|---|---|---|---|
| Prohibited AI | Article 5 | Social scoring, workplace emotion inference, untargeted facial scraping | [Check](https://aiactcheck.site/?result=banned) |
| High Risk | Article 6 & Annex III | Resume screening, credit scoring, biometric ID, critical infrastructure, clinical triage | [Check](https://aiactcheck.site/?result=high) |
| General-Purpose AI | Articles 51-55 | Foundation model providers, fine-tuned GPAI APIs with systemic risk triggers | [Check](https://aiactcheck.site/?result=gpai) |
| Limited Risk | Article 50 | Customer support chatbots, synthetic media / deepfake generators, AI content labeling | [Check](https://aiactcheck.site/?result=limited) |
| Minimal Risk | Recitals & Voluntary Codes | Spam filters, search ranking, inventory forecasting, non-regulated productivity tools | [Check](https://aiactcheck.site/?result=minimal) |
| Out of Scope | Article 2 | Purely personal non-professional use, pre-release R&D (Article 2(8)) | [Check](https://aiactcheck.site/?result=out_of_scope) |

## Embeddable Self-Assessment Badges

You can embed a static SVG self-assessment status badge in your repository README after running the [60-second client-side quiz](https://aiactcheck.site/):

```markdown
[![EU AI Act Self-Assessment](https://aiactcheck.site/badges/minimal.svg)](https://aiactcheck.site/?result=minimal)
```

Available badge endpoints:
- `https://aiactcheck.site/badges/minimal.svg`
- `https://aiactcheck.site/badges/limited.svg`
- `https://aiactcheck.site/badges/high.svg`
- `https://aiactcheck.site/badges/gpai.svg`
- `https://aiactcheck.site/badges/out_of_scope.svg`
- `https://aiactcheck.site/badges/banned.svg`

## Disclaimer

This repository provides structured technical and informational references mapped to the published text of Regulation (EU) 2024/1689. It does not constitute legal advice. Consult qualified EU legal counsel before making formal conformity or CE-marking determinations.

## License

MIT
