# Tutorial Professor Questions and Answers

## Question 1

Why do we need an embedding for road IDs? A road ID is just a number and has no semantic meaning.

### Answer

A road ID is indeed only an arbitrary identifier and should not be interpreted as a numerical value. Road ID `42` is not larger, closer, or more important than road ID `17`. The model therefore does not use the road ID as a scalar feature.

Instead, the road ID is used as a categorical key into a learned embedding table. This is similar to word embeddings in natural language processing: the integer ID is only used to select the appropriate learned vector.

The purpose of the road-ID embedding is to preserve the identity of the road segments that remain in the vehicle's route. Two vehicles may have the same remaining route length but pass through different roads, and those roads may have different ETA behavior. A route through a congested central road is not equivalent to a route of the same length through a faster peripheral road.

The embedding table gives the model one trainable vector representation per road segment. These vectors are learned during training. They are not based on the numeric value of the road ID and do not initially encode manually defined road properties. If a road segment consistently appears in routes with certain ETA patterns, the training process can adjust its embedding so that it becomes useful for ETA prediction.

This was addressed in the tutorial in the Embeddings section, pages 11-12, by clarifying that road IDs are categorical identifiers and that the lookup table represents road identity, not numerical ID magnitude.

**Tutorial update:** Updated in the Embeddings section of the tutorial.

## Question 2

What is the meaning of similarity between two embedding vectors of two road IDs?

### Answer

The idea is similar to word embeddings in natural language processing. In NLP, words that appear in similar contexts or can play similar roles often learn nearby vectors. For example, words such as "car" and "vehicle" may become close in embedding space because they are useful in similar linguistic contexts.

For road IDs, the same general idea applies: two road segments may become close in the embedding space if they play a similar role for ETA prediction. This may happen if they often appear in similar route contexts, are associated with similar travel-time behavior, or contribute similarly to the route vector used by the model.

However, the interpretation must be cautious. Road-ID embeddings are trained only through the ETA prediction objective. Therefore, closeness between two road embeddings means that the model has learned to use those roads in a similar way for ETA prediction. It does not automatically mean that the roads are geographically close, physically similar, connected in the road network, or interchangeable in a human-defined semantic sense.

To make a stronger claim about the meaning of embedding similarity, we would need a separate analysis comparing embedding distances with road properties such as location, speed limit, road length, topology, or congestion patterns.

**Tutorial update:** Updated in the Embeddings section of the tutorial.

## Question 3

On page 14, in the last formula, should the term be `H_u^(l)` instead of `H_j`?

### Answer

Yes, the notation was confusing and needed clarification.

In the GAT explanation, `u` denotes the incoming/source node and `v` denotes the receiving node. Therefore, whenever the formula refers to the neighbor that sends information to `v`, the representation should be written as:

`H_u^(l)`

The symbol `H_j` was not intended to denote a neighbor indexed by `j`. It was intended as shorthand for a junction-node representation. However, this is confusing in the GAT section because `j` can easily be read as a generic node index. To avoid this ambiguity, the tutorial should not use `H_j` there.

The correction is to write the node-type dimensions explicitly:

- `H_junction^(l) in R^128`
- `H_vehicle^(l) in R^128`

Then, in the actual GAT formula, the incoming neighbor/source node remains:

`H_u^(l)`

**Tutorial update:** Updated the GAT input-size notation to use explicit `junction` and `vehicle` labels instead of the ambiguous `H_j`.

## Question 4

What is the role of GAT in the model?

### Answer

The role of GAT is to update each node representation using information from its connected neighbors.

In this model, GAT is used inside the Graph Encoder. Before GAT is applied, every junction node and vehicle node already has a 128-dimensional vector representation. These vectors describe each node using its own features, but at that point each node is still mostly represented by its own local information.

GAT allows a node to incorporate information from nearby connected nodes. For example, a vehicle node can receive information from connected junctions or nearby vehicles through the dynamic graph edges. This is important for ETA prediction because the travel time of a vehicle depends not only on its own speed and position, but also on the surrounding road-network state.

