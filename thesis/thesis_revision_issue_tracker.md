# Thesis Revision Issue Tracker

**Purpose:** A chapter-by-chapter checklist of issues identified during the first examiner-style diagnostic of the thesis.

**How to use this file**
- Work from top to bottom, in thesis order.
- Resolve one issue at a time.
- `MUST FIX` = factual inconsistency, ambiguity affecting methodology/reproducibility, or visible submission problem.
- `SHOULD FIX` = important clarity, framing, literature, or interpretation improvement.
- `OPTIONAL / POLISH` = worthwhile but not essential.
- Cross-chapter issues are listed **only at their first major occurrence** and include a **Also check** field naming later locations.
- This tracker supersedes the earlier conversational list where noted. In particular, **Porto-G route reconstruction is not treated as a leakage/oracle-route flaw**. The intended pipeline is: domain-specific dataset construction produces the same stored `vehicle_route_left` representation, which DSTRA-GNN consumes.

---

# Front Matter

## F-01 — Hebrew abstract requires careful language and bidirectional-formatting review
**Priority:** MUST FIX  
**Location:** Hebrew abstract

### Issue
The Hebrew abstract should be checked for:
- correct expansion and ordering of “Estimated Time of Arrival (ETA)”;
- correct Hebrew terminology for ETA;
- correct rendering of English acronyms and model/dataset names inside right-to-left text;
- consistent `Porto-G`, `DSTRA-GNN`, and `Mixture-of-Experts` terminology;
- awkward machine-translated phrasing.

### Suggested fix
Manually proofread and rewrite the Hebrew abstract rather than relying on automatic bidirectional rendering. Use consistent terminology such as “זמן הגעה משוער” for ETA and preserve English model/dataset names in a way that renders correctly.

### Also check
- Hebrew table of contents.
- Hebrew title/front matter.
- Any other right-to-left pages containing English acronyms.

- [x] Resolved

---

## F-02 — Hebrew contents/front-matter punctuation and page-number placement
**Priority:** OPTIONAL / POLISH  
**Location:** Hebrew table of contents and front matter

### Issue
Check punctuation, section numbering, English acronyms, and page-number alignment in the Hebrew contents pages.

### Suggested fix
Compare against the Open University thesis-format requirements and normalize punctuation and alignment.

- [x] Resolved

---

# Abstract

## A-01 — Make the common route representation unambiguous across SUMO and Porto-G
**Priority:** SHOULD FIX  
**Location:** Abstract, where the two datasets and route-aware representation are introduced

### Issue
The thesis intends the same model-facing representation in both domains:
- SUMO produces a route directly during simulation/dataset generation.
- Porto-G obtains a road-edge route by offline map matching of the recorded GPS trajectory.
- Both datasets store the same `vehicle_route_left` representation for the model.

This distinction should remain clear whenever the two domains are summarized.

### Suggested fix
Use wording that emphasizes:
1. different raw sources and domain-specific preprocessing;
2. the same resulting route-aware graph representation;
3. DSTRA-GNN consumes the stored representation and does not perform route computation or map matching.

Do **not** describe Porto-G as an “oracle-route” or leakage problem. The route-construction difference is a dataset-provenance distinction, not a flaw in the model pipeline.

### Also check
- Chapter 1: dataset overview and contributions.
- §3.2.3 Route Intent.
- §3.3 Porto-G conversion.
- Chapter 6 discussion.
- Chapter 7 conclusion.

- [x] Resolved

---

## A-02 — Keep the Porto baseline claim explicitly comparative rather than superior
**Priority:** SHOULD FIX  
**Location:** Abstract, final results/conclusion sentences

### Issue
DSTRA-GNN, DeepTTE, and MetaTTE are not evaluated on exact trip-identical test populations. The thesis already acknowledges this later.

### Suggested fix
Use wording such as:
- “competitive with strong trajectory-native baselines”;
- “in the same accuracy range/band”;
- “under the aligned cross-representation evaluation.”

Avoid:
- “outperforms DeepTTE”;
- “state of the art”;
- claims that the 68.05 s vs. 68.59 s difference establishes superiority.

### Also check
- Chapter 1 contributions/summary.
- §4.3 Porto evaluation protocol.
- §5.4 baseline comparison.
- Chapter 6 discussion.
- Chapter 7 conclusion.

- [x] Resolved

---

# Chapter 1 — Introduction

## 1-01 — Soften categorical claims about the absence of open datasets
**Priority:** SHOULD FIX  
**Location:** Introduction, research-gap discussion

### Issue
Claims such as “there is no open dataset” combining all required properties are difficult to prove exhaustively.

### Suggested fix
Prefer:
- “we are not aware of a widely used open benchmark that jointly exposes…”
- “the commonly used public datasets reviewed in this thesis do not jointly expose…”

Tie the claim to the literature actually reviewed.

### Also check
- Abstract.
- Chapter 2 related-work synthesis.
- Chapter 7 conclusion.

- [x] Resolved

---

## 1-02 — Clarify the hierarchy of contributions
**Priority:** SHOULD FIX  
**Location:** Contributions section

