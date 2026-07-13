# MSc Thesis Writing Plan

Working title: **Dynamic Spatio-Temporal Route-Aware Graph Neural Networks for ETA Prediction**

Target length: about **70 thesis pages** excluding bibliography and appendices. Use LaTeX with a `report` or university thesis class, one chapter per file, BibTeX/BibLaTeX references, and a `figures/` tree copied or linked from the publication folders.

## Thesis Narrative

The thesis should tell one coherent story:

1. ETA prediction is inherently path-dependent and time-dependent: the same origin and destination can produce different arrival times depending on the planned route, local traffic interactions, and recent congestion evolution.
2. Existing open datasets and models usually expose only part of this picture: trajectories without explicit graph route state, sensor graphs without individual vehicle routes, or proprietary production systems with no reproducible data.
3. This creates the central dataset gap: there is no convenient public benchmark that combines road-network graph structure, per-vehicle dynamics, explicit route context, temporal snapshots, and ETA labels.
4. The thesis therefore builds two complementary graph-based evaluation domains: a controlled SUMO simulation dataset where routes and traffic state are fully observable, and a Porto-G conversion of real Porto taxi trajectories to test whether the representation transfers to real-world traces.
5. DSTRA-GNN uses this representation through dynamic vehicle-centered graph snapshots, explicit remaining-route encoding, temporal aggregation, and a Mixture-of-Experts ETA head.
6. Experiments on SUMO and Porto-G show why graph representation, route awareness, and temporality matter: each adds measurable value, and the full model is competitive with strong trajectory-native baselines on Porto.

The thesis should **not** present the dataset generator tool or web validation platform as primary research contributions. They are implementation infrastructure. Discuss them only as needed to explain how the datasets were produced, how route matching/conversion works, and why the resulting experimental setup is credible.

## Publication Basis

The thesis is based on three related research contributions that should be cited where relevant.

1. **I3E 2025 foundation paper**: `Estimating Accurate Traffic Time by Smart Simulative Route Predictions`.
   - Status: published in the I3E 2025 proceedings.
   - DOI: `10.1007/978-3-032-06164-5_1`.
   - Thesis role: this paper is the foundation for the route-awareness direction. It motivates the idea that ETA and route choice should account for route-specific traffic conditions rather than relying only on static shortest paths or general traffic summaries.
   - Use in thesis:
     - Cite it in Chapter 1 when introducing the route-awareness motivation.
     - Cite it in Chapter 2 when discussing routing, route-aware ETA, and the transition from heuristic route-aware simulation to learned route-aware graph models.
     - Cite it in Chapter 4 or the discussion when explaining how DSTRA-GNN extends the earlier route-aware idea from heuristic simulation toward learned dynamic graph representation.
   - Bibliography key: `SmartSimulativeRoute2025`.

2. **NiDS 2026 paper**: `Route-Aware Dynamic Traffic Graphs for ETA: Dataset Generation and Interactive Model Testing`.
   - Status: accepted and expected to be published before the thesis defense.
   - Thesis role: this paper supports the dataset-generation and conversion contribution. It shows that the generated SUMO and Porto-converted graph datasets are coherent, learnable, and usable for ETA modeling.
   - Use in thesis:
     - Cite it in Chapter 3 when explaining the SUMO construction path, Porto conversion path, route matching, graph schema, and dataset learnability.
     - Cite it in the reproducibility appendix for implementation and dataset-construction details.
     - Mention its dataset-validity results briefly, but do not turn the thesis into a web-platform thesis.
   - Bibliography status: use the provisional BibTeX key `tordjman2026nids`. Add DOI once published.

3. **SNCS 2026 paper**: `Accurate ETA Prediction Using Dynamic Route-Aware Graph Neural Networks for Improved Urban Mobility and Well-Being`.
   - Status: accepted in SN Computer Science.
   - DOI: `10.1007/s42979-026-05212-0`.
   - Thesis role: this paper is the core model contribution. The thesis should be a longer, more detailed version of this paper, with expanded motivation, dataset discussion, methodology, experiments, limitations, and appendices.
   - Use in thesis:
     - Cite it when introducing DSTRA-GNN as prior published/accepted work by the thesis author.
     - Use it as the primary source for Chapters 4, 5, and 6.
     - Expand the paper rather than merely copying it. Add more explanation, derivations, design rationale, and limitations.
   - Bibliography key: `tordjman2026sncs`.

## Writing Style