The attention part of GAT controls how much each incoming neighbor contributes. Not every connected neighbor should matter equally. A nearby vehicle ahead on the same road segment may be more relevant than another connected element. GAT learns these contribution weights from data.

In short:

- The graph structure defines which nodes are connected.
- GAT uses that structure to pass information between connected nodes.
- Attention decides how strongly each neighbor should influence the updated node vector.
- The output is an updated 128-dimensional representation for each node.

After the Graph Encoder finishes, the model selects the vehicle-node embeddings and sends them to the fusion stage, where they are combined with route and temporal information for ETA prediction.

**Tutorial update:** Expanded the Role paragraph in the GAT section. The tutorial now states more explicitly that GAT is used inside the Graph Encoder to turn snapshot node vectors into context-aware node representations before vehicle nodes are selected and passed to fusion.

## Question 5

Why are two GAT layers needed? Why is one GAT layer not enough?

### Answer

One GAT layer allows each node to receive information from its directly connected neighbors only. This is a one-hop update.

For example, if vehicle node `v` is connected to junction `A` and nearby vehicle `u`, then after one GAT layer, the representation of `v` can include information from `A` and `u`.

Two GAT layers allow information to travel one step farther. After the first layer, `A` and `u` have already updated their own representations using their own neighbors. When the second GAT layer runs, `v` receives information from these already-updated neighbors. Therefore, `v` can indirectly receive information from a wider local graph neighborhood.

The second GAT layer does not receive only `H^(1)` by itself. It receives `H^(1)` together with the same edge-index structure `E_t`. The matrix `H^(1)` contains the updated vector for every node, while `E_t` still stores the source and destination relations. For node `v`, the edge index tells the second layer which rows of `H^(1)` are the direct incoming neighbors of `v`. Therefore, the direct neighbors are still present; they are selected through the edge-index tensor rather than written as a separate list in the diagram.

In simple terms:

- One GAT layer: direct neighbors only.
- Two GAT layers: direct neighbors plus information that reached those neighbors from their neighbors.

This matters for ETA prediction because traffic context is not always limited to the immediately connected node. Congestion, vehicle interactions, and road-state effects can propagate through nearby road-network structure.

Using two layers is also a practical balance. More layers could increase computational cost and may blur node representations too much. One layer may be too local. Two layers give the model a wider local context while keeping the graph encoder relatively shallow and stable.

**Tutorial update:** Expanded in the Graph Encoder section. The tutorial now explicitly states that the second GATv2 layer receives `H^(1)` together with the same edge index `E_t`, and that `E_t` selects the direct incoming neighbors from the rows of `H^(1)`.

## Question 6

Request for clarification on page 26.

### Answer

Page 26 corresponds to the output part of the Temporal GRU section. The unclear part is the transition from the final GRU hidden state to the edge-level temporal vector `q_e`, and then from all `q_e` vectors to the global temporal context vector `c_t`.

The intended explanation is:

1. For each persistent road edge, the GRU reads that road edge's recent history.
2. The final hidden state summarizes the recent behavior of that one road edge.
3. LayerNorm and the output projection convert that hidden state into `q_e`, a 128-dimensional temporal summary for road edge `e`.
4. The model repeats this for all persistent road edges.
5. The model averages all `q_e` vectors to produce `c_t`, a 128-dimensional network-level temporal context vector.

So:

- `q_e` = recent temporal summary of one road edge.
- `c_t` = average temporal summary of the whole road network at the current prediction time.

**Tutorial update:** Rewrote the page-26 explanation in the Temporal GRU section. Added a plain-language numbered breakdown before the formulas for `q_e` and `c_t`.

## Question 7

What is the difference between the MoE experts?

### Answer

The experts have the same architecture, but they have different learned parameters.

In this model, each expert is a small residual MLP. All experts receive the same type of input: the fused vehicle vector `u_i` from the fusion module. However, Expert 0, Expert 1, Expert 2, and so on each have their own weights. They do not share the same MLP parameters.

Therefore, the difference between experts is not that they are manually designed for different traffic cases. The difference is learned during training. The router assigns different examples to different experts with different weights. The selected experts receive stronger gradient updates for those examples, so over time they may learn different regression behavior.

