# WorkforceInsightMesh — Capability Scope

## Status convention

- **Proposed:** included in the product direction, but not implemented or validated.
- **Open:** requires product discovery or an explicit owner decision.
- **Excluded:** not part of the current authorized product scope.

No capability in this document is a claim of current software functionality.

## Proposed capability areas

| Capability | Intended outcome | Status | Evidence still needed |
|---|---|---|---|
| Authorized workforce data context | Bring relevant HR, attendance, sales, and operational records into a coherent view | Proposed | Source owners, permitted fields, freshness, definitions, and lawful purpose |
| Role-aware employee profiles | Interpret information against role, team, and relevant work context | Proposed | Role taxonomy, job-family variation, and employee review/correction needs |
| Contextual performance trends | Help users understand changes without treating a single metric as a complete judgment | Proposed | Valid metrics, comparison periods, workload/shift context, and confounding factors |
| Meaningful-change highlights | Surface changes that may deserve human examination | Proposed | Thresholds, false-positive tolerance, subgroup impact, and explanation quality |
| Evidence-based review summaries | Prepare drafts that cite the records and context used | Proposed | Manager usefulness, employee contestability, evidence coverage, and bias evaluation |
| Training recommendations | Suggest development topics related to a role or observed evidence gap | Proposed | Skill definitions, training availability, outcome measures, and employee choice |
| Transparency and correction | Make sources, limitations, and correction paths understandable | Required product constraint; not implemented | Employee research, governance ownership, and applicable legal review |

## Data scope

The authorized product description names four broad source domains:

1. HR information.
2. Attendance information.
3. Sales information.
4. Operational information.

The actual systems, fields, refresh frequency, identity matching, access rights, retention periods, and permissible combinations remain open. No connector or data-sharing agreement is confirmed.

Only information necessary for a clearly defined purpose should be considered. Sensitive or special-category personal data, private communications, biometric information, and inferred health or emotion data are not part of the current scope.

## Interpretation rules

- A metric is not a complete measure of an employee's performance.
- Role, workload, team, shift, territory, opportunity, and operational conditions may materially affect interpretation.
- Observed records, derived measures, hypotheses, and human judgments must remain distinguishable.
- Missing or stale data means insufficient evidence; it does not establish poor performance.
- A trend or association does not establish causation.
- Draft summaries and training suggestions require human review and may be rejected or corrected.

## Excluded capabilities

The current scope excludes:
- automated hiring, candidate selection, promotion, compensation, discipline, termination, or task-allocation decisions;
- universal employee scores, leaderboards, or hidden risk rankings;
- covert or continuous surveillance;
- emotion, personality, motivation, or protected-attribute inference;
- monitoring of private messages, personal devices, or off-duty activity;
- replacing HRIS, payroll, attendance, sales, or operational systems of record;
- cross-employer employee-data pooling;
- claims of objective or unbiased performance measurement.

## Trust and regulatory boundary

The EU AI Act identifies certain worker-monitoring and worker-performance-evaluation systems as employment-related high-risk use cases. A future product use case may therefore require high-risk classification analysis, appropriate human oversight, documentation, worker information, and other deployer/provider obligations. Profiling of natural persons is specifically relevant to the Article 6(3) exception rules. No compliance determination is made here.

References:
- [EU AI Act — Regulation (EU) 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng)
- [Article 6 — classification rules](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-6)
- [Annex III — employment use cases](https://ai-act-service-desk.ec.europa.eu/en/ai-act/annex-3)
- [Article 26 — deployer obligations](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-26)

Before real employee data is used, a responsible owner must resolve purpose, lawful basis, proportionality, transparency, access, retention, correction, worker-representation, and jurisdiction-specific employment requirements.

## Open scope decisions

The first role family, industry, metric definitions, minimum data set, comparison method, recommendation boundaries, employee access model, and success measures remain open. No technical architecture or implementation approach is selected.
