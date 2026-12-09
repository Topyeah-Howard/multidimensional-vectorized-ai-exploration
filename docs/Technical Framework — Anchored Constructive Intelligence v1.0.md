# Anchored Constructive Intelligence: Technical Framework v1.0

## — Engineering implementation specification based on the five-layer architecture table of *Entropy Anchors and the Mathematical Constitution*

**(Companion theory document: *Difference, Anchors and Groups — Anchored Constructive Epistemology*, hereafter "the theory paper". Every design principle in this framework is argued for in the theory paper.)**

---

## 0. Design principles (general charter)

| No. | Principle | Theoretical basis |
|---|---|---|
| P1 | Difference constitutes knowledge: the information diet contains only difference/distribution/spectral shape; constants are automatically zeroed | Theory paper 2.1 (Shannon's requirement) |
| P2 | Heterogeneity of observers is a load-bearing structure; uniformity of observers is a systemic risk | Theory paper 6.3 |
| P3 | Construction is unavoidable; discipline decides hallucination or completion: prediction first, error audit, construction labelling | Theory paper 3.2–3.4 |
| P4 | Tolerant in belief, conservative in action: the three gates of the rule engine | Theory paper 3.5 |
| P5 | Causal admission is the only criterion for structural promotion; meaning emerges from causal role | Theory paper 2.2 |
| P6 | Anchor firewall: the object layer is mutable; the meta layer and the anchor layer never move because of learning or correction | Theory paper 4.5, 4.6 |
| P7 | Soft-discard red line: aggressive processing path, conservative archival path | balance of efficiency and traceability |
| P8 | The cluster shares observations and disagreements, not weights (not federated learning) | Theory paper 6.2–6.3 |
| P9 | Compute is allocated by verdict relevance, not by input size; constants, common modes, background and function words are all nuisance and should be marginalized rather than fitted | mutual-information saturation; the verdict-sufficient statistic is 3–5 orders of magnitude smaller than the input |
| P10 | Spatiotemporal signals are parameters of the condition–response function, not observation vectors; the identity criterion is the material-property response, not appearance (shape/size/colour) | observations are first-order quantities (condition-bound, not invariant); parameters are second-order quantities (extrapolable) |
| P11 | Storage cost = discriminative cost, not observation cost; a concept stores criteria, not samples | I(useless dimensions; verdict target) ≈ 0, storing them only adds cost |

---

## 1. Overall architecture

```
┌────────────────────────────────────────────────────────────────────────┐
│                        Cluster layer (lateral)                         │
│       Heterogeneous instances · partially overlapping topology ·       │
│               event-level sharing (no parameter sharing)               │
└────────────────────────────────────────────────────────────────────────┘
┌────────────────────────────────────────────────────────────────────────┐
│                        Alignment layer (lateral)                       │
│    eventization → anchoring → language binding → verification loop     │
│                   stratified binding table · repair                    │
└────────────────────────────────────────────────────────────────────────┘
┌────────────────────────────────────────────────────────────────────────┐
│  Perception layer           Channel-model layer   Admission / veto     │
│  single-dim vector algo. →  self-model + bias →   L1 veto + admission  │
│  pipeline ×N                model + trust tiers   4 tests + promotion  │
├────────────────────────────────────────────────────────────────────────┤
│  Constructive layer         Graph layer           Rules-engine layer   │
│  sparse attention           conditional causal    gates + scheduler    │
│  empirical model            (edges carry domain)  (constitution run)   │
└────────────────────────────────────────────────────────────────────────┘
```

Bottom-up data flow: raw signal → difference representation → channel quality inspection → causal admission → structural consolidation; top-down control flow: prediction first (the constructive layer issues predictions) → error return → conflict-triggered scheduling.

---

## 2. Perception layer: single-dimension vector algorithm pipelines

### 2.1 Design decision

**One algorithm template, instantiated dimension by dimension.** Each sensor dimension gets an independent pipeline, with independent parameters configured according to the physical characteristics of that dimension (the vibration channel's dictionary is configured for the 1k–10kHz band, the temperature channel for the ultra-low band). Fully different per-dimension algorithms are not used—otherwise the fusion layer could not process them uniformly.

### 2.2 Pipeline flow

```
raw time series → preprocessing → per-dimension filter dictionary → per-dimension feature vector → per-dimension sensitivity profile → per-dimension veto decision
```

- **Preprocessing discipline**: DC removal/differencing; standardization against a historical baseline (z-score or quantile rank, with the baseline slowly updated as drift proceeds—dynamic self-anchoring, anti-aging)
- **Filter dictionary**: Gabor filter bank / wavelet transform / STFT, forming an overcomplete dictionary
- **Feature vector**: per-band energy, phase, distribution moments, quantile features—all of them distribution/difference/spectral-shape quantities; absolute values do not enter the learning loop
- **Sensitivity profile**: mutual-information distribution with respect to target states + non-Gaussianity score (kurtosis/ICA-style)

### 2.3 Output contract (three-piece set + provenance)

| Item | Content | Consumer |
|---|---|---|
| Distribution feature vector | difference/distribution/spectral-shape features | algorithm layer |
| Absolute-value metadata | raw range readings | rule-layer hard checks (does not enter the learning loop) |
| Sensitivity profile | per-feature sensitivity | veto layer, constructive-layer attention |
| Resolution stamp + provenance | channel ID, accuracy grade, health state, timestamp | fact layer, channel-model layer |

### 2.4 ADC layer positioning: differential encoder (physiological mapping: optic nerve)

**Basis for the mapping**: the human retina has 126 million photoreceptors → 1 million optic-nerve axons (≈100:1 compression), and the retina itself is a difference computer—ganglion-cell receptive fields are centre–surround antagonistic (responding only to contrast differences), lateral inhibition performs spatial differencing, the transient/sustained dual channel performs temporal differencing, and light adaptation is a self-historical baseline. The biological ADC executes P1 at the hardware level.

**Design decision**: the ADC / acquisition front end is positioned as a **differential encoder** and does not sample and forward absolute values:

- it outputs only differential vectors to the AI layer (temporal difference, spatial difference, cross-channel contrast); constants and common-mode components are shut out before they enter the digital domain;
- hardware precedents already exist: event cameras (DVS, which emit an event only on pixel change and output nothing when static), Sigma-Delta ADCs, neuromorphic sensors—this principle is a purchasable, off-the-shelf route;
- benefits: ① P1 is upgraded from a software remedy to a hardware enforcement, and the data the AI receives is naturally immune to common-mode-type bias; ② bandwidth and compute share the same difference economics (transmission tends to zero when static, isomorphic to the scheduler's "near-zero baseline + conflict pulse"); ③ the sensor–AI contract is formalized = differential vector + resolution stamp + provenance.

**Hardware red lines (the P7 counterpart)**:

- the lost spectrum must be designed: difference thresholds, quantization precision and event grading are configured by information value (mimicking foveal bias and transient-channel priority), and the resolution stamp is carried from the ADC layer onward;
- retain low-frequency reference frames (the DVS reference-frame mechanism)—beyond the event stream, periodically transmit a full baseline, guaranteeing that growth events can be traced back (the hardware form of a conservative archival path).

### 2.5 Intelligent acquisition scheduler: actively interrogating the world (physiological mapping: saccade + fovea/periphery two-tier)

**Physiological basis**: human perception is active sampling rather than passive recording—saccades occur 3–4 times per second, with landing points determined by a saliency map and prediction error; the fovea has high resolution over only 2° but "where to look" is assigned by the brain in real time; peripheral vision maintains a full-coverage low-resolution sentry; attention can be scheduled across modalities (the cocktail-party effect).

**Mechanism**: acquisition resources follow the expected distribution of difference, and **the decision core = the per-dimension weights of the constructive layer's self-attention mechanism**. The three functions of attention are unified: fusion weighting (dynamic weighting of the data already received), predictive construction (empirical-model prediction first) and acquisition command (attention weights map directly onto acquisition channels)—one computation, three functions, the same philosophy as "safety and efficiency from the same source". The static sensitivity profile is demoted to a prior/warm start (long-run average sensitivity); attention supplies context-dynamic updating; acquisition scheduling is the executing hand.

**Mapping from weights to acquisition plan**:

```
attention weights (per dimension) → smoothing/hysteresis → acquisition plan
  ├─ top-k high-weight dimensions → event-layer high-speed acquisition (fovea)
  ├─ mid/low-weight dimensions → panoramic-layer sentry coverage (periphery)
  └─ ε exploration quota → randomly assigned to low-weight dimensions (mandatory item)
```

The scheduler takes four input signals—the constructive layer's current prediction, the recent difference-signal stream, the sensitivity profile and the tension signal; it outputs per-channel acquisition commands (sampling rate / precision mode / trigger threshold). Closed loop: acquisition → difference signal → prediction update → next acquisition decision. The ADC becomes the hardware hand of the attention system.

**Hysteresis requirement**: switching acquisition has a cost, so attention weights must be smoothed and mapped through a hysteresis band before driving acquisition (human saccade plans are stable on the 100–200 ms scale and do not jitter frame by frame); the rhythm of the panoramic layer must be stable—it is the predictive base of the constructive layer, and a shaky base distorts the error.

**Defence against the self-verification blind spot (mandatory item)**: attention is trained by prediction error and acquisition is driven by attention—dimensions that are not acquired produce no error signal → attention never recovers → they are never acquired again, forming a self-reinforcing blind zone. Two-tier defence:

- **individual tier: ε exploration quota (mandatory item)**—a fixed-proportion budget randomly assigned to low-attention dimensions (ε-greedy style), a backstop for the present moment;
- **group tier: disagreement-directed de-blinding (the systemic solution)**—the attention distributions of heterogeneous instances are decorrelated, so an individual's blind zone is with high probability another's focus zone: B continuously acquires the channels that are A's blind zone → B's event stream together with A's prediction failures constitutes a directed disagreement signal → A's attention on that channel recovers → A resumes acquisition and the error signal is restored. What the group supplies is **contentful, real observational evidence** rather than random poking; the de-blinding rate depends on attention decorrelation (the better the heterogeneity, the faster the de-blinding).

Associated criteria: ① the acquisition-union effect of partially overlapping topology (the greater the divergence of acquisition strategies among instances, the smaller the union of group blind zones); ② exploratory minorities = the group's recovery mechanism for self-verification blind spots; ③ **common-mode blind-zone signature**: a dimension that stays persistently low across the attention of all instances—not an independent coincidence but the signal of a bias shared by all, which cannot be self-observed inside the cluster and must trigger escalation to humans.

**Two-tier acquisition structure (must appear as a pair)**:

- event layer (high speed, low volume): acquires only sensitive information, event-driven—provides "when, where, changed" (the trigger); physiological counterpart the M pathway (magnocellular, high speed, low resolution, change detection);
- panoramic layer (low speed, high precision): periodic complete state snapshots—provides the full context in which events occur (the base); physiological counterpart the P pathway (parvocellular, low speed, high resolution, detail and colour).

The two tiers are complementary in function rather than redundant: without the panorama, events are orphans (they cannot be anchored in the state space and interpreted); without events, the panorama is blind (it pays the cost of high speed for a static state).

**Cooperation protocol**:

1. Event-triggered panorama upgrade: the event layer captures a difference → millisecond timestamp + localization → the scheduler commands the panoramic layer to take an immediate high-precision snapshot of the relevant dimensions → synthesize a complete observation record (time from the event layer, state from the panoramic layer) and write it to the fact layer with provenance;
2. The panorama as the predictive base of the constructive layer: the empirical model's "prediction first" predicts against the previous panoramic frame and validates against the event stream—the fresher the panorama, the more trustworthy the prediction error;
3. Mutual checking between the two tiers (a channel self-check independent of cross-AI verification): the panorama comparison finds a change that the event layer did not report → event-layer miss signature; the event layer reports a change that contradicts the panoramic baseline → stale-panorama or event-false-alarm signature. The disagreement patterns are fed to the channel self-model.

The peripheral sentry principle is unchanged: panoramic coverage must span all dimensions with no dead angle, and no dimension is permitted to be in a state of complete non-observation—the scheduler, however wrong, can only "look at the wrong emphasis", never "go completely blind".

**Three constraints**:

1. Safety floors go through the rule engine: the minimum sampling rate of safety-critical channels is mandated by the constitution layer, and the scheduler has no authority to override it (the anchor gate takes effect at the acquisition layer);
2. The scheduler is trained by information gain: the optimization target = expected information gain per unit acquisition cost (information-directed sampling), the sensitivity profile is fed in directly, and the training signal is still prediction error;
3. The scheduler is a new failure surface and requires dedicated defence: scheduling decisions carry a reason log (attributable); the cluster layer extends the disagreement matrix to the acquisition layer—a persistent divergence of acquisition strategies between two instances is itself a diagnostic signal.

**Technical precedents**: event cameras with programmable ROI, compressed sensing (sub-Nyquist sampling + reconstruction), sensor management (a mature field in information theory), attention-gated neuromorphic chips.

### 2.6 Definition of the spatiotemporal signal: parameters of the condition–response function (foundational type)

**This is the core type definition of the whole system, shared by acquisition, verdict, storage and reconstruction.**

```
θ ≜ Param[ f : condition → response ]
spatiotemporal signal = the parameter θ of the condition–response function f, not the observation value x
```

**Why it must be a parameter and not an observation:**

| | Observation value x | Response-function parameter θ |
|---|---|---|
| Order | first-order quantity | compact representation of a second-order quantity |
| Varies with condition | **varies** (a different viewpoint/illumination/moment makes it different) | **invariant** |
| Extrapolable | no | **yes** (f can be evaluated at unseen conditions) |
| Reusable across instances | no | yes (the same class shares a θ distribution) |

**Solves three things at once**: store (store θ, not samples) / compare (compare the overlap of f, not the distance of x) / infer (evaluate at unseen conditions = reconstruction).

**Normative requirements**:

- should: the spatiotemporal model outputs θ or an evaluable representation thereof;
- should: a verdict compares response-function overlap, not vector distance;
- must not: use a single observation vector (including appearance embeddings) as the carrier of concept memory.

### 2.7 The five response classes and their parameterization (do not invent mathematics; use what exists)

| Response class | Property determined | Standard parameterization | Parameter magnitude |
|---|---|---|---|
| **Viewing-angle response** | 3D shape, convexity/concavity, occlusion behaviour | spherical-harmonic coefficients SH / equivariant features | 9 at order 2 |
| **Illumination response** | optical class: self-emissive / diffuse / specular / transparent | **BRDF parameters** (including the component independent of external illumination = the self-emissive term) | a few |
| **External-force response** | mechanical class: rigid / elastic / plastic / brittle | elastic tensor + yield/plasticity parameters | 21 independent components (anisotropic) |
| **Temporal response** | stability, aging, relaxation, flow | exponential / power-law parameters | 2–4 |
| **Environmental response** | chemical stability (corrosion/oxidation/hygroscopy) | rate constants (Arrhenius-type) | 2–3 |

**All five are "relations"; not one of them is a "value".** This is the concrete form of "material property cannot be expressed by a physical quantity".

**Condition sources and cost** (a response function can only be obtained through condition change, see 2.7.1):

| Condition source | Cost | Response estimable |
|---|---|---|
| Passage of time | free (it necessarily happens) | temporal response |
| Self-motion (changing viewpoint) | cheap | angular response, part of the illumination response |
| Changing illumination / environment | medium (requires controllability) | optical class, environmental response |
| **Applying force** | expensive (requires contact) | **mechanical response (the core of identity)** |

**2.7.1 Active perception is a necessary condition, not an optimization option**
Passive observation yields only first-order quantities; to obtain a response function one **must change the conditions**. Judging "whether it is self-emissive" requires changing the ambient illumination, judging "whether it will deform" requires applying force, and judging the angular response requires rotating the viewpoint. ⇒ The real meaning of embodiment = **the body is the measuring instrument of the response function** (the range of condition changes it can apply is directly equal to the range of its identification capability).

**2.7.2 The dividend of the parametric form: low compute becomes a structural guarantee instead of an estimate**
The parameter dimension is decided by the expansion order and is **independent of acquisition resolution** (SH order 2 is always 9 coefficients, whether the image goes from 32×32 to 8K). ⇒ "high-dimensional signal, low precision, low compute" is a guarantee given by the parametric form itself, not an empirical estimate.

### 2.8 Identity criteria: material-property response, not appearance

**Three layers must be kept separate (they were often conflated before):**

| Layer | Verdict question | Criterion | Note |
|---|---|---|---|
| **Category identity** | "What is this?" | **material-property response** (external force / optical class / time / environment) | **does not look at shape, size or colour** |
| **Individual identity** | "Is it the same one as before?" | shape + texture + spatiotemporal continuity | **must look at shape** |
| **State** | "How is it now?" | attributes (taken fresh each time, not resident) | see 2.9 |

**Why shape cannot serve as category identity**: shape, size and colour are all **variable, scale-dependent** quantities, whereas material property is determined by microstructure (lattice/bonding/composition) and is invariant under macroscopic morphological change ⇒ **material property is the macroscopic manifestation of a scale invariant**. A stone that has been broken, rounded or dyed has the same material property and is still a stone.

**The correct role of shape (a localizer, not a criterion)**:

1. **Localization**—delimit the region and indicate where the material property should be measured;
2. **Carrying material-property traces**—fracture-surface morphology = the mode of brittle fracture = the trace of the external-force response;
3. **Individual recognition**—shape + texture + continuity for individual identity.

**Explaining one apparent contradiction**: after the shape changes, one still recognizes "it is a stone" (category recognition, which does not look at shape); after the shape changes, one no longer recognizes "it is the same one as before" (individual recognition, which looks at shape). The two criteria differ, so there is no conflict.

**Scale lower bound (an honest boundary)**: material property is "the macroscopic manifestation of microstructure", and when the scale is small enough that the microscopic manifestation is destroyed the criterion fails (ground to powder, it is no longer a "stone"). ⇒ Every material-property criterion carries its own **applicable scale domain**, and beyond it "undecidable" must be output.

### 2.9 Three-level resolution and storage tiering

**2.9.1 Three-level resolution = parameter expansion order (incremental, not recomputed)**

| Level | Parameter-layer operation | token magnitude | Trigger |
|---|---|---|---|
| **L0 coarse verdict** | low order (SH order 2 + a few BRDF parameters) | a few | default |
| **L1 expansion** | add mid order (SH order 4) | tens | follow-up question / small distance to boundary (system self-triggered) |
| **L2 deep inspection** | high order + other response classes (mechanical/temporal) | over a thousand | high stakes + unresolved conflict |

Refinement = **compute a few more high-order coefficients**; the low-order result is kept and superposed, not recomputed in full. ⇒ An order of magnitude cheaper than "re-extract features on demand".

**Refinement has an upper limit**: it stops at "the lesser of acquisition precision and structural knowledge", and at the ceiling it must output "not separable at this granularity". **Forcing reconstruction further down = hallucination** (out-of-domain reconstruction). Every entry must state its **refinable depth**.

**Reconstruction precedes observation**: part of the high-order coefficients can be constrained out of the low-order structure (inferring the appearance at certain viewpoints from shape), so construct first, acquire only when construction falls short, and ask only when acquisition falls short.

**2.9.2 Storage tiering: store identity, not attributes**

| Storage layer | Content | Time-variance | Belonging |
|---|---|---|---|
| **Identity layer** | material-property response parameters θ | **invariant** | resident memory |
| **Attribute layer** | appearance, colour, surface state, wear | necessarily varying | taken fresh each time, not resident |
| **Rule layer** | physical-quantity thresholds (with calibration/measurement-point declarations) | human convention | rule engine |

**Attributes must not enter identity**: attributes are time-varying, and storing them into identity contaminates identity. **This is an independent source of the "dirty index"—not that the index is stale, but that a mutable quantity has been stored as an invariant.**

**2.9.3 Concept entry = three-piece set (none may be omitted)**

```
noun entry = {
  discriminative dimension set θ and its boundary,   // what to judge with
  applicable-target declaration,                     // for which verdict target this dimension set is the "minimal sufficient set"
  refinement routing                                 // where to expand when insufficient, what conditions are needed, how many tokens it adds
}
```

**The applicable-target declaration is the hidden gate against "compliantly wrong"**: a minimal sufficient set is always minimal sufficient relative to some verdict target, and it lapses once the target changes. Without this declaration the system will assume "what I have recorded is already enough" and make verdicts beyond its domain of applicability with an insufficient representation—a class of error that occurs at the memory layer and is harder to trace than one at the rule layer.

### 2.10 Physical quantity vs feature: the boundary between convention and nature

**The watershed is not "natural vs artificial" (features also have an artificial component—the choice of operator), but "whether the convention can be tested by data".**

| | Physical quantity (temperature/pressure/mass) | Feature (difference/distribution/response-curve shape) |
|---|---|---|
| Where the convention resides | **scale layer** (unit, zero point, calibration chain, measurement point, choice of quantity) | **operator layer** (which operator is chosen for extraction) |
| Testable by data | **no** (change the calibration and it changes; within the data it cannot be decided which is more correct) | **yes** (stable across calibrations/instruments/operating conditions) |

**Normative requirements**:

- should: the primary key of a noun entry is a **feature signature** (response-curve shape), with physical quantities demoted to "readable projection + safety threshold";
- should: material property is expressed by **response-curve shape**, not by physical-quantity values ("hard" = the slope interval of the force–deformation curve + whether unloading recovers; "grey" = the form in which brightness varies with incident light);
- should: physical-quantity thresholds in rules must declare their convention (calibration, measurement point, unit)—a bare numeric threshold is not auditable;
- should: add the acceptance item of **cross-calibration stability**—the same substance under a different calibration/instrument/measurement point should have a stable feature signature; an unstable one can only be a conventional projection and cannot serve as a definition;
- must not: use absolute readings of physical quantities as identity definitions.

**Physical quantities and physical laws must be cut apart** (otherwise the constraint layer is damaged):

| | What it is | Usable as definition/constraint |
|---|---|---|
| Physical **quantity** | a reading on a human-made scale | not usable as a definition |
| Physical **law** | F=ma, conservation, rate limits = relations | **usable as a constraint** (relations are natural) |

⇒ Consistent with "an anchor is not a channel but the physical constraint relation between channels": **an anchor is a relation (natural); the scale is given by humans (and cannot serve as an anchor)**.

**Three-layer decomposition of the feature domain**:

| Layer | Source | Who does it |
|---|---|---|
| **Structure** (which natural clusters exist, what the manifold shape is) | **natural**, discoverable from data | clustering / density estimation |
| **Partition** (where to cut, how many pieces) | convention | humans (or rules authorized by humans) |
| **Naming** | convention | humans alone |

**Nature provides structure, not partition.** Hence "in-domain reconstruction" is legitimate, whereas "out-of-domain reconstruction" is hallucination.

---

## 3. Channel-model layer

### 3.1 Per-channel self-model

A health state machine + a bias model (quantization signature, roll-off characteristic, blur kernel—characterizing the "shape of the observation defect" of this channel) + a fault hypothesis library.

### 3.2 Fault signature table

| Fault type | Detection signature |
|---|---|
| Stuck value | variance collapse |
| Drift | monotonic trend uncorrelated with all other channels |
| Quantization fault | fine-structure anomaly |
| Synchronization error | cross-channel order contradiction |

### 3.3 Two-hypothesis adjudication

Any anomaly always maintains two competing hypotheses at the same time—"the world changed" and "the channel changed"—adjudicated by signature differences, cross-channel comparison and physical constraints.

### 3.4 Trust grading

The score is updated by a correction-frequency formula; the admission threshold scales with trust; degraded channels: world witness → self-monitoring (with a say only over their own state).

### 3.5 Coverage-completeness check (mandatory before deployment)

| Defect type | Discovery pathway that must exist |
|---|---|
| Localized defect | structured probing/intervention |
| Uniform global defect | mutual attestation by heterogeneous observers |
| Time-varying common-mode fault | cross-channel / cross-time comparison |
| Band/scale gap | extension with heterogeneous instruments |

**Criterion: at least one discovery pathway per defect type; missing one makes the deployment nonconforming.**

---

## 4. Admission and veto layer

### 4.1 Indifference veto

L1 sparsification (coordinate-descent implementation): the weights of insensitive dimensions are **set exactly to zero**. Conflict salvage: downstream logical validation fails → lower λ → re-solve → the vetoed dimensions are re-admitted.

### 4.2 The four tests of causal admission

1. **Temporal-order invariance**: cause precedes effect, over all windows and all time scales; a single counterexample vetoes;
2. **Cross-environment invariance** (the strongest): a true cause is stable across operating conditions, a spurious correlation drifts with the environment;
3. **Conditional independence**: after adding the confounder the spurious correlation disappears and the causal chain is retained;
4. **Graph logical consistency**: no contradiction with the consolidated graph (transitivity, hierarchy, acyclicity).

### 4.3 Tiered promotion

```
candidate (passes temporal order + conditional independence) → verified (cross-environment invariance holds) → consolidated (intervention test as final review)
```

Intervention sources: real operator actions, equipment operating-condition switching, active experiments (theory paper: the algorithmic form of Proposition 18, the physical-experience closed loop).

### 4.4 Disposal red lines

Contradiction **within** a viewpoint → revise that viewpoint's model; opposition **between** viewpoints → condition discovery, **never delete the edge** (deleting an edge erases the system-level structure together with the condition boundary).

---

## 5. Constructive layer: sparse-attention empirical model

### 5.1 Model selection

An open-source framework (PyTorch) as the base + a **self-developed small model** (million-parameter scale). It is explicitly decided not to use an off-the-shelf open-source pre-trained model as the base: its representation has been fixed by other people's training data, it does not match the semantics of the physical-vector base, and the "veto" semantics cannot be built in, so they could only be forced in by fine-tuning.

### 5.2 Structural constraints (veto semantics built into the structure)

- **top-k sparse attention**: attention is precisely per-dimension dynamic sensitivity selection, and a hard cutoff is a veto—L1 zeroing and sparse attention belong to the same family;
- **prediction error as the sole driving signal**: if including a dimension lowers the error → its weight is raised (Hebbian-style credit assignment); if it contributes nothing persistently → its weight decays until vetoed;
- **representation growth**: if conflict persists and the weighted existing dimensions cannot suppress the residual → generate a new dictionary atom / new graph node (online dictionary learning)—"growth" runs through from the graph layer to the representation layer.

### 5.3 Runtime (predictive coding)

The model first constructs a complete prediction → after the observation signal arrives, only the error is computed → the error drives updating. **Residual computation**: when the prediction is accurate the computation tends to zero, and compute bursts only on conflict.

### 5.4 Construction labelling and the tension signal

The epistemological state of a fact-layer entry is three-valued: **measured / model-completed / hypothesized**. Completed content is always a hypothesis, and high-stakes scenarios mandate probe validation. **The tension signal = a domain-distance detector**: the distance by which the current input deviates from the model's verified domain—construction inside the domain is interpolation (credible), construction at the domain edge is extrapolation (confidently wrong) → automatic demotion + trigger a probe or escalate to a human.

**The truth-conditional meaning of a verdict output (aligned with Part 7 of the methodology).** All outputs of this framework are delivered under the same definition:

> **Truth = a verdict carrying a granularity declaration and a gap manifest, which within that granularity cannot be overturned by subsequent observation.**

Consequently, any output missing one of the three (granularity, gap, refutable condition) **is only a confidence in the context of this document, not a verdict**. The "undecidable" among the three values is a function of these three items (unobservable / inside the boundary band / outside the domain), not a low value of confidence—treating it as low confidence amounts to abolishing the third value.

### 5.5 Discard discipline (P7)

The processing path is aggressive: veto, downsample, skip. The archival path is conservative: vetoed/downsampled data is retained in low-cost summary-sentry archives—the reason: when a new dimension becomes relevant (a growth event) the history must be retrievable; and the veto decision itself is fallible, so a wrong one must be reversible.

---

## 6. Graph layer: conditional causal graph

### 6.1 Data structure

```
edge = (source node, target node, direction, condition domain, state[candidate/verified/consolidated], confidence, provenance)
node = channel dimension / event cluster / condition variable / physical process
```

### 6.2 Built within a viewpoint, diagnosed by cross-dimensional comparison

Each dimension's pipeline first builds a local causal graph (built within a viewpoint); cross-dimensional comparison has three dispositions: **same direction → promote to system level; reversed → condition discovery (split-variable search, insert a condition node, change to a segmented conditional edge, never delete the edge); unique to one viewpoint → keep as candidate**.

### 6.3 Growth loop

```
new observation → graph prediction → conflict → trigger re-salvage (4.1) + condition discovery (6.2)
→ graph update → repeated validation → consolidation → growth-event broadcast (cluster layer)
```

### 6.4 Revision rules

Contradiction within a viewpoint → revise that viewpoint; opposition between viewpoints → condition discovery. Conservatism criterion: a new rule must explain all the evidence the old rule explained before it may replace the old rule.

---

## 7. Rules-engine layer (runtime)

### 7.1 The three gates

| Gate | What is checked | Characteristic |
|---|---|---|
| Anchor gate | physical hard constraints, rate limits, range boundaries | does not go through the learning system; a single channel can veto |
| Consistency gate | logical consistency with the graph, the binding table and the belief set | symbolic computation, cheap |
| Stakes gate | insufficient confidence or high stakes | escalate to human adjudication |

### 7.2 Scheduler

Tension signal → threshold routing. Near-zero baseline compute + conflict-pulse compute. When tension exceeds the threshold, suspend System 1 (fast path) and invoke System 2 (Lean/Z3 verification or deep inference).

### 7.3 Kernel of the mathematical constitution

Lean 4 / Z3 connected (consolidated axioms and inference rules, non-tamperable). Its function is three consistency checkers: intra-lingual self-consistency, co-reference compatibility, cross-level consistency—and it serves at the same time as the gatekeeper of the correction loop: a binding update that violates logic is refused entry to the table, however statistically popular it is.

### 7.4 Logic selection (a decision item of the implementation phase)

Classical first-order logic / intuitionistic logic / dependent type theory. Intuitionistic logic is favoured ("unproven means unasserted" fits the hypothesis–verification character of the binding table); to be decided.

---

## 8. Alignment layer

### 8.1 The four alignment operations

1. **Eventization**: continuous distribution stream → discrete events (a distribution distance above threshold = an event; an event = a token as perceived by the machine);
2. **Anchoring**: annotate each event with structural attributes verifiable by both sides (instant, order, constraint-violation state, cross-dimensional causal position);
3. **Language binding**: on paired corpora, bind event clusters to human observational language, outputting forms such as "this pattern cluster ≈ 'abnormal noise', confidence 0.87, based on N joint observations";
4. **Verification loop**: a binding is a falsifiable hypothesis, continuously tested by subsequent joint observation; conflict triggers re-clustering or a request for human re-inspection.

### 8.2 Binding table

Stratified structure (symptom words ↔ event-cluster layer; mechanism words ↔ physical-process layer) + versioning + correction log. Four classes of correction: renaming / level mismatch / boundary correction (triggering cluster split or merge) / new word (vocabulary growth). Health metric: the correction frequency of a single binding decreases; persistent non-convergence escalates to a human.

### 8.3 The three rules of the distortion protocol

Anchor fidelity (temporal / quantity / constraint state strictly lossless) · distortion labelling (confidence = explicit declaration of the distortion budget) · no forced translation (an event without a reliable binding outputs a native report; synonym substitution is forbidden).

### 8.4 Alignment corpus

Paired data (machine sensing + human on-site observational language description) is the fuel of the alignment layer. In the cold-start phase the system can only output native event reports—what the first phase should most accumulate engineering-wise is exactly this corpus.

### 8.5 Division of labour between the text side and the perception side (the fundamental asymmetry principle)

> **Anchors must come from the perception side; semantics may come from the probabilistic side.**

| Axis | Text/language layer | Perception/physical layer |
|---|---|---|
| Channel nature | artificial discrete symbols, lossless transmission, no noise or drift | analog continuous signals, noise/drift/calibration defects |
| Differentiation | holds by nature (the difference between tokens is the primitive unit of difference) | must be enforced by the intelligent ADC + difference diet |
| Semantic nature | social-statistical convention (meaning is use) | physical causal structure (with truth to rely on) |
| Correct alignment mode | probabilistic alignment to the human word distribution (legitimate) | co-reference alignment to shared observed events (mandatory) |
| Hallucination control | retrieval / verification / tool calling bolted on to close the correction loop | the correction loop must be built into acquisition–construction–admission |

**Role division**: LLM = the interpreter in the house of language (text-side semantics, dialogue, generation and maintenance of the binding table—its probabilistic semantics tamed by the binding table and the rule engine: hallucination may occur in belief space but cannot occur in action space); perception engine = the sole source of physical anchors (differential acquisition, causal admission, graph consolidation—the grounding stake of the whole system); binding table = the interface of the two (words on the language side ↔ event clusters on the perception side, anchored to shared observed events).

**Red line**: the perception layer is forbidden to use a probabilistic representation pipeline (dense absolute-value encoding + probabilistic alignment)—if perception too is mapped probabilistically, the anchor chain is cut at the root and the whole system degenerates back to the "unanchored probabilistic mapping" diagnosed by the parent paper.

---

## 9. Cluster layer

### 9.1 Three-layer heterogeneity (none may be omitted)

| Layer | Content | What it defends against |
|---|---|---|
| Hardware layer | different transduction physics (thermocouple/RTD/infrared; accelerometer/strain gauge/ultrasound) | correlation of channel faults |
| Pipeline layer | different feature dictionaries, time scales, algorithm parameters | correlation of learning errors |
| Structural layer | attention models with independent initialization and independent training paths | the same architecture on the same data making the same error |

### 9.2 Topology: partial overlap (Venn diagram)

Overlap domains serve co-reference alignment, cross-validation and convergence measurement; unique domains serve group growth and operating-condition early warning. Full overlap = waste plus shared blind zones; full uniqueness = no cross-validation possible.

### 9.3 Red line for shared content (P8)

Only three things are shared: observation facts with provenance (co-referenced events), disagreement reports, growth-event broadcasts. Weights, binding tables and graphs grow independently and converge only at the anchor layer and the event layer. **Parameter averaging is forbidden**—federated-learning-style averaging destroys diversity = collective blind zones.

### 9.4 Disagreement matrix and fault tolerance

Pairwise disagreement localizes defects (disagreement patterns carry defect-localization information and are fed to each member's channel self-model); Byzantine bound: tolerating f faulty members requires 3f+1 independent observers; trust scores are updated across instances; persistent outliers are demoted to self-monitoring.

### 9.5 Group standard

A protocol community (sharing referents, sharing invariants) that persists across member replacement. Three kinds of minority are distinguished and handled: defect type removed / window type retained / exploratory type cherished (the early warner of operating-condition boundaries).

---

## 10. Training paradigm

- **Training signal**: prediction error (the only loss) + causal admission (the only structural promotion);
- **Cluster-style**: independent training of individuals + convergence at the event level;
- **Explicit prohibition list**:
  1. parameter averaging;
  2. data without provenance entering the fact layer;
  3. correction or learning touching the anchor layer and the meta layer;
  4. deleting an edge when viewpoints are in opposition (only condition discovery is permitted);
  5. forcing a synonym where there is no reliable binding;
  6. constructed content driving action without being labelled.

---

## 11. Experimental design (minimal validation set)

| No. | Experiment | Verification target |
|---|---|---|
| E1 | Skeleton convergence: independently built instances with partially overlapping operating conditions; the isomorphism rate of the graph's overlap domain rises with the duration of joint observation | prediction of the group standard |
| E2 | Disagreement boundary: the disagreement rate decreases inside shared operating conditions and concentrates at operating-condition boundaries | perspectival causality |
| E3 | Fault localization: inject structured channel faults; three-party cross-validation localizes within a bounded number of observations | channel defence stack |
| E4 | Minority early warning: window-type/exploratory-type minorities identify operating-condition switches earlier than the majority | value of the exploratory minority |
| E5 | Out-of-distribution physical reasoning comparison: mathematical constitution + minimal experience set vs pure data fitting | the strong prediction of open problem 6 in the parent paper |
| E6 | Construction-completion accuracy: completion under high-distortion input vs measured ground truth, evaluated in buckets by domain distance | effectiveness of the construction discipline |

---

## 12. Implementation roadmap

| Phase | Content | Delivery criterion |
|---|---|---|
| Phase 1 (single machine, single dimension) | perception pipeline + veto + graph (pure numpy), synthetic data with known causal structure | causal recovery correct, veto hits the expected dimensions |
| Phase 2 (construction + runtime) | sparse-attention empirical model + three gates of the rule engine + predictive-coding runtime | residual computation takes effect, gate interception validated |
| Phase 3 (alignment) | binding table + correction loop + alignment-corpus collection | declining curve of correction frequency |
| Phase 4 (cluster) | multi-instance heterogeneous deployment + disagreement matrix + group standard | E1–E4 passed |
| Phase 5 (constitution + intervention) | Lean 4 connected + closed loop of active-intervention experiments | E5 passed, share of the consolidated layer rising |

---

## 13. Mapping onto the five-layer architecture table of the parent paper

| Component of the parent paper | Module of this framework | Note |
|---|---|---|
| Base (consolidated mathematical constitution) | rules-engine layer 7.3 (Lean 4/Z3 connection) | "connected", not "injected" (parent paper 6.1, corrected) |
| Perception (logical pain / interoception) | constructive layer 5.4 tension signal + admission-layer error signal | proxy-signal version; internalization left to later experiments |
| Observational multivalence (8.3) | perception layer 2 + admission layer 4.1 | FFT-like dictionary, sensitivity selection, L1 veto, conflict salvage—all implemented |
| Causal-mapping growth (6.6) | graph layer 6 | statistical-causal version; ontological causality requires a physical-simulation closed loop (Phase 5) |
| Heterogeneous cross-validation (7.5) | cluster layer 9 | the heterogeneity premise made explicit |
| Cognitive scheduling (7.4) | rules-engine layer 7.2 scheduler | tension-threshold routing |
| Manifold computation replacing attention (8.1) | not implemented (explicitly out of scope) | pre-training-scale investment; this framework builds an external isomorphic substitute |
| Hardware perception layer (8.5) | interface reserved in channel-model layer 3 | multi-mode ADC is a hardware-phase task |

---

*This document and the theory paper form a pair: the theory paper answers "why design it this way", this framework answers "how exactly to design it". The testable corollaries of all design principles are in the experiment set of Section 11; all implementation taboos are in the prohibition list of Section 10.*