This means that certain experts can become better suited to certain conditions. For example, one expert may become more useful for short remaining trips, another for longer or more congested cases, and another for specific route/temporal patterns. These roles are not manually defined; they emerge because the router repeatedly sends different kinds of examples to different experts during training.

In simple terms:

- Same architecture.
- Same input type.
- Different learned weights.
- Different outputs because each expert learns its own function.
- Certain experts may perform better under certain input conditions.
- Any specialization is learned, not manually predefined.

**Tutorial update:** Added this clarification in the MoE expert architecture discussion.

## Question 8

Do the experts train on different input?

### Answer

The experts receive the same type of input, but not necessarily the same training examples.

The input type for every expert is the fused vehicle vector `u_i`, which has dimension `192`. So Expert 0, Expert 1, and the other experts all expect the same kind of vector.

However, for each specific vehicle example, the router selects only the top-k experts. In the reported model, `k = 2`. This means each example is routed to two selected experts, not to all six experts equally.

Therefore:

- All experts use the same input format: `u_i in R^192`.
- The router decides which experts receive each example.
- Different experts are selected for different examples.
- Over training, experts learn from different routed subsets of the data.

So the experts are not trained on manually separated datasets, but they are also not all trained equally on every example. The router creates a learned assignment of examples to experts.

**Tutorial update:** Added clarification in the MoE expert discussion that experts share the same input type but are trained on different routed subsets selected by the router.

## Question 9

If the experts receive the same input, how do they produce different results?

### Answer

They can produce different results because each expert has its own learned parameters.

Even if two experts receive the same fused vector `u_i`, they do not apply the same function to it. Expert 0 has its own MLP weights, Expert 1 has a different set of MLP weights, and so on. Therefore, each expert computes a different transformation of the same input.

For example, in simplified form:

- Expert 0 may learn: `f_0(u_i)`
- Expert 1 may learn: `f_1(u_i)`
- Expert 2 may learn: `f_2(u_i)`

The input `u_i` is the same type of vector, but the functions `f_0`, `f_1`, and `f_2` are different because their weights are different.

A more accurate analogy is a triage system that first selects the most relevant specialists for a patient record. The patient record is the fused vehicle vector, and the router is the triage system. It selects the top-k experts, for example two experts, and only those selected experts produce outputs for that example. The selected experts see the same input, but they may give different estimates because each has different learned weights.

During training, if the router repeatedly sends certain kinds of examples to a particular expert, that expert's weights are updated more for those examples. Over time, this can make different experts produce different predictions for the same input.

**Tutorial update:** Already clarified in the MoE expert discussion. The tutorial states that experts share the same architecture and input type, but have different learned weights, so the same fused vector can produce different scalar outputs.

## Question 10

How should the formula that combines the expert outputs on page 33 be interpreted?

### Answer

The formula is a weighted combination of the selected expert predictions.

The MoE head does not average all experts equally. For each input vehicle vector `u_i`, the router first chooses the top-k experts. In the reported model, `k = 2`, so only two experts are selected for each vehicle prediction.

Each selected expert produces one scalar output. Since `k = 2`, only two selected expert outputs are combined. For example, if the selected experts are Expert 0 and Expert 1, then:

- `f_0(u_i)` = output of Expert 0
- `f_1(u_i)` = output of Expert 1

The router also gives each selected expert a weight. These selected weights are renormalized so that they sum to 1.

The prediction is then:

`final prediction = weight_1 * expert_1_output + weight_2 * expert_2_output`

For example, suppose the router selects two experts:

- Expert 0 weight: `0.69`
- Expert 1 weight: `0.31`

and suppose their outputs are:

- Expert 0 output: `120`
- Expert 1 output: `180`

Then the combined prediction is:

`0.69 * 120 + 0.31 * 180 = 138.6`

So the final output is closer to Expert 0 because the router assigned Expert 0 the larger weight.

In the actual model, the expert outputs are in the normalized target space, and the final value is later transformed back to seconds for evaluation. The example above uses seconds only to make the weighted combination intuitive.

**Tutorial update:** Already explained in the MoE section with a numerical example showing top-k routing, expert-weight renormalization, and weighted expert combination.