### Issue
The strongest thesis-level novelty appears to be:
1. the route-aware dynamic graph representation;
2. the open datasets/conversion pipeline;
3. the experimental analysis enabled by that representation.

DSTRA-GNN combines established components—GATv2, GRU, route embeddings/pooling, and sparse MoE—into an architecture designed for this setting.

### Suggested fix
Frame DSTRA-GNN as the model developed to exploit and evaluate the proposed representation, without implying that every neural component is independently novel.

### Also check
- Abstract.
- Chapter 3 architecture introduction.
- Chapter 7 contribution summary.

- [x] Resolved

---

## 1-03 — Verify Figure 1.1 reproduction/adaptation rights
**Priority:** MUST VERIFY  
**Location:** Figure 1.1

### Issue
The caption indicates that the figure is reproduced from a published paper. Publication rights may belong to the publisher even if you are an author.

### Suggested fix
Choose one:
- verify that reuse is permitted under the publication license;
- obtain permission if required;
- redraw the figure and label it “adapted from …”.

- [x] Resolved

---

# Chapter 2 — Related Work

## 2-01 — Add citations for core machine-learning components
**Priority:** MUST FIX ACADEMICALLY  
**Location:** First substantive discussion of the architecture/components

### Issue
The thesis should cite foundational or standard references for components used centrally in DSTRA-GNN.

### Suggested fix
Add appropriate citations for:
- GATv2;
- GRU;
- Mixture-of-Experts / sparse top-k routing;
- AdamW;
- LightGBM;
- possibly GELU if discussed as a methodological choice.

### Also check
- Chapter 3 architecture sections.
- Chapter 4 baselines/training protocol.
- Bibliography.

- [x] Resolved

---

## 2-02 — Add map-matching literature and position the custom method
**Priority:** SHOULD FIX  
**Location:** Related work before the Porto conversion methodology

### Issue
The thesis uses a custom tiered A*/candidate-scoring map-matching procedure but does not sufficiently position it relative to established map-matching approaches.

### Suggested fix
Briefly discuss:
- nearest-edge matching;
- sequence-aware/probabilistic map matching;
- HMM-based approaches;
- routing-constrained map matching.

Then explain why the chosen method is suitable for the thesis’s conversion objective. Do not claim superiority unless experimentally demonstrated.

### Also check
- §3.3 trajectory-to-route conversion.
- Appendix A.

- [x] Resolved

---

## 2-03 — Review whether route-aware academic ETA literature is sufficiently broad
**Priority:** SHOULD FIX  
**Location:** Related-work synthesis

### Issue
The literature review strongly motivates the representation gap, but the route-aware ETA discussion should be broad enough that the novelty claim does not depend mainly on production/proprietary systems.

### Suggested fix
Perform a targeted literature check for academic work on:
- route-based travel-time estimation;
- path-aware ETA;
- route-conditioned ETA;
- link-sequence/path-sequence travel-time models;
- graph models with explicit planned paths.

Then either add relevant work or state precisely how the thesis differs.

- [x] Resolved

---

# Chapter 3 — Methodology

## 3-01 — Make the route-source distinction explicit in §3.2.3
**Priority:** SHOULD FIX  
**Location:** §3.2.3 Route Intent

### Issue
The original generic wording can make it sound as though the route is computed in the same way in both datasets.

### Suggested fix
Use the corrected wording:

> In addition to graph-based relations, each vehicle node carries a feature called `vehicle_route_left`: the ordered sequence of edge IDs remaining along its route, from the vehicle’s current edge (exclusive) to its destination. The source of this route differs by dataset. In SUMO, we compute a single shortest path at trip start over \(E^{road}\) using fixed, pre-traffic edge costs and record its ordered edge-ID list. In Porto-G, the ordered route is obtained offline by converting the recorded GPS trajectory through the map-matching procedure described in Sect. 3.3.

Then continue with the common suffix representation used by the model.

### Important note
This is a **clarity correction**, not a leakage/oracle-route issue.

### Also check
- Abstract.
- §3.3 conversion description.
- Chapter 6.
- Chapter 7.

- [x] Resolved

---

## 3-02 — Verify and document dynamic-edge direction
**Priority:** MUST FIX / VERIFY AGAINST CODE  
**Location:** Graph construction section and Figure 3.1

### Issue
The formal text appears to define directed traversal/interaction edges, while the figure/caption may suggest bidirectional junction–vehicle relations.

This affects message passing and the meaning of neighborhood information.

### Suggested fix
Check the actual implementation and state exactly:
- whether every relation is directed;
- whether reverse edges are explicitly added;
- whether road edges follow OSM/SUMO direction;
- whether traversal and interaction edges exist in one or both directions.

Make the equations, prose, figure, and code agree.

### Also check
- Figure 3.1 caption/legend.
- Appendix B edge schema.
- Any complexity or architecture description referring to \(E_t\).

- [x] Resolved

---

## 3-03 — Define edge features for traversal and interaction edges
**Priority:** MUST FIX  
**Location:** Graph representation and graph encoder sections

### Issue
The thesis describes a multi-relational graph with:
- road edges;
- traversal edges;
- interaction edges.

