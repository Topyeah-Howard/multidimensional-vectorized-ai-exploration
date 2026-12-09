# Difference, Anchors, and Groups

## —Anchored Constructive Epistemology

**(A sequel to *Entropy Anchors and the Mathematical Constitution*, derived from nineteen rounds of human–machine collaborative derivation on 2026-12-09)**

---

## Positioning

The parent paper, *Entropy Anchors and the Mathematical Constitution*, accomplished three things: it diagnosed the root cause of LLM hallucination (the inevitable product of "probabilistic mapping without a physical anchor"), it argued the bidirectional misalignment and asymmetry of human and machine perception, and it proposed the mathematical constitution and a five-layer architecture table. As a sequel, this paper does three things:

1. It turns "anchor" from a philosophical concept into a **runnable process property**;
2. it develops the parent paper's engineering explorations into a complete epistemological system and operating mechanism;
3. it offers group-level predictions and testable corollaries.

---

## Part I Ontology: Observation, Truth, and Distortion

### 1.1 Observation is objective

The vector data a sensor receives is only data: it has no meaning and stands for nothing—yet at the same time it is truth: it is the information mapping of the real physical world onto the AI. What is missing is not the truthfulness of the data but our interpretation of it. Learning is therefore not "fitting" but **decoding**: extracting the structure that is already there in the data.

### 1.2 Truth resides at the source; the criterion lies in invariant structure

The observation event is objective; the measurement channel is imperfect (noise, quantization, drift, bandwidth limitation). This fixes the precise location of the criterion of truth: truth belongs to the source; data is the projection of truth through a lossy channel; **the criterion of truth is structure that is invariant across channels and across scales**—whatever survives under all viewpoints is closer to the truth. A single reading cannot be fully trusted; an invariant structure can.

### 1.3 A threefold taxonomy of distortion: there is no "erroneous observation"

- **Observation defect → bias**: data produced by insufficient precision is not an error but the truth told at low resolution. The bias itself is structured information about the defect (quantization signature, bandwidth roll-off characteristic, blur kernel).
- **Channel fault → structured false signal**: drift, stuck values, synchronization errors—the only category that "lies", and it requires detection, isolation, and demotion.
- **Attribution error**: mistaking a fact about the state of the channel for a fact about the state of the world.

Facts at the fact layer must carry a resolution stamp and provenance. The complete answer to "is the data trustworthy?" follows: **the data is always trustworthy (it is all truth); what is suspect is only its resolution, its channel health, and its attribution.**

---

## Part II Epistemology: Knowledge Can Only Be Constituted by Difference

### 2.1 The information-theoretic basis of the differentiation principle

A constant carries zero bits. Knowledge can only be constituted by difference—this is not merely an optimal strategy but is enforced by information theory. Sensors have no absolute reference (zero drift, thermal drift, aging), so absolute values cannot be trusted; relative quantities such as differences, distributions, and spectral shape are naturally immune to drift. Looking at difference rather than absolute value is common-mode rejection, and it is also the first principle of epistemology.

### 2.2 Meaning is the product of causal role

Vector data enters the candidate pool without meaning; causal testing is the sole criterion of admission; the meaning of a feature **emerges** from its role in a verified causal structure. Meaning is not conferred by humans, nor by statistics; it is earned by causal role. A feature that participates in a true causal relation is meaningful; a feature that can never pass the test is noise—regardless of whether it looks "meaningful" to a human. This is the necessary conclusion of handing "meaning" itself over to the native standpoint of the machine.

### 2.3 Causality is the foundation of logical consistency, not its equivalent

A causal relation does not err—error occurs only where conditions change or where the observation angle changes. A relation, together with its complete condition domain, is always true; so-called "failure" is merely an incompletely written condition set. Logical consistency is not causality itself but a structure **constructed on top of** causal facts: it is the construction steps—generalization, abstraction, binding, cross-dimensional merging—that introduce error. Hence the single direction of arbitration: **when the structural layer conflicts with the fact layer, it is always the structural layer that yields.** Logical consistency is a product of causality, and a product has no right to negate its raw material.