- Prefer clear, direct sentences.
- Avoid semicolons. Use a period or comma instead unless a semicolon is truly needed to avoid ambiguity.
- Position the thesis as a complementary research contribution. Do not frame existing trajectory-based or sensor-based work as inferior.
- Introduce machine learning as the approach used in this thesis, not as the only way to improve ETA.

## Recommended LaTeX Structure

Proposed repository layout:

```text
thesis/
  main.tex
  frontmatter/
    abstract.tex
    acknowledgements.tex
  chapters/
    01_introduction.tex
    02_background_related_work.tex
    03_dataset_generation_representation.tex
    04_model_methodology.tex
    05_experimental_protocol.tex
    06_results_analysis.tex
    07_discussion_conclusion.tex
  appendices/
    a_route_matching.tex
    b_feature_schema.tex
    c_reproducibility.tex
  references.bib
  figures/
```

Recommended base class:

```latex
\documentclass[12pt,a4paper]{report}
\usepackage[margin=2.5cm]{geometry}
\usepackage[T1]{fontenc}
\usepackage[utf8]{inputenc}
\usepackage{graphicx,booktabs,amsmath,amssymb}
\usepackage{algorithm,algpseudocode}
\usepackage{tikz}
\usepackage[numbers,sort&compress]{natbib}
\usepackage[hidelinks]{hyperref}
\usepackage[nameinlink,capitalize]{cleveref}
\onehalfspacing
```

If the Open University provides an official thesis class or cover template, use that instead of plain `report`.

## Chapter Plan and Page Budget

### Front Matter, 3-5 pages

Sources:
- `MyPapers/SNCS2026v2/Springer/main/sections/abstract.tex`
- `MyPapers/NIDS2026/sections/abstract.tex`
- `MyPapers/OPU_Project_22997/Project_Report/latex/chapters/abstract.tex`

Content:
- Thesis abstract: combine the dataset-gap motivation, graph representation, SUMO/Porto-G construction, and DSTRA-GNN model contribution.
- Publication note: if appropriate for the university format, mention that parts of the thesis are based on the accepted NiDS 2026 and SNCS 2026 papers.
- Acknowledgements and funding.
- Table of contents, list of figures, list of tables.

The abstract should not read like a paper abstract only. It should state the broader thesis arc: dataset gap, graph representation, SUMO and Porto-G construction, model, and evaluation.

### Chapter 1: Introduction, 7-8 pages

Primary sources:
- SNCS introduction
- NIDS introduction
- OPU project report introduction
- I3E 2025 foundation paper for route-awareness motivation, cite as `SmartSimulativeRoute2025`

Sections:
- Motivation: ETA in navigation, dispatch, logistics, urban reliability.
- Problem: route intent is usually hidden or proprietary, and open reproducible ETA datasets are limited.
- Graph-based representation:
  - roads and junctions are naturally structured as a network.
  - local traffic effects propagate through topology.
  - vehicle interactions can be represented as dynamic graph relations.
- Route awareness:
  - ETA depends on the remaining path, not only current position.
  - route state resolves ambiguity between vehicles with similar current locations but different future paths.
- Temporal context:
  - congestion has momentum and cannot be fully inferred from a single snapshot.
  - recent road states give context for buildup, dissipation, and recurring traffic patterns.
- Dataset gap:
  - public trajectory datasets rarely expose planned routes and road-graph dynamics.
  - public sensor datasets are graph-based but usually not vehicle-level route-aware ETA datasets.
  - production route-aware ETA systems are not reproducible.
- Research questions:
  - Can simulation and real trajectories be converted to one route-aware dynamic graph representation?
  - Does explicit route state improve graph-native ETA prediction?
  - Does temporal context compound the value of dynamic graph and route features?
  - Can a graph-native model be competitive with trajectory-native baselines on Porto?
- Contributions:
  - A route-aware dynamic graph representation for ETA.
  - A controlled SUMO graph dataset motivated by the absence of open route-aware dynamic ETA data.
  - A Porto trajectory conversion path that tests the representation on real-world traces.
  - DSTRA-GNN architecture.
  - SUMO and Porto-G/Porto-T evaluation protocol.
  - Empirical evidence isolating the value of graph structure, route awareness, and temporal context.
- Thesis organization.

Key thesis framing:
- The thesis is not a tool/platform thesis. The generator and conversion implementation are support work for the scientific question.
- The core is: dataset gap -> graph/route/temporal representation -> model -> evidence.
- NiDS and SNCS are direct thesis contributions. NiDS supports dataset construction and learnability. SNCS is the core DSTRA-GNN research result.