However, the listed 7-dimensional edge feature vector appears to describe road edges. GATv2 is said to use edge features, so the reader needs to know what feature vectors non-road edges receive.

### Suggested fix
Document exactly:
- the feature vector for each edge type;
- whether zero padding is used;
- whether relation type is encoded explicitly;
- where the distance weight \(\omega(d)\) is stored;
- whether all edge types share one GATv2 layer;
- whether relation-specific processing is used.

### Also check
- Table 3.1.
- Appendix B.
- Reproducibility appendix.

- [x] Resolved

---

## 3-04 — Clarify what `base_graph` contains
**Priority:** SHOULD FIX  
**Location:** Ablation/model-variant definitions

### Issue
A “static road graph only” variant must still produce ETA predictions for vehicle nodes.

### Suggested fix
State explicitly what happens to vehicle nodes in A1:
- Are vehicle nodes present but isolated from dynamic traversal/interaction edges?
- Are they connected in another way?
- How does the prediction head obtain their embeddings?

Use the actual implementation.

### Also check
- Chapter 4 ablation table.
- Chapter 5 interpretation of A1→A2.

- [x] Resolved

---

## 3-05 — Clarify that the implemented route encoder does not preserve edge order
**Priority:** SHOULD FIX  
**Location:** Route encoder section

### Issue
`vehicle_route_left` is an ordered sequence, but the current route encoder embeds the edge IDs and mean-pools them. Mean pooling is permutation-invariant.

### Suggested fix
State precisely:
- the dataset stores an ordered route suffix;
- the current encoder summarizes its edge composition using mean pooling;
- exact traversal order is not explicitly modeled by this encoder.

Avoid wording implying that the current route encoder directly models sequential route order.

### Also check
- Chapter 6 limitations/future work.
- Chapter 7 conclusion if it refers to ordered-route modeling.

- [x] Resolved

---

## 3-06 — Define behavior for an empty `vehicle_route_left`
**Priority:** MUST FIX / VERIFY AGAINST CODE  
**Location:** Route encoder equations

### Issue
If the current edge is excluded and the vehicle is already on its final edge, the remaining route can be empty. A mean over \(L_i=0\) is undefined.

### Suggested fix
Check the implementation and document the actual behavior, e.g.:
- zero vector;
- learned empty-route embedding;
- padding/mask;
- destination token;
- another rule.

Update the equation if necessary.

### Also check
- Appendix C/reproducibility.
- Dataset schema if empty lists are possible.

- [x] Resolved

---

## 3-07 — Verify temporal-branch output dimension
**Priority:** MUST FIX / VERIFY AGAINST CODE  
**Location:** Temporal branch prose, Table 3.2, Figure 3.7

### Issue
The descriptions appear inconsistent:
- prose/Table 3.2: temporal context is 128-dimensional;
- Figure 3.7: GRU output is projected “back to edge dimension” before pooling, which may imply 7 dimensions.

### Suggested fix
Check the code and make:
- prose;
- equations;
- Table 3.2;
- Figure 3.7

all state the same actual dimensions.

- [x] Resolved

---

## 3-08 — Clarify what the temporal ablation actually establishes
**Priority:** SHOULD FIX  
**Location:** Temporal module and ablation motivation

### Issue
The temporal branch processes road-edge sequences containing both dynamic and static edge attributes and adds extra trainable capacity. Therefore, improvement from the temporal branch is not a perfect isolation of “temporal evolution only.”

### Suggested fix
Use careful wording:
- the experiment evaluates the incremental contribution of the temporal branch;
- the strongest evidence is that temporal context improves the full route-aware model.

Do not claim that the experiment uniquely proves that all gain comes only from temporal change.

### Also check
- Chapter 4 ablation design.
- Chapter 5 temporal interpretation.
- Chapter 6 limitations.
- Chapter 7 conclusion.

- [x] Resolved

---

## 3-09 — Discuss global temporal pooling versus route-conditioned temporal context
**Priority:** SHOULD FIX / FUTURE WORK  
**Location:** Temporal branch discussion

### Issue
The temporal branch globally mean-pools road-edge temporal representations into one network-level vector. The target vehicle’s route is fused only afterward.

This may dilute localized route-specific traffic signals, especially in large sparse graphs such as Porto-G.

### Suggested fix
Add a limitation/future-work point:
- route-conditioned temporal aggregation;
- temporal retrieval along the target vehicle’s remaining route;
- route-aware attention over temporal road states.

### Also check
- Chapter 6 future work.

- [x] Resolved

---

## 3-10 — Clarify the scientific status of the Mixture-of-Experts head
**Priority:** SHOULD FIX  
**Location:** MoE architecture section

### Issue
The thesis studies expert count but does not appear to compare MoE against a similarly sized standard MLP head. Therefore, the current experiments do not establish that MoE itself is superior.

### Suggested fix
Treat MoE as an architectural design choice unless a direct head ablation exists.

Avoid implying that the thesis experimentally isolates the MoE contribution.

### Also check
- Contributions.
- Chapter 4 ablation description.
- Chapter 5 sensitivity analysis.
- Chapter 7 contribution summary.

- [x] Resolved

---

