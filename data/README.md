# Medicare reference files

[Medicare Chat Assistant](../README.md) · [Yohannes Azeze (@yazeze2)](https://github.com/yazeze2)

The public repository contains the three files below. The [initial timing experiment](../notebooks/01_initial_inference_latency_test.ipynb) generated text directly from a prompt. It did not retrieve passages from these files.

| File | Contents | Potential use |
| --- | --- | --- |
| [Enrollment periods guide (PDF)](enrollment/understanding-medicare-advantage-and-medicare-drug-plan-enrollment-periods.pdf) | Medicare Advantage and prescription drug plan enrollment periods | Check whether a retrieved passage keeps its heading and page reference |
| [HCPCS lookup (CSV)](lookup/HCPCS_2020.csv) | The file is labeled 2020 | Test exact procedure-code lookup separately from semantic search |
| [Cost parameters (YAML)](costs/amounts_2025.yaml) | Year-specific amounts labeled 2025 | Test whether a lookup uses the requested year |

The files span different years. They are experimental inputs, and their currency and completeness have not been validated for decisions about care, benefits or billing.

## Proposed additions

The Medicare & You handbook, benefit and claims-processing manuals, and coverage determinations are candidates for future retrieval experiments. They are absent from this snapshot. Before adding material, record the publisher, source URL, publication date and effective period. Keep private health information and model credentials out of the repository.