### Chapter 2: Background and Related Work, 10-11 pages

Primary sources:
- `SNCS2026v2/Springer/main/sections/related_work.tex`
- `NIDS2026/sections/related_work.tex`

Sections:
- ETA prediction task and metrics.
- Classical and tabular ETA models: AVG, LR, GBM, historical speed methods.
- Trajectory-native ETA models: DeepTTE, MetaTTE, WDR, STNN.
- Traffic forecasting with graph neural networks: DCRNN, ST-GCN, Graph WaveNet.
- Route-aware graph ETA in production systems: Google Maps, ConSTGAT, DuETA.
- Traffic simulation and open dataset construction: SUMO, TraCI, OSM, Porto taxi.
- Positioning table: whether each method uses road graph, vehicle dynamics, explicit route, public data.

Writing goal:
- Expand beyond the paper version by explaining why sensor forecasting, trajectory ETA, and route-aware production ETA are adjacent but different tasks.
- End with a clear research gap: open, vehicle-centered, route-aware, temporal graph ETA with reproducible evaluation.

### Chapter 3: Dataset Gap, Construction, and Shared Representation, 14-15 pages

Primary sources:
- `NIDS2026/sections/system_overview.tex`
- `NIDS2026/sections/dataset_representation.tex`
- `OPU_Project_22997/Project_Report/latex/chapters/dataset_and_representation.tex`
- Accepted NiDS 2026 paper, cite as `tordjman2026nids`

Sections:
- Dataset gap and design requirements:
  - graph topology.
  - per-vehicle state.
  - explicit route context.
  - temporal snapshots.
  - aligned ETA labels.
- Two construction paths feeding one graph schema.
- Simulation path:
  - why SUMO was needed: controllability, observability, reproducible routes, dense labels, and controlled traffic regimes.
  - SUMO scenario generation.
  - Zones, vehicle schedules, routes, snapshots.
  - Static and dynamic graph extraction.
- Trajectory path:
  - why Porto was chosen: open, dense GPS trajectory data, year-long taxi coverage, established ETA benchmark status through DeepTTE/MetaTTE-style work.
  - Porto taxi source.
  - OSM/SUMO network preparation.
  - trajectory repair, splitting, route inference.
- Route matching:
  - bounding-box subnetwork.
  - heading/distance candidate scoring.
  - multi-start A* route extraction.
  - keep implementation detail concise. Cite the associated dataset/conversion paper for full implementation details.
- Shared graph representation:
  - static junction nodes and road edges.
  - dynamic vehicle nodes.
  - dynamic interaction edges.
  - route suffix and ETA labels.
  - snapshot and label synchronization.
- Dataset learnability:
  - briefly report that the accepted NiDS paper evaluated the generated simulation and conversion datasets with a compatible ETA model.
  - use this as evidence that the generated datasets are not only syntactically valid but also learnable.
  - keep the focus on dataset validity, not on the web evaluation platform.
- Feature schema summary.

Figures/tables to reuse:
- Simplified construction-path figure, edited to remove web validation.
- static/dynamic graph schema.
- route matching bounding-box and split figures.
- dataset feature tables from the OPU report, shortened in the main text.

Move bulky feature tables to Appendix B if they consume too many pages.

Do **not** include desktop application screenshots or web evaluation screenshots in the main thesis.

### Chapter 4: DSTRA-GNN Methodology, 10-11 pages

Primary sources:
- `SNCS2026v2/Springer/main/sections/methodology.tex`
- SNCS TikZ model figures in `MyPapers/SNCS2026v2/figures/`
- Accepted SNCS 2026 paper, cite as `tordjman2026sncs`

Sections:
- Formal task definition:
  - dynamic graph snapshots.
  - vehicle-level ETA target.
  - temporal window.
- Input representation:
  - road-edge features.
  - vehicle features.
  - dynamic edges.
  - remaining-route sequence.
- Graph encoder:
  - static and dynamic message passing.
  - vehicle-centered embedding.
- Route encoder:
  - edge-ID embeddings.
  - remaining-route aggregation.
- Temporal module:
  - GRU over road-edge state windows.
  - relation to temporal congestion buildup.
- Mixture-of-Experts ETA head:
  - expert routing.
  - regression output.