## 3-11 — Complete the MoE routing specification
**Priority:** MUST FIX FOR REPRODUCIBILITY  
**Location:** MoE equations/training description

### Issue
The exact implementation should answer:
- Are top-k probabilities renormalized after masking?
- Is routing noise used only during training?
- Was KL-to-uniform regularization enabled in the reported runs?
- What exact \(\lambda_{kl}\) was used?
- How is expert load computed?
- What happens when an expert receives no samples?

### Suggested fix
Document the exact reported configuration, not “optional” alternatives.

### Also check
- Appendix C.
- Hyperparameter table.

- [x] Resolved

---

## 3-12 — Fix notation collision for \(V_t\)
**Priority:** MUST FIX LOCALLY  
**Location:** Graph definition and problem formulation

### Issue
\(V_t\) appears to denote the full node set in one place and the vehicle set in another.

### Suggested fix
Use distinct notation, for example:
- \(V_t\): all graph nodes;
- \(V^j\): junction nodes;
- \(V_t^v\): active vehicle nodes.

Keep this consistent throughout.

- [x] Resolved

---

## 3-13 — Distinguish training loss from reported seconds-space MAE
**Priority:** SHOULD FIX  
**Location:** Problem formulation/training objective

### Issue
The implementation trains using a normalized/log-transformed target, while a later equation may look like direct seconds-space MAE.

### Suggested fix
Define separately:
- \(\mathcal{L}_{train}\): actual optimization loss in transformed/normalized space;
- evaluation MAE/RMSE/MAPE after inverse transformation into seconds.

### Also check
- Chapter 4 training protocol.
- Appendix C.

- [x] Resolved

---

## 3-14 — Qualify complexity statements
**Priority:** OPTIONAL / POLISH  
**Location:** Complexity discussion

### Issue
Statements such as \(O(|E_t|)\) suppress dependence on hidden dimensions and attention heads.

### Suggested fix
Add:
> “Treating hidden dimensions and the number of attention heads as fixed…”

Also distinguish:
- model inference latency;
- data loading;
- upstream dataset construction/map matching/graph generation.

### Also check
- Runtime results in Chapter 5.
- Deployment discussion in Chapter 6.

- [x] Resolved

---

## 3-15 — Clarify `edge_demand` semantics consistently
**Priority:** SHOULD FIX  
**Location:** Dynamic edge/road feature definition and leakage discussion

### Issue
`edge_demand` depends on the remaining routes stored for currently active vehicles. The text should describe it consistently as a feature derived from the dataset’s available route representation.

### Suggested fix
State exactly:
- which active vehicles contribute;
- whether only the current snapshot is used;
- whether future traffic measurements are excluded;
- that the feature is computed from stored remaining routes, whose source differs by dataset as already explained.

Avoid conflating route provenance with model-time route computation.

### Also check
- §3.3 leakage considerations.
- Appendix B feature schema.

- [x] Resolved

---

# Chapter 4 — Experimental Setup

## 4-01 — Fix window stride/overlap terminology
**Priority:** MUST FIX  
**Location:** Window-construction description and Table 4.1

### Issue
If:
- window length \(H=30\);
- stride = 10 snapshots;

then adjacent windows overlap by 20 snapshots, not 10.

### Suggested fix
Verify the code and correct one of:
- stride;
- overlap;
- table label.

If the stride really is 10, state:
- window length = 30 snapshots;
- stride = 10 snapshots;
- overlap = 20 snapshots.

Also consider saying “approximately 15 minutes” for 30 snapshots sampled every 30 seconds.

### Also check
- Chapter 3 dataset construction.
- Appendix C.

- [x] Resolved

---

## 4-02 — Document exact trip-start prediction alignment
**Priority:** MUST FIX / VERIFY AGAINST PIPELINE  
**Location:** Evaluation protocol

### Issue
The graph model predicts active vehicles at a final snapshot, while the comparison protocol uses one prediction per trip start.

The thesis should explain:
- how a trip start is aligned to a snapshot;
- whether the first snapshot containing the vehicle is used;
- whether every eligible trip receives exactly one prediction;
- whether sliding-window stride affects eligibility;
- why DSTRA-GNN and some Porto-G baselines differ slightly in sample count.

### Suggested fix
Add a short algorithmic description of sample extraction.

### Also check
- Chapter 5 table sample counts.
- Appendix C.

- [x] Resolved

---

## 4-03 — Document Porto-G duration matching exactly
**Priority:** MUST FIX / VERIFY AGAINST CODE  
**Location:** Dataset/evaluation protocol

### Issue
Porto-G conversion succeeds for a subset of trips and the converted set has a different duration distribution. The matching procedure must be reproducible.

### Suggested fix
State:
- whether matching is done separately for train/validation/test;
- what reference distribution is used;
- bucket boundaries;
- whether only downsampling is used;
- whether oversampling/duplication occurs;
- random seed;
- whether the same matched corpus is used for all graph-model variants;
- whether matching uses total trip duration.

If the test population is selected using known completed-trip duration, describe this as an evaluation-population alignment procedure, not a deployable online selection rule.

### Also check
- Chapter 3 Porto-G dataset construction.
- Chapter 5 baseline comparison.
- Chapter 6 limitations/fairness.
- Appendix C.

