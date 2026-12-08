# Public evidence index

This index links public claims to inspectable evidence, distinguishing publisher records, author-reported research metadata and synthetic computational outputs. It does not certify private employment records or unpublished manuscripts.

| ID | Claim and scope | Public evidence | Status |
| --- | --- | --- | --- |
| E-001 | Published 2022 article on socioemotional skills, metacognition and emotion regulation in higher education internships | [Publisher record](https://revistafacso.ucentral.cl/index.php/liminales/article/view/685) · [DOI](https://doi.org/10.54255/lim.vol11.num22.685) | Publisher-verified bibliography |
| E-002 | University Pathways uses simulated longitudinal educational trajectories; no real participants | [Design and code](../05-reproducible-examples/university-pathways/README.md) · [Python](../05-reproducible-examples/university-pathways/analysis.py) | Synthetic, executed |
| E-003 | Outcome definitions, denominators, competing first events and conditional employment affect the estimand | [Results and interpretation](../05-reproducible-examples/university-pathways/RESULTS_INTERPRETATION.md) · [Output](../05-reproducible-examples/university-pathways/results/summary.json) | Synthetic, documented |
| E-004 | Selected numerical quantities are independently recalculated in base R; automated checks recorded | [R code](../05-reproducible-examples/university-pathways/validation.R) · [Joint CI run](https://github.com/cjofbar-sys/research-portfolio/actions/runs/42448180637) | Selected checks only, not universal model validation |
| E-005 | Gaussian GEE and student random-intercept mixed model compared on a simulated event-selected panel; singular covariance warning retained despite reported convergence | [Comparison and diagnostics](../05-reproducible-examples/university-pathways/MULTILEVEL_RESULTS_INTERPRETATION.md) · [Output](../05-reproducible-examples/university-pathways/results/multilevel_comparison.json) · [CI](https://github.com/cjofbar-sys/research-portfolio/actions/runs/42754180525) | Synthetic, executed; no causal identification or psychological mechanism inferred |
| E-006 | Separate longitudinal multilevel example provides public Python code; R counterpart and numerical parity remain planned | [Example documentation](../05-reproducible-examples/longitudinal-multilevel/README.md) | Code available; execution not independently verified in this audit |
| E-007 | Current research programme and four analytical lenses | [Programme overview](../01-research-program/README.md) · [Website Research](https://cristianjofrebarrera.com/research) | Author's evolving programme; not four completed studies |
| E-008 | Current author-reported scholarly work and editorial stages | [Website writing and research outputs](https://cristianjofrebarrera.com/about#rec-pub) · [Scholarly outputs](../06-scholarly-outputs/README.md) | Unpublished stages are self-reported, not publisher verification |
| E-009 | High-level descriptions of LifeProject, Research Studio and Observatorio SAP–IA | [Selected systems](../03-selected-projects/README.md) | Research infrastructure descriptions, not efficacy or validation claims |

The researcher's contribution to the public computational case is documented in its repository and source attribution. This index does not independently certify individual coding effort or proficiency. The synthetic case demonstrates methodological reasoning, not empirical findings about actual students.

Private employment evidence, participant data, unpublished manuscripts, credentials and private repository links are excluded. Public claims about appointments, assessment roles, training and scholarly service will be added only after source and disclosure review.

Updated 2026-12-08.