- Training objective and implementation details.
- Ablation variants A1-A6:
  - static only.
  - dynamic edges.
  - dynamic plus route.
  - temporal base.
  - temporal dynamic.
  - full temporal route-aware model.

Figures to reuse:
- `fig_model_twopanel.tikz`
- `fig_dynamic_graph.tikz`
- `fig_route_encoder.tikz`
- `fig_temporal_moe_eta.tikz`
- optional detailed GRU/Transformer figures if needed.

Writing goal:
- Make this chapter more tutorial than the paper. Define every tensor and module once so the experimental chapters can be concise.

### Chapter 5: Experimental Protocol, 7-8 pages

Primary sources:
- `SNCS2026v2/Springer/main/sections/experiments.tex`
- `SNCS2026v2/Springer/METATTE_EXPERIMENT_PROTOCOL.md`
- `SNCS2026v2/Springer/MODEL_TRAINING_MATRIX.md`
- Accepted SNCS 2026 paper, cite as `tordjman2026sncs`

Sections:
- Datasets:
  - SUMO graph snapshots.
  - Porto-G graph-converted snapshots.
  - Porto-T trajectory baselines.
- Split policy:
  - SUMO two weeks train, one validation, one test.
  - Porto train 2013-07-01 to 2014-02-28, validation 2014-03-01 to 2014-04-01, test 2014-05-01 to 2014-07-01.
- Evaluation protocol:
  - MetaTTE-aligned 315-945 s range.
  - SUMO p95-filtered view.
  - one prediction per trip start where applicable.
- Metrics:
  - MAE, RMSE, MAPE.
  - optionally MedAE/P90/P95 in thesis if available from project report or reruns.
- Baselines:
  - AVG, LR, GBM, TEMP.
  - Route-sum.
  - DCRNN.
  - DeepTTE, MetaTTE, WDR, STNN.
- Seeds, model selection, leakage controls.

Figures/tables:
- dataset statistics table from SNCS.
- distribution plots for SUMO, Porto-T, Porto-G.
- speed/volume by hour plots.

Important clarification:
- Porto-G and Porto-T originate from the same raw Porto dataset but are not exact trip-identical test populations. The thesis should state this plainly.

### Chapter 6: Results and Analysis, 12-13 pages

Primary sources:
- `SNCS2026v2/Springer/main/sections/results.tex`
- `SNCS2026v2/Springer/main/sections/discussion.tex`
- `SNCS2026v2/Springer/PAPER_RESULTS_FINAL.md`
- Accepted SNCS 2026 paper, cite as `tordjman2026sncs`

Sections:
- Ablation results on Porto-G:
  - A1 93.29 s MAE to A6 68.05 s.
  - route awareness and temporal context as main gains.
- Ablation results on SUMO protocol range:
  - A1 80.10 s MAE to A6 54.75 s.
- SUMO p95-filtered results:
  - A6 72.44 s MAE.
  - comparison to AVG/LR/GBM/Route-sum/DCRNN.
- Porto baseline comparison:
  - DSTRA-GNN A6 68.05 s MAE.
  - DeepTTE 68.59 s, MetaTTE 69.46 s.
  - explain cross-representation comparison.
- Error by trip-duration bin.
- Interpretation:
  - route intent dominates non-temporal gains.
  - dynamic edges help more under denser SUMO conditions.
  - temporal context complements spatial and route structure.
  - graph-native model is competitive with trajectory-native baselines.

Figures/tables:
- SNCS ablation tables.
- baseline comparison tables.
- `dstra_trip_duration_bin_mae.png`.
- optional ablation progression TikZ figure.

Writing goal:
- Separate "what happened" from "why it matters." Use tables first, then interpret. Avoid overstating Porto comparisons because Porto-G and Porto-T are not paired.

### Chapter 7: Discussion, Limitations, and Conclusion, 8-9 pages

Primary sources:
- SNCS discussion and conclusion.
- NIDS discussion/conclusion.
- OPU report discussion.

Sections:
- Summary of contributions.
- Scientific interpretation:
  - graph representation matches the structure of the road network and supports local interaction modeling.
  - route state resolves destination/path ambiguity.
  - dynamic edges encode local context.
  - temporal aggregation captures congestion evolution.
- Practical implications:
  - public route-aware dynamic graph ETA benchmark.
  - graph-native alternative to trajectory-native models.
- Dataset construction rationale:
  - SUMO was necessary because no open benchmark provided fully observed route-aware dynamic graph ETA data.
  - Porto-G was necessary because simulation alone cannot show transfer to real trajectory traces.
  - the generator/conversion software is supporting infrastructure, not the thesis topic.