- [x] Resolved

---

## 4-04 — Clarify SUMO p95 threshold construction and interpretation
**Priority:** MUST FIX / VERIFY AGAINST CODE  
**Location:** Evaluation populations

### Issue
The p95 population uses a true trip-duration threshold. The thesis should state:
- how 2,587 s was calculated;
- from which split/population;
- whether the test set is filtered using completed-trip duration.

### Suggested fix
Describe the p95 result as performance on a retrospectively defined retained population if that is what the code does.

Avoid implying that the p95 rule itself is an online deployable filter.

### Also check
- Chapter 5 SUMO results.
- Chapter 6 interpretation.
- Appendix C.

- [x] Resolved

---

## 4-05 — Define exact Porto split boundaries
**Priority:** MUST FIX  
**Location:** Porto train/validation/test split description

### Issue
Date ranges are ambiguous about inclusive/exclusive endpoints and appear to leave a gap around April.

### Suggested fix
Use explicit interval notation or exact timestamp boundaries and state:
- whether end dates are inclusive or exclusive;
- whether April is deliberately unused;
- whether the protocol follows a cited baseline protocol exactly.

### Also check
- Appendix C.
- Baseline implementation notes.

- [x] Resolved

---

## 4-06 — Expand baseline implementation details
**Priority:** MUST FIX FOR REPRODUCIBILITY  
**Location:** Baselines section

### Issue
For DeepTTE, MetaTTE, WDR, STNN, DCRNN, GBM, TEMP, and other implemented baselines, the current notes may be insufficient to reproduce the exact tables.

### Suggested fix
For each baseline, document:
- source repository/implementation;
- exact commit/version if applicable;
- modifications from the original;
- input features;
- key architecture dimensions;
- training epochs;
- optimizer/learning rate;
- target transformation;
- checkpoint selection;
- hyperparameter tuning procedure;
- seeds;
- exact dataset filtering and split.

### Also check
- Appendix C.
- Bibliography/citations.

- [x] Resolved

---

## 4-07 — Explain the DCRNN adaptation in detail
**Priority:** MUST FIX  
**Location:** DCRNN baseline description

### Issue
DCRNN is traditionally a fixed-node traffic forecasting model. The thesis adapts it to per-vehicle ETA on a road-edge line graph, but the mapping needs to be explicit.

### Suggested fix
Explain:
- what a DCRNN node represents;
- what temporal signal is provided;
- how the target vehicle is represented;
- whether route/destination information is available;
- how the network output becomes one scalar ETA;
- what information DCRNN receives relative to DSTRA-GNN.

### Also check
- Chapter 5 interpretation of DCRNN performance.

- [x] Resolved

---

## 4-08 — Verify the SUMO “3-Zone” versus `nzone=4` terminology
**Priority:** SHOULD VERIFY  
**Location:** SUMO dataset description

### Issue
The dataset name suggests three zones, while the configuration/text may use four zone labels or categories.

### Suggested fix
Check the generator and explain the naming convention, or correct the count.

### Also check
- Public dataset description.
- Feature schema.
- Figures/maps.

- [x] Resolved

---

## 4-09 — Verify the reported GPU/hardware
**Priority:** MUST VERIFY  
**Location:** Training/runtime hardware description

### Issue
The exact GPU model must match the hardware actually used for the reported experiments.

### Suggested fix
Verify from the experiment environment/logs and correct the thesis if necessary.

### Also check
- Appendix C.
- Any paper/repository documentation reporting runtime.

- [x] Resolved

---

## 4-10 — Avoid saying the ablation grid fully “isolates” every component
**Priority:** SHOULD FIX  
**Location:** Ablation-design description

### Issue
The six variants form a useful incremental ladder but not a complete factorial design. Some interactions are not separately tested.

### Suggested fix
Prefer:
> “The ablations estimate the incremental contribution of selected component combinations.”

State explicitly that the grid is not fully factorial.

### Also check
- Chapter 5 ablation interpretation.
- Chapter 7 contribution summary.

- [x] Resolved

---

## 4-11 — Consider completing seed coverage for A1 and A2
**Priority:** SHOULD FIX / OPTIONAL NEW EXPERIMENT  
**Location:** Seed protocol

### Issue
A1 and A2 use one seed while A3–A6 use three. This weakens uncertainty characterization for comparisons involving A1/A2.

### Suggested fix
Best option:
- run A1 and A2 with the same three seeds.

If not feasible:
- state clearly that uncertainty for A1/A2 is not estimated;
- avoid overinterpreting small differences involving those variants.

### Also check
- Chapter 5 tables and discussion.

- [x] Resolved

---

## 4-12 — Report MAPE aggregation consistently across seeds
**Priority:** SHOULD FIX  
**Location:** Metrics/reporting protocol

### Issue
If multiple seeds exist, MAPE should have a clearly defined aggregation rule.

### Suggested fix
Either:
- report mean ± standard deviation;
- or report the mean and explicitly state that standard deviation is omitted for the secondary metric.

Use one convention consistently.

### Also check
- Chapter 5 tables.

- [x] Resolved

