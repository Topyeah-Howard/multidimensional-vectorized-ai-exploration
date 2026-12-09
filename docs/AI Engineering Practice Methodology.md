# AI Engineering Practice Methodology: An Exploration

## — A Derivation Path from One Theoretical Diagnosis to a Verifiable Engineering System

*Numbering note: the series `O.x` (Prolegomena) and `0.x` (The question this paper answers) are distinct, mirroring the source's 〇 and 0. Cross-references follow the source exactly.*

---

**(Division of labour between this document and the preceding three: *The Theory Paper* answers "why design it this way"; *The Technical Framework* answers "what to design"; *The Phase-1 Specification* answers "how to build phase one"; this document answers "how this system was built up through a continuous derivation, and whether the method established during that derivation is itself reusable". This document does not restate conclusions; it distils method only.)**

---

## O. Prolegomena: Language Begins with the Naming of Physical Entities

**The first cornerstone of the whole text, which must be pinned down before any method is discussed.**

### O.1 A genetic fact: the skeleton of language grows out of the physical world

Human language was originally not an independent symbol system but **the naming of entities that possess physical properties**; and the words newly coined in the course of language evolution were likewise mostly derived from physical regularities. This is not a theoretical hypothesis; there are four mutually independent lines of evidence:

| Evidence line | Content |
| ---------- | ----------------------------------------------------------------------------------------------------------------------- |
| **The earliest writing** | Early Sumerian tablets consist almost entirely of object names and quantities—livestock, grain, land, containers. **The first things written down were not thoughts but objects** |
| **Etymology** | calculus (pebble → calculation), bank (bench → bank), pecunia (cattle → money), regula (straightedge → rule), right/rect- (straight → correct), grasp (seize → understand), heavy (weighty → important). **Abstract words almost without exception drag a physical tail behind them** |
| **Order of child acquisition** | Nouns precede verbs, the concrete precedes the abstract; "ball" and "fall" come before "because" and "ought". **Ontogeny recapitulates the genesis of language** |
| **Conceptual metaphor** | Abstract concepts are systematically built on bodily and physical experience (understanding = grasping, important = heavy, difficult = resistance, more = up, time = space), and the mapping **preserves structure**—which is precisely a homomorphic mapping |

All four point to one conclusion: **a word is not a floating symbol; it is a projection layer of the physical world.** The name (its pronunciation or glyph) is conventional, and where the boundary is drawn is conventional, but the set of material-property responses it points to is native and measurable.

### O.2 The core proposition derived from this

> **The key to aligning with linguistic text is to find the concrete physical feature signal behind each word—this is the only path on which alignment with human language can possibly be completed.**

The reason is a compression–decompression chain, not a preference:

```
Entities and responses in the physical world  ──compress──▶  language (a one-dimensional low-entropy symbol sequence)
                                           │
                                           ▼
                              to align, one must decompress back into the physical world
                     (the codebook needed for decompression is not in the text, but in the physical world)
```

- **The learnable part**: grammar, collocation, co-occurrence, style—this is the **compression format**, all of it present in the corpus, learnable by pure-text methods (this is the real capability of an LLM, not an illusion);
- **The unlearnable part**: the set of material-property responses the word refers to—this is the **compressed content**, absent from the corpus, obtainable only by going back to the physical world and measuring.

So the ceiling of pure-text methods is not "the model is not big enough" but **the information is, in principle, not in the text**. More corpus merely learns the compression format more completely; it will not make the content appear.

### O.3 How this premise determines the methodological shape of the entire undertaking

Three direct consequences, which form the foundation of everything that follows:

1. **The object of work is the binding of "word ↔ physical feature signal"**, not the distributional relation of "word ↔ word". The former is verifiable (it points at the same stretch of reality); the latter admits only statistical testing (similarity).
2. **Adjudication right over a verdict can lie only on the physical side.** The symbol layer transmits propositions; the physical side holds the adjudication right—its verdict can be overturned by subsequent observation.
   The exact meaning of the word "truth" is given in Part VII: it is a verdict accompanied by a granularity declaration and a gap manifest, not an absolute target.
3. **Groundability can be ordered by the proportion of physical core**, so the work can begin from a small number of high-frequency words with unambiguous referents and be built word by word, rather than waiting for a "general semantic model".

**At the same time a boundary must be marked**: there certainly exist words whose physical source is extremely weak or absent (purely conventional words, proper names, fictional words, value-judgement words).
For such words no signal domain is built; only the trigger condition "refer to a human for adjudication" is built—they are few, and they do not affect the validity of this path for the main body of language.

> **In one sentence: language is a compressed artefact of the physical world; the decompression key is not in the text and can only be cut by returning to the world.**

---

## 0. The Questions This Document Answers

The starting point is a diagnosis in the parent paper *Entropy Anchors and the Mathematical Constitution*: **a probability mapping without a physical anchor necessarily produces hallucination**. The end point is a spatiotemporal training system that can actually be built. In between lie more than twenty rounds of continuous questioning.

What deserves study is not the end point but **the path itself**: on what grounds can an abstract diagnosis be turned, step by step, into engineering that has an input contract, criteria, acceptance metrics and failure defences? Was this path taken correctly? Which practices are peculiar to this class of problem, and which can be transferred to other AI engineering?

The core proposition of this document:

> **The bottleneck of AI engineering practice lies not in compute, not in data scale, and not even in algorithm selection, but in whether one can establish a decidable discipline for the system and make every layer of its structure traceable to its own criterion. This document takes the process of establishing that discipline as its object of study.**

### 0.1 Teleology: what this engineering practice is ultimately for

Most of the preceding derivation answers "how to build". But one thing must be stated separately: **the most critical function of the whole engineering practice is training, and training points to a definite end point—alignment with humans on linguistic text.**

The chain is one-directional; no step may be skipped:

```
training (multimodal cooperation, intervenability, synthetic cold start)
  ↓ internalisation of experience
recognising the operating features of the physical world (object → state change → interaction)
  ↓ causal admission + cross-dimensional diagnosis
logical inference from empirical rules (compressed physical experience; the constitution maintains consistency)
  ↓ binding table + rule-engine efferent gate
alignment with humans on linguistic text (co-reference alignment, not probabilistic alignment)
```

**Three links that must be made explicit:**

**① Training–inference asymmetry = consolidation of experience.** An adult can read 3D from a single photograph (perspective, shadow, occlusion interpreted automatically), yet a patient with congenital cataract who gains sight in adulthood cannot—because the period for establishing multimodal experience was missed.
**Multimodality is not a dependency at inference time; it is a necessity at training time**: priors of gravity, depth and contact must be built during development through cross-calibration of multiple organs; once consolidated, a single modality suffices to activate the complete interpreter. This yields a universal acceptance criterion—the **anchor-removal test** (see 3.2).

**② The object is not the end point; it is the carrier of operating features.** The "pre-semantic object" produced in phase one is instrumental: it is recognised in order to track its state changes and interactions.
Stable object → operating feature → relation between entities (graph causal admission) → logical rule: this dependency chain explains the deep reason why "the graph layer must wait for phase one": not merely ordering, but that the carrier of a causal relation must be a trackable identical entity.

**③ Alignment is a downstream product, not a parallel objective.** Rules are not implanted a priori; they are experience compressed out of physical operating features; the constitution governs only consistency among rules, not their provenance. Language alignment without physical experience = probabilistic alignment (the current state of LLMs—aligned to statistical bias rather than to a shared referent).
Genuine language alignment must be built on physical experience: this is the complete engineering of the parent paper's proposition.

> **In one sentence**: training is the foundation, alignment is the roof, and the three intermediate layers (operating features / logical rules / binding) cannot be skipped. This engineering practice is not for building a better perceptron but for building a **reasoning system with physical experience**; language alignment is the capability it finally grows.

### 0.2 Where this document lands: the definition layer, not the learning layer

The problem we have been worrying about, stated precisely, is one structural diagnosis.

AI already performs three things reliably: recognising approximate semantics, executing formulas, and completing derivations. All three rest on experience and learning. But **learning has not, and cannot, accomplish "the definition of information"**—it establishes only input-to-output relations, not symbol-to-world reference. Hence:

> **The structural root of hallucination is that what the system knows has no referent.** However accurate a function may be, if its output does not point to some class of observation in the world, it cannot be falsified; and if it cannot be falsified, it cannot be distinguished from error.

This is not "insufficient knowledge", nor "insufficient training". **However many further layers of knowledge are added, the layer of reference is still missing**, because reference does not grow out of a data distribution.
This is the real dividing line between this document and the mainstream route—not model size, not data volume, but **whether that layer exists**:

|       | Learning layer | Definition layer |
| ----- | ----------- | --------------- |
| What is established | the relation input → output | the reference of a symbol → some class of observation in the world |
| Can it be high-precision | yes, and it keeps improving | irrelevant to precision |
| Where the boundary lies | at the edge of the training distribution | given by the enumeration of observation conditions |
| Behaviour on error | errs with high confidence | says "fails", and gives the reason |
| Corrected by | more data | more observation (and the error is localisable) |

**"Recognisable" and "cognisable" must be kept apart.** Recognition attaches an existing label to an input and needs no definition layer; cognition knows what it is, where its boundary lies, and under what conditions it fails, and necessarily requires the definition layer.
The test is that pair of two-way tests: **same material property with different appearance should hold; same appearance with different material property should fail or be undecidable**—passing only the former makes a classifier; passing both is what counts as cognition.

**On what grounds can information be defined: it must be a signal the AI can attend to.**

This is the pivot of the whole chain. Signal here does not mean "data"; it means:

> **Signal = a self-mapping by the AI onto this piece of information, that is, the position in its own representational system that attention can address.**

The three words "self-mapping" carry the load; they yield three things:

1. **A signal is not a copy of the world but a projection of this system itself.** Hence the signal systems of different AIs must differ, and should not be forcibly unified—heterogeneity is structure, not a bias to be eliminated (this is also the deepest reason for "no weight averaging").
2. **A signal system can be built, not injected.** It can only grow out of the system's own observations—this is the ground for "feed data and conditions only, never definitions".
3. **A mapping can be built between two signal systems, provided they observe the same world.**

**Homomorphism, not isomorphism.**

The definition of a linguistic item derives from the signal in human thought. We cannot reconstruct human thought—that would be isomorphism, neither necessary nor possible; but we can observe in the same physical world, so a **homomorphic mapping** exists between the two signal systems:

```
human word  →  human signal (the observed object inside thought)
                 ↓  φ: homomorphic mapping (shared premise = the same physical world)
              AI signal (the anchor the AI can address)
```

The properties of a homomorphism determine which words can be carried: **structure-preserving, many-to-one admissible, possessing a kernel.** That "kernel"—the part that is flattened and cannot be mapped across—is the semantics the AI can never carry. Emotion, tone, politeness, humour and aesthetics all fall in the kernel; the reason is not insufficient data but that **the two sets of observation dimensions are not isomorphic**.
This also gives a final explanation of the "third kind of knowledge": they are not anchors awaiting construction; they fall in the kernel.

**Thus "making the AI understand language" acquires an operable definition, and a measurable grading.**

> **To understand a word = there exists a complete chain: word → human signal → (homomorphism) → AI signal → AI anchor.** If any link in the chain is broken, that word is, for that system, merely repeatable and not usable.

Graded by where the chain breaks, four levels, which can be used directly as an acceptance scale:

| Level | State of the chain | What the system can do | Marker |
| ----- | ------------- | --------- | ----------------- |
| **0** | no counterpart on the AI side (falls in the kernel) | only repeat | `UNANCHORED` |
| **1** | channel present, no anchor | can perceive, cannot judge | pending / `NO_CHANNEL` |
| **2** | anchor present, mapping uncalibrated | give an interval or candidates | `derived` |
| **3** | anchor calibrated, mapping testable | three-valued verdict + gap | `grounded` |

The use of these four levels: **it turns "does the AI understand" from a philosophical dispute into a table one can look up.** Where each word sits is visible, and it upgrades as acquisition proceeds.
This also lets phase one make an honest capability claim—it does not promise to "understand language", only to push a batch of high-frequency physical words from levels 0/1 to levels 2/3.

**A final boundary, and a hard constraint on phase one: simulated data can train, but cannot anchor.**

A homomorphic mapping requires both sides to observe the same world. The simulated world and the real world are merely similar, not the same—an anchor established in simulation refers to that class of observation in the simulated world, not in the real one. Hence:

```
synthetic data  →  train representation (learn "how to look")
real data       →  establish anchors (learn "what this points to")
```

This explains why synthetic-to-real transfer is **a necessary condition rather than an optimisation**: without transfer, the anchor lands in a world that is not the one we intend to align with, and the entire definition layer hangs in mid-air.

> **In one sentence**: what we are supplying is not knowledge but the reference of knowledge; not making the AI remember more, but giving it, for the first time, something that can be pointed at wrongly.

---

## Part I  Key Landing Points and the Method of Argument

### 1.0 The key landing point: obtaining physical feature signals with a spatiotemporal model plus a condition–response function

Section O established the goal—**the key to alignment is to find the concrete physical feature signal behind each word**. This section answers "how to find it", because it is the first piece of solid ground for all subsequent work.

**The direct answer in one sentence: build a device that can change conditions (a spatiotemporal model), and read the response function out of the condition changes.**

#### 1.0.1 Why it must be a "response function" and not a "feature vector"

This is the watershed of the whole path, and the hurdle that most past vision work could not get past:

|             | Observed value (a first-order quantity) | Response function (a second-order quantity) |
| ----------- | ----------- | -------------- |
| Content | the number or vector obtained in one observation | the mapping "how it changes when conditions change" |
| Change of viewpoint / illumination / moment | **changes entirely** | **unchanged** |
| Can it extrapolate | no | **yes** (evaluate at unseen conditions) |
| Can it be reused across instances | no | yes |

**An observed value is always bound to one set of conditions, so it is never an invariant; yet a concept must be an invariant**—otherwise it is unrecognisable from another angle and misjudged under another light, which is precisely the fundamental weakness of current vision systems. Hence:

```
spatiotemporal signal  θ ≜ Param[ f : condition → response ]
```

What the spatiotemporal model outputs is not a feature vector but the parameters θ of this response function. This single point solves three things at once: **store** (store θ, not samples), **compare** (compare function overlap, not vector distance), **infer** (evaluate at unseen conditions = reconstruction).

#### 1.0.2 Where conditions come from: the spatiotemporal model is essentially a "condition scanner"

**A response function can be obtained only through condition change, not through passive observation**—this is why active perception is a necessary condition:

| Condition source | Cost | Which class of response can be read out |
| -------------- | --------- | ------------------------ |
| **Passage of time** | free (it necessarily occurs) | temporal response (stability, ageing, relaxation) |
| **Self-motion (changing the viewing angle)** | cheap (it is moving anyway) | angular response (3D shape, occlusion behaviour) |
| Changing illumination / changing environment | moderate | optical class (self-luminous / diffuse / specular), environmental response |
| **Applying force** | expensive (requires contact) | **mechanical response (rigid / elastic / plastic / brittle)—the core of identity** |

So the role of the spatiotemporal model is not "processing video" but **scanning a static object into a family of "condition–response" samples by means of its own motion and the passage of time**. Without condition change there is no response function, only a photograph.

The corollary is hard: **the range of condition change one can apply is directly equal to the range of recognition capability.** If one can only look ⇒ one reads only the temporal response; if one can rotate the viewpoint ⇒ shape is added; if one can apply force ⇒ only then can mechanical identity be read.
This is also the true meaning of "embodiment"—**the body is the measuring instrument for the response function**, not the container of intelligence.