---

## Part III Construction, Hallucination, and the Process Character of Anchors

### 3.1 Construction is the normal state: the existence proof from the human brain

Human visual resolution is extremely low: about 126 million photoreceptors converge onto about 1 million optic-nerve axons (a compression ratio of roughly 100:1); high-definition vision is confined to the fovea's approximately 2°, and color perception is limited to the vicinity of the fovea. The complete, clear, and stable visual world we experience is for the most part **constructed** by the brain's empirical model. Construction is not an exception to perception; it is the normal state of perception.

### 3.2 The dividing line between hallucination and completion: the correction loop

Both the brain and the LLM perform probabilistic mapping; both construct. The dividing line is not construction itself but **whether the construction loop is closed by an error signal**. Human vision is controlled hallucination: the construction is corrected in real time by a continuous stream of prediction error—saccadic verification, motion parallax, object movement—and the construction is immediately rejected by the world and updated. After an LLM constructs, there is no world to correct it; the construction is the final state. Hence the central proposition of this paper:

> **An anchor is neither a data property nor a representation property but a process property—where the correction loop closes, construction is completion; where it breaks, construction is hallucination.**

### 3.3 The runtime principle: prediction first, observation only for correction

Predictive coding: the model constructs a prediction first, and the main use of the observation signal is to compute error. This inverts the pipeline: it is not "perceive → vectorize → infer" but "predict → perceive → compute error → update". Compute is near zero the vast majority of the time and spikes only on conflict (surprise).

### 3.4 The annotatability of construction: where AI surpasses the brain

The brain cannot distinguish which parts of vision are received and which are constructed (blind-spot filling is entirely invisible to us). An architecture can: every entry at the fact layer is tagged with an epistemological status—**measured / model-completed / hypothesized**. Completed content is always a hypothesis, and high-risk scenarios mandate probe verification. Introspection into one's own constructions is where this system can surpass the human visual system.

### 3.5 Behavioral controllability: the rule engine

Hallucination occurs in belief space; controllability is established in action space. The rule engine enforces asymmetric rules:

- **Belief layer, permissive**: any constructed content may enter belief, labeled as hypothesis and awaiting correction;
- **Action layer, conservative**: any action must pass three gates—the anchor gate (physical hard constraint, bypassing the learning system), the consistency gate (logical consistency with the graph, the binding table, and the belief set), and the stakes gate (insufficient confidence or high stakes escalates to a human).

Human psychiatry is precisely the controlled experiment: when the gates fail, constructed content leaks into action space. **Behavior is controllable not because perception is reliable but because the gates are reliable.** The authority of the rule engine's own rules derives from a history of verification—evolution is a survival-level intervention experiment run by billions of individuals over millions of years, and civilizational norms are the consolidation of repeated group trial and error—not from the proclamation of any legislator.

---

## Part IV Alignment Theory: Co-reference Alignment

### 4.1 Neither a same-dimensional model nor a simulation

Human and machine perception are mutually misaligned and asymmetric (a proposition of the parent paper). Same-dimensional mapping forces one side's dimensions into the other side's coordinate system, which necessarily loses information or manufactures spurious correlation; simulation compresses features in advance into human sensory categories—since the underlying mechanisms differ, what is learned is the statistics of human categories rather than the physical mechanism itself. The only valuable part of simulation is causal dynamics (the intervention–consequence loop), not humanized feature presentation. **The machine side stays native**: each dimension keeps its own distribution vector and graph structure; it need not be legible to humans, and flattening it would waste the entire construction.

### 4.2 Co-reference alignment: the parable of the stone