---

# Chapter 5 — Results

## 5-01 — Investigate unusually weak SUMO classical baselines
**Priority:** MUST VERIFY  
**Location:** SUMO baseline table

### Issue
The reported SUMO values for linear regression, GBM, and route-sum appear unusually weak relative to DSTRA-GNN and should be sanity-checked before strong claims are made.

### Suggested fix
Verify:
- target transformation/inverse transformation;
- feature scaling;
- whether negative predictions are possible;
- route-length units;
- route-sum calculation;
- train/test population alignment;
- GBM hyperparameters;
- whether baselines use the intended trip-start rows.

Add simple sanity baselines if useful:
- global mean/median duration;
- route length divided by global average speed;
- route length divided by speed-limit-based estimate.

If the current results are correct, explain why these baselines are weak in this setting.

- [x] Resolved

---

## 5-02 — Qualify the route-awareness conclusion to match the actual ablation design
**Priority:** SHOULD FIX  
**Location:** Route ablation interpretation

### Issue
The results strongly support route awareness in the tested graph families, but the design does not independently test every possible interaction.

### Suggested fix
Use:
> “Adding explicit route encoding to the evaluated dynamic graph configurations substantially improves ETA prediction.”

Avoid:
> “The experiment uniquely isolates route awareness independently of all other factors.”

### Also check
- Chapter 6.
- Chapter 7.

- [x] Resolved

---

## 5-03 — Qualify claims about temporal gains
**Priority:** SHOULD FIX  
**Location:** Temporal ablation interpretation

### Issue
Temporal-only variants may not improve every metric/population consistently. The strongest result is the improvement when temporal context is added to the route-aware model.

### Suggested fix
Prefer:
> “Temporal context provides its clearest and most consistent benefit when combined with route-aware and dynamic graph features.”

Avoid a blanket claim that temporal context alone improves every setting.

### Also check
- Abstract if temporal gains are summarized.
- Chapter 6.
- Chapter 7.

- [x] Resolved

---

## 5-04 — Treat sparse Porto density as an interpretation, not a proven cause
**Priority:** SHOULD FIX  
**Location:** Discussion of dynamic-edge effects in Porto-G

### Issue
It is plausible that sparse observed taxi density explains weaker dynamic-edge gains, but no density-controlled experiment directly establishes causality.

### Suggested fix
Use:
- “is consistent with”;
- “may reflect”;
- “one plausible explanation is”.

Suggest density-stratified analysis as future work.

### Also check
- Chapter 6.

- [x] Resolved

---

## 5-05 — Preserve cautious Porto-G versus Porto-T comparison language
**Priority:** MUST PRESERVE  
**Location:** Cross-representation baseline comparison

### Issue
The test populations are not trip-identical and the input representations differ.

### Suggested fix
Keep the existing cautious framing:
- “same accuracy band”;
- “competitive”;
- “cross-representation comparison.”

Do not interpret the small numerical advantage over DeepTTE as decisive.

### Also check
- Abstract.
- Chapter 6.
- Chapter 7.

- [x] Resolved

---

## 5-06 — Explain sample-count discrepancies
**Priority:** MUST FIX  
**Location:** Result tables, especially Porto-G comparisons

### Issue
Some methods differ slightly in the number of evaluated samples.

### Suggested fix
State exactly why:
- eligibility rules;
- missing windows;
- filtering;
- failed predictions;
- alignment differences;
- another pipeline reason.

The explanation should connect directly to the sample-extraction protocol in Chapter 4.

- [x] Resolved

---

## 5-07 — Use uncertainty to constrain interpretation of small numerical differences
**Priority:** SHOULD FIX  
**Location:** Results narrative

### Issue
Small differences may be below seed variability or occur across different test populations.

### Suggested fix
Distinguish:
- large, robust effects such as route-awareness gains;
- small nominal differences that should not be overinterpreted.

Formal significance testing is not necessarily required, but effect size and seed variability should guide the language.

- [x] Resolved

---

## 5-08 — Clarify model-inference runtime versus end-to-end system latency
**Priority:** SHOULD FIX  
**Location:** Runtime results

### Issue
Reported runtime may include data loading but exclude:
- map matching;
- graph construction;
- route generation;
- upstream sensing/data ingestion.

### Suggested fix
State exactly what the timing measurement includes and excludes.

Use “model inference runtime” unless the complete pipeline is measured.

### Also check
- Chapter 3 complexity discussion.
- Chapter 6 deployment discussion.

- [ ] Resolved

---

## 5-09 — Change “graph snapshot” to “graph window” where temporal models use \(H>1\)
**Priority:** OPTIONAL / POLISH  
**Location:** Baseline comparison tables/captions

### Issue
DSTRA-GNN uses a temporal graph window rather than a single graph snapshot.

### Suggested fix
Use “graph window” or “sequence of graph snapshots” for temporal models.

- [ ] Resolved

---

# Chapter 6 — Discussion

## 6-01 — Strengthen the discussion of the common representation and domain-specific route provenance
**Priority:** SHOULD FIX  
**Location:** Main cross-domain discussion

