# Phase 1: Spatiotemporal Training System v1.0

## — Spatial Sense, Temporal Sense, Object: A Three-Head Joint Training Specification for the Self-Attention Mechanism

**(Companion documents: *Technical Framework v1.0*, Section 2 (perception layer); *Theory Article*, Parts 2–3. This specification is the detailed implementation, in the visual–spatial direction, of "Phase 1" in the technical framework's implementation roadmap; it runs in parallel with the single-dimensional vector pipeline for industrial sensors and supplies the object substrate for the layers above it.)**

---

## 0. Positioning and Boundaries

### 0.1 What This Phase Must Solve

Given three data streams — **visual observation + gyroscope/accelerometer + timestamps** — train three kinds of recognition experience with **one and the same self-attention mechanism**:

| Experience | One-sentence definition | Output |
|---|---|---|
| **Spatial sense** | Knows "what it looks like, which way it is turned, where it is" | Equivariant 3D structural representation |
| **Temporal sense** | Knows "how fast it is, what rhythm, how long it lasts" | Temporal signature (scale + phase + direction) |
| **Object** | Knows "this is still the same thing as before" | Spatiotemporal joint prototype library |

### 0.2 Division of Labour with Existing Modules

| Module | Input | Method | Status |
|---|---|---|---|
| Single-dimensional vector pipeline (Technical Framework 2.2) | Scalar sensors (temperature / vibration / current) | numpy filter dictionary + L1 veto | Parallel; does not depend on neural networks |
| **This specification: spatiotemporal training system** | Vision + IMU + timestamps | Self-attention network + multi-task self-supervision | **This document** |
| Graph layer (Technical Framework 6) | Entities + events | Causal discovery | Cannot start until this phase outputs "entities" |

**Dependency**: for causal admission to speak of "relations between entities", stable entities must exist first. This phase establishes the fact that "there are stable objects in the world" and is therefore a precondition for the graph layer.

### 0.3 Boundaries (Must Be Marked; No Promises Beyond Them)

- The output is a **pre-semantic object**: the system knows "this is a stable entity, what its spatial structure is, what its temporal signature is", but **does not know "what this is"**
- No category, no semantic label, no causality, no language binding, no value judgement
- Answers exactly one question: **are there stable entities in the world that can be re-identified across space and time?**
- **Meaning takes part in no step of this phase.** Meaning is a translation product of the interface layer (Technical Framework Section 8); it grows on the binding table, not inside training. Every criterion in this phase is a signal criterion.

### 0.4 Which Classes of Response This Phase Can Estimate (Making the Capability Boundary Precise)

By the core type definition (Technical Framework 2.6), a spatiotemporal signal is the **parameter θ of a condition–response function**. A response function, however, can only be obtained through "condition change", and the condition changes that three data streams can supply are limited:

| Response type | Estimable in this phase? | Basis |
|---|---|---|
| **Observation-angle response** (3D shape, occlusion behaviour) | **Yes** | Self-motion / multiple viewpoints suffice to change the condition |
| **Temporal response** (stability, relaxation, flow) | **Yes** | The passage of time is a free condition |
| Illumination response (emissive / diffuse / specular) | **Yes (Bench A, P2 angular light sweep)** | Controllable multiple light sources + turntable = **an active experiment along the illumination dimension**, part of the Tier S configuration (mandatory item in §4.6.3, §4.6.6); weak estimation under natural illumination is a supplement, not the only route |
| **External-force response** (rigid / elastic / plastic / brittle) | **Two routes: controlled loading = not done; naturally excited events = observable** | No actuators, so loads cannot be generated and calibrated; but collisions, drops, wind loading and deformation that occur naturally in the scene are free, observable samples |
| Environmental response (corrosion / oxidation / moisture uptake) | **No** | Requires changing environmental conditions |

**This yields one clear conclusion**:

> **What this phase establishes is "individual identity + shape / temporal / optical signatures"; category identity holds along the optical, scale and stability dimensions (Tier S suffices), holds along the mechanical material-property dimension only when Tier M P3 is enabled, and is marked "not measured" along all remaining dimensions.**

**Both colloquial readings of this sentence must be avoided**: (1) "this phase has no category identity" (wrong — Tier S can separate mountain / building / tree / person); (2) "this phase has complete category identity" (wrong — controlled mechanical parameters are missing). The accurate form is a **per-dimension table of holds**, and P3 fills in only one of those dimensions.

**On the question of "whether there is any means of applying force", this must be settled once and for all (v1.1 corrects a scope conflict).** The earlier text said here that "the external-force response cannot be estimated and category identity is not established", while §4.6 lists P3 quasi-static loading as a mandatory item — **the two cannot both be true**. They are now unified into two tiers; the tier must be selected and fixed at project initiation and must not be mixed:

| Tier | Configuration | What it can do | What it cannot do |
|---|---|---|---|
| **Tier S** (pure three-channel) | Vision + IMU + timestamps, no force application | Individual identity, shape / temporal signatures, **optical material family + scale + stability** (enough to separate mountain / building / tree / car / person), the **form** of force families under natural excitation | **Controlled mechanical parameters** (modulus, strength, friction); Bench B and A-5 of algorithm §7.5 are out of scope |
| **Tier M** (three-channel + mechanics bench) | Adds a pusher / force sensor (P3) | Everything in Tier S + **quasi-static regime assignment** (rigid / plastic / fluid) + weak estimation of elastic parameters | Still cannot do friction, impact brittleness, environmental response (these need more complex loading or an environmental chamber) |

**This specification is written for Tier S by default.** The reason is not conservatism but that Tier S is **the ordinary form of natural observation**: the overwhelming majority of objects in nature cannot be interacted with — mountains, rivers, clouds, buildings, celestial bodies; graspable small objects are in fact the minority. Tier M is retained as an **optional extension**, enabled only for topics with "small objects + a test bench"; only then do Bench B of §4.6.6 and algorithm §7.5 come into scope.

**The capability boundary of Tier S must be stated precisely**: Tier S does not mean "there is no force-family information"; it means **loads cannot be generated and calibrated**. It can still observe **responses under natural excitation** — collisions, drops, being blown by wind, slow deformation — all free samples, except that the excitation conditions are uncalibrated, so **"excitation uncalibrated" must be marked**, and such results must not be mixed with conclusions from controlled loading.

This yields one acquisition principle:

> **Tier S should "wait for" events, not "create" them.** Do not acquire in the normal state; densify on anomaly (**event-triggered acquisition**).

This is the same logic as the indifference veto — and it is the only route by which Tier S obtains mechanical samples, **and it is free**. The implementation of event-triggered acquisition is given in the supplementary section of §4.6.

**At the same time one implicit assumption must be corrected: material property ≠ mechanical parameter.** For large, non-interactable targets, material property manifests as scale, material composition, stability and immobility — **all of which can be obtained in Tier S without touching the target**:

| Target | How material property manifests | How Tier S measures it | Cannot measure |
|---|---|---|---|
| **Mountain** | Scale, material (rock / soil / vegetation), stability, immobility | Scale from parallax and motion parallax; material from optical family; stability from no displacement over long periods | Rock mass strength, internal structure |
| **Building** | Scale, material (concrete / glass / steel), rigidity (no deformation), immobility | **Preservation of straight edges** (deformation detection); facade reflectance for material; constant position over long periods | Load-bearing capacity, structural safety |

These two examples show that **"whether it can be pushed" is only one kind of material property, and the one least suited to defining large-scale targets.**

**This also corrects the strength of the phrase "does not know what this is" in 0.3**: it means **does not know the name humans give it**, not "knows nothing about its material properties". Tier S can deliver material family, order of magnitude of scale, stability, and shape and temporal signatures — enough to separate "mountain / building / tree / car / person / pile of rocks"; what is missing is only the step of "binding the signature to a word", which belongs to the interface layer (see the six-step pipeline in Methodology 7.10).

**Normative requirements for the implementation**:

- Should: the spatial head outputs **angle-response parameters** (SH coefficients) and the temporal head outputs **temporal response parameters** (exponential / power-law coefficients), rather than unstructured feature vectors;
- Should: **the illumination response is driven mainly by active excitation on Bench A, protocol P2** (angular light sweep = an active experiment along the illumination dimension), with weak estimation under natural illumination change as a supplement, and the "condition lower bound" marked;
- Must not: pass shape / appearance off as category identity; shape features used for individual recognition must not be used for category verdicts (see the three-layer separation in Technical Framework 2.8);
- Should: response types that are absent are explicitly marked **"not measured"** in the output, and must not be replaced by inference from other response types.

### 0.5 Three Levels of Accessibility, Dual Coordinate Systems, and Class Space (the Real Goal of This Phase)

**First, one statement of the goal must be corrected.** What this phase needs is not "a definition for each individual object" but **a set of transferable definitions for the physical world**. The two differ by an order of magnitude:

- Enumerating objects: objects are unlimited, **it cannot be finished**
- Building a **class space + representation dictionary**: classes are finite, **it can be finished and incrementally extended**

So the signature of a single object is not the body of knowledge; it is one entry in the three tables below.

#### 0.5.1 Three Levels of Accessibility (Most of the Real World Reaches Only the Second)

| Level | Definition | Can give | Typical objects |
|---|---|---|---|
| **Testable** | Controlled excitation can be applied, variables can be controlled, observation is repeatable | **Two-sided bound** (value + error) | Bench specimens, graspable small objects |
| **Observable** | Can only be seen, not moved; but can be observed over long periods, from changed viewpoints, waiting for events | **One-sided bound + exclusion set** | Mountains, buildings, rivers, clouds, celestial bodies |
| **Derivable** | Neither testable nor sufficiently observable; can only be inferred from verified propositions + a few observations | **Interval + condition declaration** | Earth's core, stellar interiors, historical objects |

**Tier S falls on the second level, and this is the mainstream case, not the exception.** The second level does not give point values: a building with no displacement over a long period and edges that stay straight → low stiffness can be **excluded**, but no stiffness value can be **given**. Therefore:

> **Observability provides negative evidence — it appears not as "what happened" but as "what did not happen".**

This yields a discipline with the same origin as "give intervals, not values": **the bound type must be declared explicitly.**

| Bound type | Can do | Cannot do |
|---|---|---|
| Two-sided bound | Compare magnitudes, rank priorities | — |
| **One-sided bound** | **Exclusion only** | **Must not be used for ranking** (knowing "it will not break" is not knowing "it is stronger than another") |

Using a one-sided bound as a two-sided bound is the most typical "compliant error": the number is present, the unit is correct, the conclusion is wrong.

#### 0.5.2 Dual Coordinate Systems: An Operator M Is Missing Between θ_m and θ_o

This is the formalisation of the capability boundary in 0.4. **A mechanical feature is not a set of values that can be injected directly; it and "what is observed" belong to two coordinate systems:**

```
Measurement frame  θ_m = Param[f_m: controlled conditions → instrument readings]    (E≈50GPa, σ_c≈120MPa)
Observation frame  θ_o = Param[f_o: natural conditions → observable manifestations]  (crack growth, block separation, accelerating displacement, dust)

Mapping            M : θ_m ⇄ θ_o        M ≠ identity
```

**Why "direct injection of mechanical parameters" must fail**: what is injected is `θ_m`, whereas what the verdict needs is `θ_o`, and `M` is missing in between. The knowledge enters the library but attaches to no observable phenomenon — it becomes an entry that is "known but unusable".

So what an entry must record is not the parameter value but **parameter + manifestation correspondence**:

```
stone = {
  θ_m:   E≈50GPa, σ_c≈120MPa, brittle,        ← measurement frame; metadata / prior only
  manifestations: [uniaxial compression → splitting + powder + sharp crack sound],
                  [bending              → rough fracture surface, no obvious plasticity],
                  [free fall            → breaks into angular blocks, no adhesion],
  bridges:  {geometric: usable, condition: needs triaxial stress correction, structural: broken},
  domain of applicability: room temperature and pressure, quasi-static, single-block scale
}
```

> **An entry without the "manifestations" field must not enter the library** — it cannot be tested by any observation.

**But "manifestations" is not a specification to feed the network; it is our own check-list** (§0.5.6). What is actually injected into the AI is **data, conditions and tasks**; the manifestation correspondence is used afterwards to check "whether this signal really appeared in its own acquired data". **Once manifestations are issued as a specification, we are writing the answer for it in our own words.**

**Why "values" must fail while "manifestations" can work (this is harder than the previous point, because it explains the mechanism of the failure)**

An object carries two classes of information, fundamentally different in origin:

| Class | How obtained | Available in Tier S? | Examples |
|---|---|---|---|
| **Appearance feature** | **Pure observation** | Available (no excitation needed) | Colour, texture, contour, specularity, change of form with viewpoint / time |
| **Physical property** | **Measured** (needs instruments or controlled excitation) | Mostly unavailable | Modulus, strength, density, viscosity, yield point |

`E≈50GPa` is a **measurement result**, not observed content. The AI's channels contain no quantity called GPa at all — only pixels, acceleration and timestamps. So this symbol **has no referent** inside the system: it can be printed and cited, but it cannot be pointed to by any acquired data.

**The precise meaning of "absolute-value-ification"**: a number is treated as a **directly comparable coordinate**, while the instrument, the excitation mode and the condition domain on which it rests are erased together with it. The result is that it can be verified neither by observation nor aligned with other observations — **it becomes an unfalsifiable constant**. This is not a problem of "too much precision"; it is a problem of **the reference having been erased**.

**Corollary: the `GPa` level belongs to the scale layer, not to knowledge.** It is of the same kind as "kilogram" and "second" (§1.4 item 5, algorithm §1.6): units and dimensions are human conventions, unverifiable, and do not enter the definition domain. **Injecting values without manifestations amounts to stuffing something from the scale layer into the definition domain as knowledge** — the same error as "stuffing a constant dimension into the signature", only in a different place.

#### 0.5.3 The Stone and the Mountain: Crossing π Space Requires Vertical Construction, Not Direct Injection

| | Stone | Mountain made of stones |
|---|---|---|
| Object | Single body, approximately homogeneous | Multi-body, **partitioned by structural planes (joints / bedding / weak zones)** |
| What determines the parameters | Material (minerals, pores) | **Structure** (geometry, connectivity, infill) |
| Failure mechanism | **Material failure** (crushing, splitting) | **Structural instability** (block sliding, toppling, progressive failure) |
| Criterion | stress > strength | block kinematic admissibility + through-going structural plane |

Formally: the π-group of a stone **has no "structural-plane density" dimension**, and the π-group of a mountain **has no "grain-scale" dimension**. **The two are not in the same π space.**

**But this does not mean "stone measurements are useless for mountains" (this must be stated precisely, otherwise the most useful route would be ruled out).** The accurate statement is:

> **Crossing π space forbids "direct injection" but permits "vertical construction" — what is pushed upward is a candidate, not a conclusion.**

Direct injection (treating a stone's E and strength as the mountain's E and strength) is invalid; vertical construction (using stone parameters + structural combination information to construct a **candidate** parameter family for the mountain) is **necessary**, and it is exactly what humans actually do.

**The complete loop (seven steps, the form of the established human method)**

```
① Distant view      low resolution → the mountain appears as "a continuum" (single entity)
② Approach          resolution rises → compositional relations are revealed: "made of countless stones"
③ Experiment        measure θ_m on a stone (modulus, strength, friction angle)
④ Construction      lower-level parameters → upper-level candidates (dimension raising: joint spacing, block size distribution, strength ratio of structural planes)
⑤ Re-observe        upper-level observations narrow the candidates (displacement rate, fracture connectivity, seepage at the slope toe, tree tilt)
⑥ Conflict          observation disagrees with candidate → **not a wrong conclusion but a missing dimension** (groundwater, weak interlayer, time effects)
⑦ Return to ④      add the dimension, rebuild the candidates → loop
```

**Step ④ differs in direction from the "lateral transfer" of 0.5.4 and must not be confused with it:**

| | Lateral analogy (A-6) | Vertical construction (A-7) |
|---|---|---|
| Direction | Same resolution, **different objects** | **Same object, different resolutions** |
| Basis | Equal π-groups → the verdict can be inherited | Lower-level parameters → upper-level **candidates** |
| Product | A verdict (marked as analogy) | **Candidate space + gaps**, not a verdict |
| Can it settle a case alone | Yes (within π tolerance) | **Never**; it must be narrowed by upper-level observation |

**A harder corollary: π space is a function of resolution.**

When you say "close enough, one can see that the mountain is made of countless stones" — that is not a detail; it shows that **compositional relations are a product of observation, not an intrinsic property of the object**. Change the resolution on the same object and the mechanical description changes to another set, and each set is correct:

| Resolution | Form of the object | Appropriate mechanical description |
|---|---|---|
| Far (metres to hundreds of metres) | Continuum | Elastic / plastic continuum |
| Medium (tens of centimetres to metres) | Assemblage of blocks | Block kinematics, structural-plane sliding |
| Near (millimetres) | Assemblage of grains / crystals | Granular mechanics, crystal plasticity |

Hence `π = Π(config)`, and **resolution is one dimension of config**. This is precisely the mechanical form of "the same object has several equally correct names" — not ambiguity, but different resolution indices (Methodology 7.0, general outline).

**This calibrates the assumption that "composition is identity": the signature must be split into three fields:**

```
composition  = what it is made of            → stone        (observable, available in Tier S)
regime       = which equations describe it   → block / structural body (inferred back from manifestations, not given by composition)
failure mode = how it breaks                 → structural-plane sliding / progressive collapse (the real target of the verdict)
```

The difference between correct and incorrect use lies in one step:

- **Legitimate**: composition → **candidates** (possible structures, possible parameter families)
- **Illegitimate**: composition → **failure-mode verdict** ("made of stone, therefore it breaks like stone")

Engineering has long worked this way: **landslide warning never looks at rock strength; it looks at the displacement-rate curve** (steady → accelerating → imminent sliding). Rock strength is used only to **construct candidates** (the possible range of slip-surface strength), while the verdict is given by the displacement-rate curve — which is pure θ_o.

**Convergence criterion of the loop (testable; no need to wait for the answer to be right)**

```
Each round: volume of the candidate space ↓ (narrowing)  and  number of dimensions ↑ (increase only)
If the volume does not fall and the dimensions do not grow → the loop has stalled: observation supplied no new constraint (acquisition or granularity is at fault)
```

**Four failure modes**

| Failure | Symptom | Cause |
|---|---|---|
| **Direct verdict** | Stone parameters → assertion about mountain strength | Treating candidates as conclusions |
| **Construction without narrowing** | Once candidates are given, proceed | Upper-level observation unused, i.e. pure deduction |
| **Adjusting parameters on conflict** | Observation disagrees → tune stone parameters to fit | **Changing parameters when a dimension should be added**; the most insidious: after tuning it will "fit", and the missing dimension vanishes permanently |
| **Resolution undeclared** | Continuum and block descriptions mixed | config missing a dimension, π space misaligned |

#### 0.5.4 Defining the Physical World = Three Tables + One Construction Rule

```
① Dimensionless class table            π-group → mechanical family (material failure / structural instability / granular flow / viscoelastic / fatigue …)
② Representation correspondence table  mechanical family → what it looks like on the observation channels (crack growth / block separation / accelerating displacement / dust …)
③ Transfer rule                        same π-group + same failure mode → transferable verdict (**lateral**, same resolution, different objects)
④ Construction rule                    lower-level parameters + hierarchical relations → upper-level candidates (**vertical**, same object, different resolutions)
```

**① determines "which mechanical family it belongs to", ② determines "how that family is seen", ③ determines "when re-measurement can be dispensed with", ④ determines "what the possible parameters are after a change of resolution".**

**The products of ③ and ④ are entirely different in nature; this is where confusion and error are most likely:**

| | ③ Lateral transfer | ④ Vertical construction |
|---|---|---|
| Product | **Verdict** (directly usable, marked as analogy) | **Candidates + gaps** (not directly usable) |
| Further testing needed? | Already within π tolerance, no | **Mandatory**; must be narrowed by upper-level observation |
| Form of error | False analogy (π matches but failure mode differs) | **Treating candidates as conclusions** |

The order cannot be reversed: **first the class space, then individual entries**. The reverse (accumulate a pile of individual signatures, then cluster) is pure induction and can never yield transferable classes — because clustering gives "similarity", not "the same π-group".

Likewise, ④ cannot replace ③: construction can only generate "what the level above might look like"; it cannot establish classes, because a class is fixed by equality of π. **Construction and transfer are two orthogonal routes; missing either leaves the picture incomplete.**

#### 0.5.5 Four Disciplines

1. **Analogy values must carry a π tolerance**: not "same family" but "π_i within ±δ_i". A family membership without tolerance cannot be tested
2. **The failure mode must be verified to be of the same class**: matching π with a different failure mode is the most insidious false analogy (both are "beams", one bending-controlled, one shear-controlled)
3. **Analogy products are marked "analogy", not "measured"**: they give intervals, and one-sided bounds must not be used for ranking (0.5.1)
4. **On conflict, add dimensions, do not adjust parameters**: when observation disagrees with candidates, the correct action is to **add a dimension that was not modelled before** (groundwater, weak interlayer, time effects), not to go back and tune lower-level parameters to fit. Tuning parameters makes the candidates "fit", after which the missing dimension vanishes permanently — that converts a cognitive error into precision

**M is not a philosophical problem; it can be calibrated**: alignment is possible as soon as a case is found in which "the same process is recorded simultaneously on two channels" (dam / bridge health monitoring, landslide monitoring, high-speed photography of material tests). That is why the event-triggered acquisition of §4.6.8 carries a second value — **natural events are the only free calibration points for M.**

#### 0.5.6 Injection Discipline: Feed Data and Conditions Only, Never Definitions

**In one sentence**: **any acquired data may be injected, but do not define it.** If something we define has no signal in the AI's acquired data, it cannot complete "understanding" — it is merely one more string that can be repeated but not pointed to.

So there are only three injectables, and **definition is not among them**:

| Injectable | What it is | Example (gravity direction) |
|---|---|---|
| **① Data** | Channel readings, given as-is | Raw readings of a triaxial accelerometer |
| **② Conditions** | Observation conditions that make the target feature **become an observable difference** | Carrier rotation, free fall, rest — when attitude changes, gravity changes relative to the body |
| **③ Task** | A prediction or consistency task that **can be stated without prior definition** and that cannot be solved well unless the feature is used | "predict where the object goes after release", "are cross-frame displacement and acceleration mutually consistent", "which direction is down" |

**"Guided discovery" means all three are in place at once**: the conditions make the feature show up as a difference in the data, and the task makes that difference **a necessary intermediate quantity for solving**. Without either, the feature will not emerge — data without conditions leaves it constant and vetoed; conditions without a task exert no pressure to extract it separately.

**The name is attached afterwards, not given in advance.**

```
data + conditions + task → the network extracts a certain signal by itself → the name "gravity" is bound to it afterwards
                            ↑ discovery                                        ↑ binding (interface layer: LLM proposal + signal-layer check)
```

Reverse the order (give the name and definition first, then let it fit) and only two paths remain: repeat our wording, or learn the definition as a label into a classification head. **Neither produces "understanding", because understanding = this signal exists in its own representation and is used by a task.**

**Thus the "manifestation correspondence" we write must be repositioned: it is an acceptance check-list, not injected content.**

| Use | Permitted? |
|---|---|
| Checking afterwards "whether this signal really appeared" (Q1–Q4) | **Yes, and required** |
| Handing it to the network as a specification to fit | **No** — that would be issuing it the answer in our own words |

**Four checks (Q1–Q4, used for post-hoc acceptance)**:

| # | Check | Question | Disposition when it fails |
|---|---|---|---|
| Q1 | **The signal expression exists** | On which of my channels, in which class of change, can it be seen? | Unusable → may only be stored as metadata (scale layer) or listed as a target to be acquired |
| Q2 | **Distinguishable** | Can this difference be resolved at the present granularity (is the signal-to-noise ratio sufficient)? | Demote to "undecidable" and write it into the gaps (`b_j=0` in algorithm §7.2) |
| Q3 | **Counterexamples separable** | Do two objects exist with the same name but different signal expressions? If so, can this be explained? | The expression is incomplete or a dimension is missing; it must not be used as a basis for a verdict |
| Q4 | **Refutable** | If this expression is used to predict an unobserved signal, can observation refute it? | If not → it is dogma, not knowledge |

**Q4 is the watershed**: an entry that cannot say "what observation would falsify me" does not enter the verdict chain however precise it is — the same statement as the truth definition in Part 7 (a verdict with granularity and gaps, refutable).

**One example running through Q1–Q4** ("water is a fluid"):

```
Q1 signal expression: in a container the free surface stays horizontal; when poured the shape follows the container; under shear it deforms continuously
Q2 resolvable        : Tier S can see "whether the free surface is horizontal + whether the shape follows the container"; the signal-to-noise ratio is sufficient
Q3 counterexample    : ice (same substance, does not hold at room temperature) → the expression lacks the "temperature condition" dimension, which must be added to the condition domain
Q4 refutable         : if some "water sample" is observed to keep fixed edges when tilted, then "this is water" must be judged as failing
```

Note the output of Q3: it does not reject "water is a fluid" but **adds to the condition domain** (room temperature and pressure). This is exactly what "the law is not updated, the domain of applicability grows" looks like at the injection step.

**This also defines the position of the LLM precisely**: the LLM can perform the **proposal** step of Q1 (it has read corpora and knows what phenomenon "water is a fluid" usually refers to), but Q2, Q3 and Q4 can be judged only by the signal layer. If the LLM is allowed to do all of it, what it gives is "a substitution expression of co-occurrence inside language" (`GPa` always appears together with "hard") — **right in what it says, but unable to point** — and that is precisely the boundary between probabilistic alignment and co-reference alignment.

#### 0.5.7 Signal Is Sensation: Without a Signal the Definition Domain Cannot Be Determined

**"Sensation" in this specification is not a figure of speech but three operational conditions**:

```
A quantity x can be sensed  ⟺  ① there exists a channel c on which x has a mapping
                              ② that mapping produces distinguishable change within the observation set (it is not constant)
                              ③ that change has a sufficient signal-to-noise ratio at the present granularity (it can be resolved)
```

If any one of the three is missing, the quantity "cannot be sensed". And **the definition domain can only be inferred back from "sensation"** — because the domain asks "under which conditions does this name hold", and "under which conditions it holds" can only be answered by "under which conditions I can see it change":

```
D_n  ≈  { condition k | under k the quantity denoted by name n produces a distinguishable sensation }
```

**No signal ⇒ under that condition at least one of ①②③ is broken ⇒ that stretch of the domain cannot be determined.** This is not "the domain is too large, hence hard to measure"; it is "no decidable basis exists for that stretch of the domain".

**The strongest consequence: for knowledge without a signal, the definition domain degenerates into the universal set, and the universal set equals no boundary.**

If a quantity produces no distinguishable sensation under any condition, its contribution to a verdict is zero, so it "holds everywhere" — and "holds everywhere" means **it excludes nothing**. Excluding nothing means unfalsifiable; unfalsifiable means it is dogma rather than verdict. This is the same lesion as Q4 of §0.5.6 and as the "absolute-value-ified physical quantity", stated in three ways:

| Statement | Symptom |
|---|---|
| No signal | Cannot be pointed to in the acquired data |
| Definition domain = universal set | Holds everywhere, no boundary |
| Unfalsifiable | Cannot say what observation would refute it |

**The three kinds of "cannot be sensed" have entirely different dispositions** (they correspond one-to-one to the three thresholds of algorithm §7.2, hence they can be classified and stated):

| Type | Symptom | Criterion | Disposition |
|---|---|---|---|
| **Relatively insensitive** | Constant under this config, changes under another condition | `S_j = 0` (within this config) | **Change the condition** (attitude, temperature, time window, external force); only judge it unusable if it stays constant after the change |
| **Channel missing** | The channel corresponding to that quantity does not exist at all | No mapping, `S_j` cannot be computed | Changing the condition is useless; **a channel must be added or the carrier changed**; until then, always "undecidable" |
| **Insufficient resolution** | Seen, but not resolvable | `σ²_j ≥ λ_g` | **Raise precision or change granularity**; must not be replaced by inference from other dimensions |

These three must be returned separately, because **their remediation costs differ by an order of magnitude**: changing the condition is an acquisition-scheduling problem (doable on the spot), adding a channel is a hardware problem (not achievable this period), raising precision is a budget problem (computable). Merging them into one "unknown" throws away the only information that can guide the next action.

**One admission criterion obtained from this (far more useful than "whether this quantity objectively exists")**:

> **Whether a quantity can enter the definition domain of a name depends on whether it produces a distinguishable difference "among the instances of that name", not on whether it objectively exists.**

This explains two apparently contradictory phenomena with one and the same ruler:

- **The direction of gravity does not enter the definition domain of "stone"** — between one stone and another, the gravity direction shows no distinguishable difference (all point down, all 9.8). It carries zero bits for "is this a stone". Humans are insensitive to it not out of negligence; it genuinely carries no information there.
- **The direction of gravity does enter the definition domain of "attitude / stability"** — when the machine turns, it produces a distinguishable difference relative to the body, and then it carries full information.

So "whether a quantity should enter the signature" is decided neither by us nor by the word, but by **whether it is distinguishable within the class**. This is also the intersection of the two principles "a constant carries zero bits" and "no signal, no domain": **it is not that we ignore it; it simply carries no information in that position.**

---

### 0.6 Knowledge Representation: Anchors First, Names Are Only Aliases

§0.5 above dealt with "what can enter the system". This section deals with a question one step earlier: **in what form knowledge exists in the system as a primary key.**

#### 0.6.1 Foundation: Signals Are Objective, Definitions Are Subjective

The usage of these two words must be pinned down first, otherwise the whole argument of this section will be read backwards.

**"Objective" refers to a very narrow thing: independent of our conventions.** Not "error-free", and not "complete".

```
The same segment of acquired data, under a different set of names, a different set of classes,
a different set of verdict rules, yields an unchanged observation result  ⇒  the signal is objective
```

Note that it can simultaneously be coarse, noisy and missing dimensions — every limitation admitted earlier in this specification holds here. Objectivity denies exactly one thing: **it does not change because of how you define it.**

**Names, class boundaries and verdict rules are all subjective constructs.** They have no corresponding physical entity, only convention. Therefore:

> **A definition must be bound to an objective signal, otherwise it is unanchored.**

"Unanchored" has two checkable features, and they are in fact the same thing:

| Feature | Question |
|---|---|
| **Arbitrariness** | Would changing this definition produce any difference in observation? |
| **Unfalsifiability** | Is there any observation that could refute it? |

A definition that produces no difference however it is changed is equivalent to no definition — **everything stays the same inside its scope, and outside its scope its failure cannot be discovered**. This is exactly the third way of stating Q4 in §0.5.6 and "the domain degenerates into the universal set" in §0.5.7.

**Corollary 1: subjective definitions may coexist in plurality; the objective signal is only one.**

This directly explains why the many-to-many relation of §0.6.4 is legitimate, and draws its boundary:

- **One name, many anchors** (the same reality partitioned in layers by different observation conditions) → legitimate; it is a layering of definitions
- **One anchor, many names** (the same reality denoted by several words) → legitimate; it is naming redundancy
- **The same name with different material properties under the same config** → **illegitimate, and not "many-to-many"** — that is **one definition pointing at two different objective realities**, an ambiguity of the definition itself. It must be resolved (decide whether they are two appearances of the same anchor) and must not be settled by keeping one and discarding the other

**Corollary 2: the binding direction can only be objective → subjective.**

Signal first and name afterwards is binding; definition first and then a search for the signal is **treating the subjective as objective** — which is exactly the route forbidden by §0.5.6, because it can only produce repetition or a label head.

**One distinction that must be made: objective ≠ truth.**

| | What it says | Guaranteed by |
|---|---|---|
| **Objective** | Independent of convention; changing the observer or the definition gives the same result | Cross-verification (heterogeneous observers) |
| **Truth** | A verdict with a granularity declaration and a gap manifest that cannot be refuted within that granularity | Granularity + gaps + refutable conditions (Part 7) |

Objective is **a property of the signal**; truth is **the qualification of a verdict**. Confusing them turns "observation is objective" into "our output is therefore correct" — exactly the absolutism that 7.6 is meant to block.

#### 0.6.2 The Two Identities of "Signal": Without Both There Is No Signal

This word carries two functions in this specification, and both must be satisfied at once:

| Identity | Meaning | Opposite (when unsatisfied) |
|---|---|---|
| **① A condition–response feature of the physical world** | It is the shape of the mapping `condition → response` (the θ of §0.5.2), not some numerical value | An absolute value: one number that does not change under any condition |
| **② A feature that is observed** | Swept out by the perception layer; its existence is proved by "whether it can be seen to change" (§0.5.7) | A measurement conclusion: supplied by an instrument, with no counterpart in the channels |

The two are two faces of one thing: **a condition–response becomes visible only over the condition interval that was swept**, and "becoming visible" is being observed. Therefore:

> **A signal = a condition–response observed over some condition interval.** Conditions without observation give a formula; observation without conditions gives a snapshot; only both together give a signal.

This explains why neither "injecting formulas" nor "injecting images" works: the former lacks ② (the formula has no observed instance), the latter lacks ① (an image is a snapshot with no condition axis, unrecognisable from another viewpoint).

#### 0.6.3 The Attention Anchor: Definition and Structure

**Definition**: the minimal structure through which a piece of knowledge can be **found and pointed at** by the system. It is an addressable node in representation space, not a string entry.

```
anchor A = {
  condition axis     : which condition dimensions were swept, which intervals covered   ← the independent variable that makes the response visible
  response signature : the shape of θ (how it changes, not a value)                     ← the dependent variable
  granularity        : λ_g (decision equivalence class resolution)
  evidence           : { slice list, T_ij, conf_ij }                                    ← why one says it "is here"
  gaps               : the manifest of the three kinds of non-sensable (§0.5.7)          ← what it does not cover
}
```

**This is not a database primary key; it is an attention anchor.** The two differ in nature, not in name:

| | Database primary key | Attention anchor |
|---|---|---|
| Purpose | Fast retrieval | **Enable attention to point at it** |
| Can it be an arbitrary string | Yes | **No** — it must have a position in representation space |
| Consequence when absent | Cannot be found | **No object to point at; the knowledge is unusable** |

That difference is the entire point of this section: the system's downstream actions (verdict, analogy, rule execution, three-valued output) are all **attention distributing weights among nodes**. Therefore:

> **The usability of knowledge depends on whether it has an anchor that attention can point at — not on whether it has been stored.**

This also upgrades the sentence in §0.5.7, "without sensation the definition domain cannot be determined", from a criterion to a mechanism: no signal ⇒ no such position in representation space ⇒ attention has nowhere to point ⇒ the knowledge can only be repeated, not used.

#### 0.6.4 A Name Is an Alias of an Anchor, Not the Entry Itself

The binding direction must be **anchor → name**:

```
anchor ──bind name──▶ name        (one-to-many and many-to-one permitted)
name   ──✗──▶ anchor              (cannot serve as the primary key, because it is not unique)
```

Many-to-many is structural, not dirty data:

- **One name, many anchors**: the same word has different domains under different configs (close up, "stone"; far away, "that pile of stuff"; struck quickly, "hard"; pressed slowly, "soft"). This is the direct consequence of the general outline in §7.0, "names arise layered by observation" — **so a name must be resolved together with its config**; a bare name is unusable.
- **One anchor, many names**: the same material-property response is denoted by several words ("rock / stone / block of rock"). This is not a question of synonyms but the multi-valuedness of the binding.

**Corollary**: the primary key of the knowledge base must be the anchor ID. The name table is only a foreign-key index onto the anchor table.

#### 0.6.5 Demarcation of Three Classes of Knowledge (Including the Explicit Boundary for Emotion Words)

| Class | Has an anchor? | Examples | Position in the system |
|---|---|---|---|
| **Groundable** | Yes, and already built | Stone, water, rigid body, passage, graspable | **Decidable** (three-valued + gaps) |
| **Derivable** | No anchor of its own, **but an anchor chain** | Mountain strength, core density, working conditions a century ago | Can give **intervals / candidates**, marked `source=derived`; one-sided bounds must not be ranked |
| **Ungroundable** | None, and no chain can be built | Interjections, emotion, politeness, humour, aesthetics | **Only reportable, not decidable**, marked `UNANCHORED` |

The third class must be written out separately, because it is the direct consequence of **non-isomorphic observation dimensions**, not a deficiency of capability:

- Humans sense emotion through two channels, interoception + social feedback; **the AI lacks both** (it has no bodily state, and no process of being shaped by social reward and punishment). So words such as "angry", "perfunctory" and "sincere" have **no counterpart** in its acquired data.
- Forcing anchors onto them would create the worst kind of "compliant error": **false positives in emotion verdicts, with no way to detect them** — because the missing channel produces no residual (§0.5.7).
- The correct disposition is division of labour, not a forced retrofit: **such content is handled entirely by the language layer (LLM); the signal layer does not intervene, does not veto, and does not endorse.** This forms a three-way division with the two tiers above: signal layer adjudicates / signal layer gives intervals / **language layer has full authority**.

#### 0.6.6 The Order in Which Anchors Are Built Cannot Be Reversed

```
① Acquire conditions (A-1, three axes)   → make the response visible
② Fit slices (A-3)                       → obtain θ
③ Align and merge (A-4)                  → the anchor takes shape (with config / granularity / gaps / evidence)
④ Bind a name (LLM proposal + A-6 check) → the name becomes an alias
```

The reverse order (name first, then look for an anchor) has only two exits: repeating wording, or learning the definition into a label classification head. **Neither produces usable knowledge** — this is the form, in data structure, of "the name is attached afterwards".

#### 0.6.7 Four Hard Constraints Arising from This

1. **Primary key**: the knowledge base uses anchor IDs as primary keys, not names
2. **Resolution**: a name query must carry the config; a query without config returns a candidate set (several anchors) and must not return a single record
3. **Rules**: every rule entry must declare the set of anchor IDs it references; a rule that references a non-existent anchor is demoted to `UNANCHORED_RULE`, which may be explained but not executed
4. **Back-reference**: a verdict output must back-reference anchor IDs — **a verdict without anchor IDs is regarded as an unqualified output**

Clause 4 turns "traceability" from a documentation discipline into a structural property: for every sentence of "holds / fails / undecidable" in the output, one can ask "on which signal do you say so", and a concrete ID can be given in answer.

#### 0.6.8 Connections with the Preceding Sections

| Section | Relation |
|---|---|
| §0.5.6 injection discipline | **Admission** of anchors (what can become an anchor) |
| §0.5.7 signal is sensation | **Existence criterion** of an anchor (no sensation, no anchor) |
| §0.6 | Anchors as the **primary key of the representation layer** (this section) |
| §4.5 class space | **Construction cost** of anchors (three-axis separation replaces distribution coverage) |
| §7.0 general outline (Methodology) | Names arise from observation ⇒ the basis for **names being aliases of anchors** |

#### 0.6.9 Between Two Signal Systems: Homomorphic Mapping and the Grading of Understanding

The above builds anchors inside the AI's own representation. But the goal is to **understand human language**, so one more step is needed: connect human words to the AI's anchors. This step performs a **homomorphic mapping**, not an isomorphism.

**Why it can only be a homomorphism**

The definitions of language originate from signals inside human thought. Reconstructing human thought (isomorphism) is neither necessary nor possible; the only thing that can be exploited is one fact — **the two systems observe the same physical world**. Hence a mapping exists on the common space "conditions × response":

```
human word  →  human signal (the observed object inside thought)
                 ↓  φ: homomorphic mapping (preserves structure, many-to-one, has kernel)
              AI signal (addressable anchor A)
```

**Three interface requirements** (if one is missing, the mapping does not hold):

| Requirement | Content | When unsatisfied |
|---|---|---|
| **Common condition space** | Both sides must have swept the same set of condition dimensions (viewpoint / illumination / external force / time / environment) | No definition domains to compare; the mapping cannot be established |
| **Many-to-one allowed** | Several words may map to the same anchor (different names for the same thing), and one word may map to several anchors (layering across config) | Forcing one-to-one → manufactures distinctions that do not exist |
| **The kernel must be registered** | The part that does not map across (`ker φ`) must be recorded explicitly and must not be treated as "not yet done" | The kernel will masquerade as "anchors still to be built", can never be built, and produces no residual |

**The nature of the kernel**: it is meaning that has been flattened and merged. **Emotion, tone, politeness, humour and aesthetics fall inside the kernel** — not because data are insufficient, but because the two sets of observation dimensions are not isomorphic (humans rely on interoception and social feedback; the AI lacks both). So they are not "buildable later"; they are **in principle outside the range of this mapping**.

**Grading of understanding (directly usable for acceptance)**

> **To understand a word = there exists a complete chain: word → human signal → (φ) → AI signal → anchor.** If any link in the chain is broken, the word is, for this system, only repeatable, not usable.

| Grade | State of the chain | What the system can do | Mark | Upgrade condition |
|---|---|---|---|---|
| **0** | No counterpart on the AI side (falls in `ker φ`) | Can only report | `UNANCHORED` | **Cannot be upgraded** (dimensions are not isomorphic) |
| **1** | Channel exists, no anchor | Can sense, cannot decide | to be built | Add three-axis acquisition → an anchor grows |
| **2** | Anchor exists, mapping uncalibrated | Give intervals or candidates | `derived` | Add calibration (align out the parameters of φ) |
| **3** | Anchor calibrated, mapping testable | **Three-valued verdict + gaps** | `grounded` | — |

Three usage rules:

1. **No skipping grades**: there is no direct path from 0 to 3. A claim that some word has reached grade 3 must produce the evidence for that grade (anchor ID + calibration record of φ)
2. **Grades can fall**: when observation refutes it, demote but do not delete (retain "under which conditions it once held"), consistent with the version discipline of §7.4
3. **The kernel must be registered**: grade-0 words form a separate table and **must not be mixed into the to-do list** — they are not debts but outside the range

**One corollary that constitutes a hard constraint for this phase: simulated data can train, but cannot anchor.**

The homomorphic mapping requires both sides to observe the **same** world. A simulated world is merely similar to the real one — an anchor built in simulation has, as its referent, that class of observation in the simulated world. Therefore:

```
synthetic data → train the representation (learn "how to look", i.e. encoder and backbone)
real data      → build anchors (learn "what this points at", i.e. A-4 → A-8)
```

**Corollary**: the synthetic-to-real transfer is not an optimisation item but **a precondition for building anchors**. Issuing anchors in the synthetic domain without transfer amounts to building the definition layer on a world that is not the one to be aligned with — internally consistent, externally suspended, and **with no visible problem**.

---

## 1. Input Layer: The Three-Channel Contract

### 1.1 Channel Classification: Exteroception vs Interoception

The three channels are not "two sensors + one piece of metadata" but two classes of perception:

| Class | Channel | What it measures | What it describes |
|---|---|---|---|
| **Exteroception** | Vision V(t) | What the world looks like | The external world |
| **Interoception** | IMU I(t) | How I move, which side is down | The observer itself |
| **Interoception** | Timestamp τ(t) | Where my clock has got to | The observer itself |

This classification determines the core principle of what follows: **the role of the interoceptive channels is to supply a "baseline of one's own state", not to supply "world content".** They enjoy no privilege; only the described object differs — which is precisely the implementation of "the observer is also part of the observed system".

### 1.2 The Visual Channel V(t)

- Input: a continuous frame sequence (monocular or multi-ocular)
- Processing: spatiotemporal patch tokenisation (joint splitting by patch size + time window), entering the self-attention backbone
- Carries: resolution stamp (the smallest spatial / temporal scale actually resolvable), provenance (camera ID, intrinsics and extrinsics, health state), dimension-completeness flag (whether depth is present, whether multiple viewpoints are present)
- Hard constraint: **intrinsics and extrinsics must be maintained online**; calibration drift is a channel fault and goes through the channel self-model

### 1.3 The IMU Channel I(t)

- Input: triaxial acceleration a(t) + triaxial angular rate ω(t)
- Processing: short-window features (sliding-window mean / variance + frequency-domain features + **gravity-direction projection**), time-aligned with the visual tokens and then concatenated
- Key property: **the accelerometer measures the observer's own acceleration** (including the gravity reaction), and the gyroscope measures its own angular rate — this is proprioception plus vestibular sense, not world perception
- Carries: sampling rate, range, bias estimate and drift state

### 1.4 The Timestamp Channel τ(t): As an Observed Natural Phenomenon

**Design decision: the timestamp is not injected as metadata but as "an observed natural phenomenon"** — equivalent to giving the AI a reference whose temporal regularity is extremely precise ("the AI's sun").

Reason and method:

1. **The path by which humans established a time coordinate is the observation of natural cycles** (sun / lunar phases / seasons → calendar). Letting the AI observe an absolutely regular signal replicates that path; it does not invent a new mechanism
2. **It enters the data stream as an ordinary channel**, receiving exactly the same treatment as vision and IMU: provenance, resolution stamp, channel self-model, demotable — **no privileged channel**
3. **Do not feed t itself; nor feed Δt as a continuous signal**: in normal acquisition `Δt` is essentially constant, and **a constant quantity is discrete and stable, so it should be introduced as one scalar parameter per segment** (discrete step + jitter amplitude + frame-drop rate + calibration state), not as frame-by-frame continuous difference regression — the latter only fits the jitter. Per frame, retain only discrete event markers (frame drop / rate change / clip crossing)
4. **Four correct uses**:
   - discrete step scalar → the **unit** of "how long this step is" (a constant is still required, otherwise a change of sampling rate would read "frames became denser" as "things became slower")
   - event markers → frame drops, rate changes, clip-crossing seams (anomaly is the signal)
   - combined with the signal change Δx/Δt → **rate** (this is what carries content)
   - used as the **span ruler** for multi-span prediction (the "second" in "predict 5 seconds" is given jointly by the calibrated Δt and gravity dynamics)
5. **There is no such identity as a "ruler dimension"**: `Δt` (and the gravity direction, the temperature scale) is not a constant reference but a **perception channel** — they carry information only when change is observed (`Δx/Δt` co-varying, carrier rotation, ambient temperature change). In a segment where attitude never changes, the gravity direction is constant ⇒ that segment can supply no attitude information, **and this is a correct conclusion, not a defect**. Unit conversion belongs to the scale layer (human convention, unverifiable, not entering the signature) and is stored with the record as metadata; **the basis of a verdict recognises only observed differences**. This bears directly on language alignment: the word "stone" in language contains no gravity direction and no 25 °C (those are too natural in human observation and have been discarded by the indifference mechanism); if our signature retains constant dimensions, it has one dimension more than the word's definition domain, and co-reference must misalign
6. **The physical second must be calibrated through co-variation**: an absolute time scale can only be pinned down by dynamics containing `g` (free fall `h=½gt²`, simple pendulum `T=2π√(L/g)`); the conversion is "vision gives metres + IMU gives m/s² ⇒ solve jointly for seconds". Time calibration and spatial scale therefore depend on each other — this is the hard reason why the three objectives must be trained jointly. When there is no change to look at, only relative time "in units of steps" can be given, and the state must be declared (`calibrated / uncalibrated / suspect`)
7. **Secondary function**: the timestamp is the metronome of acquisition — dense sampling in periods of dense change, sparse sampling in steady periods (a time-axis version of the event camera, meshing with the acquisition scheduler)
8. **Counterexample (forbidden)**: normalising the timestamp into a value and using it directly as a feature → what is learned is "spurious correlation between the timestamp value and the label" (e.g. "all faults happen in the afternoon"), equivalent to the LLM's pathology of reading number tokens. **Timestamp as feature = spurious correlation; timestamp as scale = true measurement**

### 1.5 The Three-Channel Equality Principle (P0)

> **No channel is a reference frame by nature. The status of "baseline" emerges from the data through stability; it is not conferred by declaration.**

Engineering implementation: compute a **stability score** for each channel (negative entropy / inverse variance / autocorrelation); the weight of a highly stable channel naturally takes on the role of a normalisation baseline. The timestamp emerges as the time scale because it is "strictly monotonic, equidistant, with extremely high autocorrelation"; the IMU gravity component emerges as the direction baseline because it is "almost unchanged during violent motion". **The rule lives in the properties of the data, not in external prohibitions.**

**But "emerging as an anchor" is not the same as "becoming a constant / being exempt from veto"**; three points must be kept apart, otherwise one slides back to an "external baseline":

1. An anchor is a **normalisation relation**, not a fixed parameter. The evidence for its holding is precisely **relative change** — gravity can fix a direction because it changed relative to the body when the body turned; if the attitude never changes throughout, that observation cannot extract a direction baseline (failing to extract is correct, not a task failure)
2. An anchor **does not enter the signature dimensions**. The signature holds only observed differences (§1.4 item 5); the anchor's role is **conversion / alignment** within one observation, an internal mechanism
3. An anchor **emerges from the properties of the data**, and can therefore be demoted, tested and broken — precisely what distinguishes it from an "externally injected baseline"

**This is necessary for language alignment**: the word "stone" in language has no gravity-direction dimension (too heavily lexicalised and too natural in human observation; already discarded by the indifference mechanism). If we stuff the anchor into the signature, word and signature will not match — not because the word is imprecise, but because we have loaded one dimension too many.

---

## 2. Constraint Layer: Physical-Constraint Residuals (Replacing the "Reference Frame")

### 2.1 Why Not Use a "Reference Frame"

If the IMU or the timestamp were designated an "absolute reference frame", they would stand above the channel model (unmodelled, untested, unbreakable), violating P0 and the channel-equality principle. The correct form is: **three equal channels + a set of physical constraint relations + mutual cross-verification** — the baseline is a product of that set of relations.

### 2.2 Triangular Cross-Verification Matrix

The three channels can mutually verify in pairs, forming a closed loop:

| Verification pair | Verifying bridge | Fault signature |
|---|---|---|
| Vision ↔ IMU | Motion prior vs feature tracking (VIO, bidirectional) | Visual tracking drift / IMU bias drift |
| Vision ↔ timestamp | Rate of change / event-time alignment / period consistency | Clock jump / clock drift / visual frame freeze |
| **IMU ↔ timestamp** | **Physical laws** | Mismatch between clock and inertial scale |

The third pair is the most critical: **physical laws link the readings of different channels and make them witnesses to each other** —

- Free fall: h = ½gt² → IMU acceleration integrated × timestamp duration ≈ visual displacement
- Uniform motion: visual displacement ÷ timestamp duration = IMU velocity reading
- Periodic motion: IMU oscillation period = timestamp-measured period = visual period

### 2.3 Three Constraint Residuals (Both Training Signals and Diagnostic Signals)

| Residual | Definition | Disposition above threshold |
|---|---|---|
| Kinematic residual | Deviation in the relation among displacement / velocity / acceleration / time | Localise to the specific channel → demote or flag |
| Event-time consistency residual | Time offset of the same physical event across the three channels | Clock or calibration fault |
| Period-consistency residual | Difference in the same period measured by the three channels | Sampling-rate or clock fault |

One mechanism with two uses (training signal + fault diagnosis), the same economy as "safety and efficiency share one source".

### 2.4 The Corroborability of the Timestamp (Correction Note)

The timestamp **can be corroborated externally**, because visual change and the time scale co-refer to the temporal evolution of the same physical process — this is the verification of co-reference alignment. But corroboration has a **division of resolution**:

- **Vision provides coarse consistency checks**: whether there are large jumps, whether there is severe drift, whether event times are aligned
- **Known periodic sources provide fine checks**: whether it is 1.000 s or 1.001 s, vision cannot decide

The two divisions do not conflict. The three channels therefore form a complete closed loop of mutual verification.

---

## 3. Representation Layer: The Self-Attention Backbone

### 3.1 Input Tokenisation

```
visual patch token    ─┐
IMU short-window token ─┼→ unified token sequence → self-attention encoder → shared spatiotemporal representation z
timestamp Δt token    ─┘
```

- The three token streams are concatenated after strict temporal alignment
- Backbone pre-training scale: a small model (a few million to ten million parameters), trained from scratch (no third-party pre-trained visual encoder — its representation space has been fixed by others' training data, importing semantics, which conflicts with "self-built causal roles")
- Reference paradigms: DINO-style self-distillation (unsupervised emergence of object focus in the self-attention maps) + SFA (slow temporal variation) + SfM (structure recovery)

### 3.2 The Temporal Semantics of Attention: Temporal Sense Is "Look-Back Distance"

This is the most central definition of this layer:

- **Query** = the current moment
- **Key/Value** = multi-scale representations of past moments
- **Attention weight** = for a prediction span h, how far back to look and which segments to look at

> **The physical form of "temporal sense" inside the self-attention mechanism is exactly the look-back distance distribution of the attention weights.**

A short-span prediction needs only the previous frame; a long-span prediction must look further back. Different spans force the network to grow different temporal horizons — **the scale layering needs no manual design; it is cut out automatically by the training objective**.

**Hysteresis requirement**: the mapping from attention weights to downstream decisions (acquisition / construction) must pass through smoothing + a hysteresis band to prevent frame-by-frame jitter (the human saccade plan is stable at the 100–200 ms level).

---

## 4. Output Layer: Three Heads, Three Experiences

The three heads share the backbone and are trained jointly. **They must not be split into three independent models** — the reason is given in 4.4.

### 4.1 The Spatial Head

**Supervision signals**

| Signal | Source | Nature |
|---|---|---|
| Gravity-direction regression | IMU gravity projection | Absolute supervision (corroborable by the visual horizon) |
| Cross-frame reprojection error minimisation | Visual self-supervision | Self-supervised |
| Depth / structure consistency | Multi-view or monocular self-supervision | Self-supervised |

**Output**: an SO(3) **equivariant** 3D representation (not an invariant one)

**Core distinction: equivariance vs invariance**

- Invariance: the representation is exactly the same after rotation → viewpoint information is discarded → rotation defeats it
- **Equivariance: the representation changes together in a predictable way after rotation** → spatial information is retained → the 3D structure can be inferred back

**Do not manufacture invariance with data augmentation**: that is stuffing a large number of 2D viewpoints into the training set, and the model still never understands "the same 3D object is turning".

### 4.2 The Temporal Head

**Supervision signals (five classes, each governing one temporal dimension)**

| Signal | Corresponding dimension | Role | Nature |
|---|---|---|---|
| Multi-span prediction error (1 / 10 / 100 steps) | Scale layering | Main signal; cuts out fast / medium / slow | Self-supervised |
| Temporal-order discrimination (which of two segments came first) | Time direction | Builds the arrow of time (irreversibility) | Self-supervised |
| Rate-of-change and acceleration prediction | Sense of speed | Builds "how fast" | **IMU acceleration, absolute supervision** |
| Periodic autocorrelation (predict the next period) | Sense of rhythm | Builds "what rhythm" | Self-supervised |
| Event-boundary detection (points of sudden error increase) | Discretisation | Time tokenisation | Self-supervised (derivative of the prediction error) |

**Correspondence of anchors** (symmetric to spatial sense):

| Capability | Absolute supervision source | Deceivable relative estimate |
|---|---|---|
| Spatial sense | Gravity vector (IMU) | Visual parallax (deceivable by an Ames room) |
| Temporal sense | Acceleration (IMU) + known periodic sources | Subjective duration estimate (distorted by fear / boredom) |

**One IMU supplies both anchors at once**: gravity governs space, acceleration governs time.

**Output**: temporal signature z_T (scale + phase + direction)

### 4.3 The Object Head

**Three evidences of identity (merge only if all three pass; any veto blocks the merge)**

| Signal | Principle | Criterion |
|---|---|---|
| Temporal continuity | The entity changes smoothly across adjacent frames | **tracklet survival length** (noise tracklets are short, entities long) |
| Multi-view geometric consistency | The 3D structure of the same entity has a small reprojection error | reprojection error < threshold |
| Motion wholeness | Rigid-body pixels move together | The motion-field residual can be explained by a single rigid-body transform |

**Consolidation criterion (two thresholds)**

> Candidate entity = the triple (tracklet, 3D structure, motion signature)
> **Consolidation condition: number of cross-view recurrences ≥ N and temporal survival length ≥ L**

- Appearing once = transient (light spot / noise / specularity)
- Multiple appearances + cross-view consistency = entity
- No recurrence over a long period → prototype decay (the memory-layer version of the "indifference veto")

**Re-identification = finding the nearest point on the SO(3) orbit**

If the representation is equivariant, "the same entity from different viewpoints" is the orbit of the representation under the action of the SO(3) group, and re-identification is equivalent to minimising the group-action distance — **this is the mathematical form of "mental rotation"** (humans match objects through rotation operations inside representation space, countering viewpoint dependence).

Identity strength: **S(a,b) = exp( − d_SO3(z_a, z_b) / τ )**

**`d_SO3` must be split into two paths (an implementation detail, but one that affects correctness)**:

| Path | Definition | Use |
|---|---|---|
| **Online comparison** | `‖z_a − ρ(R̂_a)ᵀρ(R̂_b) z_b‖` (Euclidean distance after attitude normalisation) | Hot path, tracklet, real-time re-identification |
| **Offline diagnostics** | `min_{R∈SO(3)} ‖z_a − ρ(R)z_b‖` (continuous-group minimisation) | Only for plotting the rotation-robustness curve; supplies an upper bound |

The two mean different things: normalisation gives "how similar they are after alignment by the estimated attitude", minimisation gives "how similar some attitude could make them". **Using the latter as the former systematically overestimates identity** (an angle can always be found that makes them look alike). The online path is the same thing as the attitude normalisation of scheme B in §3.1, so the optimisation need not be solved again — continuous SO(3) minimisation easily falls into local minima in high-dimensional representations and cannot be guaranteed real-time.
This scalar is what the user means by "feature-signal strength" — how much it decays after rotation directly constitutes the robustness curve.

**Composite entities (must be permitted)**: the common-motion assumption will merge person and box when "two people carry a box". Handling: allow composite entities to exist legitimately (person + box really are "one whole"), and let splitting be driven by subsequent observation (automatic splitting when one of them appears alone). This is the proper form of a hierarchical entity structure (composite ⊃ parts), not a defect.

### 4.4 Why Joint Training Is Mandatory (the Core of the Design)

The three heads are preconditions for one another; trained separately, each is crippled:

| What is missing | Consequence |
|---|---|
| Spatial sense missing → temporal sense | Δx/Δt needs the spatial metric of x; velocity is meaningless |
| Temporal sense missing → spatial sense | Parallax-to-depth needs Δt; without knowing "how fast", "how far" cannot be solved |
| Both missing → object | Entity identity = spatial structure (SO(3) orbit) + temporal signature (rhythm / scale); missing either cripples it |

> **Spatial sense and temporal sense are each other's unit of measure, so sharing a representation is not a saving of compute but a necessity.**

---

### 4.5 Class Space and the Representation Dictionary: Three-Axis Separation, Slice Alignment and π Classification

**The object head outputs "what this is this time"; this section specifies "how to consolidate multiple observations into one class".** This is the real deliverable of the phase — the table of "common physical nouns ↔ signal-feature domains" is generated at this layer.

#### 4.5.1 Two Premises (Which Determine Feasibility)

1. **The functional form is given by physics; only the parameters remain to be estimated.** If the form is unknown, inferring a function from finite slices is ill-conditioned (infinitely many functions pass through finite slices); if the form is known, only the parameters remain — so this is **system identification**, not learning from scratch
2. **One observation gives only one segment, not the whole function.** This is the origin of the slice model below, and the reason "multiple observations must be aligned"

#### 4.5.2 Three-Axis Separation: The Acquisition Specification

Human summarisation of categories involves only two kinds of behaviour, but structurally they are **two mutually independent transformation axes**, plus one falsification axis:

| Axis | What is held fixed | What is varied | What is divided out | What is obtained |
|---|---|---|---|---|
| **A** | The same object | Conditions (viewpoint / illumination / time / external force) | The condition transformation group | **Response signature** (invariant across conditions) |
| **B** | The same material property | Form (shape / size / proportions / material layout) | The form transformation group | **Whether the attribute is a true material property** |
| **C** | The same form | Material properties | — (the falsification axis) | **Whether appearance is a criterion** |

**The two axes are independent ⇒ no cross-product enumeration is needed.** This is the entire source of the scheme's advantage in data volume: it does not rely on covering the distribution but on separating variables.

**Axis B simultaneously supplies the qualification criterion for material property:**

> **An attribute is a material property only if it is invariant under the form group; if it changes with shape, it is merely a description of configuration or function.**

| Attribute | Does it change when shape changes? | Conclusion |
|---|---|---|
| Mass, density, hardness, yield | Unchanged | True material property → may enter the class signature |
| "Whether it can stand upright" | Changes | Configurational property → does not enter the signature |
| "Whether it can hold water" | Changes | Functional property → does not enter the signature |

This draws the boundary of applicability for this phase: **only material-property words (stone, water, iron, sand), not functional / configurational words (chair, cup, bridge).** The latter are defined by use and intention and belong to another mechanism; this phase makes no commitment about them.

#### 4.5.3 The Slice Model: What One Observation Yields

```
true function  F: conditions → response   (the class signature; unknown, to be extracted)
k-th occasion  O_k = F|_{C_k}             (C_k = the subset of conditions actually swept this time)
```

**One observation gives a sampling of F on one condition slice, not F itself.** Therefore:

- The shapes of `O_k` from different scenes may be entirely different — **this is correct, not an error**
- Whether two observations are of the same origin is judged not by "whether they look alike" but by **whether they can be converted into each other by transformations inside the admissible transformation group**

#### 4.5.4 Four Forms of Slices from Different Scenes (and the Corresponding Tests)

| Form | Scene | Relation | Test |
|---|---|---|---|
| **Affine** | Same dimensions, different segments | `f_B(x) = f_A(αx + β)` | Residual of the fit of α, β |
| **Projection** | Different subsets of dimensions | `proj_shared f_A = proj_shared f_B` | Must agree on the shared dimensions |
| **Coarsening** | Different resolutions | `f_coarse = coarsen(f_fine)` | Coarsening consistency (pure logic, no new data needed) |
| **Scale** | Different time windows | The two ends of the same relaxation spectrum | `De = τ_relax / τ_obs` |

**The scale case is the one most easily misjudged as a contradiction**: the same piece of pitch struck quickly behaves like an elastic solid, pressed slowly like a fluid — not two conclusions but the two ends of one curve. This is the established correct treatment in physics, adopted directly here.

**The admissible transformation group G has a computable subset: the π-preserving group.**

Replace G as "we decree which differences are negligible" with "computed from dimensional analysis":

```
G ⊇ G_π = { T | for the key π-groups, π_i(T·X) = π_i(X)  ∀i }
```

Similarity transformations (geometric scaling), time scaling and condition translation "should not count as differences" precisely because they do not change the dimensionless numbers. **A transformation that changes π is not in G** — so which differences can be divided out is not a matter of convention but of whether the dimensionless numbers are preserved.

This also gives a computable criterion for "whether two things are of the same class" (replacing similarity):

```
X ~ Y  ⟺  ∀i ∈ key π-groups, π_i(X) ≈ π_i(Y) (within ±δ_i), and the failure mode is of the same class
```

**The third condition (failure mode) cannot be omitted.** Matching π with a different failure mode is the most insidious false analogy — two "beams", one bending-controlled and one shear-controlled, can have almost identical π-groups yet entirely different criteria. The classification procedure is given in algorithm A-6.

#### 4.5.5 The Three-Step Extraction Procedure

```
① Local fitting     O_k → estimate θ_k on that slice, recording config / residuals / gaps
② Overlap alignment using the shared condition region, solve the transform T_ij: map θ_i into the coordinate system of θ_j
③ Consistency merge check whether T_ij falls inside the admissible transformation group G
             ├─ inside G → merge, extend the domain (the axis of 4.5.2 advances one step)
             ├─ not in G → keep both records, mark "suspected dimension gap"
             └─ T_ij cannot be solved (no overlap) → merging forbidden, register only
```

**Step ② is the whole key, and the fundamental divide from mainstream methods:**

> **Observations are aligned through the overlap region, not matched by similarity.** What is solved for is a transform, not a distance.

This also turns "no weight averaging" into an executable action: **do not average two θ's; solve for the T between them.**

#### 4.5.6 Dual-Anchor Acquisition (Hard Constraint)

Step ② presupposes overlap. Without overlap there can be no alignment — two maps that do not meet are each accurate and cannot be joined.

> **Every acquisition must overlap with existing records on at least two known conditions: one for alignment (solving T) and one for verification (checking the reliability of T).**

This turns "extending the domain by changing scene" from "acquire once more" into "**acquire once more with anchors**". Data from unanchored acquisition **do not enter the merge queue; they are only registered**.

#### 4.5.7 The Class-Signature Record (Deliverable Format)

Each row of the correspondence table is not a value but this record:

```
class signature = {
  name,                     # common physical noun (bound by the interface layer; this layer only verifies / vetoes)
  composition,              # what it is made of (observable, available in Tier S) — a clue only, not a criterion
  regime,                   # which equations describe it (rigid / fluid / granular / block system …)
  failure mode,             # how it breaks (material failure / structural instability / fatigue / environmental degradation) — the real target of the verdict
  response signature,       # θ_o: "how it changes" along each condition dimension, not values
  π-groups,                 # array of dimensionless numbers + each tolerance δ_i (the index key for analogy)
  admissible transformation group G,   # the π-preserving group + the form group (which changes should be divided out)
  bridge availability,      # {geometric: usable / needs correction / broken, condition: …, structural: …} (see 0.5.2)
  bound type,               # two-sided / one-sided / interval (one-sided bounds must not be used for ranking, see 0.5.1)
  granularity,              # the decision equivalence class resolution required by the verdict
  gaps,                     # uncovered dimensions / boundary intervals not acquired / insufficient number of π's
  evidence,                 # the list of supporting slices and the T_ij records
  version
}
```

**`composition` and `regime / failure mode` must be kept apart.** A mountain is made of stone, but the failure mode of a mountain is structural-plane sliding, not material crushing — **treating composition as identity produces systematic misjudgement on macroscopic objects** (0.5.3).

**`π-groups` are an index key, not a description.** A signature without π-groups can only find neighbours by similarity, which falls back to probabilistic alignment.

**Give no values.** Giving a value masquerades as verification — the same discipline as the reverse water-filling allocation of precision and as "granularity must be declared".

#### 4.5.8 Interface with the Acceptance System

The output of this section is accepted along the three axes separately, corresponding to the dual-perturbation test of 6.2:

| Test | Expected result | Explanation |
|---|---|---|
| Same material property, different appearance (inside axis A) | **Holds** | Tests extensional coverage |
| Same appearance, different material property (axis C) | **Fails** or **undecidable** | Tests intensional exclusivity |
| Same material property, different form (axis B) | Signature unchanged | Tests the qualification of material property |

Only when both pass is there a definition domain; passing only the first makes it a classifier, passing neither makes it a fitter.

**Data boundary**: axis C needs paired samples (visually identical, physically different). If no paired data exist in this phase, axis C can only be brought in as an **external validation set**, and synthetic samples must not be passed off as substitutes.

#### 4.5.9 Prohibitions

1. **Averaging θ across slices is forbidden** — averaging across configs is a type error: what comes out is not an intermediate granularity but a meaningless number
2. **Using similarity for cross-scene alignment is forbidden** — solve the transform T, not a distance
3. **Using appearance to judge material property is forbidden** — appearance is only evidence, and the kind of evidence that most easily yields high-confidence wrong evidence
4. **Merging without overlap is forbidden** — register only, do not merge
5. **Writing configurational / functional attributes into the class signature is forbidden** — an attribute that has not passed the axis-B test does not count as a material property

### 4.6 Acquisition Design: The Three Axes of Scene, Protocol and Sample

**4.5 specifies "which three axes are needed"; this section specifies "which benches to use, which protocols to run, which samples to prepare". If any one of the three is missing, the axes cannot be implemented.**

#### 4.6.1 Fix the Goal First: The Three Kinds of "Recognition" Differ Threefold in Cost

| Goal | What is needed | Cost |
|---|---|---|
| Deciding the **regime** (is it a rigid body) | Tier M: one protocol, P3; **Tier S: event-triggered acquisition (wait for natural excitation)** | Very low / must wait for events |
| Deciding **material-property identity** (which class it belongs to) | **Tier S: 3 protocols (P1/P2/P5) + three-axis samples**; Tier M: 5 protocols | Medium |
| Deciding **individual identity** (is it the same one) | Surround + temporal continuity + cross-scene consistency | Low |

**Using the single word "recognition" to cover all three is forbidden** — the acceptance metrics are entirely different. The primary goal of this phase is the second row.

#### 4.6.2 The Three Physical Scenes

| Bench | Configuration | Construction cost |
|---|---|---|
| **Bench A, optics** | Turntable + controllable multiple light sources + low-reflectance background + reference objects of known reflectance | Low |
| **Bench B, mechanics** (**Tier M only**; not built in Tier S) | Pusher or gripping arm + force sensor + high-speed camera + drop platform | Medium |
| **Bench C, field** | Uncalibrated light, background present, occlusion present, motion present | Zero (this is reality) |

#### 4.6.3 Five Observation Protocols (the Protocol Matters, Not the Bench)

| Protocol | Bench | Responsibility | Why it cannot be replaced | Key metric |
|---|---|---|---|---|
| **P1 surround, static** | A | Geometric envelope + viewpoint response | The only way to measure "how appearance changes with viewpoint" | Specular-move rate, contour stability |
| **P2 angular light sweep** | A | BRDF, polarisation, surface family | **An active experiment along the illumination dimension**; without it, "dark" cannot be told apart as material or as lighting | Lobe width, degree of polarisation, **specular colour** |
| **P3 quasi-static loading** (Tier M only) | B | Stiffness, elasticity, yield | **The only way to decide "whether deformation is recoverable"**, and the only one that can assign regime directly | Shape of the stress–strain curve |
| **P4 impact / drop** | B | Mass, centre of mass, moment of inertia, brittleness | Statics cannot measure mass (acceleration or gravity is required); the fracture threshold can only be obtained by impact | Coefficient of restitution, fracture threshold, rotational decay |
| **P5 cross-scene transfer** | C | Verifying the boundary of the transformation group G | **The only way to rule out "it only memorised the calibration environment"** | Verdict flip rate, gaps added |

**There is only one load-bearing item: P2 (angular light sweep).** It is required by both Tier S and Tier M — without active illumination excitation, the optical family is essentially invalid. P3 is the second load-bearing item of Tier M and is out of scope in Tier S.

**P5 is not optional.** Without it, every conclusion from P1–P4 is unable to exclude the explanation "overfitted to the studio" — and that is the item most easily struck down at acceptance.

#### 4.6.4 Sample Design: The Scene Fixes the Dimensions, the Sample Fixes the Axes

This is the step most easily skipped and most easily wasted:

```
scene  → which condition dimensions are covered (viewpoint / illumination / external force / time)
sample → which transformation axes are covered (same class, different forms = axis B; same form, different material properties = axis C)
```

| Sample group | Content | Which axis it secures |
|---|---|---|
| **Same form, same material property** (repeated) | Repeated observation of the same object | Baseline (redundancy removal, 7.9.1) |
| **Same class, different forms** | ≥3 members of the same class with clearly different shapes / sizes (e.g. three different stones) | **Axis B**: which attributes are class attributes |
| **Same form, different material properties** | ≥1 group of same-shape surrogates (stone / same-shape foam / same-shape resin) | **Axis C**: whether optics is a sufficient criterion |

**Building only benches and no samples yields "the signature of this one object", not "a class".**

#### 4.6.5 The P3 Criterion: The Stress–Strain Curve Is Itself a Regime Classifier

**Applicability: Tier M.** Tier S (the default) has no controlled loading, so this criterion is unavailable; the Tier S substitute is the event-triggered acquisition of §4.6.8 — using **naturally excited events** to obtain uncalibrated response segments, **judging only "whether the deformation recovers", not the modulus** (because the magnitude of the force is unknown).

| Curve shape | Judged as | Explanation |
|---|---|---|
| Linear + recoverable on unloading | **Elastic solid (rigid body)** | The primary criterion of this phase |
| Nonlinear + with a plateau | Plastic body | Irreversible after yield |
| Residual deformation after unloading | Elastoplastic | Partially recoverable |
| Continuous deformation, no recovery | **Fluid** | No fixed shape |

**This makes regime assignment need no complex scene: one pusher + one force sensor + one curve is enough.** Relative to the first row of 4.6.1, this is the step with the highest return on investment in the whole scheme.

#### 4.6.6 The Minimal Viable Set and Priorities

**This table is given for Tier S (the default); the two Bench-B items of Tier M are marked "optional extension" and enter scope only when Tier M is enabled (for the two-tier wording see §0.4).**

| Priority | Content | Reason |
|---|---|---|
| **Mandatory** | Bench A, P2 angular light sweep | Without active illumination excitation, the optical family is essentially invalid |
| **Mandatory** | Axis B samples ≥3 forms; axis C samples ≥1 group | Otherwise no "class" can be obtained |
| **Mandatory (specific to Tier S)** | **Event-triggered acquisition** (natural excitation: collision / drop / wind / deformation) | The **only** route for Tier S to obtain force-family samples, and it is free |
| Strongly recommended | Bench A, P1 surround | Lowest cost; supplies geometry and viewpoint response |
| **Mandatory (prerequisite for acceptance)** | Bench C, P5 cross-scene transfer | **The only means of ruling out "it only memorised this studio"** (§4.6.3 already states that it is not optional). Bench C is reality; cost ≈ 0, so there is no reason to demote it. If it truly cannot be executed, the acceptance conclusion must explicitly state "this conclusion is not extrapolated", and generalisation must not be claimed on that basis |
| Optional (Tier M) | Bench B, P3 quasi-static loading | Only when Tier M is enabled; enables **controlled** regime assignment |
| Deferrable | P4 impact / drop | Not required for "recognition"; required for "passability verdicts" |

#### 4.6.7 Acquisition Discipline (Continuing 4.5.6)

1. **Dual anchor**: every acquisition overlaps with existing records on at least two known conditions — the studio uses **reference objects** as an absolute scale anchor, the mechanics bench uses **another protocol on the same sample** as a cross anchor
2. **Every protocol must record config**: bench, optical path, magnitude and direction of force, sampling rate, duration — a record without config cannot be compared with any other record (7.9)
3. **Unanchored data are registered only, not merged**
4. **P5 must overlap with the data of at least one calibrated bench**, otherwise field data cannot be attached to the scale and the acquisition is wasted

#### 4.6.8 Event-Triggered Acquisition (the Only Route by Which Tier S Obtains Force-Family Samples)

**Problem**: Tier S has no means of applying force, yet "whether it deforms, whether it recovers, whether it breaks" are the key material-property criteria. The solution is not to apply force but to **wait** — mechanical events happen in nature every day.

**Trigger conditions (any one suffices)**

| Trigger source | Detection | Typical event |
|---|---|---|
| **Sudden change in the observer's own acceleration** | `‖jerk(IMU)‖ > j_th` | Missing a step, sudden stop, being hit |
| **Sudden change in the target's visual displacement** | Optical-flow inconsistency / track break | Target struck, falling, sliding |
| **Target deformation** | Sudden change in the curvature of a straight edge; contour deviating from the historical envelope | Being crushed, dented, bent |
| **New object entering** | Segmentation change with no corresponding track | Person / vehicle / object entering the scene |

**Trigger action**

```
At trigger time t_e:
  ① Retrospective buffer: keep complete frames for T_pre (suggested 2 s) before t_e (normally only a low-bitrate ring buffer is stored)
  ② Densified sampling: raise frame rate and resolution for T_post (suggested 3 s) after t_e
  ③ Record the excitation type (collision / drop / wind / compression / unknown) + the relative motion direction
  ④ Mark "excitation uncalibrated" — only the direction and the moment are known, not the magnitude of the force
```

**What can and cannot be judged**

| What can be decided | Basis | What cannot be decided |
|---|---|---|
| Whether the deformation is **recovered** | Whether the envelope returns to its pre-event state | **The magnitude of the modulus** (force unknown) |
| Whether it **breaks** | Whether the track splits into several after the event | Fracture-strength threshold |
| Whether it **moves** | Displacement of the centre of mass after the event | Friction coefficient |
| The **time scale** of the response | How long recovery took | — |

**Key: judge only the form, not the amplitude.** This is two sides of the same constraint as "excitation uncalibrated" — conclusions about event form must not be mixed with conclusions from controlled loading.

**Second value (the most underrated point of event acquisition): natural events are free calibration points for M.**

Recall §0.5.2: a mapping `M` is missing between `θ_m` (measurement frame) and `θ_o` (observation frame), and M is not a philosophical problem — **calibration is possible as soon as there is a case where "the same process is recorded simultaneously on two channels"**. Natural events supply exactly this condition:

```
When an event occurs and a measurement-channel record also exists (strain gauge / displacement gauge / crack meter / force sensor)
   → one co-occurrence alignment of θ_m ↔ θ_o = one calibration of M
When an event occurs with only the observation channel
   → one pure θ_o sample (M still missing, but the coverage of θ_o has grown by one cell)
```

This is the same structure as the dual-anchor acquisition of §4.5.6: **alignment requires an anchor**; here the anchor simply spans two coordinate systems. Such data exist in abundance in reality (dam / bridge health monitoring, landslide monitoring, high-speed photography of material tests); they are just not usually used as "bridge calibration".

**The corresponding requirement on the acquisition side**: when recording an event window, it must also be marked **whether a concurrent measurement channel exists**. This decides whether the event enters the "θ_o sample queue" or the "M calibration queue" — the two must not be mixed, otherwise uncalibrated observations are treated as calibrated parameters.

**Why this conforms to the indifference veto**

```
normal state : low frame rate, low resolution, summary only (no compute consumed)
event        : high frame rate, high resolution, complete segment retained (compute concentrated on the moment of conflict)
```

This is the acquisition-side form of "prediction error is the only driving signal", and it also makes Tier S one to two orders of magnitude cheaper in compute than "high frame rate throughout".

**One cost that must be admitted**: event triggering is **passive** and depends on events occurring. For targets that "never undergo mechanical events" (distant mountains, buildings, stationary boulders), force families can never be obtained — this does not count as failure, because **the material properties of those targets are simply not expressed in mechanical response** (see the table of large-scale targets in §0.4: their material properties are scale, material and stability).

**Correcting the wording of the previous paragraph (in line with §0.5.3)**: "force families can never be obtained" is inaccurate. The accurate statement is: **the mechanical identity of these targets is not on `θ_m` but on `θ_o`.** Whether a distant mountain will collapse, whether a building will become unstable, is decided by observable manifestations (whether structural planes are through-going, whether the displacement rate is accelerating, whether cracks are propagating), not by material parameters. So what is missing is not "mechanical information" but **the θ_o criteria for that class of object, which have not yet been built** — that is an acquisition and annotation task, not a capability defect.

This also explains established engineering practice: landslide warning looks at the displacement-rate curve (steady → accelerating → imminent sliding) and never at rock strength. **That is pure θ_o, and effective θ_o.**

**Acceptance wording**: for event-triggered acquisition, **coverage is not used as a metric** — its denominator is "number of events that occurred", not "number of acquisitions"; assessing by coverage would push the system to fabricate events. Only "whether the event was completely captured once it occurred" is assessed.

## 5. Criterion Layer: Signal Criteria (Zero Semantics)

No criterion in this layer accepts any semantic-label input:

| Head | Criterion | Type |
|---|---|---|
| Spatial | Equivariance consistency (whether the representation transform after rotation is predictable), reprojection residual, gravity-direction error | Residual |
| Temporal | Multi-span prediction error, temporal-discrimination accuracy, period-estimation consistency | Residual |
| Object | Identity retention rate, false-merge rate, consolidation double threshold | Ratio / threshold |

**Pre-semantic declaration**: every criterion can be computed from the structure of the data itself and depends on no human-annotated category or name. This is why the phase can be fully self-supervised.

---

## 6. Acceptance System

### 6.1 Itemised Metrics

| Head | Primary metric | Secondary metric |
|---|---|---|
| Spatial | Gravity-direction error, depth / structure error | SO(3) equivariance consistency |
| Temporal | Multi-span prediction accuracy | Temporal-discrimination accuracy, period-estimation error |
| Object | **Identity retention rate** (primary) | False-merge rate, rotation-robustness decay curve |
| **Common (new)** | **Extrapolation test**: prediction error of θ's response to unseen conditions (new viewpoint / new moment) | **Degradation invariance**: retention of the output after artificially coarsening the observation granularity |

**The extrapolation test is the hardest in this group**: it cannot be passed by "memorising samples" — one must actually hold the response function to evaluate it at unseen conditions. **Degradation invariance** tests whether "low-precision acquisition + structure reconstruction" holds (a model with strong reconstruction should decay gently when granularity drops).

**Under Tier S the criterion for the "extrapolation test" must be changed (otherwise the wording conflicts)**: Tier S gives only one-sided bounds and exclusion sets (§0.5.1), so assessing it by "numerical prediction error under unseen conditions" amounts to demanding two-sided bounds from it. The correct Tier S criterion is:

| Tier | Extrapolation-test criterion | Form of failure |
|---|---|---|
| Tier M (two-sided bounds) | **Numerical** error against the true value under unseen conditions | Error above threshold |
| **Tier S (one-sided bounds / exclusion sets)** | Whether, outside the domain, it **correctly returns "undecidable" or a one-sided bound**; whether the exclusion set still contains the true solution | **Giving a precise number outside the domain** (masquerading as verified); or using a one-sided bound for ranking |

### 6.2 Main Acceptance: The Spatiotemporal Dual-Perturbation Test

Existing re-ID tests viewpoint perturbation only. This phase must test **spatiotemporal dual perturbation**:

> The same entity with **simultaneous change of viewpoint** (rotation / camera change) **and motion speed** (fast / slow / variable playback) — how much identity retention remains?

This is the only hard test of whether "a joint spatiotemporal representation really holds". A purely visual method must collapse here (useless as soon as the viewpoint changes, more useless as soon as the rhythm changes). This metric is also the most direct measurable evidence for "difference anchoring" in the theory article.

### 6.3 Internalisation Test: Remove the Timestamp

> **After training is complete, remove the timestamp input: how much time-estimation capability is retained?**

- Collapsing as soon as it is removed = it only learned to "read the stamp", not internalised
- Still able to estimate rate / rhythm after removal = genuinely internalised (corresponding to the human ability "to estimate time without a clock")

This is the objective acceptance criterion for "whether the timestamp has been used correctly", corresponding to the "tool internalisation" requirement of the technical framework.

### 6.4 Three Failure Modes That Must Be Checked

| Failure mode | Detection method |
|---|---|
| Visual deception (Ames-room type) | Construct conflict scenes; test whether the system relies on the visual channel alone |
| Timestamp spurious correlation | Shuffle the correspondence between timestamps and events; test whether performance depends on it abnormally |
| False merge under common motion | Composite-entity scenes; test whether splitting occurs |

---

## 7. Training Strategy and Prohibition List

### 7.1 Three-Segment Training (to Avoid Non-Convergence of Joint Training)

| Segment | Content | Reason |
|---|---|---|
| One | **Joint spatial + temporal** | IMU dual-anchor supervision is the hardest; stabilise the backbone first |
| Two | **Connect the object head** | Needs the metric space supplied by the first two; clustering is inaccurate if introduced earlier |
| Three | **Joint fine-tuning of all three** | End-to-end convergence |

### 7.2 Three Anti-Degeneration Measures (Mandatory for Temporal Prediction)

Temporal prediction most easily learns to "copy the previous frame" (identity shortcut); the following are mandatory:

1. **Lengthen the prediction span** — a short span inevitably degenerates into copying
2. **Mask intermediate frames** — cut out a segment to force inference, so it cannot copy
3. **Use contrastive prediction (CPC-style) rather than pixel reconstruction** — predict future representations rather than future pixels, avoiding being dragged off by texture detail

### 7.3 Prohibition List

1. Normalising the timestamp and feeding it directly as a feature (spurious correlation);
2. Manufacturing viewpoint invariance with data augmentation (do equivariance, not invariance);
3. Using a third-party pre-trained visual encoder as a fixed representation (imported semantics, destroying "role emergence");
4. Splitting the three heads into three independent models (destroying their mutual metric relation);
5. Using 2D appearance templates as memory (it should be a 3D equivariant prototype);
6. Granting any channel an "untestable" privileged status (violating P0);
7. Using the prototypes produced in this phase directly as "categories" (the pre-semantic boundary).

### 7.4 Data-Source Plan

| Stage | Data | Use |
|---|---|---|
| Cold start | **Physics-engine synthesis** (MuJoCo / Isaac class) | Perfect three-channel alignment + exact ground truth (pose / IMU / segmentation). Simulation here is used only to **generate multi-view-consistent observations and ground truth**, not for human sensory realism |
| Generalisation validation | Real multi-view video + phone IMU | Tests synthetic → real transfer |
| Stress test | Constructed conflict scenes (Ames type, composite entities) | The failure-mode checks of 6.4 |

---

## 8. Master Table of Physiological–Engineering Mapping

| Human mechanism | Engineering counterpart | Location in this specification |
|---|---|---|
| Retina (difference computer) | Visual preprocessing / differential encoding | 1.2 |
| Vestibular system (otolith organs + semicircular canals) | IMU acceleration + angular rate | 1.3 |
| Interoceptive rhythm (heartbeat / breathing) | Timestamp (own clock) | 1.4 |
| Cortical multi-frequency oscillation | Scale layering cut out by multi-span prediction | 4.2 |
| Striatal phase detection | Periodic autocorrelation / temporal signature | 4.2 |
| Event boundaries (sudden rise in prediction error) | Event segmentation = time tokenisation | 4.2 |
| Hippocampal time cell / place cell | Temporal positional encoding / equivariant spatial representation | 3.2, 4.1 |
| Mental rotation (Shepard–Metzler) | Nearest-point matching on the SO(3) orbit | 4.3 |
| Social discovery of blindsight / colour blindness | Channel cross-verification and disagreement localisation | 2.2 |
| Vestibular–visual conflict (motion sickness) | Kinematic residual above threshold | 2.3 |

---

## 9. Interfaces with Upper-Layer Modules

| Downstream module | Provided by this phase | Interface form |
|---|---|---|
| Graph layer (Framework 6) | Entity nodes, events (time tokens) | Entity ID + spatiotemporal signature + provenance |
| Construction layer (Framework 5) | Prediction substrate, tension signal | Shared representation z + prediction residual |
| Acquisition scheduler (Framework 2.5) | Attention weights (basis for acquisition), timestamp metronome | Weight vector + change density |
| Alignment layer (Framework 8) | Event clusters (human-language targets awaiting binding) | Events + anchor structural attributes |
| Admission layer (Framework 4) | Cross-view consistency evidence for entities | Reprojection residual |

---

## 10. Implementation Checklist (Executable Order)

1. **Acquisition scenes and protocols (build per tier, not all at once)**

   | Tier | What to build | Notes |
   |---|---|---|
   | **Tier S (default)** | **Bench A, optics** (P1 surround / P2 angular light sweep) + **event-triggered acquisition** + three-axis samples (same form & material property / same class, different forms ≥3 / same form, different material properties ≥1 group) | P2 is the load-bearing item (§4.6.3); event acquisition is the only source of force-family samples (§4.6.8). **Do not build Bench B** |
   | **Only when Tier M is enabled** | Add **Bench B, mechanics** (P3 quasi-static / P4 impact) | P3 serves controlled regime assignment (algorithm A-5); irrelevant to this phase when Tier M is not enabled |

   **The pusher and force sensor belong to Tier M, not to the default schedule.** If the mechanics bench is built first when working from this checklist, the tier has not been fixed or the checklist has been misread — **the first action at project initiation is to fix the tier** (§0.4).
2. **Data pipeline**: build the physics-engine scenes (≥3 object classes × multiple viewpoints × variable-speed motion), export the three channels + ground truth. **Lay out the scenes along the three axes of §4.5.2**: axis A (same object, multiple conditions), axis B (same material property, multiple forms), axis C (paired samples, if generable). **Four classes of common-mode perturbation must be injected at the same time** (illumination drift / exposure-gain drift / IMU bias thermal drift / clock jitter, see algorithm §1.1), otherwise there is no training signal for common-mode suppression in this phase. **Inject only the zero-mean jitter component for clock jitter, and do not randomise the sampling rate at the same time** — real rate variation is a signal to be retained, and must be constructed separately and accepted separately (algorithm §1.3, §9)
3. **Encoder skeleton**: spatiotemporal patches + IMU short windows + Δt tokenisation, a small ViT backbone
4. **First training segment**: spatial head (gravity regression + reprojection) + temporal head (multi-span prediction); verify that the dual-anchor supervision takes effect
5. **Second training segment**: connect the object head; tracklet + multi-view consistency + two-threshold consolidation
6. **Cross-scene extraction**: follow the three-step procedure of §4.5.5 (local fitting → overlap alignment to solve T_ij → consistency merge / coexistence), producing the class-signature records of §4.5.7; each acquisition is dual-anchor checked per §4.5.6 and §4.6.7, and unanchored data are registered only, not merged
7. **Criterion implementation**: identity retention rate, false-merge rate, equivariance consistency; **regime criteria split by tier** — Tier M uses the P3 stress–strain criterion (§4.6.5), Tier S uses the event-form criterion (§4.6.8 + algorithm A-5′)
8. **Main acceptance**: spatiotemporal dual-perturbation test + anchor-removal internalisation test + the three-axis acceptance of §4.5.8 (same material property, different appearance should hold / same appearance, different material property should fail or be undecidable / same material property, different form → signature unchanged)
9. **Generalisation**: Bench C, P5 transfer test (verdict flip rate, gaps added), then fine-tuning on real data
10. **Stress test**: Ames-type conflict scenes, composite-entity splitting

---

## 11. One-Sentence Summary

**This system does not establish "meaning"; it establishes only "verdicts": three-channel equal input → mutual verification by physical constraints → self-attention shared representation → spatial / temporal / object heads → cross-scene extraction separated along three axes (A condition axis / B form axis / C falsification axis) → slice alignment synthesising class signatures → all-signal criteria → dual-perturbation acceptance. Meaning is left to the interface layer, value is left to humans; the engine is responsible only for stably recognising, inside the world, "still that same thing".**

**It does not obtain generalisation by covering all scenes; it separates "what is changing" from "what is not".** This is the sole reason the scheme needs less data than end-to-end methods — axis separation replaces distribution coverage. If this fails on some class of objects, that class lacks separable transformation axes; this should be recorded first, not patched by expanding the data.

**The real deliverable of this phase is not a library of object signatures but three tables (§0.5.4)**: (1) the dimensionless class table (fixing mechanical families) (2) the representation correspondence table (fixing what that family looks like in observation) (3) the transfer rule (fixing when re-measurement can be dispensed with). An individual signature is merely one entry in these three tables — **first the class space, then individual entries**; doing it the other way round is pure induction and never yields transferable classes.

The focus of acceptance therefore shifts accordingly: not "how many kinds of object it recognises" but **"whether the π-groups are complete, whether the representation dictionary covers, whether transfer carries tolerances and failure-mode checks"**. The former can be gamed by data volume; the latter cannot.

---

*This document and Section 2 (perception layer) of Technical Framework v1.0 stand in a relation of containment: the technical framework specifies "what the perception layer must contain", and this specification specifies "how the first phase in the visual–spatial direction is to be built". All criteria can be computed without labels; no channel has a privileged status; all outputs are pre-semantic objects.*