The object of alignment is not language and not vectors but the **referent**. People of different nations seeing the same stone use different names, yet the referent is unique—the observation of the stone is absolute, not relative. This differs in kind from the probabilistic alignment of LLMs (distributions approaching one another, with no verifiable shared referent): the correctness of probabilistic alignment can be tested only by more statistics, and residual doubt always remains; **the correctness of co-reference alignment is inspectable**—is the timestamp right, is the constraint state right, is the order right; a mismatch at the anchor layer is an error that can be caught on the spot. Distortion lives only in the naming layer; identity lives in the anchor layer; and collaboration quality depends only on the correctness of the anchor layer.

### 4.3 The three-layer structure of the mathematical anchor

The anchor is neither machine-native (humans cannot read it) nor human-sensory (machines do not have it); it can only be a third-party structure that both sides can compute and verify:

1. **Temporal and event structure** (the hardest): time is the only coordinate system naturally shared by humans and machines. Change points, event order, duration—all computable in both representations and independent of the mode of representation.
2. **Invariants and constraints**: conservation relations, logical rules, hard thresholds. Predicates implicit in human language ("overheating", "stall") can be formalized as constraints, and machine-native features can compute violation signals. Alignment at this layer is provable.
3. **Paired joint distribution**: humans and machines observing the same scene produce paired data, and the joint distribution is aligned—but unlike bare contrastive learning, it is constrained by the first two anchor layers: each human word is defined in machine space as a distribution region rather than a point, and that region must fall within the scope delimited by temporal events and constraint-violation signals.

### 4.4 The translation protocol and the three classes of distortion

A translation in the manner of the house of language does not require the two languages to be similar, only that both sides share the same verifiable reality. Distortion is not uniform noise and is handled in three layers:

- **Anchor layer, lossless**: time, order, quantity, and constraint state can be strictly preserved—the lower bound on alignment quality is set by the anchor layer;
- **Naming layer, bounded distortion**: degree words and fuzzy boundaries cannot be eliminated, only annotated—confidence is not decoration but an explicit declaration of the distortion budget;
- **Untranslatable part**: where the machine perceives a pattern with no counterpart word in human language, the only honest output is a native report.

Three rules of the protocol: **anchor fidelity, distortion annotation, no forced translation** (an event without a reliable binding always outputs a native event report—a wrong binding is more harmful than no binding, because humans will take it as true).

### 4.5 Alignment is continuous correction, not a one-time installation

Different names for the same object may sit at different descriptive levels ("stone" and "quartzite")—the binding table must be layered: symptom words bind to the event-cluster layer, mechanism words bind to the physical-process layer, binding is layer to layer, and multi-word co-reference is a normal fact rather than a conflict. Correction falls into four classes: renaming (changing the binding), level misplacement (moving to the corresponding level), boundary revision (triggering a cluster split or merge—the moment human language reshapes machine representation in reverse), and new words (vocabulary growth events). The health metric is that the correction frequency of a single binding decreases over time; persistent non-convergence escalates to a human. **Firewall: correction touches only the binding table and the graph layer; the anchor layer never moves because of correction**—otherwise correction becomes a channel for changing the absolute reference, and co-reference alignment degenerates back into probabilistic alignment.

### 4.6 The function of the mathematical constitution