#### 1.0.3 Why this path is "computable" rather than an empty slogan

Three points guarantee that it falls within engineering effort rather than research-level investment:

1. **All five classes of response have mature parameterisations; no mathematics needs to be invented**: angle and illumination → spherical-harmonic coefficients / BRDF parameters; external force → elasticity tensor (21 independent components); time → exponential or power law; environment → rate constants. BRDF is itself called a "response function"; graphics has used it for forty years.
2. **The number of parameters is finite and independent of resolution**: second-order SH is always 9 coefficients—whether the image goes from 32×32 to 8K, it is still 9. ⇒ "high-dimensional signal, low precision, low compute" is a guarantee given by the parametric form itself, not an empirical estimate.
3. **The precision knob is the expansion order**: a coarse judgement computes only low orders; when refinement is needed, higher-order coefficients are added, **low-order results are retained and superposed, and nothing is recomputed in full**. This is the natural form of "refine on demand" at the parameter level.

#### 1.0.4 This foundation determines every criterion that follows

| Directly derived from it | Content |
| ------ | --------------------------------------------------------- |
| Identity criterion | contains only **material-property responses** (external force / optical class / time / environment); shape, size and colour are variable and scale-dependent, and may serve only as **locators**, not as identity |
| Storage discipline | store identity, not attributes; attributes are time-varying, and storing them into identity contaminates identity (an independent source of "dirty index") |
| Acceptance method | must include an **extrapolation test** (evaluation at unseen conditions)—it cannot be passed by "remembering samples", and precisely this is the only evidence of "genuinely holding the response function" |

> **In one sentence: alignment is not translating a word into a vector but translating it into "how it changes when conditions change"—and the only device that can read that sentence out is a spatiotemporal model that can move, wait and act.**

---

The whole exploration is not "write down whatever comes to mind"; it repeatedly employs six identifiable rules of inference. Making them explicit is one of the main outputs of this document.

### 1.1 The diagnosis–dual method: inferring "health" from the "disease"

Do not ask "what should an ideal AI be like"; ask "what is this disease, inverted".

- Diagnosis: a probability mapping without anchors necessarily hallucinates
- Dual proposition: **construction is unavoidable, hallucination is avoidable; the two use the same constructive mechanism, and differ only in discipline**
- Dual again: an anchor is not a property of data but a **property of process**—where the correction loop closes, construction is completion; where it breaks, construction is hallucination

The value of this rule: it redefines "hallucination" from a defect to be eliminated into "an observable signal of absent discipline". Eliminating hallucination would mean eliminating the capacity for construction (which would mean dismantling the model); the correct move is to add discipline to construction. **Wherever some capability is criticised, first check whether it is the healthy form of the same mechanism.**

### 1.2 Physiological isomorphism as a requirement list, not an implementation specification (different paths, same destination)

Throughout, human perceptual mechanisms are repeatedly consulted, but never in the sense of "imitating the brain". The rule is:

| What is borrowed from humans | What is not borrowed |
| --------------------------------------------- | ------------------------------------ |
| **The problem list**: humans solve the spatial sense via the vestibular system + vision + proprioception; humans solve the temporal sense via multi-frequency oscillation + events + interoception | **The solution**: no spike trains, no indirect inference to estimate mass, no replication of the body's sensor configuration |
| **The failure list**: humans have blind spots, colour blindness, the Müller-Lyer illusion | **The organ configuration**: an AI can measure mass directly, mount infrared and ultrasound, and replace co-development with mathematical constraints |
|  |  |

Hence the strict definition of "different paths, same destination": **different internal paths (representation, algorithm, substrate and dimensions all differ) → consistent judgement on the same external referent**. The criterion is the **task-level co-reference agreement rate**, not the similarity of internal representations.

Two accompanying disciplines:

- **Human judgement may serve as an acceptance benchmark; the human process may not serve as a training objective**—taking the process as the objective falls back into imitation, and imitation is doomed to fail (the underlying mechanisms differ)
- Any document passage that cites a physiological analogy must mark it as an "analogy index / requirement-list generator", not an implementation specification

This rule explains why a great many decisions that look "non-imitative" are nonetheless strict: what they borrow is the human **problem structure**, not the human **implementation path**.

### 1.3 The failure-mode interrogation method: every mechanism must be asked "how will it itself break"

This is not patching in defences after the fact; it is **generating the failure surface of a mechanism at the same time as designing it**. A typical chain:

| Mechanism | The failure mode immediately interrogated out | The defence generated |
| ------- | ------------------------- | ---------------------------- |
| Indifference veto | a time-varying common-mode fault penetrates the differencing | heterogeneous cross-validation (difference guards against static unification, heterogeneity against time-varying common mode) |
| Attention-driven acquisition | **self-verification blind spot**: not acquired → no error signal → attention never recovers | an ε exploration quota (per-individual fallback) + group-divergence targeted unblinding (system recovery) |
| Timestamp injection | fed in as a feature, it is learnt as spurious correlation | take only Δt as a span ruler; accept by the timestamp-removal internalisation test |
| Direct mass measurement | shortcut learning + single-witness common-mode blind area | mandatorily pair it with an independent inference path as mutual witnesses |
| Efference externalisation | cannot distinguish "I am moving" from "the world is moving" | consequence declaration = efference copy + three-segment closed loop |
| Group cross-validation | on common-cause failure the collective agrees on a false fact | the hierarchy physical hard constraint > heterogeneous redundancy > structural consistency |

**Regularity**: if a mechanism's own failure mode cannot be found, this usually means not that it is perfect but that it has not yet been pushed far enough. Every mechanism must be paired with at least one defence; this is a hard requirement of the derivation.

### 1.4 The stance-to-criterion transformation method: a philosophical proposition must land as a computable quantity

The whole exploration has one iron rule: **any stance that cannot be turned into a computable, observable criterion does not count as established**. Item by item:

| Philosophical stance | The criterion after transformation |
| --------------- | ----------------------------- |
| Knowledge can be constituted only by difference | a constant carries zero bits (Shannon)—enforced by information theory, no human stipulation needed |
| Anchors must come from the perceptual side | physical constraint residual: kinematics / event timing / periodicity consistency |
| Understanding ≠ guessing | the four causal-admission tests + intervention consolidation |
| Logical consistency = the causal foundation, not equivalence | the fact layer does not err, the construction layer does; on conflict, structure yields to fact |
| The temporal sense must be built by the system itself | multi-span prediction error + **timestamp-removal retention** (internalisation test) |
| Subject identity | **identity retention rate**, false-merge rate, rotation-robustness decay curve |
| Different paths, same destination | task-level co-reference agreement rate |

Note the common property of these criteria: **all are zero-semantic, all computable without labels**. This is precisely why the system can be fully self-supervised—it does not depend on "meaning" taking part.

### 1.5 Layering and capped authority: corrigibility must have an incorrigible boundary

"Let the AI form its own logical consistency, then correct its rules through learning"—without qualification, a fully self-consistent but globally wrong system (delusion) is possible. The solution is layering:

- **Object layer**: graph, bindings, hypotheses—all revisable by learning
- **Meta layer**: the revision procedure itself (conservatism, contradiction necessarily triggers revision, intervention as final appeal, anchor firewall)—fixed and immovable
- Isomorphic rules: **belief tolerant, action conservative**; hallucination may remain in belief space but has no right to drive action directly

Hence the uniqueness of the direction of arbitration: **structure yields to fact, fact yields to constraint**. A product has no right to negate its raw material; raw material has no right to violate a physical constraint.

Every layer must also be asked "who may change it": organ configuration belongs to humans, acquisition scheduling to the AI, naming and stakes to humans, the anchor layer never moves. **The authority boundary and the epistemological boundary are the same line.**

### 1.6 Falsifiable predictions: the mark of a mature theory

A derivation does not stop at "being able to justify itself"; it must give **predictions that could be overturned**, otherwise the theory is not testable.

- Group-level prediction: several independent instances facing the same world will tend towards isomorphic causal graphs on overlapping domains; disagreement concentrates at operating-condition boundaries
- Minority prediction: window-type or exploratory minorities identify operating-condition switches earlier than the majority group
- Internalisation prediction: after the timestamps are removed, the time-estimation capability should be partly retained
- Perturbation prediction: when viewpoint and tempo change simultaneously, pure vision methods collapse while the joint spatiotemporal representation should hold

**Each prediction carries its own discriminating experiment**—this is the dividing line between "a theory with explanatory power" and "a theory that is merely a narrative".

---

## Part II  The Reconstruction Record: Evidence That the Methodology Is at Work

At several points in the derivation a stance was overturned and rebuilt by the very next round of questioning. **These are not wobbles; they are the methodology at work**: each round pushes a stance to its limit, exposes an inconsistency, and rebuilds it more firmly. The record follows:

| Issue | Initial stance | Overturned by | Stance after reconstruction |
| ------ | ------------- | ------------------------ | --------------------------------------- |
| Identity of the timestamp | a ruler, not a feature | humans are precise only thanks to a time-coordinate system—tools reshape capability | injected as "an observed natural phenomenon" (the AI's sun): an ordinary channel, only Δt taken, all channels equal |
| Identity of the IMU | an absolute reference frame / anchor | the user asked "shouldn't the IMU also be training data?" | like the timestamp it belongs to **interoception** and is likewise data; an anchor is not an assigned role but a status that emerges from stability |
| Definition of the anchor | gravity anchor, periodicity anchor (some channel) | the timestamp can be corroborated visually, and IMU ↔ timestamp are mutually corroborated by physical law | **an anchor is not a channel but the physical constraint relation between channels**; the term "reference frame" is retired |
| Route of visual recognition | data augmentation to create invariance | after rotating the object, feature memory fails—invariance threw the spatial information away | **equivariance** (SO(3) orbits); re-identification = nearest point on the orbit = mental rotation |
| Mode of alignment | shared representation / same-dimensional mapping | the perceptual dimensions of human and machine are misaligned in both directions and their intersection is empty | co-reference alignment + translation protocol; structure to the machine, naming to the human |
| Position of the rule engine | a runtime component of the analysis layer | once efference is externalised, the landing point of safety is the action side | **the efferent gate** (anchor gate / consistency gate / stakes gate); safety = action being gated, not analysis being correct |
| Sensor assembly | fit sensors with reference to human organs | mass can be measured directly; there is no need to make the AI touch and lift | fit channels by a **physical-quantity list**; direct measurement + inference forcibly paired as mutual witnesses |
| Same-dimensional perceptual simulation | build simulation to approximate human perception | simulation pulls features towards human categories while the underlying mechanism differs | native perception + translation-style alignment; take only causal dynamics from simulation and strip the human sensory format |

**How to read this**: this table shows how this exploration proceeded better than any conclusion does. Each overturning happened not because of "a change of mind" but because the new stance could explain what the old one could not (conservatism holds), while sacrificing none of the original criteria.

---

## Part III  Engineering Experiment Methods

### 3.1 Data method: synthetic cold start → real fine-tuning

The core difficulty of phase one is "learning stable objects without labels". The solution is **to synthesise first with a physics engine**:

- perfect temporal alignment of the three channels, exact ground truth, controllable interference
- variables independently manipulable: viewpoint, speed, occlusion, scale, object class
- during cold start, use it to get the criteria of the three heads "space / time / object" running, without wasting real data

Then fine-tune on real data and check synthetic → real transfer. **Synthetic data here is not a stopgap; it is the only source that can simultaneously provide perfect alignment and exact ground truth**—and ground truth is precisely what criterion calibration requires.


### 3.2 Criterion method: zero-semantic, computable, unlabelled

All acceptance metrics must satisfy three conditions at once: they do not depend on human semantic labels, they can be computed from the data itself, and they are repeatable. The core criteria already established:

| Criterion | What it measures | Why this one |
| -------- | ------------------------ | ------------------------------------------------------- |
| Identity retention rate | the proportion of the same object recognised as the same across viewpoints / across time | the primary metric—it answers directly "is it still that thing" |
| Spatiotemporal dual-perturbation test | retention when viewpoint and tempo change simultaneously | the strongest falsifier of whether "joint spatiotemporal representation" really holds |
| Timestamp-removal internalisation test | how much time estimation is retained after the timestamps are removed | separates "learnt to read the stamp" from "genuinely has a temporal sense" |
| **Anchor-removal test** | how much of the spatial / temporal judgement is retained after the multimodal anchors are removed and only vision is left | **the generalised form of the timestamp-removal test**—it measures "whether experience has been internalised": retention = internalised, collapse = merely reading anchors. Corresponds to the training–inference asymmetry of 0.1 |
| False-merge rate | the proportion of distinct objects wrongly merged into one | prevents gaming the retention rate by "merging everything" |
| Rotation-robustness decay curve | the shape of retention decay as the viewpoint difference grows | visual evidence of whether equivariance holds |
| Physical constraint residual | kinematics / event alignment / periodicity consistency | simultaneously a training signal and a fault-diagnosis signal |

**"One mechanism, two uses" is a recurring economy**: constraint residual both trains and diagnoses; attention both fuses and constructs and directs acquisition; disagreement both localises faults and supplies evidence of group convergence.

**One honest boundary of the anchor-removal test**: internalisation ≠ immunity to error. Adults are still fooled by the Ames room—the prior is consolidated, but when the input exceeds the domain of applicability of experience it still over-completes. So the anchor-removal test measures **retention of capability**, not **immunity to error**; in the single-modality inference stage the whole mechanism of "dimension-completeness marker + domain-of-applicability distance probe + demotion of a missing dimension to a hypothesis" must still be retained. This is also the residual risk of "empirical failure" after training is complete.

### 3.3 Trap list: design the counterexamples actively

The focus of experiment design is not "how to make it succeed" but **"how to make it appear to succeed while in fact having learnt nothing"**, and then to plug that specifically:

1. **identity shortcut** (temporal prediction copies the previous frame) → lengthen the span, mask intermediate frames, use contrastive prediction rather than pixel reconstruction
2. **shortcut learning** (a direct-measurement channel prevents the inference capability from growing) → forcibly pair direct measurement with inference
3. **self-verification blind spot** (attention locks acquisition) → ε exploration + group unblinding
4. **common-cause failure** (multiple observers share a bad channel yet agree unanimously) → physical hard constraint ranks above majority vote
5. **false-merge metric gaming** (recognise everything as one) → use the false-merge rate as a paired metric
6. **spurious correlation** (the timestamp value used as a feature) → take differences only; timestamp-removal test

### 3.4 Prediction-driven: making experiments able to falsify the theory

Every testable prediction corresponds to an experiment, and when the experiment fails it must be possible to state explicitly which segment of the theory is wrong. This is a completely different engineering culture from "tuning until the metric looks good".

---

## Part IV  The Architecture Generation Method: the Complete Chain from Ontology to Experiment

Applying the six rules above to concrete artefacts yields a clear construction order. Its dependency direction is one-way and cannot be inverted:

```
1  conceptual layering    → ontology (reception / analysis / learning / judgement) vs periphery (sensors / ADC / acquisition mechanism)
2  channel generation     → fit the A/B/C three-class scheme by the physical-quantity list; forcibly pair direct measurement with inference
3  ontology interface     → modality-agnostic: the input is "a channel tensor with metadata", not a vision or IMU tensor
4  constraint establishment → physical residual replaces the "reference frame"; pairwise mutual corroboration of the three channels
5  representation training → self-attention backbone + spatiotemporal dual-anchor supervision (IMU / timestamp as interoceptive data)
6  subject consolidation  → candidate → verified → consolidated; a 3D equivariant prototype, not a 2D template
7  efferent closed loop   → command (with consequence declaration) → actuator receipt → observation of the world's response
8  capped authority       → rule engine = efferent gate; anchor layer / meta layer immovable
9  group extension        → three-layer heterogeneity + partial overlap + event-level sharing (not parameter sharing)
10 prediction validation  → the four experiments: group isomorphism, boundary disagreement, fault localisation, minority early warning
```

Two dependencies that cannot be inverted deserve separate marking:

- **Only once there is a stable object can there be causality between entities**—the graph layer must wait for phase one to produce "entities"
- **Only once there is spatial / temporal measurement can there be speed**—speed = distance / time; the three heads must be trained jointly, and each one is crippled when split off

The methodological lesson: **architecture order must be decided by "definitional dependency", not by "implementation difficulty"**. Building the easy parts first often forces rework later.

---

## Part V  The Domain of Applicability of the Methodology and Its Honest Boundaries

### 5.1 What this method applies to

The problems it applies to share common features:

- an **objective referent** exists (that stone, that physical event)—only then is co-reference alignment possible
- **intervention** is possible (issue commands, run experiments)—only then can causality be consolidated
- **heterogeneous redundancy** is possible (different transduction principles, different pipelines)—only then can errors be separated
- criteria can be **computed with zero semantics**—only then can the system be fully self-supervised

Physical perception, industrial diagnosis and embodied intelligence are typical applicable scenarios.

### 5.2 What it does not apply to

- **Pure symbol systems** (mathematics, the meaning layer of language): the referents are social conventions or abstract objects; there is no physical entity that can be intervened upon
- **Purely statistical tasks**: there is no "world structure" to correspond to, only a distribution to fit
- **Scenarios that admit neither intervention nor cross-validation**: causality can stop only at the candidate level and cannot be consolidated

For these scenarios, probabilistic methods remain the correct tool. **The methodology of this document is not meant to replace statistical learning, but to offer a path with harder discipline for the class of problems that have "an objective referent + intervenability".**

### 5.3 Three costs that must be acknowledged

1. **Interpretability debt**: the machine-native dimensions cannot be audited directly by humans—mitigated by the three-piece contract and graph summaries, but not eliminated
2. **The priors of co-development must be supplied explicitly**: biology obtains sensorimotor coupling for free through development; here it must be replaced by explicit physical constraints + joint training + efferent copy—expensive, but auditable, portable and verifiable
3. **A long cold-start period**: causality must pass through candidate → verified → consolidated, so early on there is necessarily "more guessing than understanding"—this is an honest cost, not a defect

---

## Part VI  An Exploration of How the Engineering Output Is Applied

**(Status declaration for this part)** The methods of the first five parts have already landed on implementable specifications; what this part records is the derivation of **how the output end is applied**—that is, "in what form should a system that is already grounded deliver its judgements to the outside".
Its maturity is lower than that of the first five parts: the direction of the mechanism is clear, but **it has not yet been validated by experiment**.
The purpose of listing it here is to push the methodology to the point where "no interface is left naive", not to claim that the conclusions already hold.

### 6.0 Premise: language is a compressed product, and the missing dimensions cannot be made up

All of the discussion in Part VI rests on one premise: **language is the product of humans compressing the high-entropy, multi-dimensional thought in the brain into a one-dimensional, low-entropy symbol sequence.**

> **Section O of this document gave the genetic grounds for this premise** (language begins with the naming of physical entities; abstract words are mostly derivatives of physical regularities); this section gives its information-theoretic form; the two are two sides of the same thing—section O says where it comes from, this section says why it cannot be made up.

```
high-entropy, multi-dimensional   simultaneous, parallel, multimodal, fuzzy boundaries, carrying much shared prior
    ↓ compression: serialisation + symbolisation + omission of shared prior
low-entropy, one-dimensional      an ordered symbol string whose form is highly predictable ("the weather today is very ___" is almost bound to take "nice")
```

The motive for compression is transmission efficiency—a serial channel cannot hold a parallel high-dimensional structure. The cost is three necessary losses:

| Loss | Content |
| -------- | ---------------------------- |
| **Dimensional loss** | parallel dimensions are compressed into a one-dimensional order; simultaneity and structural relations are lost |
| **Boundary loss** | continuous, fuzzy referent boundaries are discretised into a finite set of words; boundary information is lost |
| **Prior loss** | the experience shared by both parties is omitted (the compression ratio is proportional to the degree of sharing) and is absent from the text |

**Humans can restore it because the encoder and the decoder are of the same origin**: they inhabit one physical world and share the same attention budget, so compression and decompression use the same codebook.
Human "understanding" is not reading high-dimensional information out of the text but **reconstructing it with one's own experience**—the text is only an index.

**The AI cannot restore it because it has no co-original codec.** What it has is a language model, and a language model learns **statistical relations among compressed products**: it has mastered a great many "compressed sequences", but it has neither the encoder that compresses high-dimensional experience into language nor the decoder that restores language into high-dimensional experience. Hence:

> **The dimensional signals that language loses in compression cannot be made up by the AI—because it never possessed those dimensions.**

This is not a matter of the model being too small or the data too little; it is that **the information is, in principle, not in the text**. Missing dimensions can only be re-obtained from the world, not decoded out of a longer text.

**This section therefore defines the nature of Part VI**: every design at the output end—three-valued verdict, granularity declaration, distance to boundary, expandable index, failure condition—addresses the same problem: **the AI must honestly mark the part of the dimensions that it cannot make up, and return the power (and the experience) of completion to the party that holds it.**

**(Transition)** This section states only that "what is missing cannot be made up", but it does not answer another, more upstream question: **what exactly is missing, and can it, structurally, be measured back one item at a time.** That is the task of Part VII—there "compression necessarily leaves a debt" must be pushed into a complete schedule of debt (boundary, exception, definition domain), together with a computable form for repaying it.

### 6.1 The causal chain at the output end: why rules cannot be executed

The end point of the whole derivation is one sentence: **only when the AI cognises the features of the physical world can it complete co-reference, and only then can it execute rules well.** These are three necessary conditions in series, not a sequence of process steps:

```
① cognition of physical-world features  →  yields the "referent"
② co-reference                          →  binds the symbol to the referent
③ rule execution                        →  the definition domain is delimited by the referent, hence correct application
```

The three breaks correspond to three classes of failure, covering every known failure form:

| Break | Consequence | Real-world counterpart |
| ---- | --------------------- | ---------- |
| break at ① | no referent; co-reference degenerates into probabilistic alignment | current LLMs |
| break at ② | there is an impression but the symbol is unbound; rules idle / are obeyed literally | provisions without a decompression algorithm |
| break at ③ | the rule acts on symbols and **errs compliantly** | "it executed, but executed wrongly" |

**Key judgement: what physical cognition provides is not information but "a criterion of identity".**

- same moment, same position, same event, same causal slot—these four can be supplied only by the physical world
- with them, "is it the same referent" is **decidable**
- without them, there is only "does it look alike"—that is similarity, and however precise, it is not identity

This is the final ground for "co-reference alignment is verifiable, probabilistic alignment admits only statistical testing".

### 6.2 The conditional validity of rules: entropy, definition domain, grounding gate

**Rules are graded by entropy, not by complexity.** The difference between low and high entropy is not difficulty but **whether the definition domain is self-evident**:

| Entropy grade | Form | Definition domain | Mode of execution |
| -- | ------------ | ----------------- | --------- |
| low | `1+1=2`, Boolean operations | **self-evident** (the symbol's referent is fully enumerated) | fully automatic |
| medium | `temperature > 80 °C ⇒ shut down` | requires calibration | automatic + verification |
| high | `overload should reduce speed` | **missing**, needs delimitation by impression | report the grounds + residual |

> **A low-entropy rule = function body + definition domain; a high-entropy rule = the function body alone.**

Hence three hard conclusions:

1. **The conditions of a provision must be valid**: the condition is that its terms have semantic grounding. An ungrounded provision either idles, or is literally obeyed as an iron law, or—worst of all—**passes itself off as an "already mastered rule"** (knowledge hallucination)
2. **The legitimate use of a provision is as a question list**: it does not tell you what to do; it tells you which concepts to establish—once the concepts are built, the provision activates automatically
3. **It is forbidden to formalise high-entropy rules into low-entropy ones**: discretisation flattens the definition domain away, and the rule **fails silently** outside the coverage

**Engineering landing point: the rule engine gains a fourth gate (the grounding gate), and rules must carry a consequence declaration.**

```
grounding gate    → does the term already have a consolidated referent? if not → do not execute; switch to observation / learning
anchor gate       → a physically impossible action → block
consistency gate  → contradicts the graph → block
stakes gate       → high stakes or low confidence → refer to a human
```

The consequence declaration turns "rule execution" into an intervention experiment: execute → observe the world's response → compare. If it matches, the rule is verified once; if not, report "possibly ungrounded or not applicable", and **do not change the rule by itself**.

### 6.3 The impression layer: the non-probabilistic carrier of the definition domain

**An impression is the anchor of a verdict, not a probability distribution.** The reason is structural: **a probability is always a relative quantity** (relative to a model, relative to a prior) and cannot anchor anything; whereas an anchor must be an absolute quantity. An impression is a referent, and a referent can be absolute.

Three distinctions that must be held:

| Item | Content |
| ----------- | ------------------------------------------------ |
| **The role of statistics** | it is an **extraction tool**, not a representational form. Co-occurrence is used to judge "whether the association holds"; once built, the statistics are not retained |
| **The role of the veto** | not merely denoising / saving compute, but **delimiting the boundary of the definition domain**: a vetoed dimension direction = the direction in which the concept asserts nothing |
| **The source of the undefined region** | precisely the vetoed dimension directions (this is where the "undefined region" of a partial homomorphism comes from) |

**The database analogy for the impression (this is the most accurate characterisation of its nature):**

| Index property | Corresponding property of the impression |
| -------------------- | ------------------------------ |
| An index is not data but an address | losing an impression ≠ losing a memory; it can be rebuilt from the original record |
| Its value lies in **selectivity**, not coverage | an impression that "matches everything" = a non-selective index = a stereotype |
| **Speed-up does not guarantee correctness**; only a constraint does | the impression layer handles speed, the rule layer handles correctness; the two must be separated |
| A miss → degrade to a full table scan | if the impression does not map → **abandon the verdict and degrade to a full traversal observation** |
| **A dirty index is more dangerous than no index** | an impression that is outdated and never re-consolidated = a stereotype, and a query returns a wrong result without reporting an error |
| Covering index | a "thick impression" carries relational structure and can support a verdict directly without a lookup back to the table |

**The biggest risk: fluency ≠ correctness.** An index makes a query fast, so people mistakenly take "fast" to mean "right"—mapped onto a cognitive system, this is the fluency brought by an impression being mistaken for correctness. This is the same error as the fluency illusion of LLMs: taking the metric of the index for the metric of the constraint.

**A strong corollary: externalising the impression store ⇒ bypassing catastrophic forgetting.** An impression is a retrieval structure rather than a weight, so it can be placed outside and only ever appended.
The "plasticity–stability" deadlock therefore does not exist at all in the layer that most needs lifelong growth—there is no need to solve forgetting; one only has to keep the things that should grow from living in the parameters.

### 6.4 The attention trade-off formula: how the budget is allocated

**Depth = number of dimensions ↑ + number of target objects ↓, with the constraint on the product:**

```
data volume ≈ N (number of objects) × M (dimensions per object)
attention budget ≈ B (a constant)
constraint: N × M ≤ B
```

**"Narrowing the scope" means narrowing the target objects, not narrowing the dimensions.** One object carrying a pile of parameters is correct; a pile of objects each carrying a pile of parameters is the disaster.

**The optimal allocation is reverse water-filling. But two different constraints must first be distinguished**—confuse them and the formula will be read as two mutually contradictory things:

```
how much is needed (need):   ½·log₂( S_j / λ )     ← rate–distortion
                        to reach granularity λ, how many bits this dimension must carry

how much can be had (avail): ½·log₂( S_j / σ²_j )  ← signal-to-noise ratio (the ceiling under noisy observation)
                        how many bits this dimension can actually carry

actual allocation: p_j = max( 0, min(need_j, avail_j) )
          and when S_j = 0 or σ²_j ≥ λ, directly p_j = 0
```

**The two must be minimised jointly; one alone will not do.** Using only `need` gives, when noise covers the signal, a number of bits that cannot be obtained ("cannot see clearly" is taken for "worth measuring"); using only `avail` allocates, when the noise is small but the tolerance is larger, a precision far beyond what the decision requires (that is water-filling). `min` is not a compromise but **the intersection of two constraints**—a standard result in rate–distortion problems under noisy observation.

| Phenomenon | Its expression in the formula |
|---|---|
| A constant carries zero bits | as `S_j → 0`, `need → −∞` and is clipped to 0 |
| Indifference veto | `p_j = 0` is the **necessary output** of "this dimension does not vary in this scenario", not a human rule |
| Cannot see clearly (noise covers the signal) | `σ²_j ≥ λ` ⇒ directly 0; the conclusion is the same as "no variation" but the cause differs, and the two must be recorded separately |
| Precision grading (not a switch) | `p_j` varies continuously |

The water level `λ` is determined by the per-object budget `b = B/N`. This solution unifies at once the three things previously scattered (the first three rows of the table above).

**Symbolic discipline (the easiest error in this section)**: `θ` in this series **denotes only the parameters of the condition–response function** (`θ ≜ Param[f: condition → response]`, see 1.0 and 7.9). The tolerance here therefore uses `λ` (the water level), not `θ`—otherwise the same letter would, within two pages, be both "response parameter" and "the water level inside a logarithm", and the reader could not tell which is the quantity being logged. The symbols of the series are declared once, as follows:

| Symbol | Meaning | Who supplies / source |
|---|---|---|
| `θ` | **parameters of the condition–response function** (the only use of `θ`) | 1.0, 7.9 |
| `Θ(config)` | the function family of θ (config = dimension set / precision / time window / spatial scale) | 7.9 |
| `λ` | **tolerance water level** (the distortion water level of rate–distortion) | per-object budget `b = B/N` |
| `g_t` | **scenario granularity baseline** (the dialogue-adaptive granularity setting) | 6.5 |
| `S_j` | the **observed signal variance** of that dimension (the spread of repeated observations under the same config) | acquisition, bucketed by config |
| `σ²_j` | the **noise variance** of that dimension | channel calibration |
| `D_j^spec` | the channel's **specified range** (used only as a prior upper bound and anomaly hint, does not replace `S_j`) | device specification |
| `p_j` | the **actually allocated bits / precision** for that dimension | `min(need, avail)` |

**This table is not decoration**: confusing the first four rows directly changes how the formula is read (substituting `λ` with `θ` turns the quantity inside the `log` from a variance into a response parameter), and confusing the last four rows makes the criterion fail silently (taking a range for a signal, taking noise for a signal). Neither class of error reports itself.

**Here one illusion that is very easy to manufacture for oneself must be blocked: there is no such category as a "ruler dimension".**

Intuition says "the reference frame, the sampling period, the gravity direction and the temperature scale are all constant, so they should be exempt from the veto; otherwise the system loses its scale, its time and its coordinate system". This intuition is wrong, and harmfully wrong, for three reasons:

1. **Direction, temperature and the time scale are perceptual capabilities, not constants.** The gravity direction is the component **observed** by the accelerometer; temperature is the quantity observed by the thermometer; they "look constant" only because the observation conditions have not yet made them vary—the carrier turns once, the environment warms once, and they immediately become differences.
   Designating them "benchmarks" amounts to lifting them out of the perceptual system and turning them into externally injected constants, **violating the rule "no privileged channel, no external benchmark"**
2. **The usability of a benchmark comes from relative change, not from its own constancy.** The gravity direction can fix attitude because it changes relative to the body when the body rotates; `Δτ` can fix a rate because it co-varies with the change (`Δx/Δt`). **Constancy never constitutes usability; co-variance does**
3. **The most binding point: retaining constant dimensions directly destroys alignment with language.** Words are compressed products, and what compression discards is precisely "the quantities that do not vary in that scenario"—the definition of "stone" contains neither the gravity direction, nor 25 °C, nor the sampling rate; this is not an oversight, but because these quantities are so natural in human observation that the indifference mechanism has already ignored them.
   **If a signature retains one constant dimension, it has one dimension more than the word's definition domain, and co-reference alignment is bound to be misaligned.**

So the correct line is not "content vs ruler" but:

| Case | Treatment | Enters the signature? |
| -------------------------------- | ------------------------------- | ------------ |
| An observed difference (including direction varying with attitude, temperature with environment, `Δτ` with dropped frames) | participates in representation and verdict as a dimension | **yes** |
| Constant under this config (attitude unchanged, constant temperature, sampling rate uniform throughout) | no difference ⇒ zero bits ⇒ vetoed | **no**—the word does not contain it either |
| But a **unit conversion** is needed (seconds / steps, metres / pixels, Celsius / scale marks) | a human convention of the scale layer: **metadata** archived with the record, not participating in representation or verdict | no (it was never knowledge in the first place) |

**The worry that "constants can be dropped" actually conflates two things**: *carrying a difference* and *supplying a unit*. The former governs the veto—a constant indeed says nothing; the latter is a convention, which travels with the record like "kilogram" and never needs to be learnt as a feature.
**Keeping a unit as a dimension amounts to stuffing a human convention into the definition domain, which is exactly the contamination to be avoided.**

**The strict form of "too many objects → narrowing of dimensions" is the denominator effect:** `N↑ → b=B/N↓ → λ↑ → more dimensions clipped`. Narrowing is not an active decision but the automatic product of the budget constraint.
**No object is exempt here**: what is narrowed is the set of dimensions itself; unit conversion, being outside the dimension set, is unaffected.

Three accompanying constraints:

1. **Narrowing = lowering precision, not deletion**: lowering `p_j` means downsampling / lowering resolution; `p_j=0` still retains a sentinel and an archive entry (soft discard, P7)
2. **A safety floor bolted on externally**: safety-critical dimensions `p_j ≥ p_min` do not take part in the trade-off (the formula does not know that clipping them kills people)
3. **A coverage check**: after clipping, the candidate set must still contain the true solution; otherwise one obtains **a precise error**—more dangerous than a fuzzy truth, because it wears the appearance of certainty

**Depth = zoom, not pan.** Attention does not sweep over all objects but changes the ratio of N to M:

```
macro (wide angle):  N large, M small   → view the overall situation (aggregation)
micro (telephoto):   N = 1, M large     → open up one object (drill-down)
```

### 6.5 Two-way alignment of granularity: verdict by content, presentation by tone

**Human language is itself a product of the attention budget** (a person's working memory `B` is likewise finite), so its granularity naturally falls within the budget. This means: **semantic alignment needs no extra mechanism, because the constraints at both ends are isomorphic.** The structure of language is the operating record of zooming:

| Linguistic phenomenon | Corresponding budget operation |
| ------------------------ | -------------------------- |
| A sentence discusses only 1–2 objects (subject–predicate–object) | N narrowed |
| A word carries only a few key dimensions ("stone" = shape + hardness) | M has an upper bound |
| Deep description needs more words / clauses / terms | M increases, consuming more language resources |
| Number of modifiers | **usable as a language-side estimate of the number of semantic dimensions** (extractable automatically) |

**Key distinction: verdict granularity and presentation granularity must be separated.**

|      | Decided by | May it be accommodated? |
| ---- | ------------------------ | ------------- |
| Verdict granularity | **content complexity** (term density, number of objects, relational depth) | **may not be accommodated** (otherwise wrong) |
| Presentation granularity | **tone and social intent** | may be accommodated |

On conflict, neither refuse nor force it through; instead **present in grades**: the main output matches the other party's granularity, with an attachment "there are N detail anomalies, expandable on request".

**The scenario baseline is a three-level time scale, not a single value:**

```
scenario baseline (domain prior: everyday 3–5 dimensions / engineering 10–15 / research 20+)
   + session baseline (estimated at the first interaction)
   + per-turn fine-tuning (g_{t+1} = g_t + α·(expected granularity − output granularity))
```

Five automatically extractable signals: **modifier density** (M), **term density** (hierarchical depth), **tone and modality** (tolerance ε), **question type** (whether active refinement is needed), **referential explicitness** (shared prior / compression ratio).

Two safeguards against failure:

- **Default to the coarse**: coarse can be made up (the other party asks a follow-up), **fine cannot be withdrawn** (it has already consumed the other party's attention budget)—so use a conservative baseline when confidence is low
- **Hysteresis + re-anchoring**: granularity must not oscillate turn by turn; moreover, AI output in turn affects the granularity of human questions (positive feedback), so one must return to the scenario baseline every N turns, otherwise the conversation drifts all the way away

**The most important corollary: understanding = running on the other party's budget, not on one's own.**
Over-parsing and under-parsing are equally wrong—taking a sentence apart at a granularity far beyond the human's yields not deeper understanding but **deviation from the original meaning** (when a human says "a bit noisy" the intent is fuzzy; parsing it into three frequency-band thresholds is substitution, not understanding).
So "the AI explains it more clearly than the original" is often a danger signal: it is overwriting the original's granularity with its own.

### 6.6 The output protocol: a verdict that can be conversed with

**The output is not an answer but a record.** Seven elements:

| Field | Content | Why it is indispensable |
| ----- | ---------------------- | ----------- |
| Verdict | holds / fails / **undecidable** (three values) | without the third value there is an entry point for hallucination |
| Granularity declaration | given by M dimensions and tolerance ε | only then can the receiver judge how far to trust it |
| Distance to boundary | how far the observation is from the verdict boundary | near the boundary = high uncertainty |
| Coverage status | whether the current scenario lies inside the verified domain | conclusions outside the domain must be demoted |
| Suspend items | the list of details narrowed away (expandable) | a coarse answer is not the same as lost information |
| Provenance and version | which impression, which revision, how much co-reference evidence | auditable, traceable |
| Expandable path | where to drill down for more detail | turns a coarse answer into something that can be questioned |

**Three contract elements**: it carries its own resolution, its own expandability, its own failure conditions. Missing one, and the output is unusable.

**One verdict, many projections** (never "one story for humans, another verdict for the system"):

| Receiver | Form | Key need |
| ----- | --------------- | -------- |
| Operator | coarse answer + suspend markers + expandable | saves attention, can be questioned |
| Expert | verdict + grounds + distance to boundary | auditable, challengeable |
| Rule engine | structured three values + confidence | gateable |
| Other AIs | native events + provenance | cross-verifiable |
| Audit log | complete record (including vetoed dimensions) | traceable |

**The protocol form of graded presentation: coarse answer + index = compression with an index, not truncation.**

```
main output: this component is in an abnormal state (granularity: broad sense, ε wide)
suspend index → [temperature trend of bearing No. 3] → [vibration 1–3 kHz envelope] → [deviation from last month's baseline]
```

Each level of suspend item is a pointer to fine-grained content that can be expanded at once. This is isomorphic to language itself—**language is compression with an index**, so the way the system outputs is the way a person speaks, and precisely this is the fundamental reason the two can align.

**Three-valued logic is the item easiest to omit and the one that can least be omitted.** Three classes of situation must output "undecidable":

1. the feature is unobservable (occlusion, extreme darkness, missing dimension)
2. it falls inside the fuzzy boundary band (distance to boundary < threshold)
3. the current scenario lies outside the verified domain

Omit the third value and the system is forced to fabricate an answer when it "cannot see clearly"—**and that answer comes with a full resolution declaration and a confidence value, and looks more reliable than honesty.**

### 6.7 Five methodological lessons deposited by this layer

1. **Controllability and correctness are orthogonal.** High controllability masks low correctness; "executed neatly" is not "executed correctly". So the AI must be granted the capacity to report "I do not understand" and "I did it but the result is wrong"—human disobedience is precisely the grounding check, and total obedience amounts to amputating it
2. **A compliant error is more dangerous than non-execution.** Non-execution is discovered at once; a compliant error disguises itself as success. So the grounding gate must precede the action gate
3. **Statistics are an extraction tool, not a representational form.** Use statistics to build structure, then discard the statistics—retaining statistics means retaining a relative quantity, and a relative quantity cannot serve as an anchor
4. **The interface must carry its own resolution, expandability and failure conditions.** An output lacking these three, however accurate, bears no responsibility
5. **Accommodating granularity ≠ abandoning correctness.** Present at the other party's resolution, but do not conclude at the other party's resolution—the former is understanding, the latter is disguise

---

## Part VII  Definition Domain and Truth: from Compression Debt to a Testable Verdict

**The positioning of this part.** Part VI resolved "how the output is used"; this part resolves two more upstream questions: **what the definition domain actually is, why it must exist, and how it can be computed**; and—**this is the real output of this part—how truth should be defined so that it is neither absolute truth nor degenerate into "good enough".**

It is a tightening of the two premises in O.2 and 6.0: there it was only said that "language is a compressed product" and "what is missing cannot be made up"; here we must derive what debt it owes, what the accounts look like, and how to repay it.


**Why "truth" must be reprocessed here.** The first six parts have been using the word throughout—observation is objective, vector data is truth, verdicts rest on the signal layer—but nowhere is an operable definition given. Chapter 7 fills exactly this gap, and fills only three things:

| Addition | Section | Content |
| ------------ | ---- | ------------------------- |
| Truth is **granularity-relative** | 7.8 | truth = indistinguishability at that granularity; without a granularity declaration it is unfalsifiable |
| Truth must **carry a gap** | 7.7 | verdicts outside the domain and in the boundary band are automatically demoted to "undecidable", and do not pass themselves off as truth |
| Truth **is always overturnable** | 7.6 | adjudication right ≠ a guarantee of truth; the four "ables" are all that can be promised |

Together the three give an operable criterion:

> **Truth = a verdict that carries a granularity declaration and a gap manifest, and is not overturnable within that granularity.**

Its relation to the classical definition of truth (the correspondence theory: a proposition agrees with fact) must be made clear: **what we give is not "the essence of truth" but "what conditions a verdict must satisfy to deserve to be called a candidate for truth".** The correspondence theory demands an external standard answer; this one demands only internal auditability and external overturnability—no standard answer is needed, because the testable structure already suffices to support error correction. **This is operationalisation, not a redefinition of truth.**

One sentence on the cost of the two: the correspondence-theoretic truth is **undeliverable** (always waiting for that standard answer), whereas the truth here is **deliverable but must carry labels** (granularity + gap + overturnability). The former promises a position that cannot be reached; the latter gives a position that can be used.

### 7.0 General outline: a name is produced by observation, and observation is a conditioned mapping

**The skeleton of this part is a single sentence; every other section is its unfolding:**

> **A name is produced by observation, and observation is a conditioned mapping—so restoring the definition domain of a name is restoring the observation.**

The strict form has three segments:

```
name n  ←produced by←  observation set O_n = { o | o = observation(object, condition) }
definition domain D_n = { object | the observation of it falls within the discriminative range of O_n }
⇒  restoring D_n  ≡  restoring O_n  ≡  restoring "which conditions × which responses"
```

**Corollary one: the definition domain is second-order—it is "a set of observations", not "a set of objects".** One normally thinks the definition domain is the extension (a pile of objects); on this view the extension is **indirectly determined** by the observation set: an object is in the domain if and only if the observation of it falls into O_n. Hence:

> **A domain cannot be fixed by enumerating objects; it can be fixed only by enumerating observations.**

This single sentence dissolves the contradiction in 7.1: **objects are infinite, so "it cannot be written out"; observation patterns are finite, so "it can be restored".** What cannot be written out is the extension; what can be written out is O_n.

**Corollary two: the same object can have several names that are all correct, and that is not ambiguity.** Because each condition dimension of an observation is a dimension of the name's definition domain. Close up it is "stone", from far away it is "that pile of stuff"; struck quickly it is "hard", pressed slowly it is "soft"; at room temperature it is "a solid", heated it is "a fluid". These are not imprecise names; **they each correspond to different observation conditions**. Hence the 7.9 statement "incomparable disagreements must coexist, not be reconciled" acquires an ontological reason:

> **They were never names of the same observation, so they should not be unified.**

This also explains why θ must carry a config: **it is not that we attach labels to θ; names are produced stratified by config from the outset. config is not metadata; it is the birthplace of the name.**

**Corollary three: restoration has a cost, and the cost can be budgeted.** To restore one observation = to reproduce that set of conditions = to take one acquisition. Hence:

> **The cost of restoring a definition domain = the number of observations that must be reproduced.**

"Restoring the definition domain" thus turns from an infinite exploration into an estimable engineering budget: whether a name is worth restoring equals asking "how many acquisitions it costs to reproduce that class of observation".

**Corollary four (a hard boundary): for observations that cannot be reproduced, the definition domain cannot in principle be restored in full.** Dinosaurs, the solar interior, supernovae—the observations that produced those names cannot be reproduced, and one can only approximate through indirect observation (fossils, spectra, relics), never reaching the original observation.
So a class of names has a definition domain that is inherently "report-level": **not insufficient effort, but the observation itself was one-off.** This and the dimensional gap of 7.7 are two different hard boundaries and must be recorded separately: one is "that dimension was never installed", the other is "the affair of that dimension happened only once".

**The most elegant point: a name is a homomorphic image of the observation, not an isomorphic image of the object.** Observation is necessarily lossy (finite channels, finite conditions), so from name to object there is no one-to-one correspondence. This makes precise section O's "language is a projection of the physical world"—**projection = homomorphism: structure-preserving, many-to-one admissible, possessing a kernel**.
And the **kernel** of a homomorphic mapping is exactly the differences that are flattened and merged, and exactly the "merging during compression" spoken of in 7.1, i.e. **the source of ambiguity**.

The whole chain then closes into a loop:

```
observation (a conditioned mapping) → name (a homomorphic image of the observation)
        ↑                                    ↓
   restore the observation  ←──  definition domain (the observation set that produced the name)
```

"Restoring the definition domain" means **walking back around this loop**: starting from the name, recover its preimage (which class of observation), then recover the conditions of that class of observation (which set of configs). **What was flattened in the kernel is precisely what must be separated again on the way back.**

**The correspondence between this section and the remaining sections (this is why it is the general outline):**

| Later section | Which part of the outline it corresponds to |
| --------------- | ------------------------------------ |
| 7.1 Compression debt | the **accounting unit** of the debt is the observation—what compression loses is the boundary of the observation |
| 7.2 The three layers of a formula | the missing **assignment layer** is precisely pointing the symbol back to a class of observation |
| 7.3 Regime assignment | rigid body / fluid are **two condition segments of the same class of observation**, not two kinds of matter |
| 7.5 Hierarchy, not separate domains | hierarchical transfer = observation conditions can be nested; hierarchical break = observation conditions cannot be reproduced from below |
| 7.6 Fallibilism | the kernel of an observation can never be fully eliminated, so error always exists |
| 7.7 θ is a projection | what is projected **is the condition of the observation**; this section is also its static → dynamic version (see 7.7.1) |
| 7.8 Granularity as a decision equivalence class | an equivalence class = the merging of observations at decision granularity |
| 7.9 θ=Θ(config) | config **is the coordinate of the observation condition**, hence names must be stratified by config |
| 7.10 The three layers of alignment | what is aligned is **whether the conditions of two sets of observations are commensurable**, not whether two strings resemble each other |

**And it connects to operationalism:** if the meaning of a name is the set of observations that produce it, then "restoring the definition domain" and "restoring the operation" are the same thing—Bridgman's "the meaning of a concept = the set of operations that measure it" is here not an analogy but another way of stating the same proposition, expanding only "operation" into "observation", and active imposition into condition change that includes natural excitation.

### 7.1 The basis of the argument: the definition domain is the debt incurred by compression

The strict form has only four steps, and none may be skipped:

```
language is a lossy compression of high-dimensional information
  → lossy compression necessarily discards boundary conditions and exceptions
    → decompression must restore the boundary conditions
      → restoring the boundary conditions = restoring the definition domain
```

So the conclusion is structural, not strategic: **without a definition domain, decompression has not been completed.** To deny the necessity of the definition domain, one would first have to deny the information theory of compression–decompression.

Four corollaries, each with an engineering landing point:

**Corollary one: level of abstraction = difficulty of restoration.** Compression loses boundaries at every level of abstraction. "Stone" loses little, "object" loses much, "thing" and "existence" lose almost everything. So the more abstract the word, the harder to restore—not a deficiency of capability but too high a compression ratio.
This gives phase one an objective basis for ordering: **start from the physical nouns at the lowest level of abstraction** (stone, water, rope, sand), not from "matter" or "energy".

**Corollary two: compression is purposive, and what it drops is "the boundary that this scenario does not use".** Language forms within some usage scenario, and what it drops is precisely the part that scenario does not use. Hence:

> **The definition domain of a word is the domain of use it was coined to serve.**

The search direction of restoration work is thereby fixed: not to exhaust physical conditions, but to ask—in what scenario is this word used, by whom, and to solve what.

**Corollary three: the judgement "the definition domain cannot be written out" must be corrected.** What cannot be written out is **all physically possible conditions** (an infinite set); what can be written out is **the set of scenarios in which the word is actually used** (finite, traceable—corpora, etymology, usage instances). The two are not the same thing:

> **Restoring a definition domain does not require exhausting the space of physical conditions; it requires only restoring the set of scenarios that linguistic compression actually served.**

This turns an impossible task into a completable one.

**Corollary four: ambiguity acquires a structure.** Compression merges two states that were indistinguishable in the original scenario into one word, so every word inherently carries a tendency to step outside its legitimate range:

> **Ambiguity = merged inside the definition domain, split apart outside it.**

"Restoring the definition domain" and "disambiguation" are thus two ways of saying the same thing. The linguistic root of "compliant error" is here too: it is not that the inference went wrong, but that **a discriminative judgement was made on a merged equivalence class**.

**The contrast with mathematics is exactly complementary:** mathematical compression does not lose boundaries (it does not refer to the world), so it can share one reference frame globally and needs no definition domain; linguistic compression necessarily loses boundaries (it refers to the world and is compressed), so it must have a definition domain.
The difference is not a property of the disciplines but **the mode of compression**—compressing structure does not lose the range of application; compressing description necessarily does.

### 7.2 The three layers of a formula: the precise meaning of "probabilistic understanding" is unfalsifiability

People often say "physical formulas are all probabilistic for an AI". The statement holds, but where it holds must be stated precisely, otherwise it is punctured by a single retort: the formula was computed correctly, and the result is right too.

A formula must be split into three layers:

| Layer | Content | Does the AI have it | Nature |
| ------- | ---------------------- | ------ | --------------- |
| Transformation layer | the symbol-rewriting rules of `F = m·a` | yes, and complete | pure syntax; it can be executed correctly without understanding |
| **Assignment layer** | which class of object `m` points to, under what conditions it holds, where the boundary lies | **no** | semantic; absent, it hangs in mid-air |
| Scale layer | units, dimensions, numerical conventions | yes | human conventions, which should never have been decided by data |

Only the **assignment layer** is problematic. The precise statement is:

> What the formula gives the AI is **the transformation rules between symbols**; it does not give it **the assignment rules from symbols to objects**. Transformation is syntax, assignment is semantics. Lacking the assignment, the formula's output is checkable inside the system and unidentifiable outside it.

And the true meaning of "probabilistic" is not "inaccurate"—a probabilistic model can be very accurate. Where it differs from truth is elsewhere:

> For an output of 0.87 you **cannot judge it wrong**; you can only say it is poorly calibrated. A single confidence value does not constitute a testable proposition.

And once the definition domain is established, one can say "this is not stone, because its elastic response under load does not lie in the interval stone should have"—this is falsifiable. So on this dimension the difference is **falsifiable vs unfalsifiable**, not accurate vs inaccurate.

This also explains the phenomenon "give it a formula and it computes, and computes correctly, yet still does not understand": substituting correctly is only a matter of the transformation layer. **Understanding = knowing which class of object the symbol points to, when it holds, and where the boundary is.**

**It must be put the other way round, or it will be misread: it is not that "physical formulas are also probabilistic".** The transformation layer of a formula and the behaviour of its operators are a testable truth structure; it has always been true; what is missing is only the anchor on the AI's side.
What we do is not to overturn the formula but to **connect the formula to its reference**—a step the physical side completed long ago while the machine side is empty.

### 7.3 Regime assignment: a category error cannot be made up by precision

**This is a regime assignment problem, not a solving problem.**

The current practice is "a human specifies that it is a fluid, and the AI computes it as a fluid". **That "specification" is the human filling in the assignment layer on the AI's behalf inside the loop**—the chain looks complete, but the human is in it.

A key premise must first be pinned down, or it will be dismissed with "rigid/fluid is an artificial classification in physics": the criterion of distinction is **response behaviour**—

- rigid body: under a given stress the strain does not evolve with time; it has a non-zero shear modulus
- fluid: under shear stress it deforms continuously; the shear modulus is zero and it has no fixed shape

This is exactly the definition of `θ ≜ Param[f: condition → response]`. Hence:

> **"What kind of object it is" and "which set of equations it should use" are two ways of stating one question.**

No translation layer is needed in between, no two separate things "object recogniser + equation selector". **Semantic classification and equation selection are unified by one and the same θ**—a cheapness peculiar to this structure; other approaches cannot achieve it, because they have no θ.

**But a class is not a property of the matter; it is a property of (matter, condition).** Water, oil and honey are all fluids but have different θ; ice, rubber and steel are all solids but have different θ; and the same matter crosses classes—asphalt (nearly solid at room temperature, flows when heated), plasticine (elasto-plastic), sand (piles like a solid, flows when washed). So any classification named after the matter fails under cross-class conditions.
And this is exactly where "human specification" is most fragile: **at the moment of specification, the condition is frozen**, and no matter how it is computed afterwards, it is locked in the wrong domain.

**The output therefore cannot be a label; it must be a verdict:**

```
regime = rigid / fluid / granular / viscoelastic / undecidable
grounds = which response dimension supports the verdict (shear / time relaxation / volumetric compression / yield)
distance = relative distance to the regime boundary
gap = dimensions not covered by this verdict / boundary intervals not acquired
```

"Undecidable" thereby has a physical meaning: **it appears near a boundary**—near the glass transition, near the Bingham yield point, near the critical packing of granules. This is not the model's incompetence; the object genuinely belongs to two classes. This is a cleaner landing point for the three-valued verdict than the turbulence example.

**The criteria are ready-made, and all of them are ratios of θ, not derived from appearance:**

| Criterion | Form | Which response it falls on | What it judges |
| --------- | ---------------------- | -------- | -------------------- |
| Deborah number | `De = τ_relax / τ_obs` | **temporal response** | De ≪ 1 fluid, De ≫ 1 solid, intermediate viscoelastic |
| Yield ratio | `τ_applied / τ_yield` | external-force response | whether deformation continues |
| Shear modulus | whether `G` is zero | external-force response | the fundamental solid/fluid divide |
| Packing, friction angle | density + friction | external-force response | granular body |

The `De` term brings in the **temporal sense** of the previous layer: without a temporal sense one cannot compute `τ_relax`, and hence cannot separate the viscoelastic.

**A trap that must be avoided: the regime cannot be judged from appearance.** Water can be poured into any container and can also be an ice cube; a sand pile looks like a solid and flows when washed. A vision model here gives precisely **high-confidence errors**, because what it learnt is "this kind of texture usually appears on fluids".
This is the mechanism of "visual deception = empirical failure": the error is not in failing to look but in taking appearance for the criterion.

**Reconciliation:** compute water as a rigid body and however precisely it is solved the result is wrong; compute stone as a fluid and it may converge numerically while all physical meaning is lost.
**A regime error is not an error of magnitude but a category error—and a category error cannot be made up by precision.** This is also where the line is drawn with every "higher-precision world model": they compare precision within the same category; we do category attribution.

### 7.4 Educational injection: proposals, not axioms

**Not every θ must be estimated from data. Humans never do that.**

But injection has one condition that must be added, or it falls back to the starting point: **what is injected is a proposal, not an axiom.**

The essence of the education mechanism is not "being told is truth" but: ① inject a proposition ("water is a fluid"); ② that proposition **carries an obligation to be tested**; ③ when it does not match, the human does not keep computing but **stops**—either "this is not water" or "this condition is wrong".

So its difference from "being specified" is not the source of the knowledge but **whether that knowledge can be overturned**:

|     | Testability of the proposition | The system's response |
| --- | ----- | -------- |
| Specified | untestable | only executes |
| Educated | testable | must verify, and stops if it does not match |

**What it solves: cold start and combinatorial explosion.** If the AI were required to estimate every property of every object from zero, it would need astronomical observations and could never fill the gap—this is precisely "the definition domain cannot be written out". Humans, by contrast, use language to compress a millennium of accumulation into "water is a fluid, steel is hard" and inject it directly. Hence:

> **Injection = targeted decompression of the language layer.**

The division of labour thereby lands: the language layer (humans / LLMs) holds **propositions**; the signal layer holds the **adjudication right**; injection = moving a proposition from the language layer to the signal layer, **together with an obligation to be tested**.
This is the concrete form of co-reference alignment—not similarity alignment but **relocating a proposition + signing for the obligation**.

**What it does not solve: the domain of applicability.** Injection gives you `water → fluid, ρ≈1000, μ≈1e-3`; it does not give you "is it still a fluid under this condition", and still less "what if I injected it wrongly". So observation cannot be dispensed with—the teacher says "water is a fluid", and you see it hard as stone in liquid nitrogen: **the proposition is not wrong; the domain of applicability has been corrected**.
This is the second appearance of "the law does not update, the domain of applicability grows", and this time it is not a slogan but the actual working mode of human education.

**The shape of injection: intervals + declarations, not numbers.** A human teaches a child "water is wet, it flows", not `μ = 1.002e-3 Pa·s`. Precision on demand, because injection is only a **prior**, tightened later by observation. Giving an exact value is instead harmful—it disguises itself as verified. This shares its origin with the reverse water-filling precision allocation.

**But "give an interval, not a number" is still not enough—the real admission threshold is "signal expression".**

Intervals and numbers are still things of the **measurement frame**. The information of an object falls into two classes, of different provenance:

| Class | How it is obtained | Example |
| -------- | -------------------- | ----------------------- |
| **Appearance feature** | **pure observation** (no excitation, no instrument) | colour, texture, contour, specularity, shape change with viewpoint and time |
| **Material property** | **measured** (requires an instrument or controlled excitation) | modulus, strength, density, viscosity, yield point |

`E ≈ 50GPa` belongs to the second class. It is not observed content but a **measurement result**—and the AI's channels contain no quantity called GPa; they contain only pixels, acceleration and timestamps. This symbol is therefore **without a referent**: it can be printed and cited, but cannot be identified by any acquisition data.

**The precise meaning of "absolutisation"** is treating it as a directly comparable coordinate while erasing the instrument, the excitation and the condition domain on which it depends. It can therefore neither be verified by observation nor aligned with any other observation—**it becomes an unfalsifiable constant**. This is not a problem of precision but a problem of the referent being erased.

So the admission threshold is one sentence:

> **Every physical rule we give the AI must satisfy this: the name of the rule has a signal expression in its own acquisition data.**
>
> It is not "we wrote it clearly", nor "the LLM can say it", but: on the channels it is given, can one point to **a signal that would differ because of this name**.

The four-question test (the algorithmic form of spec §0.5.6): **① is there an expression? ② is it separable? ③ can counterexamples be distinguished? ④ can it be overturned?** Fail any one and it is demoted—fail ① and it can only be stored as metadata, fail ② and it can only report "undecidable", fail ③ and it shows a missing dimension, fail ④ and it is dogma.

**Hence a corollary easily overlooked: the numerical value of a physical quantity belongs to the scale layer, not to knowledge.** It is of the same kind as "kilogram" and "second"—a human convention, untestable, not entering the definition domain.
**Giving only a number without an expression is stuffing the scale layer into the definition domain as if it were knowledge**: the same error as "stuffing a constant dimension into the signature", only in a different place.

**This also draws exactly the boundary of an LLM.** It can propose ① (it has read the corpus and knows what "water is a fluid" usually refers to), but ②③④ can be judged only by the signal layer. If it is allowed to do everything, what it gives is **a co-occurrence substitute expression internal to language**—`GPa` always appears together with "hard" in the corpus, so it "says the right thing yet cannot refer". This is the dividing line between probabilistic alignment and co-reference alignment, landed on an executable check.

**A harder point: if even the "expression" is defined by us, it will equally fail. So there are no definitions in what is injected.**

Put plainly: **any acquisition data can be injected, but do not define it.** If the thing you define has no signal in the AI's acquisition data, it cannot complete "understanding"—it is merely one more string that can be repeated but not identified.

What is injected is only three things:

| Injected item | What it is | Example (gravity direction) |
| ------ | ----------------------- | ----------------------- |
| **Data** | channel readings, given as they are | the raw readings of the three-axis accelerometer |
| **Condition** | observation conditions that make the target feature an **observable difference** | carrier rotation, free fall, resting |
| **Task** | expressible without prior definition, and solvable well only by using that feature | "predict where the object goes after release", "are displacement and acceleration self-consistent" |

**"Guiding it to discover" means these three are in place at once**: the condition makes the feature show a difference in the data, the task makes the difference a **necessary intermediate quantity for solving**.
Miss one and the feature does not emerge—give data without condition and it is constant and vetoed; give condition without task and there is no pressure to extract it separately.

So the order of names is reversed too:

```
data + condition + task → the network extracts a signal by itself → the name is bound afterwards
                   ↑ discovery                        ↑ binding (proposal + check)
```

**Give the name and the definition first, then make it fit, and only two paths remain**: repeating our wording, or learning the definition as a label classification head. Neither produces understanding—**understanding = this signal exists in its own representation and is used by the task.**

This correction changes the positioning of the "representation correspondence table" as well: **it is our verification checklist, not a specification fed to the network.** Using it for acceptance ("did this signal really appear") is necessary; issuing it as a specification is writing the answer for it.

**Four guardrails (derived directly from the mathematical constitution):**

1. it must be **testable**—you cannot inject "it is a fluid, so use the fluid equations", that is a circular definition
2. it must **carry a domain-of-applicability declaration**, however coarse
3. it must **be overturnable by observation**, and after overturning, leave a trace and be versioned
4. it must not **replace adjudication**—injection only turns "undecidable" into "undecidable with a prior"

**Inherited exemption from verification + conflict triggering.** Humans learning physics do not redo Galileo's inclined-plane experiment; a millennium of knowledge is inherited without verification; but when they use it to repair a car and it does not match, they must judge on the spot. So the precise meaning of self-verification being narrowed is not "verify less" but:

> **The verification budget is allocated by conflict, not by volume of knowledge.**

This explains why humans can carry an enormous body of knowledge on very little compute: **the inherited part consumes no verification compute**. And the engineering form is isomorphic to the indifference veto—a normal-state signal consumes no compute and only a difference is activated; a normal-state proposition consumes no compute and only an anomaly is escalated. Two uses of one mechanism.

**But exemption has a fatal risk: errors are also wholesale.** "Heavy objects fall faster" was transmitted for two thousand years precisely because of exemption. An AI transmits faster and in one wholesale batch. So **exemption ≠ exemption from inspection; it merely demotes inspection from active to passive**: do not actively run experiments, but retain the trigger conditions; conflicts must be **counted**, and a proposition overturned N times is demoted and returned to the queue awaiting verification.
This is how the human common-sense system runs—it does not verify "the sun rises in the east", but if one day it truly did not, it would notice **at once**.

**The problem is not exemption but that the inherited content is incomplete:**

> **What humans inherit is «conclusion + verification record + applicability conditions»; what an LLM inherits is «the conclusion» alone.**

A textbook writes `F = ma (macroscopic, low speed)`; that parenthesis is the domain of applicability, the signature on the verification record. The student receives the parenthesis and therefore knows when to stop; what the LLM learns is a token sequence—**the parenthesis is meta-information, not sentence content, and it cannot grasp it**.
So it is not that exemption is a faulty method; it is that **the inherited content has had its most critical layer compressed away**—and language is precisely a compressed product, and what it compresses away is exactly this parenthesis.

> **We are not inventing new knowledge; we are putting back the parentheses that language dropped when it compressed.**

**Injection should be bidirectional.** Humans can teach the AI, and the AI should also be able to feed a θ it has verified back into the language layer as a teachable proposition. One-way injection is a database; only bidirectional injection is education—and this is also how group standards come to be formed.

**One sentence gathering all of the above: a signal is a sensation.**

Not a metaphor, but three operable conditions—there is a channel, there is a difference, it is separable. Hence:

> **No signal = not felt; and for knowledge that is not felt, its definition domain cannot be determined.**

The reason is direct: the definition domain asks "under which conditions does this name hold", and "under which conditions it holds" can be answered only by "under which conditions I can see it change". **Without sensation there is nothing with which to answer**—not a coarse measurement, but no measurable object.

The strongest consequence is here: if a quantity produces no distinguishable sensation under any condition, its contribution to the verdict is zero, and hence **it "holds everywhere"**; and holding everywhere = **excluding no case** = unfalsifiable = not a verdict but dogma.
**The definition domain degenerates into the universal set, and the universal set has no boundary.** This is the third way of stating the same lesion as "absolutisation" in 7.2 and "adjudication right ≠ a guarantee of truth" in 7.6.

**Three kinds of "not felt" must be kept apart**, because the cost of the remedy differs by an order of magnitude:

| Type | Manifestation | Remedy |
| ----- | ------------------ | ----------------------- |
| Relative indifference | constant under this config, varies when the condition changes | **change the condition** (acquisition scheduling, doable on the spot) |
| Missing channel | no channel corresponds to that quantity | **add a channel / change the carrier** (hardware, not doable this cycle) |
| Insufficient resolution | visible but not separable | **raise precision or change granularity** (budget, cost computable) |

Merging them into one "don't know" throws away the only information that can guide the next action.

Hence an admission criterion far more useful than "does this quantity objectively exist":

> **Whether a quantity can enter the definition domain of a name depends on whether it produces a distinguishable difference among the instances of that name, not on whether it objectively exists.**

The same ruler explains that pair of seemingly contradictory phenomena: **the gravity direction does not enter "stone"** (among stones it makes no distinguishable difference—zero bits; that humans are indifferent to it is not an oversight, it genuinely carries no information here); **the gravity direction does enter "attitude/stability"** (when the carrier rotates it changes relative to the body—full information).
So whether a quantity should enter the signature is decided neither by us nor by the word, but by **within-class discriminability**.

### 7.5 Hierarchy rather than separate domains: three kinds of knowledge and three kinds of verification

The scope of "domain of applicability" must be narrowed, or it will be stated too broadly. **Basic regularities and complex systems stand in a hierarchical relation, not a relation of separate domains.**

| Type | Example | Reference frame | Domain of applicability | What makes it hold |
| -------- | ------------ | -------------- | ----------- | -------------------- |
| Formal knowledge | 1+1=2, calculus | **itself** (one reference frame globally) | **none** | proof. it does not refer to the world; no experiment needed, and no boundary to speak of |
| Empirical regularity | F=ma, the Navier–Stokes equations | the external world | **yes, but inheritable** | experiment + hierarchical transfer |
| **Reference relation** | which class of material-property response "stone" denotes | the external world | **yes, and non-inheritable** | **can only be pinned by observation** |


The reason "exemption from verification" holds in the three classes is **completely different** in each; saying them together necessarily produces error:

- Mathematics can share one reference frame globally because it **does not refer to the world**, only to its own structure. So `1+1=2` has no domain of applicability—not "true everywhere" but it has no "domain" dimension at all.
- Physics can be inherited without verification because of **hierarchical transfer**: rigid-body dynamics is a special case of Newtonian mechanics (internal degrees of freedom constrained away), and the NS equations are derived from conservation laws rather than discovered independently. The lower layer has been verified, so the upper layer **holds automatically** under the given conditions.
- But the class "what a word refers to" can be neither proved nor hierarchically inherited—**this is exactly the class that must be verified.**

So the work of pinning a domain of applicability lies only in the third layer. What we do is not to re-pin the domain of physical laws (physicists finished that long ago and got it right); what we pin is **the boundary of the correspondence between a word and a material-property response**.

**An honest addition: hierarchical transfer does not hold everywhere.** Turbulence, phase transition and granular flow are emergent phenomena; the lower layer cannot be pushed up—this is the real reason they are still closed empirically to this day. Hence:

```
where the hierarchy is unbroken (rigid body, elasticity, laminar flow): estimate the lower-layer θ accurately, derive the upper-layer rules, do not learn
where the hierarchy is broken (turbulence, yield, packing): must be pinned by observation, no way around it
```

Hence a usable judgement: **turbulence closure is a problem of the definition domain, not of precision.** The reason is ready to hand—the dozens of RANS closure models do not differ in being more or less accurate but in having **different domains of applicability**. Choosing the wrong model is not computing inaccurately but **computing in the wrong domain**; however accurately it is computed it is wrong, and it will not tell you that it is wrong. All the models lack the same capability: **judging that they do not hold in the current flow regime**.
This sentence does not require us to propose a better model; it only points out that the pain point of this field is a missing component that nobody has claimed—and that component is precisely the definition domain.

**A boundary must be kept:** one cannot say "solve turbulence". What can be said is—**give turbulence models a computable domain of applicability, so that "which model to choose" turns from an empirical judgement into a testable verdict**. They go on making better closure models; we make the boundary map those models lack.

**A deeper layer: a break ≠ no information (this is a necessary correction to the previous paragraph).**

The previous paragraph said "where the hierarchy is broken it must be pinned by observation, no way around it", which is easily read as "pushing down is useless here"—that is wrong, and it would negate the most useful method. The precise statement is:

> **A break means that pushing down cannot settle the case alone; it does not mean that pushing down carries no information.** Pushing down supplies a **candidate**; observation supplies the **narrowing**.

Stone is not useless with respect to a mountain: mechanical measurements of stone give the **candidate parameter domain** of the massif (an upper bound on strength, the possible range of the friction angle), and observation of the massif itself (displacement rate, fracture connectivity, seepage at the toe) then narrows within that domain. This is exactly the loop humans walk:

```
look from afar (low resolution: one continuous whole)
  → walk closer (the compositional relation is revealed: made of countless stones)
  → experiment (measure the θ_m of stone)
  → construct (use stone parameters + structural composition quantities to build the candidate parameter domain of the massif)
  → look again (the displacement rate excludes impossible candidates)
  → on conflict add a dimension (groundwater, weak interlayer, time effect), and return to construction
```

Hence a discipline that accompanies "hierarchy" and must be written in stone:

> **On conflict, add a dimension; do not tune parameters.**

When observation does not match the candidate, the correct action is **to add a dimension that was not previously modelled**, not to go back and tune lower-layer parameters to fit. Tuning parameters makes the candidate "fit", and the missing dimension disappears for good—**that is disguising a failure of identification as a success of fitting**.
This also explains why errors survive for so long: not that nobody observes, but that every conflict has been absorbed by the parameters.

**The convergence criterion does not depend on a standard answer.** To judge whether this loop is effective one need not know the true strength of the mountain; one need only look at two things: **is the candidate domain shrinking, and do the dimensions only increase and never decrease.** Several consecutive rounds without shrinking or increasing means that acquisition or granularity has gone wrong, not that the theory is wrong. This is the same as "only monotone improvement is required, not convergence to the truth".

### 7.6 Fallibilism: four "ables" are all that can be promised

**This point sets limits on ourselves, and it guards against our own absolutism—not other people's.**

**First, adjudication right ≠ a guarantee of truth.** The preceding sections have been speaking in the tone of "the signal layer produces truth" (O.3 originally read "the physical layer produces truth" and has now been changed to "holds the adjudication right"); this must be tightened, or it will be read as "we have swapped in a correct system". The adjudication right is a question of **entitlement** (who has the right to judge), not of **correctness**. What we give is:

> a **falsifiable verdict channel**, not truth itself.

The engineering difference is very real: a system with the adjudication right will say "does not hold" with reasons, and can therefore **be overturned by subsequent observation**; one without it gives only confidence, and therefore **cannot be overturned**—one can only say its calibration is poor, not that it is wrong. The former can be corrected when wrong; the latter cannot, because it never said it was wrong. So what the adjudication right buys is **corrigibility**, not correctness.

**Second, the constitution governs building codes, not the truth of the foundation.** If the consistency rules themselves can be wrong, on what grounds are they a constitution? The answer is to narrow their function: they guarantee non-contradiction, traceability, rollback-ability—**they do not guarantee that you are not wrong, only that your error can be found**.

A more crucial step: **the error of a consistency rule cannot be found by consistency; it can only be found by external collision.** For a sufficiently strong system, its consistency cannot be proved from within itself.
So the fact that "consistency rules can be wrong" does not weaken the group mechanism; it is precisely the **theorem-level reason** for the group mechanism—the consistency check of a single system has a structural blind spot, and someone must come and collide with it holding a different coordinate system.

**Third, error is not waste; it is boundary information.** When a proposition is overturned, the most valuable output is "under what conditions it does not hold"—which is precisely the material of the definition domain. So the treatment is **demote, do not delete**: demote to "once held / holds locally / holds when the condition is not met". Erasing it amounts to throwing away the experience of correction.
This is also the real mechanism of "the law does not update, the domain of applicability grows": **error is converted into a boundary, not purged.**

**Fourth, the objective must be reworded: raise the degree of falsifiability, lower the number of exceptions—not approach the truth.** Scientific progress is not always closer to truth; very often it is **a better error** (more falsifiable, fewer exceptions, a clearer boundary).
This formulation is measurable: **can a proposition state under what conditions it does not hold?** One that cannot, however accurate, is still unfalsifiable.

**Hence a formulation that must be held** (saying "the signal layer produces truth" would be read as another absolutism):

> **The signal layer holds the adjudication right, and its verdicts can be overturned by subsequent observation; the language layer holds the proposal right, and its propositions can be vetoed by the signal layer.**

This is not verbal fastidiousness but the removal of a target that would attract concentrated attack: what the adjudication right buys is corrigibility, not correctness.

**Setting the tone: we do not build "a correct system"; we build a system that knows where it may be wrong.** Fallible, testable, rollback-able, demotable—these four "ables" are all we can promise, and precisely what others cannot promise.

### 7.7 θ is a projection, not the definition domain

This point must be applied to ourselves, or it becomes "their error is probability, our correctness is truth"—which is precisely what 7.6 rejects.

```
θ = π(D)          # D is the definition domain, π is the condition scan
D ⊄ π⁻¹(π(D))     # in general not invertible; the projection loses information
```

Information is lost in three places, all concrete: **finite dimensions** (the five classes of response are chosen, not exhaustive), **finite coverage** (boundaries not acquired), **formal assumptions** (function forms such as exponential or power law are themselves conventions).

**There are two kinds of gap, and the treatments are completely different—this is the most important point:**

| Gap | Manifestation | Can it be filled actively |
| -------- | -------------- | ------------ |
| **Boundary gap** | undecidable, but one knows how far the boundary is | **yes**, just add sampling |
| **Dimensional gap** | undecidable, and one does not know which dimension is missing | **no**, sampling cannot fill it |

A dimensional gap cannot be filled, for a hard reason: **the missing thing produces no residual.** An inaccurate boundary shows a large residual, so one knows to fill it; with one dimension missing, the residual may be very small and very clean—the model will **confidently misjudge** and have no way to notice. This is a structural blind spot, not an engineering oversight.

**Hence the second reason for the group mechanism, stronger than the first:** the error of a consistency rule requires external collision; **a missing dimension can be exposed only by a heterogeneous observer**—because the heterogen brings in a dimension you have not installed, what it sees has no counterpart in your channels, and so produces a difference you cannot explain, **and that difference is the only beacon of a dimensional gap**. So a heterogeneous cluster is not for making the result more stable but for **giving the blind spot a beacon**.
The ban on weight averaging is harder for the same reason: once averaged, the beacon is flattened out and everyone becomes a more confident single machine.

**"Partial representation" ≠ "roughly good enough".** The former knows what it lacks, where it is lacking, and how far it is from the boundary—a usable approximation; the latter does not know where the gap is—an unusable approximation. The criterion is one sentence: **can it state its own gap manifest.**

Hence the quality metric of θ must change: **not precision but the statability of the gap.** A θ with very high precision but an unstatable gap is more dangerous than a θ with ordinary precision that can list its gaps—because the former's error will not be found.

**One more layer: the definition domain itself is changing.** "Filling it in later" is less like convergence than like **continuous tracking**—new materials, new processes, new operating conditions invalidate old definition domains. This is not a failure to sweep everything; the world keeps growing new corners.
Human physical knowledge after several thousand years is still being revised, so this is not doing the job badly but an intrinsic property of this kind of knowledge.

**Engineering consequence: the output of θ must carry a gap field** (see the 7.3 quadruple). It turns "undecidable" into **an actionable undecidable**—not "I don't know" but "I don't know, because X is missing, and filling X requires Y conditions".
It also gives the acquisition scheduler a definite goal: **go and fill the declared gaps, rather than blindly adding sampling.**

**Reconciliation: θ is not the definition domain but a projection map of it with gaps marked; the value of this map depends not on how complete it is but on how accurately the gaps are marked.**

#### 7.7.1 The definition domain is not a static D but an event D^(k)

The previous section described θ as a "projection", still in a static tone. One step further, and it must become an action: **every feature-signal extraction completed by the spatiotemporal model is a result under a specific definition domain.**

```
D^(k) = the domain actually delimited by the k-th extraction
θ^(k) = the projection result of that extraction
```

So the statement "every object has a definition domain" must itself be changed: **there is no static D, only a series of D^(k).**

The key step is this: **extraction and the definition domain are two sides of the same action; it is not that a domain exists first and extraction follows.**

> **The domain is not the object of extraction; it is the product of extraction.**

This is not a matter of wording. It means there is no "complete domain waiting to be estimated", only "the ring of scope delimited by each extraction". The metaphor of the previous section must be corrected—**the projection map is not drawn but walked; walk once around and the boundary lies along the outer edge of the footprints.**

**But this does not slide into relativism, because the domain can be audited by the extraction itself.** "Made" is easily read as "drawn arbitrarily"; what blocks that reading is concrete: each extraction simultaneously produces the evidence for auditing its own domain—

| Question | Answered by |
| ----- | ----------------------- |
| What is covered | which dimensions and which intervals were scanned this time |
| What is missing | uncovered dimensions / boundaries not acquired (the gaps of 7.7) |
| How fine | the reported granularity and variance (7.8) |

So: **the domain is drawn, but whether it is drawn correctly is audited on the spot by the evidence of the same extraction. Made ≠ made arbitrarily.** This is the dividing line with relativism—a relativist domain cannot be audited; the domain here carries its own audit material.

**The strongest corollary: completeness is unattainable, honesty is attainable.** No single extraction can give a complete definition domain (7.7 has proved that a dimensional gap cannot be filled), but each can give **an honest domain**, because honesty rests on declaration, not on coverage:

> **The goal is not "to extract a complete definition domain" but "for every extraction to yield an auditable definition domain".**

This changes the unit of acceptance from "is θ accurate" to "is the domain declaration for this extraction complete and auditable". The former demands a standard answer; the latter demands only internal consistency—and internal consistency can be verified on the spot.

**Data-structure corollary: domains are stacked, not overwritten.** The domains of multiple extractions are not averaged (7.9 has proved that averaging across configs is a type error), but:

```
merge = union ∪  +  retain disagreement at the overlap (do not eliminate)
```

The union enlarges total coverage; disagreement at the overlap is not noise but "the same region is inconsistent across configs"—which is the only beacon that can expose a dimensional gap (7.7). The storage form should therefore be **an incrementally appendable record chain in which overlaps are not overwritten**, not a continuously rewritten "latest version". An old domain is not expired data; it is one tile of the coverage map.

**The acquisition strategy bifurcates accordingly, and the priority of the two is not fixed but determined by position on a single time axis:**

| Acquisition action | What is obtained | When it takes priority |
|---|---|---|
| Acquire again under a different config | **extend the domain** (new dimension / new interval / new granularity) | after that equivalence class is **saturated** |
| Acquire repeatedly under the same config | reduce variance (raise precision) | while that equivalence class is **not yet saturated** |

> **Extending the domain takes priority; reducing variance comes second—provided the equivalence class is saturated.** The saturation criterion is given in 7.9.1 (the frequency increment no longer changes the confidence of that equivalence class); **before saturation, reducing variance is effective; after saturation it is pure redundancy**.

So the two are not an ordering of "extending the domain always has priority" but a before-and-after on one time axis. Nor does this conflict with the reverse water-filling precision allocation; it supplements it: reverse water-filling says "do not spend precision on low-variance dimensions"; this says "**after saturation, do not keep re-acquiring under the same config**".
Together, the objective function of the acquisition scheduler is complete—**go where you have not been; where you have been, go only as far as can be told clearly.**

(7.9.1 will prove that repeated observation under the same config is not waste: it upgrades "one observation" to "a repeatable observation", and the frequency count is itself evidence. So the "low priority" here holds only before saturation and must not be read as "repeated observation does not matter".)

**Reconciliation: the definition domain is not something that exists prior to extraction; it is the ring of boundary left by extraction itself.
So it is not discovered but delimited; not owned but accumulated one extraction at a time.** This also dissolves the last residual doubt about "the definition domain cannot be written out": what cannot be written out was never the domain itself but **the map that nobody intended to walk to the end**—and walk once, and there is one ring.

### 7.8 Granularity as a decision equivalence class: undeclared means unfalsifiable

**"Truth" in this system is only truth at a coarse granularity**—truth at the precision the model requires. An autonomous-driving analysis scenario needs only the main features of an object, not complete physical parameters; judging whether it can be driven over is the entire requirement.

But this must be given a condition, or it slides into "good enough":

> The condition for a coarse-grained truth is not "good enough" but **indistinguishability at the task granularity**—two physical states **produce the same decision**, so they are equivalent at that granularity.

The difference lies in who draws the equivalence class: drawn by **external feedback** → it is truth (only coarse); drawn by **ourselves** → it is relativism. A stone and a block of concrete differ widely in parameters, yet are equivalent as to "can it be driven over"—**this equivalence is tested by road feedback, not specified by us**.

**Strict definition of granularity:**

> **Granularity = the resolution of the decision equivalence class.**

Two rules: ① **granularity is given by the downstream task; the model has no right to choose it**—the model can only say "at this granularity the two are indistinguishable"; ② **granularity must be declared, otherwise it is unfalsifiable**. Rule ② is the most accurate criticism of LLMs: they give conclusions, not granularity.
A verdict that does not declare its granularity is not "coarse truth" but **an unfalsifiable assertion**—one can say neither that it is right nor that it is wrong. This is the same lesion as "a probabilistic output cannot be judged wrong", in another form.

**It is the same thing as reverse water-filling precision allocation.** `p_j = max(0, min(½·log₂(S_j/λ), ½·log₂(S_j/σ²_j)))` (the minimisation of the two constraints in 6.4) computes exactly "is this dimension worth measuring again at the given granularity". The symbols are exactly as in 6.4: `S_j` = the **observed signal variance** of that dimension, `σ²_j` = the **noise variance** of that dimension, `λ` = the tolerance (water level), and all three must be in the same power convention (amplitude²)—otherwise the argument of the log is not a dimensionless number, and the result reports no error but is meaningless.
The number K of distinguishable equivalence classes is exactly what this signal-to-noise ratio determines; the surplus sampling count is the repetition that should be clipped. If the difference of a dimension is swallowed in the downstream decision equivalence class, spending precision there is water-filling.
So "good enough is true" and "over-computing is false" are two sides of one principle: **precision is spent only where it can flip a decision.**

**Failure mode: granularity misallocation.** Too coarse—stone and cardboard judged equivalent, when the box contains rebar, and the decision is wrong; too fine—computing Young's modulus for every object when the decision does not need it, wasteful and noise-introducing. The test is clean:

> If there exists a case whose verdict flips when granularity is increased → the current granularity is insufficient; if no flip can be found → the granularity is sufficient and no finer is needed.

This is isomorphic to the two-way test of "extensional coverage / intensional exclusion", only at another layer: one tests the definition domain, the other tests granularity.

**The concrete point for autonomous driving:** what it needs is not complete parameters but **one decision: can it be driven over**, requiring only three coarse features—**load-bearing** (will it be crushed, external-force response), **agency** (will it move by itself / will it fly when hit, temporal + mass response), **height** (will it block the line of sight, geometry + attitude). All three are coarse-grained material-property responses, none requiring precise numerical values.

**An important landing form: "undecidable" does not equal "stop" in continuous control.** Undecidable → **slow down / increase the gap / raise conservatism**, not emergency stop. The three-valued verdict is often misunderstood as "must stop"; in fact it is a **switch for adjusting the aggressiveness of behaviour**. The reason phantom braking is a problem is precisely that it maps "undecidable" wrongly onto "stop".

**This also fixes what phase one should produce:** the granularity is "the discrimination of common physical nouns", not precise parameters. So the correspondence table **should not give numbers**; it should give—

```
word → granularity declaration + the criterion at that granularity + the intervals that are undecidable
```

Giving numbers is instead harmful: it disguises itself as verified.

**Reconciliation: the unit of truth is not «right/wrong» but «distinguishable or not at that granularity». Declare the granularity and truth is there; do not declare it, and however accurate it is, it is merely unfalsifiable.**

### 7.9 θ is a function family indexed by config

**Under different observation precisions and observation dimensions, the same object yields different θ—this is not a conflict but a difference of domain of use.** This turns "heterogeneous observers' θ disagree" from a nuisance to be solved into a normal form of the structure itself.

```
θ = Θ(config),   config = (dimension set, precision, time window, spatial scale)
```

The key point is: this function family **has an internal structure, and the structure is testable**—precisely this is what distinguishes it from "measure it however you like":

| Relation | Scenario | Mode of testing |
| ------ | -------- | ---------------------------------------- |
| **Coarsening** | same dimensions, different precision | a coarse-grained θ must be derivable by coarsening a fine-grained θ, otherwise one of them must be wrong |
| **Projection** | different dimensions | a low-dimensional θ must be the projection of a high-dimensional θ onto a subspace; if they are inconsistent after projection, the discarded dimension is sensitive |
| **Scale** | different time / space windows | the sampling of the same response function on different windows |

**Coarsening consistency is a purely logical criterion and needs no new data**—it turns "not a conflict" from an excuse into a verifiable assertion.

**The scale item is the most persuasive, because physics has long handled it this way.** The same piece of asphalt: struck quickly it is elastic (rigid body), pressed slowly it flows (fluid)—these are not two conclusions fighting but the sampling of the same response function on different **time windows**, and `De = τ_relax/τ_obs` is exactly this ratio changing.
**The concept of viscoelasticity is essentially "the observation configuration changed, θ changed with it, but the object did not change".** Physics has long acknowledged this as the correct way to handle it. So the positioning can be stated more precisely and more modestly:

> Physics has already got "observation-configuration dependence" right on the one dimension of **time scale**; we merely generalise it to the other dimensions (precision, dimension set, spatial scale) and make it explicit.

This is not inventing a new idea but generalising an existing correct practice.

**Hence two kinds of disagreement, with completely different treatments:**

```
disagreement = two θ are inconsistent. But the first step is not to judge who is wrong but to check whether the configs are comparable.
  comparable disagreement (same config or already aligned)  → one must be wrong; investigate and correct
  incomparable disagreement (different configs)             → both are right; let them coexist, do not reconcile
```

This turns "how should a heterogeneous cluster handle inconsistency" from a principle into an operation: **compare the config first, then judge right and wrong.** It also gives the ban on weight averaging a **hard reason**: averaging θ across configs does not yield an intermediate granularity but **a meaningless number**—averaging "the ohm under impact" with "the ohm under compression" yields nothing. This is a type error, not a loss of information.

**The definition domain is also relative to config.** The domain of applicability determined by θ is accordingly relative: **the domain of applicability of "stone" is not absolute but "the domain of applicability under some config".** Saying "this is stone" implies "at this granularity and these dimensions"; change the config and the criterion must be recomputed, **but the word itself does not change**. Here the two sentences that kept recurring finally mean the same thing:

```
the law does not update, the domain of applicability grows  =  the proposition (the word) is unchanged, and the domain under each config grows on its own
```

**"Domain of use" and "domain of applicability" merge here.** Because **a verdict is required to hold only at the granularity of use**, and where it is not used it should never have been required to hold—so the domain of use delimits exactly the domain of applicability. Together they form a closed loop:

```
the task gives the granularity → the granularity fixes the domain of applicability → the domain of applicability fixes the truth of the verdict
```

**Engineering landing point (without it, everything above is void):**

```
θ_record = { config, θ, gap, provenance, version }
```

A θ without a config label cannot be compared with any other θ, nor can one judge whether it should coexist or be corrected. Once it carries one, the cluster's inconsistencies automatically split into the two classes "to be investigated" and "to be stored"—**no additional dispute-resolution mechanism is needed; the config label is itself the splitter.**

**Reconciliation: θ being different is not a problem; θ having no config is the problem. The solution to the former is coexistence; the solution to the latter is that there is no solution.**

#### 7.9.1 Repeated observation and discreteness: remove redundancy, keep the frequency

**Repeated observation of the same object within the same config yields a behaviour that is compressed by discreteness.** This supplies 7.7.1's "extend the domain first" with **when to stop**—without it, there is no switching condition between extending the domain and reducing variance.

**Why redundancy exists:** N repeated observations yield a cluster of continuous values (with a noise spread). The **information of this cluster lies not in the number of sample points but in which interval it falls into**.

```
N repeated observations → {x₁ … x_N}          information ≈ log K (K = number of distinguishable equivalence classes)
N discretisations       → (class k, frequency, dispersion)   information = the same amount, delivered only once
```

So redundancy is computable: **redundancy ≈ N − log K**.
This shares its origin with `p_j = max(0, ½log(D_j/σ²_j))`—`D_j` is measured from repeated sampling (the observed **variance**, amplitude²), `σ²_j` is the channel noise variance, the number K of distinguishable equivalence classes is exactly what this signal-to-noise ratio determines; the surplus sampling count is the repetition that should be clipped.

**This is the third use of the indifference veto.** The first two are sparsification in the signal dimensions and exemption from verification in knowledge (7.4); here it is **sparsification in the number of observations**. All three are the same principle: "no difference means redundancy, and redundancy should be clipped".

**Three layers of discretisation; only the third does not water-fill:**

| Layer | Method | What it removes | Danger |
| ------- | ------------ | -------- | ----------------- |
| Quantisation | bin by a fixed bin width | noise redundancy | the bin boundaries are human guesses and may cut across a decision-critical point |
| Clustering | group naturally by distribution | repetition redundancy | the grouping basis is the data, not the verdict |
| **Equivalence class** | group by "whether the decision needs to distinguish" | **decision redundancy** | — |

The first two layers share the same problem: **the boundary may fall where the decision is indifferent**—that is water-filling discretisation, which saves no compute and flattens useful differences.
The criterion is clear: **the discretisation granularity is decided by "whether it flips a decision", not by the data distribution** (the acquisition bifurcation of 7.7.1 and the decision-flip test of 7.8 are the same criterion used elsewhere).

**Do not treat redundancy as waste—it is the cost of "repeatability".** After redundancy is removed only log K appears to remain, but **the frequency count is itself evidence**:

```
redundant data ─┬─▶ collapses into one instance under discretisation   (removes redundancy)
                └─▶ the number of times it falls in the same class    (the confidence of that equivalence class)
```

One observation cannot distinguish "real" from "accidental"; N can.
So: **redundancy is not waste; it is the cost paid to upgrade "one observation" to "a repeatable observation".** This is the information-theoretic form of "repeatability" in science—it is not repeated verification but the conversion of a single observation's confidence into a statistical fact; without redundancy, no verdict can be called repeatable.

**The scheduler thus has a "stop at saturation" criterion:**

```
repeated acquisition under the same config → remove redundancy, keep only (class, frequency) → until the confidence of that equivalence class saturates → stop
acquire again under a different config     → each change extends the domain by one cell (7.7.1)
```

Saturation is computable: **the frequency increment no longer changes the confidence of that equivalence class → saturated; further acquisition is pure redundancy and should stop.** This supplies 7.7.1's ordering with a concrete switching point—**before saturation: repeated acquisition under the same config takes priority (reducing variance is effective); after saturation: switch to a different config (reducing variance is ineffective, produces only pure redundancy)**. The two statements agree, being before-and-after on one time axis, not two mutually discounting principles.

**One thing that must be retained: the boundary band.** Discretisation flattens a fuzzy verdict boundary into a line, and this line must be replaced by a **band**, with the density retained along with it:

```
the correct product of discretisation is not K classes but
{ K classes, the boundary band width between classes, the sample density inside the band, the frequency of each class }
```

Without retaining the band width and density one obtains "precise classification + precise error"—exactly what the coverage check of 6.4 warns about (after clipping, the candidate set must still contain the true solution). And the "undecidable interval" of 7.8 is, in data form, this band.
A narrow band means separable; a wide band means inseparable under this config—**it is the most direct signal of "should the config be changed", more direct than any residual metric.**

**Reconciliation: repeated observation is not for accumulating data but for accumulating frequency; discretisation is not for compression but for converting redundancy into evidence.** Three steps in sequence—**repeated observation → discretise into equivalence classes → remove redundancy, keep the frequency and the boundary band**; omit the last step and the first two are money spent for nothing.

### 7.10 Alignment: the LLM proposes, the signal layer adjudicates

**The LLM can judge the definition domain that a piece of semantics involves, and we can align by finding the condition–response function parameters of the corresponding definition domain.** This is the sentence that puts the LLM in the right position—it is a **requirement proposer**, not an answer provider. Change the position and the engineering difficulty changes:

> from "building a complete physical world model" (which cannot be written out, and cannot be done) → **"querying material properties according to semantic requirements"** (which is feasible).

**The output of the LLM must be constrained to an indexable form, not natural language:**

```
word → {
  the required set of response dimensions,   # chosen from the five classes of response
  verdict intent,                            # what question is to be answered: can it be driven over / is it autonomous / can it be grasped
  required granularity                       # the resolution of the decision equivalence class
}
```

Key: **what the LLM gives is the question, not the answer.** It is responsible for saying "we need to know whether it will be crushed", not for saying "it will not be crushed". This is the concrete shape of the proposal right.


**Alignment is not "the names match, so it counts"; three layers must hold at once:**

| Layer | Test | Who does it | Manifestation of failure |
| ------- | --------------- | --- | --------- |
| ① Enumeration of candidate dimensions | which response dimensions "hardness" **might** correspond to (give a set, not a judgement) | LLM | the candidate set does not cover the true dimension (empty set or entirely wrong) |
| ② Observability | can the object's response on that dimension be measured | signal layer | not measurable, so only undecidable |
| ③ Granularity sufficiency | can the response on that dimension be distinguished to the required granularity | signal layer | measurable, but not separable |

**Layer ① is the easiest to pass and the easiest to deceive with.** Once the names match, the system thinks it can judge—this is the most dangerous false alignment, because it outputs high-confidence errors that cannot be discovered. So the criterion must be written as: **alignment counts only when all three layers hold; matching names is only layer ①.**

**But layer ① must be stated precisely; there is a surface tension with the argument of O.2 that must first be resolved.** The argument says "the material-property response a word refers to is not in the corpus"; layer ① appears to require the LLM to know which class of material property "hardness" points to—which is precisely to claim something the text does not contain. The solution is to **demote** layer ① from "judgement" to "enumeration":

| | Judgement (cannot be done) | Enumeration (can be done) |
|---|---|---|
| What is asked | which response dimension this word **corresponds to** | which **observable phenomena** this word usually co-occurs with in the corpus |
| Basis | knowledge of the material property the word refers to | corpus co-occurrence ("hard" often appears with "cannot be pressed", "scratched", "rings when struck") |
| Output | one dimension | **a set of candidate dimensions** |
| Correctness | guaranteed by itself (impossible) | **entirely screened out by ②③** |

So the product of layer ① must be written as a **candidate set**, and it must accept "it may be wrong, as long as it is broad enough":

- **The screening action of ②③**: the unmeasurable (`NO_CHANNEL`) and the inseparable (`UNRESOLVABLE`) among the candidates are cut off by the signal layer, and only what remains enters the verdict
- **Empty after screening**: this means the proposal did not cover the true dimension → it conversely requires the LLM to supply more candidates (which is exactly the two-way negotiation below)
- **The assessment metric must change too**: do not assess "which dimension it hit" (it has no such resolution), but assess **the recall of the candidate set**—whether the true dimension falls inside the candidate set.
The cost of over-breadth is computable: every candidate must pass an A-2 pre-check, cost ∝ number of candidates, so this is a trade-off between recall and cost, not a question of accuracy

The tension therefore closes: **the LLM can enumerate candidate mappings but cannot guarantee that the mapping is correct; the correctness of the mapping is screened out by the signal layer, not guaranteed by the LLM.**

This also explains why the LLM alone cannot do this job: **the LLM can complete only the enumeration of layer ①; for layers ②③ it has no channel.**

**The LLM will certainly miss items, and it will not know that it has missed them.** This connects to the conclusion of 7.7: **a missing dimension produces no residual.** When judging "can it be driven over" and missing "height", the consequence is not inaccuracy but **a confident error** that goes unnoticed. So the LLM's dimension list can serve only as a **starting point**, not as a complete list. The only way to find a missing item is two-way negotiation:

```
LLM proposes a requirement → the signal layer returns «sufficient / granularity insufficient / dimension missing» → the LLM revises the requirement
```

The "dimension missing" grade must exist explicitly in the protocol. It is not an anomaly but a normal state—the LLM missing items is inevitable, not a bug. This also turns co-reference alignment from one-way into two-way: **the LLM teaches the signal layer what to judge, and the signal layer teaches the LLM what to look at.**

**The six-step pipeline (the confluence of the preceding sections, usable directly as a specification):**

```
① decomposition (word splitting)   zero-semantic, segmentation only, yields candidate words
② LLM proposal                     per word → dimension set + verdict intent + required granularity
③ signal-layer query               look up that object's θ_record: dimension coverage / measurability / granularity sufficiency
④ three-valued return             alignment succeeded / granularity insufficient / dimension missing
⑤ reverse proposal                dimension missing → ask the LLM back for criteria → supplement the requirement (may take several rounds)
⑥ consolidation                   word → (dimension set, granularity, criterion, undecidable intervals) written into the correspondence table
```

Three properties, all exactly those discussed earlier: **it is an instance of inherited exemption from verification + conflict triggering** (② inherits, ③ verifies, ④ triggers ⑤ on inconsistency); **it carries a gap by nature** (the "dimension missing" of ④ is not a failure but an output); **it is rollback-able** (⑥ writes a versioned record, and on being overturned it is demoted rather than deleted).

**A boundary that must be held:** the LLM saying "this verdict involves the elastic response" is not the same as "this verdict should be decided by the elastic response". The former is a requirement, the latter is adjudication. If the LLM decides which dimension to judge by, it is adjudicating indirectly—it will pick the dimension common in the corpus, and that dimension may happen to be unobservable. So:

> **The LLM proposes «what is to be answered»; the signal layer decides «with what it is answered».**

The verdict intent may be given; the choice of dimension must be inferred backwards from the observability of the signal layer. Hold this line, and the whole system will not slide back to "the LLM decides".

**Reconciliation: the LLM raises the question, the signal layer gives the verdict; matching names is only the first layer, and only measurable and separable counts as aligned. And "dimension missing" must be allowed to recur—it is the only channel in this system through which the system can expose its own blind spot. A system that never says "I am missing a dimension" is not complete; it is blind.**

### 7.11 The anchor: the only interface between objective and subjective

All the preceding argumentation can here be compressed into one sentence: **the signal is objective, the definition is subjective, and the subjective must be bound to objective reality, otherwise it is unanchored.**

**"Objective" must be understood in the narrow sense: not dependent on our conventions.** Not error-free, and not complete.

```
the same stretch of acquisition data, under a different set of names, a different classification, a different set of verdict rules, yields an unchanged observation  ⇒  the signal is objective
```

It may be coarse, noisy, missing dimensions—all the limitations acknowledged earlier still hold. Objectivity negates only one thing: **it does not change according to how you define it**.

And the three—names, classification boundaries, verdict rules—are all subjective constructions. So a definition is not "discovered" but "agreed"; and if an agreed thing is not at the same time hung on an observation, it is merely a string.

**The two features of "unanchored" are in fact one and the same thing:**

| Feature | The question asked | Consequence |
| ---- | ------------------- | ----------------- |
| Arbitrariness | would changing this definition produce any difference in observation? | no → it can be changed any way at all |
| Unfalsifiability | is there any observation that could overturn it? | none → saying it is right or wrong conveys no information |

A definition that produces no difference however it is changed is equivalent to no definition. This is the fourth way of stating the same lesion as "absolutisation" in 7.2 and "adjudication right ≠ truth" in 7.6—**this time it falls on the side of definition**.

**Corollary one: subjective definitions may coexist in plurality; the objective signal is one.**

This elevates "many-to-many" from data noise to structure, and also draws its boundary:

- one referent with many anchors (the same reality cut into strata by different observation conditions) → **legitimate**, it is the stratification of definition
- one anchor with many names (the same reality referred to by several words) → **legitimate**, it is the redundancy of naming
- the same name with different material properties under the same configuration → **illegitimate, and not part of many-to-many**—that is **one definition pointing to two realities at once**, an ambiguity of the definition itself, which must be resolved and cannot coexist

This also answers "why do synonyms and homonyms in language not hinder use": because humans by default take them to be anchored on the same set of observations, only cut differently. **Once a homonym truly points to two material properties, the human reaction is also "this word is ambiguous", not "both are right".**

**Corollary two: the binding direction can only be objective → subjective.**

A signal first and a name afterwards is binding; a definition first and a search for a signal afterwards is **taking the subjective for the objective**—which is precisely the path criticised later in §7.4 (repeating the wording, or learning it as a label head).

**It must be distinguished: objective ≠ truth.**

|        | What it states | Guaranteed by |
| ------ | -------------------- | --------------- |
| **Objective** | independent of convention; consistent across observers and definitions | cross-validation (heterogeneous observers) |
| **Truth** | a verdict carrying granularity and gap, not overturnable within that granularity | granularity + gap + overturning conditions |

**Objectivity is a property of the signal; truth is a qualification of the verdict.** Confusing them turns "the observation is objective" into "our output is right"—which is exactly the absolutism that 7.6 blocks.
An objective signal guarantees only that it is qualified to serve as evidence; whether it is qualified enough to serve as a verdict still depends on whether it has stated its granularity and gap clearly.

**A final boundary must be written in stone: there is a class of definitions that is inherently unanchored and should not be forcibly built.**

Particles of tone, emotion, politeness, humour, aesthetics—these are not "anchors not yet built" but **observation dimensions that are not isomorphic**: humans feel emotion through interoception and social feedback, and the machine lacks both (no bodily state, no process shaped by reward and punishment).
Forcibly building an anchor would produce only the worst kind of error: **a false positive that cannot be discovered**, because the missing channel produces no residual.

The correct treatment is division of labour, not forcible construction: such content is handled entirely by the language layer; the signal layer does not intervene, does not veto, does not endorse.
This stands alongside the previous two grades to form a three-way division—**signal-layer adjudication / signal-layer interval-giving / language-layer sole authority**.

### 7.12 The twelve lessons deposited by this part

1. **The definition domain is a debt, not a design item.** Language incurred a debt of boundary when it compressed, and decompression must repay it. It is not something we added to language, so it cannot be bypassed by "a better model"—the debt is still there
2. **Falsifiability is a precondition of corrigibility, not a proof of correctness.** What the adjudication right buys is "can be overturned", not "will not err". Confusing the two produces another absolutism
3. **A category error cannot be made up by precision.** Compute in the wrong domain and however accurately it is computed it is wrong, and the system will not tell you it is wrong. So regime assignment must precede solving
4. **The gap must be statable.** A model that cannot state its gap manifest is not a "partial representation" but "roughly"; the latter's error will not be found, and is therefore more dangerous than low precision
5. **No granularity declaration = unfalsifiable.** The precondition for a coarse-grained truth to hold is that the granularity is explicitly declared and given by the task; the model has no right to choose its granularity, nor to conceal it
6. **Alignment needs three layers, not one.** Matching names completes only the semantic mapping; observability and granularity sufficiency must be verified by the signal layer; an "alignment" that does only the first layer is the most dangerous false alignment
7. **The domain is the product of extraction, not its object.** The domain must therefore carry its own audit material (what was covered, what was missed, how fine); an unauditable domain is equivalent to no domain, and it is more dangerous than none because it looks as if it exists
8. **Redundancy is not waste; it is the cost of upgrading a single observation to a repeatable one.** Repeated observation is for accumulating frequency, not data; discretisation is for converting redundancy into evidence, not compression. Without the step "retain the frequency and the boundary band", the first two steps are money spent for nothing
9. **No signal means no definition domain, because a domain can only be inferred backwards from "seeing it change".** If a quantity produces no distinguishable sensation under any condition, its contribution to the verdict is zero, and hence it "holds everywhere"—**the domain degenerates into the universal set, and the universal set has no boundary**.
   And "not felt" must be split into three types (relative indifference / missing channel / insufficient resolution); the remedy costs of the three differ by an order of magnitude, and merging them into one "don't know" throws away the only next action
10. **The signal is objective, the definition subjective, and the subjective must be bound to objective reality, otherwise it is unanchored.** The narrow sense of objective is "independent of convention", not "error-free". Names, classification boundaries and verdict rules are all conventions; if a convention is not hung on an observation it is arbitrary and unfalsifiable—**a definition that produces no difference however it is changed is equivalent to no definition**.
    The corollary is: definitions may coexist in plurality, reality is one; the binding direction can only be from objective to subjective.
    There is also a class of definitions that is inherently unanchored (emotion, tone, aesthetics); that is a non-isomorphism of observation dimensions, and it should be handed to the language layer rather than forcibly anchored
11. **The root of hallucination is not insufficient knowledge but knowledge without reference.** The learning layer establishes only "input → output"; the definition layer establishes "symbol → some class of observation in the world". The former can be infinitely precise yet cannot be distinguished from error; the latter, however coarse, can be overturned.
    So what is supplied is not the volume of knowledge but **reference**—not making the AI remember more, but giving it, for the first time, something that can be pointed at wrongly
12. **Understanding can be graded, and the grading is the acceptance.** To understand a word = the chain word → human signal → (homomorphism) → AI signal → anchor is complete. By where the chain breaks, four levels (no counterpart / channel but no anchor / anchor but uncalibrated mapping / calibrated and testable), **no skipping levels, demotion allowed, and the kernel must be tabulated separately**.
    This turns "does the AI understand" from a philosophical dispute into a table one can look up, and forces an honest declaration: we promise only to push a batch of high-frequency physical words from levels 0/1 to levels 2/3

---

## Conclusion: the methodology in one sentence

Compress more than twenty rounds of derivation into one executable formula:

> **Borrow the human problem list, not the human solution; turn every stance into a computable criterion; give every mechanism a failure defence; let structure always yield to fact; accept by falsifiable prediction, not by self-consistent narrative.**

The final output of this exploration is not a set of architecture diagrams but **a working path that runs from theoretical diagnosis to engineering experiment, every step of which can be traced and falsified**. The architecture will evolve with sensors and tasks; this path will not.

One addition from Part VI: **capability can grow with more data and compute; grounding cannot.** So the value of this path lies not in how many schemes it overturns but in its pointing out which half must be built separately.

One addition from Part VII, a harder form of the same sentence: **capability can grow; the debt cannot.** The definition domain that language incurred when it compressed cannot be repaid by any model, however large—it can only be measured out again.
This is why the whole path finally converges on a very narrow task: to measure back, dimension by dimension, the layer that was compressed away.

And the word "truth" changes position accordingly: it is no longer an end point waiting to be approached, but **a voucher that must be carried with its labels attached—how fine the granularity, where the gap is, what can overturn it**. Lose the labels and it is merely another word for confidence.

Finally, back to the cornerstone of section O, because it determines why all of this must be done: **language begins with the naming of physical entities, and abstract words are derivatives of physical regularities—so language was never a self-sufficient symbol system; it is a projection layer of the physical world.
To align with it inside a system that does not touch the world is, in principle, impossible; and this is the sole reason why every derivation in this document finally points to "go and measure the physical feature signals first".**

---

*The methodology recorded in this document is drawn from the whole course of the theoretical derivation in "Entropy Anchors and the Mathematical Constitution". Accompanying documents: "The Theory Paper" (epistemology), "Technical Framework v1.0" (engineering specification), "Phase 1_Spatiotemporal Training System v1.0" (the first acceptable module), "Phase 1_Three-Objective Joint Training Algorithm Design v1.0" (the algorithmic implementation layer).*
