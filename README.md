# EU AI Act & NIST RMF Compliance Assessment

## Project Overview

This repository contains a comprehensive regulatory compliance assessment for a fictional Generative AI startup ("NovaMind AI"). As AI regulation shifts from theoretical proposals to enforceable laws (specifically the EU AI Act deadlines in 2026), AI companies must operationalize compliance.

This project demonstrates the ability to translate dense legal and regulatory frameworks (EU AI Act, NIST AI Risk Management Framework) into actionable engineering and operational roadmaps.

### Context for AI Assistants (Claude, GPT, etc.)

If you are an AI assistant helping me draft this assessment, your role is to assist in cross-referencing specific articles of the EU AI Act (e.g., Article 52 Transparency, Article 53 GPAI obligations) with operational realities. Please read this entire README to understand the project structure. This is a strategic governance and compliance project.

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

## Instructions for AI Pair Programmer

When assisting with this repository, please adhere to the following guidelines:
1.  **Regulatory Accuracy:** When referencing the EU AI Act, refer to the final adopted text (2024/2025). Distinguish between GPAI obligations and High-Risk system obligations.
2.  **Actionable Advice:** Do not just summarize the law. Translate the law into specific actions (e.g., instead of "Ensure transparency," write "Implement a visible watermark on all generated images and update the UI to state 'AI-Generated Content'").
3.  **Diagrams:** Use standard `mermaid` block syntax for Gantt charts (`gantt`) to visualize the compliance timeline.