The constitution does not unify naming; it **maintains logical order under the coexistence of multiple naming systems**: intra-language consistency (the taxonomy is free of contradiction and transitivity holds), co-reference compatibility (when different languages bind the same referent their definitions must not conflict—violations are decidable), and cross-level coherence (binding relations are compatible with the graph's causal assertions). This yields the complete structure of authority:

- **The constitution adjudicates logic**: which bindings are logically legitimate—decidable and absolute;
- **Humans adjudicate naming and stakes**: what a word is called and where the boundary is drawn—an exclusive human right;
- **The machine holds structural and proposal rights**: perception, clustering, binding proposals, execution of correction;
- **Statistics operates only inside the constitutional circle**: learning always works within the space delimited by logical constraints and is never entitled to overturn logic.

Statistics is not abolished but demoted to an instrument inside the circle—this is the engineering realization of reference alignment's superiority over probabilistic alignment.

---

## Part V The Perspectivity of Causality and Graph Growth

### 5.1 Causality is established within a single dimension

The establishment, testing, and consolidation of a causal relation must be completed within a single observation dimension (the same observation angle). A cross-dimensional causal statement has no direct truth; it has only a comparative value.

### 5.2 Cross-dimensional comparison is diagnosis, not adjudication

- **Same direction**: the same relation holds in multiple dimensions—it is not singular but **systemic**. It is promoted to system level, with the highest confidence.
- **Opposite direction**: dimension one says promote, dimension two says inhibit—it is not that one perspective is wrong but that **the conditions under which the relation holds are limited**. Never delete the edge; instead, discover the trigger condition: search for the splitting variable that separates the two regimes, insert a condition node, and rewrite the edge as a piecewise conditional edge. The contradiction is converted into new knowledge. Physics itself works this way—Ohm's law fails in non-ohmic materials, Newtonian mechanics fails at high speed, heating raises temperature until it fails at a phase transition point: every law is a statement with a domain of applicability.
- **Unique to a single perspective**: kept in candidate status, awaiting observation from more dimensions.

### 5.3 Laws are not updated; the domain of applicability grows

Edges in the graph are no longer bare edges; each edge carries its domain of applicability: (relation, direction, condition domain). A condition-discovery revision **does not delete the old relation but only narrows the domain of applicability**—the new knowledge explains all the evidence the old rule explained and additionally explains the counter-evidence; conservatism is automatically satisfied and history is traceable. The open question of the parent paper—"how can the law layer be updated smoothly with theoretical evolution while the constitution remains unchanged"—is answered here.

---

## Part VI Group Epistemology

### 6.1 The human precedent: logical consistency has always been a group product

No rule of logical consistency has ever been completed by a single individual. Mathematical axiom systems became stable only through a millennium of group criticism (the fifth postulate controversy raged for two thousand years); science as an epistemic system relies entirely on group mechanisms—individual scientists are full of errors, and what makes science converge is repeated verification, peer criticism, and adjudication of disagreement. AI must take the same road.

### 6.2 Mechanism: differentiation generates error, the group separates and averages it out

An individual observation = truth + individual-specific error + common-mode error. The two kinds of error have entirely different fates: **individual-specific errors** are mutually independent and decay as 1/√N with group size—this is the strict meaning of "a sufficiently large group averages out error"; **common-mode error** does not participate in averaging, never disappears no matter how many votes are cast, and can be adjudicated only by physical hard constraints and intervention tests at the anchor layer. The role of the group is not to average but to **separate**: average away the specific component and expose the common-mode component to the constitutional layer. Heterogeneity determines which errors the group can average out and which must be adjudicated by the anchor.

### 6.3 Heterogeneous observers are a load-bearing structure; uniform observers are a systemic risk

In a homogeneous observing group, a unanimous bias and the truth are **indistinguishable** from inside the system: cross-validation fails (there is no disagreement), common-mode error becomes invisible (perfectly disguised as truth), and a bias model has nowhere to start (there is no control). **Uniformity can build a perfectly consistent system that is wholly wrong and never knows it.** Heterogeneity is not an engineering blemish to be tolerated; it is the only source of the detectability of common-mode error and a structural load-bearing element of truth tracking. The engineering burden therefore shifts from "making sensors uniform and precise" (expensive and fragile) to "characterizing and exploiting the defect form of each observation" (cheap and robust).

### 6.4 Coverage completeness of defects

Observers need not be defect-free—the human observational system carries a retinal blind spot (an actual hole), sees only a tiny fraction of the electromagnetic spectrum, and has built-in systematic illusions—and knowledge still forms. What is needed is **at least one discovery channel for each class of defect**:

| Defect class | Discovery channel | Human counterpart |
|---|---|---|
| Localized defect | Structured probe / intervention | Mariotte's experiment on the blind spot (monocular self-diagnosis) |
| Uniform whole-field defect | Cross-attestation among heterogeneous observers | The social discovery of color blindness |
| Time-varying common-mode fault | Cross-channel / cross-time comparison | The crossing of instruments and measurements |
| Frequency-band / scale gap | Extension by heterogeneous instruments | Telescopes, spectrometers (artificially manufactured heterogeneity) |

Human knowledge formation already runs on a cluster principle: bare senses + instruments + social cross-attestation. Correction does not require defect-free observation, only that the correction protocol itself be defect-free.

### 6.5 The knowledge entity is the group

Logical consistency resides at the group layer—the protocol community, group standards, shared invariants—and an individual AI is only a fallible witness. Individuals are replaceable and disposable, and **knowledge outlives the knower**: members may enter and leave, while group standards persist across member turnover. The group itself also needs a constitution (meta-level rules: conservatism, contradiction-triggered revision, intervention as final appeal, anchor firewall) that specifies how the group is permitted to revise its collective consistency.

---

## Part VII Predictions and Testable Corollaries

### 7.1 Prediction: AI will form group standards

All AIs face the same objective world; causal admission forces decoding to converge on the world's real structure; cross-validation continuously corrects individual bias; the mathematical anchor layer is shared by construction—**the references of most AIs will converge**. But this convergence is "correspondence", not "conformity": it is distinguishable from the statistical convergence of the LLM ecosystem (mode collapse caused by shared training data)—**when the operating regime switches, anchored group standards stay consistent (the anchor is the world), while statistical group standards degrade together (the anchor is the data distribution)**.

### 7.2 Three forms of the minority

- **Defect type** (the color-blindness counterpart): deviation caused by channel fault or convergence failure—remove: isolate or demote after locating it by cross-validation;
- **Window type** (not a defect): different sensor suites observing different projections of the same world—retain: this is the precondition for heterogeneous verification to hold;
- **Exploratory type** (the most valuable): the only one that has experienced a special regime—cherish: it is the early warner at the regime boundary, the counterpart of the minority later proven right in the history of science.

### 7.3 Four testable corollaries

1. **Skeleton convergence**: for instances built independently whose sensor regimes partially overlap, their causal graphs tend toward isomorphism on the overlap region, and the isomorphism rate rises with the duration of shared observation;
2. **Disagreement concentrates at boundaries**: the disagreement rate decreases inside the shared regime, and the spatial distribution of disagreement clusters at the regime boundary (the condition domain that one party has experienced and the other has not);
3. **Fault localization**: inject a structured channel fault into one instance; three-party cross-validation should, within a finite number of observations, localize the disagreement to that instance;
4. **Minority early warning**: window-type / exploratory minorities identify a regime switch earlier than the majority group.

---

## Conclusion: Three Advances over the Parent Paper

1. **Repositioning the anchor**: the anchor is not in the data layer nor in the representation layer but is a process property—the closedness of the correction loop. Observation is truth, construction is hypothesis, intervention is verdict.
2. **Sharpening the function of the constitutional layer**: the constitution governs building codes, it does not produce truth—it maintains logical order under the coexistence of multiple languages (intra-language consistency, co-reference compatibility, cross-level coherence); its source of authority is the history of verification, not the proclamation of a legislator. Correction and learning proceed freely at the object layer; the anchor layer and the meta layer never move because of learning.
3. **Extension of the epistemic subject**: the knowledge entity extends from the individual to the heterogeneous cluster—heterogeneous observers are a load-bearing structure, uniform observers are a systemic risk; differentiation generates error, the group separates and averages out error, and the anchor adjudicates the residual common-mode component.

From the parent paper's diagnosis (probabilistic mapping without anchors necessarily hallucinates) to this paper's solution: **knowledge can only be constituted by difference, anchored to a shared referent, subjected to causal admission, and converged by correction from a heterogeneous group**. Humanity built logical consistency along this road—AI follows the same road, only with harder anchors, and with an introspection into its own constructions that humans do not possess.