### Issue
The thesis should make the central abstraction explicit:
- different raw data sources;
- domain-specific preprocessing;
- same stored route-aware graph representation;
- same model family.

### Suggested fix
State clearly:
- SUMO routes come directly from the simulation/dataset-generation process;
- Porto-G routes come from offline GPS-to-road conversion;
- both produce `vehicle_route_left`;
- DSTRA-GNN consumes the same conceptual field.

This is a strength of the thesis, not a leakage caveat.

### Also check
- Chapter 7 conclusion.

- [ ] Resolved

---

## 6-02 — Expand the limitations discussion
**Priority:** SHOULD FIX  
**Location:** Limitations section

### Issue
Several limitations deserve explicit synthesis:
- route order is not preserved by mean pooling;
- temporal context is globally pooled rather than route-conditioned;
- the ablation grid is not fully factorial;
- A1/A2 have weaker seed coverage if not rerun;
- Porto-G observes only a sparse taxi fleet rather than full city traffic;
- Porto-G and Porto-T are not paired trip-by-trip;
- route provenance differs by dataset;
- baseline adaptations may expose different information.

### Suggested fix
Add a structured limitations subsection grouped by:
1. representation;
2. data observability;
3. experimental comparability;
4. model architecture.

- [ ] Resolved

---

## 6-03 — Consider renaming or reframing the “fairness” section
**Priority:** OPTIONAL / SHOULD FIX  
**Location:** Fairness discussion

### Issue
If the section mainly discusses observability, privacy, dataset bias, and distributional coverage rather than formal algorithmic fairness analysis, “fairness” may be too broad or misleading.

### Suggested fix
Consider a title such as:
- “Observability, Privacy, and Distributional Considerations”;
- “Data Coverage, Privacy, and Evaluation Considerations.”

If a true fairness analysis is retained, define the protected groups or fairness dimensions being considered.

- [ ] Resolved

---

## 6-04 — Add route-conditioned temporal aggregation as a concrete future direction
**Priority:** SHOULD FIX  
**Location:** Future work

### Issue
The current architecture summarizes temporal road state globally before fusing it with the target route.

### Suggested fix
Add a specific future direction:
> aggregate or attend to temporal road-state history along the target vehicle’s remaining route.

This follows directly from the thesis’s route-aware motivation.

- [ ] Resolved

---

## 6-05 — Keep “real-world validation” wording precise
**Priority:** SHOULD FIX  
**Location:** Discussion of Porto-G

### Issue
Porto-G is based on real trajectories but uses reconstructed graph state and sparse taxi observations.

### Suggested fix
Prefer:
- “real-trajectory-derived evaluation”;
- “evaluation on a graph representation reconstructed from real taxi trajectories.”

Avoid implying a full live deployment validation.

### Also check
- Abstract.
- Chapter 7.

- [ ] Resolved

---

# Chapter 7 — Conclusion

## 7-01 — Align final claims exactly with the strongest supported findings
**Priority:** SHOULD FIX  
**Location:** Conclusion

### Issue
The strongest supported conclusions are:
- a shared route-aware graph representation can be constructed for both domains;
- explicit route encoding substantially improves the evaluated graph models;
- temporal context is most clearly beneficial when combined with route-aware/dynamic features;
- DSTRA-GNN is competitive with strong trajectory-native baselines under a non-paired cross-representation comparison.

### Suggested fix
Use those precise claims.

Avoid:
- universal claims about temporal gains;
- direct superiority over DeepTTE/MetaTTE;
- simulation-to-real transfer claims unless the model was actually trained cross-domain;
- claims that every architectural component was independently validated.

- [ ] Resolved

---

## 7-02 — Make the central contribution hierarchy explicit in the final paragraph
**Priority:** SHOULD FIX  
**Location:** Final conclusion paragraph

### Issue
The thesis should leave the examiner with one clear answer to:
> “What is the main contribution?”

### Suggested fix
End with a hierarchy such as:
1. a route-aware dynamic graph representation for ETA;
2. open datasets/conversion tools that instantiate it in simulation and real-trajectory-derived data;
3. DSTRA-GNN and experiments showing the value of explicit route and temporal context.

- [ ] Resolved

---

# Appendices

## AP-A-01 — Complete map-matching algorithm parameters
**Priority:** MUST FIX FOR REPRODUCIBILITY  
**Location:** Appendix A

### Issue
The algorithm description should include all parameters required to reproduce the conversion.

### Suggested fix
Document:
- candidate count \(k\);
- candidate/search limits;
- scoring weights/penalties;
- distance thresholds;
- coordinate reference system;
- padding/segment handling;
- failure conditions;
- split-specific conversion success rates if available.

### Also check
- §3.3.

- [ ] Resolved

---

## AP-A-02 — Add route-conversion quality validation
**Priority:** SHOULD FIX  
**Location:** Appendix A

### Issue
A 75% conversion success rate is reported, but the quality of successful routes should be characterized if possible.

### Suggested fix
Add one or more:
- visual inspection protocol;
- GPS-to-route distance statistics;
- continuity checks;
- endpoint error;
- examples of successful/failed matches;
- failure-rate breakdown by trip duration or geometry.

If unavailable, state this as a limitation.

