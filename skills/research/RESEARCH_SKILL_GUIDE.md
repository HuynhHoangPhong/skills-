# Research Skill Selection Guide

Source: https://github.com/K-Dense-AI/scientific-agent-skills  
Source commit: `06ce43d059369d7e1d7c3dad9f9df57c120f9368`  
License: see [LICENSE_K_DENSE.md](k-dense/LICENSE_K_DENSE.md) and any skill-specific licenses.

## How to use this guide

1. Identify the actual research task, requested deliverable, source material and constraints.
2. Select the smallest useful set of skills from the table; do not load every skill.
3. Open each selected skill's `SKILL.md` and follow relevant guidance, subject to the user's instructions and the current environment.
4. Check referenced resources or scripts when needed. Explain the selection briefly when it helps the user.
5. Use only available tools and authorized data; verify outputs and report limits or unverified claims.

| Task | Skill | Purpose |
| --- | --- | --- |
| Literature search and synthesis | [literature-review](k-dense/literature-review/SKILL.md) | Find, screen and synthesize research; document search scope and verify original papers. |
| Citations and BibTeX | [citation-management](k-dense/citation-management/SKILL.md) | Verify publication metadata and DOIs, and prepare references. |
| Research questions and hypotheses | [hypothesis-generation](k-dense/hypothesis-generation/SKILL.md) | Develop testable hypotheses and competing explanations. |
| Scientific reasoning | [scientific-critical-thinking](k-dense/scientific-critical-thinking/SKILL.md) | Review assumptions, biases, comparisons and claims. |
| Experimental design | [experimental-design](k-dense/experimental-design/SKILL.md) | Plan controls, randomization and replication; adapt general guidance to ML. |
| Dataset exploration | [exploratory-data-analysis](k-dense/exploratory-data-analysis/SKILL.md) | Inspect supported data, missingness and possible leakage. |
| Computing resources | [get-available-resources](k-dense/get-available-resources/SKILL.md) | Inspect available CPU, GPU, memory and execution limits. |
| Multi-objective optimization | [pymoo](k-dense/pymoo/SKILL.md) | Apply only when the project uses pymoo and its supported version. |
| Machine learning | [scikit-learn](k-dense/scikit-learn/SKILL.md) | Support scikit-learn pipelines, baselines and evaluation. |
| Statistics | [statistical-analysis](k-dense/statistical-analysis/SKILL.md) | Assess statistical assumptions, methods and interpretation. |
| Mathematical checks | [sympy](k-dense/sympy/SKILL.md) | Check symbolic calculations and assumptions; do not treat computation as a general proof. |
| Research plots | [scientific-visualization](k-dense/scientific-visualization/SKILL.md) | Create accurate figures from actual results, preserving uncertainty and provenance. |
| Research writing | [scientific-writing](k-dense/scientific-writing/SKILL.md) | Draft and revise scholarly text tied to evidence. |
| Manuscript review | [peer-review](k-dense/peer-review/SKILL.md) | Critique methods, claims, evidence, figures and limitations. |
| Publication templates | [venue-templates](k-dense/venue-templates/SKILL.md) | Check official current venue requirements and formatting. |
| Document text extraction | [markitdown](k-dense/markitdown/SKILL.md) | Convert supported documents to Markdown for analysis, not layout-preserving editing. |

## Example routes

- Literature review: `literature-review`, optionally `citation-management`.
- AI/NAS planning: `hypothesis-generation`, `scientific-critical-thinking` and `experimental-design`, adapted to the actual benchmark and budget.
- Formula check: `sympy`; document assumptions, domains and limits, and inspect the proof separately.
- Results and figures: `scientific-visualization`, optionally `statistical-analysis` when appropriate to the experimental design.
- Manuscript: `scientific-writing`, `citation-management` and `peer-review`.
- Editable architecture or method diagrams: use the existing `../diagrams/drawio-skill` when appropriate.

## Research integrity and practical limits

- Check papers and citations against original sources; distinguish evidence, assumptions and hypotheses. Never invent results, quotations or references.
- Attribute sources and contributions. Paraphrasing does not eliminate the need for citation. These skills are not a plagiarism-detection service or proof of originality.
- A skill does not grant access to tools, private data, GPU resources, cloud services or paid APIs. Inspect dependencies and network/API behavior before use.
- Source files were hash-checked against the upstream commit; they have not received a complete security audit. Hash matching does not guarantee a file is malware-free.
- Some upstream skills refer to other optional skills not retained in this collection. Check actual dependencies before use and report missing ones.
- Use actual experiments and source data for findings and figures. Record configurations, seeds and costs where applicable.
- Skill discovery differs between applications. This guide cannot force automatic recognition outside a host that reads these instructions; explicit paths remain usable.
