# Public tender analysis agent (LLM)

> 🇪🇸 Resumen en español más abajo.

An LLM agent that reads the documents of a Spanish public tender (administrative and technical specifications, *PCAP* and *PPT*, plus annexes) and returns a reasoned **GO / CONDITIONAL GO / NO-GO** verdict on whether the company should bid.

I designed it during my internship in Operations at a digital health company, where it ran as a Gemini Gem. Before it, each tender was read and assessed by hand. The team estimated it saved **around 400 hours of manual work per month**.

This repo contains an improved, anonymised version of the agent's instructions. No company data, tender documents or client information are included.

## How it fits in the workflow

```
Procurement platform alert (email)
        │
        ▼
avisos-licitaciones-a-google-sheets  →  Google Sheet with open tenders
        │                                (Verdict and Justification columns left empty)
        ▼
Tender analysis agent (this repo)    →  executive summary, requirements check,
        │                                award criteria, fit score, verdict
        ▼
JSON summary  →  Verdict / Justification columns in the sheet  →  sales team decides
```

The intake step is in [avisos-licitaciones-a-google-sheets](https://github.com/franchochabier-lendines-portoles/avisos-licitaciones-a-google-sheets).

## What the agent does

For each tender it follows a fixed sequence:

0. **Document check**: lists the documents received and flags missing ones.
1. **Red-flag filter**: checks the company's deal-breakers first (minimum budget, deadlines, penalties…) and stops early with a NO-GO if one is clearly breached.
2. **Executive summary**: contracting authority, file number, lots, budget with and without VAT, estimated value, duration, deadlines, guarantees.
3. **Eligibility (PCAP)**: financial and technical solvency compared with the company profile (✅ / ⚠️ / ❌), mandatory resources, subcontracting, restrictive clauses.
4. **Technical scope (PPT)**: deliverables, integrations, security, SLAs and penalties, risks and ambiguities.
5. **Award criteria**: formula-based vs. judgement-based points, price formula, minimum thresholds, abnormally low bids.
6. **Economic viability**: only with data actually available in the documents or profile.
7. **Fit score (0–100)**: weighted score across five blocks, used as support, never overriding a hard requirement.
8. **Verdict**: GO / CONDITIONAL GO / NO-GO with 3–5 sourced reasons, clarification questions and where to focus the technical proposal.
9. **JSON summary** ready to log in a tracking sheet.

### Rules that keep it reliable
- **No made-up data**: anything not in the documents is reported as *not specified*.
- **Traceability**: every critical requirement, risk or amount cites its document and clause/page.
- **Facts vs. judgement**: what the tender says is kept apart from the agent's assessment.

## What I improved over the original

- Fail-fast **red-flag check** before the full analysis.
- **Document check** step and explicit handling of missing company-profile fields.
- **Solvency check against the company profile**, not just extraction.
- **Weighted fit score** to make verdicts consistent across tenders.
- **Per-lot analysis** and detection of contradictions between documents.
- **JSON output** to plug the verdict straight into the Google Sheets pipeline.

## Use it

1. Open [`prompts/analista-licitaciones.es.md`](prompts/analista-licitaciones.es.md) and fill in the **company profile** block.
2. Paste the whole prompt as the instructions of a Gemini Gem, a Claude Project or a custom GPT.
3. Upload the tender documents (PDF) and ask for the analysis.

The prompt is in Spanish because the tenders it analyses are Spanish public procurement documents.

---

<details>
<summary>🇪🇸 Resumen en español</summary>

Agente de IA que analiza los pliegos de una licitación pública (PCAP, PPT y anexos) y emite un veredicto razonado **GO / GO CONDICIONADO / NO-GO** sobre si presentar oferta. Lo diseñé durante mis prácticas en Operaciones en una empresa de salud digital, donde funcionaba como Gem de Gemini; el equipo estimó un ahorro de unas **400 horas de trabajo manual al mes**.

Este repositorio contiene una versión mejorada y anonimizada de las instrucciones del agente: control de documentación, filtro previo de líneas rojas, ficha ejecutiva, solvencia comparada con el perfil de la empresa, alcance técnico y SLA, criterios de adjudicación, viabilidad económica, puntuación de encaje (0-100), veredicto con fuentes y resumen en JSON para volcarlo a la hoja de seguimiento de [avisos-licitaciones-a-google-sheets](https://github.com/franchochabier-lendines-portoles/avisos-licitaciones-a-google-sheets).

Para usarlo: rellena el bloque de perfil de empresa en [`prompts/analista-licitaciones.es.md`](prompts/analista-licitaciones.es.md), pégalo como instrucciones de un Gem, un proyecto de Claude o un GPT personalizado, y sube los pliegos.

</details>
