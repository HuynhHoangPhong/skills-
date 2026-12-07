# AI Engineer Skill Guide

Select the smallest set relevant to the request. Read its SKILL.md and the necessary references before applying it. Inspect the project stack, installed versions, data splits and user constraints before proposing changes.

## Available in this folder

| Task | Skill | Scope |
| --- | --- | --- |
| General Python implementation and review | [python-pro](python-pro/SKILL.md) | Python idioms, typing, packaging and testing; adapt to the project's Python version. |
| Classical machine learning | [scikit-learn](scikit-learn/SKILL.md) | Scikit-learn pipelines, preprocessing, models and evaluation; check installed package version. |

| ML engineering lifecycle | [mle-workflow](mle-workflow/SKILL.md) | Reproducible data, training, evaluation and deployment; scale process to the project. |
| PyTorch development | [pytorch-patterns](pytorch-patterns/SKILL.md) | PyTorch model, data loader and training patterns; check versions and hardware. |
| Document-grounded LLM applications | [rag-architect](rag-architect/SKILL.md) | Retrieval, chunking, embeddings and evaluation; tailor examples and metrics to the project. |
| Embedding or reranker training | [train-sentence-transformers](train-sentence-transformers/SKILL.md) | Sentence Transformers model training, evaluation and configuration. |
| Hugging Face model GPU memory | [hf-mem](hf-mem/SKILL.md) | Estimate memory requirements; validate with a measured small run. |

## Related skills in the existing collection

| Task | Skill path |
| --- | --- |
| Dataset exploration and leakage | [exploratory-data-analysis](../research/k-dense/exploratory-data-analysis/SKILL.md) |
| Research experiments | [experimental-design](../research/k-dense/experimental-design/SKILL.md) |
| Resource inventory | [get-available-resources](../research/k-dense/get-available-resources/SKILL.md) |
| Results figures | [scientific-visualization](../research/k-dense/scientific-visualization/SKILL.md) |
| Software testing | [test-master](../testing/test-master/SKILL.md) |
| Deployment and CI/CD | [devops-engineer](../DevOps/devops-engineer/SKILL.md) |

## Provenance

- python-pro: https://github.com/Jeffallan/claude-skills/tree/main/plugin/skills/python-pro ; commit `a18b83dc75227e1900e1cdd450d5834dd6cf7e9f`; see LICENSE_JEFFALLAN.txt.
- scikit-learn: copied from the existing K-Dense collection; upstream https://github.com/K-Dense-AI/scientific-agent-skills/tree/main/skills/scikit-learn ; commit `06ce43d059369d7e1d7c3dad9f9df57c120f9368`; see LICENSE_K_DENSE.md. The two local copies are independent; update both deliberately.

- mle-workflow and pytorch-patterns: https://github.com/affaan-m/ECC ; commit `4adeee6732a12d1540f49a4d50a38ce8c97f9a53`; see LICENSE_AFFAAN-M.txt.
- train-sentence-transformers and hf-mem: https://github.com/huggingface/skills ; commit `76ef7acae7287a2263351fe5cadbef382878bac2`; see LICENSE_HUGGINGFACE.txt.
- rag-architect: https://github.com/Jeffallan/claude-skills ; commit `a18b83dc75227e1900e1cdd450d5834dd6cf7e9f`; see LICENSE_JEFFALLAN.txt.

## Working principles

Keep test data independent of model selection; verify preprocessing is fitted on the proper split and flag suspected leakage. Use baselines, record seeds and configuration, and report uncertainty and missing evidence. Never fabricate metrics or claims. Do not assume a skill grants resources, tools or permissions. Inspect third-party scripts, dependencies and services before execution. The files were checked against their sources but not fully security-audited.
