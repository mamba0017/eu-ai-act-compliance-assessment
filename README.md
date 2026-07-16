# EU AI Act & NIST RMF Compliance Assessment

## Project Overview

This repository contains a comprehensive regulatory compliance assessment for a fictional Generative AI startup ("NovaMind AI"). As AI regulation shifts from theoretical proposals to enforceable laws (specifically the EU AI Act deadlines in 2026), AI companies must operationalize compliance.

This project demonstrates the ability to translate dense legal and regulatory frameworks (EU AI Act, NIST AI Risk Management Framework) into actionable engineering and operational roadmaps.



## Project Architecture

```text
eu-ai-act-compliance-assessment/
├── README.md                 # This file
├── company_profile.md        # Description of the fictional startup (NovaMind)
├── assessment/
│   ├── risk_classification.md # EU AI Act tiering (Unacceptable, High, Limited, Minimal)
│   ├── eu_ai_act_checklist.csv # Line-by-line compliance gap analysis
│   └── nist_rmf_mapping.md   # Mapping operations to NIST (Govern, Map, Measure, Manage)
├── roadmap/
│   ├── strategic_timeline.md # Q3 2026 - Q2 2027 implementation plan
│   └── resource_allocation.md # Estimated FTE and budget requirements
└── diagrams/
    └── compliance_timeline.md # Mermaid.js Gantt charts
```

## Methodology

### 1. Company Profiling
We define "NovaMind AI" as a B2B enterprise AI assistant built on a fine-tuned open-source foundation model. Defining the product capabilities, user base (EU and US), and data sources is crucial for accurate risk classification.

### 2. Risk Classification (EU AI Act)
We apply the EU AI Act's risk taxonomy to NovaMind's specific use cases:
*   Are any features "Unacceptable Risk" (e.g., biometric categorization)?
*   Are any use cases "High-Risk" (e.g., used in employment decisions or critical infrastructure)?
*   What "Limited Risk" transparency obligations apply?
*   What "General Purpose AI" (GPAI) obligations apply?

### 3. Gap Analysis & Checklist
We create a detailed checklist mapping current (fictional) company practices against specific legal requirements (e.g., Article 53: Technical documentation, copyright policy, training data summaries). For each requirement, we identify the gap and the remediation action.

### 4. NIST AI RMF Integration
Because NovaMind operates in the US as well, we map their governance structure against the NIST AI RMF core functions:
*   **Govern:** Establishing a culture of risk management.
*   **Map:** Identifying context and capabilities.
*   **Measure:** Assessing, analyzing, and tracking risks.
*   **Manage:** Prioritizing and mitigating risks.

### 5. Strategic Roadmap
We synthesize the gap analysis into a prioritized, quarter-by-quarter execution roadmap, estimating the engineering and operational resources required to achieve full compliance before enforcement deadlines.

## Current Development Stage
*   [ ] Draft NovaMind Company Profile
*   [ ] Complete Risk Classification Matrix
*   [ ] Build EU AI Act Compliance Checklist
*   [ ] Complete NIST RMF Mapping
*   [ ] Develop Strategic Timeline
*   [ ] Generate Mermaid.js Gantt Charts
*   [ ] Write Executive Summary