- [ ] Resolved

---

## AP-B-01 — Ensure the feature schema fully defines every actual tensor
**Priority:** MUST FIX  
**Location:** Appendix B

### Issue
The schema should allow a reader to reconstruct:
- node feature dimensions;
- road-edge feature dimensions;
- traversal-edge features;
- interaction-edge features;
- relation encodings;
- route fields;
- temporal tensor shapes.

### Suggested fix
Add a complete table with:
- field name;
- type;
- dimension;
- domain availability;
- normalization;
- missing/default value;
- model component consuming it.

- [ ] Resolved

---

## AP-C-01 — Create an exact reproducibility recipe
**Priority:** MUST FIX  
**Location:** Appendix C

### Issue
The thesis has good reproducibility intent but should provide one exact path from data to reported tables.

### Suggested fix
Include:
1. repository URLs/names;
2. exact commit hashes/tags;
3. environment/package versions;
4. dataset versions;
5. split-generation commands/scripts;
6. Porto conversion command/config;
7. duration-matching command/config;
8. graph-window generation parameters;
9. training command/config;
10. baseline commands/configs;
11. evaluation command;
12. random seeds;
13. expected output table/artifact.

- [ ] Resolved

---

## AP-C-02 — Replace placeholders and “intended-public” wording with final artifact status
**Priority:** MUST FIX BEFORE SUBMISSION  
**Location:** Reproducibility appendix and bibliography

### Issue
Any placeholder DOI, repository status, or “will be made public/intended-public” wording should match the actual submission-time state.

### Suggested fix
Replace with:
- final DOI;
- final repository location;
- final dataset location;
- exact public/private status.

- [ ] Resolved

---

# Global Consistency Pass — Do After Chapter-by-Chapter Fixes

These are not new issues; they are final checks after the ordered revisions above.

## G-01 — Terminology consistency
Check every occurrence of:
- `Porto-G`;
- `Porto-T`;
- `SUMO`;
- `DSTRA-GNN`;
- `vehicle_route_left`;
- “route-aware”;
- “route intent”;
- “remaining route”;
- “planned route”;
- “map-matched route”;
- “graph snapshot” versus “graph window”;
- “dynamic edges”;
- “interaction edges”;
- “traversal edges”.

- [ ] Resolved

---

## G-02 — Numerical consistency
Check:
- sample counts;
- feature dimensions;
- number of experts;
- top-k;
- \(H=30\);
- snapshot interval;
- stride;
- overlap;
- split dates;
- p95 threshold;
- seed counts;
- GPU model;
- model parameter counts;
- runtime units.

- [ ] Resolved

---

## G-03 — Claim consistency
Ensure that the Abstract, Introduction, Results, Discussion, and Conclusion all agree on:
- what the thesis contributes;
- what RQ1–RQ4 demonstrate;
- what is directly compared versus cross-representation;
- what is planned/computed/reconstructed at dataset-construction time;
- what DSTRA-GNN actually receives;
- which results are strong and which are tentative.

- [ ] Resolved

---

## G-04 — Citation and bibliography consistency
Check:
- every cited work appears in the bibliography;
- every bibliography entry is cited;
- capitalization of model/dataset names;
- publication status;
- DOI accuracy;
- foundational ML references added during revision.

- [ ] Resolved

---

## G-05 — Figure/table consistency
Check:
- every figure/table is referenced before or near its appearance;
- captions are self-contained;
- dimensions and terminology match the text;
- Figure 3.7 matches the actual temporal architecture;
- Figure 3.1 matches actual edge direction;
- Figure 3.2 does not present a SUMO-specific vocabulary size as universal;
- Table 4.1 has correct stride/overlap values.

- [ ] Resolved

---

# Recommended Working Order

1. **First verify code/data facts before rewriting prose:**
   - 3-02 edge direction;
   - 3-03 non-road edge features;
   - 3-06 empty route behavior;
   - 3-07 temporal dimension;
   - 3-11 exact MoE configuration;
   - 4-01 stride/overlap;
   - 4-02 trip-start alignment;
   - 4-03 duration matching;
   - 4-04 p95 threshold;
   - 4-05 split boundaries;
   - 4-09 hardware;
   - 5-01 SUMO baseline sanity check.

2. **Then revise in thesis order**, starting from the front matter and Abstract.

3. **After all chapters are revised**, run the Global Consistency Pass.

4. **Finally**, perform a fresh examiner-style review of the revised thesis.

---

# Issues Removed or Downgraded After Clarification

## Porto-G route reconstruction as “oracle-route leakage”
**Status:** REMOVED AS A MAJOR ISSUE

### Reason
The thesis’s intended task is ETA prediction from a route-aware graph representation. Both datasets ultimately store the same model-facing `vehicle_route_left` field:
- SUMO obtains the route directly during simulation/dataset generation.
- Porto-G obtains the route through offline GPS map matching during dataset construction.
- DSTRA-GNN consumes the stored route representation and does not reconstruct routes.

The remaining task is only to make this pipeline explicit and consistent in the prose, especially in §3.2.3 and later summaries.

---

# Notes / Decisions

Use this section while working through the tracker.

- 
- 
- 