- Limitations:
  - Porto-G is a converted, duration-matched population, not trip-identical to Porto-T.
  - one real-world city.
  - route reconstruction rather than observed navigation routes.
  - SUMO p95 filter removes rare simulator tail.
  - sensing and privacy assumptions for real deployment.
  - no downstream fairness/emissions evaluation yet.
- Future work:
  - additional real-world graph-converted cities.
  - density-stratified dynamic-edge analysis.
  - uncertainty-aware ETA heads.
  - per-zone fairness and reliability.
  - route re-planning and online adaptation.
- Final conclusion.

## Appendices

Use appendices to keep the main 70 pages readable.

Appendix A: Route Matching Details
- Full pseudocode from NIDS.
- Parameters and examples.

Appendix B: Feature Schema
- Full junction, road-edge, vehicle, dynamic-edge, label schemas from the OPU report.

Appendix C: Reproducibility
- Training matrix.
- dataset links.
- code repository links.
- commit IDs.
- hyperparameters.
- baseline implementation notes.

Appendix D, optional: Dataset Construction Notes
- Additional route-matching examples.
- Dataset file layout.
- Conversion parameters.
- Keep GUI/web screenshots out unless the committee explicitly asks for implementation evidence.

## Source Mapping

| Thesis part | Main source material |
|---|---|
| Introduction | SNCS intro, NIDS intro, OPU intro |
| Related work | SNCS related work, I3E route-awareness foundation |
| Dataset gap and representation | Accepted NiDS paper, OPU dataset chapter |
| Route matching | NIDS route matching section and algorithms |
| Model | Accepted SNCS paper and SNCS methodology |
| Protocol | SNCS experiments, MetaTTE protocol notes, training matrix |
| Results | SNCS results, paper results markdown |
| Dataset rationale/reproducibility | Accepted NiDS paper, SNCS experiments/declarations |
| Discussion | SNCS discussion/conclusion, OPU discussion |

## Figure and Table Reuse Checklist

High-priority figures:
- Rush-hour dynamic graph snapshot.
- Dataset construction paths, without web validation.
- Static/dynamic graph schema.
- Route matching bounding box and split.
- DSTRA-GNN model overview.
- Route encoder.
- temporal MoE ETA architecture.
- SUMO and Porto distribution plots.
- duration-bin MAE.

High-priority tables:
- related work positioning table.
- dataset statistics.
- ablation tables for Porto-G and SUMO.
- baseline comparisons for Porto and SUMO p95.
- feature schema summary.

## Writing Order

1. Create LaTeX skeleton and bibliography.
2. Draft Chapter 3 first, because the representation defines the vocabulary.
3. Draft Chapter 4 next, using the representation vocabulary.
4. Draft Chapters 5 and 6 directly from the SNCS paper.
5. Draft Chapter 2 after the model/results are stable, so related work positioning is sharp.
6. Draft Chapter 1 once the contributions are finalized.
7. Draft Chapter 7 last.
8. Add appendices and polish cross-references.

## First LaTeX Milestone

Create a compilable thesis with:
- title page placeholder.
- abstract placeholder.
- all chapter files included.
- bibliography copied from SNCS `references.bib` plus missing NIDS/OPU entries.
- figure paths set up.
- one placeholder table and one placeholder figure to verify compilation.

After that, migrate chapter text one chapter at a time and compile after every chapter.

## Risks to Handle Early

- **Institution template:** confirm whether an official Open University MSc LaTeX template or cover page is required.
- **Reference consolidation:** merge SNCS, NIDS, and OPU bibliographies without duplicate keys.
- **Figure paths:** copy final figures into `thesis/figures/` rather than relying on fragile relative paths into `MyPapers/`.
- **Self-plagiarism / publication reuse:** add a short preface or acknowledgements note that parts of the thesis are based on associated publications.
- **Publication citation:** use `tordjman2026nids` for the accepted NiDS dataset paper and `tordjman2026sncs` for the accepted SNCS DSTRA-GNN paper.
- **Porto comparison wording:** keep the Porto-G vs Porto-T limitation explicit wherever comparing DSTRA-GNN to DeepTTE/MetaTTE.
- **Tool-scope drift:** do not let dataset-generator GUI, web validation, or software architecture take over the thesis.
- **Page budget:** move full feature schemas and route-matching implementation details to appendices if the main text exceeds 70 pages.
