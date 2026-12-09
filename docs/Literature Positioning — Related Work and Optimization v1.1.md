# Literature Positioning: Related-Work Comparison and Solution Optimization

**Version**: v1.1
**Positioning**: this paper repeats none of the existing conclusions and does one thing only—it assigns the relevant work of 2025–2026 to the two uses of "argument basis" and "design optimization", and honestly marks the boundary of our novelty.
**Serves**: the Theory Paper, Technical Framework v1.0, Phase-One Specification, Methodology Exploration, and Three-Objective Algorithm Design

---

## 0. Three Uses, Do Not Mix Them

| Use | Function | Risk |
|---|---|---|
| **A Plausibility argument** | Proving this is not an isolated case: several independent entry points are moving in the same direction | Easily degenerates into the empty endorsement "others say so too" |
| **B Deficiency argument** | Proving that existing approaches stop here and that the missing segment is genuinely missing | Easily erects a straw man; the boundary it **claims for itself** must be cited |
| **C Design optimization** | Directly absorbing mature findings to correct our design | Easily mistakes another's domain of applicability for universal truth |

Three disciplines:
1. Class-A citations cite only the "diagnosis", not the "solution"—diagnoses enjoy high consensus, solutions involve trade-offs
2. Class-B citations must use the limitation **it declares itself**, not a target we set up on its behalf
3. Class-C items must state clearly "which item was changed, where the change is, and why"

---

## Part I　Argument Basis A: Independent Consensus at the Diagnostic Level

### A1 The absence of anchoring is the root of hallucination

***From Anchoring Deficiency to Embodied Anchoring: Native-Understanding-Driven Real-World Large Models*** (2026, Zenodo preprint, DOI 10.5281/zenodo.20611661)

Its core claims correspond almost item by item with our diagnosis:

| Its formulation | Our formulation | Corresponding section |
|---|---|---|
| Symbolic level: the foundation of knowledge is built on statistical correlation rather than direct interaction with the real world, which makes hallucination **incurable** | Probabilistic mapping without anchors necessarily hallucinates | Theory paper §1 |
| Geometric level: prioritizing dense 3D reconstruction, systematically ignoring material, affordance, and temporal process | Simulation pulls features toward human categories; the underlying mechanisms differ | Theory paper §2 |
| The two predicaments share the same root: **the absence of anchoring between symbols and the real world** | The anchor is not a data property but a process property | Theory paper §4 |
| The perception layer provides **real-world truth anchors independent of text** | The signal layer is the only place in the whole system that holds the adjudication right (its verdict can be overturned by later observation; it does not "produce truth") | Methodology 7.6 |

**It also independently arrives at an institutional design isomorphic to ours**:

> Dual-engine collaboration, "dividing decision boundaries by domain jurisdiction"; "non-experts may offer advice to experts **but hold no final decision right**".

This is almost exactly our "separation of proposal and adjudication"—the language layer may propose, the signal layer adjudicates.

**Use**: this is the strongest item in class A. It proves that the diagnosis "hallucination is incurable + the anchor must be supplied from the physical side" has already been reached independently.
**Caution**: the paper declares itself a "system challenge paper", not an implementation report, and its core claims await experimental verification. This sentence must be carried along when citing it—otherwise the citation will be accused of overreach.

### A2 Public judgments on the world-model route (LeCun, 2026)

Three directly quotable judgments from public talks:

1. **"Building agentic systems on top of LLMs is a recipe for disaster"**—the reason: if you cannot predict the consequences of your own actions, you cannot plan a sequence of actions
2. **The sample-efficiency gap**: a 17-year-old learns to drive in about 10 hours; autonomous driving, with millions of hours of training data, still has not reached L5
3. **The criterion**: "if you throw a ball into the air and it suddenly stops or disappears, you sense something is wrong"—this is the existence test for a world model

**Use**: supports the necessity of the theory paper's "difference anchoring vs. probabilistic mapping", and the design motivation for "causal admission / consequence declaration" in phase two. Item 2 is especially useful—it turns "sample efficiency" from an engineering complaint into an architectural criterion.

### A3 The neuro-symbolic field's public admission of its own defect

**The NeSy 2026 survey** (Rani, Mishra, Thakker, *Information Systems Frontiers*) states explicitly in its consensus section:

> **"Reasoning shortcuts are a serious challenge facing NeSy systems; merely satisfying constraints is not equivalent to learning the correct semantics."**

**Use**: this is the most valuable item in class B—it is not a target we set up, but a judgment the field itself wrote into its survey consensus. It amounts to official confirmation: **"compliant error" is a real, unsolved difficulty.**

### A4 The quantified boundary of attention (Context Rot)

Several 2026 work reports: the longer the context, the worse the reasoning; the mechanism is described as "attention budget dilution" and "zero-sum attention"—adding more tokens monotonically increases representational noise, and a key sentence becomes statistically negligible in the face of a large number of distractor tokens.

**Use**: this is independent empirical evidence for N×M ≤ B and for "long-context dilution". Our formula is no longer a derivation but something with observational support.

### A5 LLMs have no internal spatial model (the SpatialText 2026 benchmark)

Systematic spatial hallucination; as spatial task complexity rises, performance drops by 42%–80% (star and mixed topologies are worst; chain topologies are relatively stable).

**Use**: directly supports the necessity of "building spatial sense from scratch" in phase one. It also gives a concrete design hint: **LLMs can handle chain relations but collapse when multiple relations converge on the same central object**—which is exactly the problem "joint localization (CSP)" is meant to solve.

### A6 Uncertainty must be split into two classes (NeurIPS 2026)

Using a two-level ensemble plus the law of total covariance, confidence is exactly decomposed into two components:

| Component | Meaning | Action to take |
|---|---|---|
| **AU (prompt ambiguity)** | The question itself is not stated clearly | **Clarify** |
| **EU (knowledge gap)** | The model genuinely does not know | Retrieve or abstain |

**Use**: this is an independent verification of our "two classes of uncertainty", and it supplies the decomposition method (we need not invent one). The more important correspondence is: **AU → ask back, EU → undecidable / retrieve**—exactly the handling ladder this programme defines.

### A7 The abstention signal cannot be obtained from the model's own mouth (TAPS)

Key finding: when compared at matched coverage, the improvement brought by "abstention training" **comes mainly from better answering ability**, while discriminative power barely changes; once a strong external confidence estimator is attached, the two routes have almost equal discriminative power. An incidental conclusion: **accuracy training often weakens the model's own confidence signal.**

**Use**: directly supports "the language layer does not adjudicate; abstention is decided by an external criterion". This item is harder than our original claim—it does not say "LLM self-reports are unreliable" but "**the discriminative power of the self-report is itself insufficient**".

### A8 How much rule-driven saves over probabilistic generation (a cognitive-architecture comparison study)

A 2026 comparison table gives the quantification: a hybrid type (cognitive architecture + LLM) relative to a pure LLM agent **reduces resource consumption by more than 70%**, while its behavior is predictable and its decisions traceable.

**Use**: supports the economic claim of "near-zero baseline compute + conflict-pulsed compute" and supplies a quotable order of magnitude.

---

## Part II　Deficiency Argument B: The Defects of Existing Methods and Our Advantages

The use of this part is: **to prove that we are not duplicating labor but filling the last segment.** Every citation uses the boundary it declares itself.

### 2.1 Where six routes stop (quick overview)

| Route | Representative | What it achieved | **Where it stops** | The segment we fill |
|---|---|---|---|---|
| **Cognitive architecture** | SOAR / ACT-R (1980s–present) | Rule base + impasse + chunking + layered memory, white-box and traceable | **Rules are hand-written symbolic rules; there is no "word → signal domain" binding** | Domain binding (a word's definition domain is placed into signal space) |
| **Neuro-symbolic** | The four NeSy modes; Cheng, AAAI 2026 | NL → symbolic language → symbolic reasoning | **Symbols are formal logic (first-order logic / SAT), not domains of physical signals** | The basis of verdict moves from text to the world |
| **World model** | The JEPA route; physical AI | Can predict state evolution from observations | **Can predict, cannot execute rules with condition domains** | Rule calculus (conditions satisfied → conclusion) |
| **Abstention research** | TAPS / CIC / geometric calibration | Statistically controllable "saying less" | **Estimates uncertainty inside the LLM without changing the basis of verdict** | The verdict is moved to the signal layer |
| **Embodied anchoring** | The 2026 preprint above | Perception supplies truth anchors + dual-engine jurisdiction | **Does not define "word → domain binding, boundary, veto"** | The concrete structure of word-level grounding |
| **Symbol grounding** | The tradition from Harnad 1990 onward | States explicitly that symbols must be grounded | **Mostly stops at philosophy and robot demonstrations, not reaching vocabulary engineering** | An exhaustible vocabulary-engineering path |

**The most persuasive sentence in this part**:

> Every route has gone deep on its own side, but all of them lack the same segment—**the computable intermediate structure of "which stretch of signal a word covers, and where it stops"**. Cognitive architectures lack it (rules are given by humans), NeSy lacks it (symbols are logic, not signal), embodied anchoring lacks it (there is a memory store but no word boundaries), abstention research lacks it (it tunes confidence without changing the basis).

### 2.2 Defects item by item

Labeling rule: **[self-stated]** = admitted by the literature itself; **[diagnosis]** = pointed out by us.

#### ① Cognitive architectures (SOAR / ACT-R, 1980s–present)

| Defect | Label | Consequence |
|---|---|---|
| **Knowledge-acquisition bottleneck** | [self-stated] classic difficulty | Rules are written by humans—incompletely, incorrectly, and endlessly; the number of definition domains grows exponentially, so manual coverage is impossible |
| **Weak generalization**: it covers only scenarios inside the preset rules | [self-stated] | Outside the rules it can only enter impasse search or fail outright |
| **No language layer**: it cannot ingest open-domain natural language | [diagnosis] | It requires prior manual formalization, which amounts to requiring humans to speak in rules first |
| **Most fundamentally: the symbols in the rules are not grounded** | [diagnosis] | At execution it can only perform **symbol matching**—"overload" is merely a word, not a signal domain. **This is the structural cause of "compliant error"** |
| Early versions of chunking learned too narrowly (recording only literal traces) | [self-stated] | Already corrected by EBBS/DIGU—which shows precisely that "how to encapsulate generally" is a real problem |

**This item is the most worth stating**: cognitive architectures do not lack mechanisms (impasse, chunking, layered memory are all present); **what they lack is the referent at the symbol end**. That is why for forty years their strongest scenario has always been the closed domain in which "a human has already formalized the problem".

#### ② Neuro-symbolic (NeSy / Cheng's two-stage framework)

| Defect | Label | Consequence |
|---|---|---|
| **The bottleneck is displaced, not eliminated**: the difficulty moves from "reasoning" to "NL → symbolic language translation" | [self-stated] Cheng lists translation refinement as future work | If the translation is wrong, all subsequent rigorous reasoning is also wrong—**the error lies at the most upstream point and is undetectable** |
| **The symbolic-language selection problem**: different problems need different formal languages, requiring adaptive selection | [self-stated] | This is itself an open problem; a wrong choice makes reasoning fail |
| **Reasoning shortcuts**: satisfying constraints ≠ learning correct semantics | [self-stated] written into the survey consensus | Superficially compliant, substantively wrong |
| **One layer of mapping between symbols and physical quantities remains undone** | [diagnosis] | The correspondence between the predicate "overload(x)" and sensor readings is not the business of formal logic |
| **The mainstream direction is end-to-end differentiability** | [self-stated] | Trading for performance and interpretability—which is precisely the price we refuse to pay |

#### ③ World models / physical AI (the JEPA route)

| Defect | Label | Consequence |
|---|---|---|
| **Can predict, cannot execute conditional rules** | [diagnosis] | It can say "if this, the ball will do that", but not "if overloaded and temperature rise > 2°C/min, then reduce speed"—it lacks a rule-calculus layer |
| **Representation black box** | [diagnosis] | Internal states are unauditable; it cannot answer "why did you judge it this way" |
| **Extremely high training cost**: it needs massive video and interaction | [self-stated] LeCun admits it has not yet been successfully realized | The sample-efficiency advantage is still a claim, not a verified fact |
| **No abstain** | [diagnosis] | It cannot say "I have never modeled this situation" |

#### ④ Abstention / uncertainty research (TAPS / CIC / geometric calibration)

| Defect | Label | Consequence |
|---|---|---|
| **It tunes only "how much to say", not "whether what is said is right"** | [diagnosis] | What is optimized is the coverage–risk trade-off; the basis of verdict is unchanged. It says less, but what it does say is still the same probabilistic mapping |
| **Uncertainty estimation is still heuristic** | [self-stated] "Entropy alone is insufficient" (2026) | Entropy and semantic entropy are only ranking signals, not the cause of error |
| **Conformal guarantees rely on the exchangeability assumption** | [self-stated] AR-NECP exists to patch this | The guarantee fails under distribution shift and needs additional machinery |
| **It controls average risk but cannot localize individual errors** | [diagnosis] | It can say "the error rate of accepted answers ≤ α", but not "why this one is wrong" |

#### ⑤ The embodied-anchoring preprint (2026)

| Defect | Label | Consequence |
|---|---|---|
| Not implemented; claims await verification | [self-stated] explicitly declared | It is a system challenge paper and cannot be treated as empirical evidence |
| **Relies on a centralized rigid multi-camera rig** | [diagnosis] | Strong hardware constraints, high cost, inflexible deployment; our route can start with monocular + IMU |
| **Stops at perception and execution; word-level grounding is undefined** | [diagnosis] | It has truth anchors and a physical memory store, but not the layer "word → domain → boundary → veto" |

#### ⑥ The LLM / agent route

| Defect | Label | Consequence |
|---|---|---|
| **No abstain channel at the architectural level** | [diagnosis] | Any input produces a distribution and always "hits"; it is not unwilling to say "I don't understand"—the signal does not exist internally |
| **Context Rot** | [self-stated] several 2026 measurements | The longer the context, the worse it gets, and hallucinations become more frequent |
| **Spatial hallucination** | [self-stated] SpatialText 2026 | As spatial complexity rises, performance drops 42%–80% |
| **Cannot predict action consequences** | [self-stated] LeCun | "Building agentic systems on LLMs is a recipe for disaster" |

---

### 2.3 Our advantages: item-by-item correspondence, with costs marked alongside

**Advantages must be stated together with their costs**; otherwise it is propaganda, not argument.

| Competitor's defect | Our corresponding advantage | **Cost** |
|---|---|---|
| Cognitive architecture: rules are human-written symbols with no grounding | **Word → domain binding**: the words in rules automatically acquire signal domains, and execution performs domain determination rather than symbol matching | Paired corpora are needed to build the table; the cost of building it cannot be circumvented by text |
| Cognitive architecture: no language layer; requires prior manual formalization | **The language layer performs decomposition (word splitting) + slot filling** and can ingest open natural-language input | It covers only words already grounded; anything outside goes on the to-be-grounded list |
| NeSy: the bottleneck is NL → logic translation | **Skip formal logic**: symbols bind directly to signal domains, with no logic-language relay | Loss of formal proof capability (no theorem proving, no full formal verification) |
| NeSy: reasoning shortcuts | **Veto boundary + three-valued localization**: stating explicitly "which dimensions this word does not govern" | Boundaries must be set by humans and will be drawn wrongly; a wrong boundary must be detectable (via domain–graph conflict) |
| World model: can predict but cannot execute rules | **Rule-calculus layer**: condition domain + four gates + consequence declaration | The rule function bodies still have to be written by humans |
| World model: representation black box | **Domain + boundary + provenance**, every step traceable | Weaker expressive power than continuous representations (especially for "hard to articulate but feels wrong") |
| Abstention research: tunes confidence only, does not change the basis | **The basis of verdict can switch layers** (to the signal layer), not merely say less | Narrow coverage; frequent "undecidable" during cold start |
| Abstention research: cannot localize individual errors | **All four failure modes are localizable**: retrieval miss / condition mismatch / the rule itself is wrong / calculus error | Requires version management of rules and domains; substantial engineering effort |
| Embodied anchoring: depends on rigid multi-camera hardware | **Independent of specific hardware**; starts with monocular + IMU and can add heterogeneous sensing | Spatial precision below that of a rigid multi-camera rig |
| Embodied anchoring: word-level grounding undefined | **Provides the concrete structure of vocabulary engineering**: domain + boundary + veto dimensions + three-state localization | This is the heaviest workload in the whole programme and also the emptiest point of originality |
| LLM: no abstain channel | **Three-state localization** (grounded and localized / grounded but not localized / ungrounded) | One must tolerate a large amount of "undecidable" early on |

**Our position in one sentence**:

> We are not stronger than any route on its home ground; our advantage lies in exactly one place—**their symbols are not connected to the world, and ours are**. Every other advantage (auditable, localizable, falsifiable, compute-saving) is a derivative of this one point.

And this also means: **if domain binding is done badly, we are a regression relative to every single route.** This is the sentence in this paper most worth remembering.

### 2.4 A reverse self-check: under what conditions our advantage disappears

| Condition | Consequence |
|---|---|
| Paired corpora cannot be built | Domains are built inaccurately, degenerating into "manual symbolic rules" (= the defect of SOAR) |
| Domains drawn too wide | The verdict degenerates into literal matching, and "compliant error" recurs |
| Domains drawn too narrow | Frequent "undecidable"; practicality collapses (excessive veto) |
| Rule function bodies written wrongly | The calculus is exact and the conclusion wrong—more dangerous than an LLM (an error carrying complete justification) |
| Binary verdicts only | Brittle under noisy regimes (SATURN has already demonstrated this: a +10.5 point gap) |
| Chunking learned badly | The rule base only grows thicker, not faster, and retrieval cost crushes real-time performance |

**These six items are our own programme's failure surface** and must be written into the risk register at project inception—they are isomorphic to the competitors' defects, only located differently.

### 2.5 Reverse check: by pipeline layer, who is occupying which layer

Section 2.1 is ordered by **line of research** (where each line stops). This section is ordered by **pipeline layer** (whether anyone is in each link of the chain). The two do not repeat each other, and the latter is the stricter test: **a line may stop, a layer may not be empty.** If a layer is already occupied, saying "we propose" is simply an admission that we have not read the work.

| Layer | What this layer has to do | Occupancy | Representative work | How far it got |
|---|---|---|---|---|
| **L1 signal → θ** | Estimate conditional response parameters from observation | **Occupied** | AP-SysID (Dec 2026) and the surrounding physical-parameter-estimation / differentiable-simulation lines | Estimates friction and planar centre of mass from interaction history and projects them onto a feasible assembly domain. **But the consumer is manipulation accuracy, not semantics** |
| **L2 θ → identity** | Judge identity by physical response rather than appearance | **Occupied, and named** | **AP-SysID**: explicitly proposes *physical ambiguity*—identical observations correspond to different hidden physical identities—and ships VIP-Bench (paired visually identical / physically different conditions) | Stops at four mechanical scalars (mass, friction, CoM x/y). **No category, no word, no veto** |
| **L3 time sense** | Make time a testable training objective | **Partly occupied; no equivalent objective found** | Work encoding physical time into attention and representations; time as "a basic component of visual representation" has been demonstrated | Used for control and retrieval. **This row's judgement needs continuous re-checking** and should not be written as settled |
| **L4 θ → a word's definition domain** | Turn θ back into "the boundary within which this word holds", computable and falsifiable | **Empty** | Closest is NS-CL's concept triple `c = ⟨parameter, program, neural-nets⟩` | **Grounding is by cosine similarity**—precisely the probabilistic alignment we oppose, not a definition domain |
| **L5 rule adjudication** | The signal layer holds adjudicating authority; three values; "undecidable" carries a gap list | **Not aligned** | Abstention and uncertainty research already has statistical guarantees (CIC conformal calibration, AU/EU split, geometric calibration) | All of it "tunes confidence", or stops in requirements engineering and the text domain. **The perceptual domain has no external protocol for "undecidable + gap list"** |
| **L6 group consensus** | No voting; combine by reliability certification; abstention allowed; does not converge to a single model | **Closest** | **Federated Verdict Fusion** (Zenodo 20707586) | Already achieves "withhold when no sensor can vouch", and demonstrates empirically that majority voting certifies a unanimous-but-wrong case as correct. **But it still has to synthesise one answer**, whereas we keep the disagreement and let the domain of applicability grow |
| **L7 institution** | The language layer holds proposal power only; adjudicating authority sits on the perceptual side | **Absent, and pointed the other way** | Existing neuro-symbolic and CoALA-style architectures | All of them have the symbolic layer adjudicate and the LLM generate. **The direction is exactly reversed—no public work found that gives adjudicating authority to the perceptual side** |

**Only three gaps remain:**

1. **θ → a word's definition domain**: turning physical parameters back into "the boundary within which this word holds"—computable and falsifiable, not proximity in an embedding space
2. **Adjudicating authority on the signal layer, with a three-valued external protocol**: "undecidable" must be handed out together with **the gap list** and **the boundary distance**, not as a low confidence score
3. **Group consensus that does not converge to a single model**: laws unchanged, **the domain of applicability grows**; agreement is not a pass, disagreement is not a failure

All three are narrow. And precisely because they are narrow, they are easy for someone to "pick up in passing"—so their premise must be stated first: **admit that the first four layers are occupied, and occupied earlier than by us.**

---

## Part III　Design Optimization C: Eight Items That Can Be Absorbed Directly

Format for each item: **its conclusion → what we originally did → after correction**

### C1 Soft logic beats hard binary (SATURN, +10.5 percentage points) ★ most important

- **Conclusion**: within one framework, three execution modes were compared—hard geometry (NumPy), binary symbols (thresholded to 0/1), and soft logic (retaining the uncertainty gradient). **Soft logic is 10.5 percentage points above binary symbols.**
- **What we originally did**: the verdict was "the output of a discrete function", easily collapsing into pure binary.
- **Correction**: **a discrete function must be a "soft verdict with confidence"**; binarization happens only when a conclusion must be reported (three-valued verdict + distance to boundary). This explains why "undecidable" must carry a distance to boundary—it is the readable projection of a soft verdict.
- **Lands in**: Methodology 6.6 (output protocol: three-valued verdict + distance to boundary), 7.8 (granularity and decision equivalence class); Technical Framework 5.4 (construction annotation and tension signal).

### C2 Abstention needs a statistical guarantee (CIC / conformal prediction)

- **Conclusion**: passing an arbitrary uncertainty score through conformal calibration yields a finite-sample, high-probability guarantee that "the error rate of accepted answers ≤ α"; the threshold is adjustable with coverage.
- **What we originally did**: three-valued verdict + distance to boundary, entirely qualitative.
- **Correction**: introduce conformal calibration as an **external statistical layer**—our "boundary sharpness" changes from a qualitative description into "coverage under risk α".
- **Lands in**: the verdict layer of the technical framework; the phase-one acceptance metrics.

### C3 Out-of-domain detection can be very cheap (geometrically calibrated abstention)

- **Conclusion**: an LLM projects the embeddings of familiar data into a narrow cone in a high-dimensional space; the more unfamiliar the query, the further it deviates from the cone. Measuring the alignment degree suffices to decide "whether it is outside the specialized domain".
- **What we originally did**: computed per domain via "membership / distance to boundary".
- **Correction**: add a **global out-of-domain detection** (deviation from the embedding cone) that first roughly decides "wholly unfamiliar" and then performs per-domain fine judgment. Its cost is far below per-domain computation, and it catches the case where "no domain is hit at all".
- **Lands in**: the impression retrieval layer (preliminary coarse screening).

### C4 The uncertainty split need not be invented by us (AU/EU, law of total covariance)

- **Conclusion**: inner stochastic decoding + outer meaning-preserving semantic perturbation, with the law of total covariance exactly separating AU and EU; only black-box sampling is required.
- **What we did**: distinguished "ambiguity" from "gap" by semantic intuition.
- **Correction**: borrow this decomposition directly, upgrading the routing between "ask back vs undecidable" from a heuristic to a computable quantity.
- **Lands in**: the context assembly layer + the routing criterion.

### C5 How chunking generalizes instead of memorizing (EBBS / DIGU in SOAR 9)

- **Conclusion**: early chunking recorded only the literal working-memory traces in substates, so the learned rules were too narrow; EBBS instead builds behavior traces from rule instantiation, recording "what matched + why it matched", and uses distributed identity graph unification (DIGU) to decide whether elements in different instances refer to the same underlying object.
- **What we did**: said only "frequent combinations are encapsulated into new rules", without saying how to encapsulate.
- **Correction**: at encapsulation time one must record **the chain of rule instances that supports the conclusion** (not the final conclusion), and use identity unification to judge cross-instance identity—otherwise chunking learns "combinations of surface features" rather than "causally relevant condition combinations".
- **Lands in**: the chunking mechanism of the rule base (an unwritten section; must be added).

### C6 Rules and representations can be bidirectional (RbJEPA / RiJEPA)

- **Conclusion**: both directions hold—**distilling** symbolic rules into representations (RbJEPA), or **injecting** rules into representation training as a **structured inductive bias** (RiJEPA); there is also "continuous rule manifold learning", which models rule validity with an energy function and supports generative discovery of new rules.
- **What we did**: considered only "rules acting on representations" (one-directional).
- **Correction**: add a reverse channel—**already verified rules can in turn constrain representation learning** (as an inductive bias). This can markedly improve sample efficiency and does not violate the separation of the two systems (constraint ≠ verdict).
- **Lands in**: the phase-one training objective (a physical-constraint residual already exists in embryonic form and can be extended into rule injection).

### C7 Coordinates for positioning among the four modes (NeSy 2026 survey)

| Mode | Do we adopt it |
|---|---|
| Sequential cascade (neural → symbolic deterministic execution) | **Adopted** (decomposition → calculus) |
| Symbolic-constraint generation (the symbolic layer constrains the generation space) | **Adopted** (the three gates of the rule engine) |
| Symbols as tools (a solver used as a tool) | Partially adopted (the rule calculus is the solver) |
| Parallel negotiation (each side reasons separately, then the results are fused) | **Explicitly excluded**—it would mix the two systems and compress convention into statistics |

**Use**: this is the shortest way to position our programme for outside readers—**we choose "sequential cascade + symbolic-constraint generation" and reject "parallel negotiation".**

### C8 The empirical magnitude of the attention budget (Context Rot)

- **Conclusion**: as context grows from 4K to 128K and even to the million level, hallucination sometimes becomes more frequent; the mechanism is budget dilution + zero-sum attention.
- **Correction**: our N×M ≤ B is no longer a theoretical derivation; measured degradation curves can be cited as grounds for "why we do not pursue longer context". It also supports the necessity of "impression indexing"—**not to let the model see more, but to let it see less**.

---

## Part IV　One Positioning Map

Our six layers compared layer by layer with mainstream routes:

| Our layer | Closest existing work | Difference |
|---|---|---|
| Perception layer (single-dimension pipeline + differential encoding) | Event cameras / neuromorphic sensing / active perception | We add "a per-dimension independent pipeline + a three-piece contract" |
| Spatiotemporal representation (equivariance + temporal signature) | JEPA / physical AI / 3D equivariant networks | We require "joint spatiotemporal identity" rather than space alone |
| Impression layer (index + chunk) | **SOAR chunking / case-based reasoning (CBR)** | We add "a selectivity metric + dirty-index detection + spatial externalization" |
| Word → domain binding (vocabulary engineering) | The semantic grounding tradition (from Harnad onward) | **This segment is the emptiest—our main point of originality** |
| Rule calculus (condition domain + four gates) | NeSy sequential cascade / LLM+P / production systems | We add "a grounding gate + consequence declaration + control rules that do not recurse" |
| Language layer (decomposition + slot filling + formulation) | LLM / CoALA / cognitive-architecture+LLM hybrids | We strictly forbid it to adjudicate |

**Concluding sentence**: five of the six layers have mature counterparts, and the blank concentrates in the **"word → domain binding"** segment; there are two further blanks **that are not in the algorithm layer**—who holds adjudicating authority, and whether consensus must converge (see 2.5). The first is the opportunity; the latter two are institutional choices. **All the risk sits on the "word → domain binding" side**, because it requires paired corpora, cross-regime coverage, and human participation in naming.

---

## Part V　Three Boundaries That Must Be Acknowledged

### 5.1 The skeleton is not new; it has a forty-year tradition

SOAR's "impasse—substate search—chunking" mechanism is fully isomorphic to our "conflict-triggered derivation → encapsulate as a rule on success":

| What we say | What SOAR calls it |
|---|---|
| Derivation is also a rule; execute when conditions are met | Impasse triggers a substate |
| Chunking: many steps compressed into one | Chunking |
| An expert is fast because there are fewer steps | The power law of skill automatization |
| Separation of control rules and object rules | Search-control knowledge (ROSK) |
| Meta-rules cannot recurse | Impasse-type constraints |
| Impression retrieval | Working memory + production matching |

**Our value must therefore be positioned as "connecting the grounding end to physical signals", not as "inventing a rule base + chunking".** This is a fact that cannot be evaded; evading it will be hit in one blow at review.

### 5.2 There is one independent work that almost collides with ours

The 2026 preprint mentioned above agrees closely with us on the diagnosis, the three-layer architecture, dual-engine jurisdiction, and the separation of proposal and adjudication. The difference is the entry point: **it is on the hardware side (a rigid multi-camera rig + a witness state machine), while we are on the algorithm side (domain binding + rule calculus).**

**This is not a bad thing**—two independent entry points pointing at the same conclusion is the strongest evidence that the direction is right. But it means: **novelty cannot rest on "the idea"; it can rest only on "depth of implementation + quality of verification".**

**There is a second, different kind of proximity**: AP-SysID does not collide at the institutional layer but at **L2 (physical response as identity criterion)**. It explicitly proposes "same observation, different hidden physical identity" and builds a paired benchmark for exactly that. In other words, **both ends of our programme already have neighbours**—the institutional end has the embodied-anchoring preprint, the parameter end has AP-SysID—**and the middle segment (θ → a word's definition domain) is still empty.** This arrangement works in our favour: it narrows the scope sharply, and raises the value of that segment just as sharply.

### 5.3 Almost nothing is original at the component level

Rule bases, chunking, impasse, indexing, event streams, abstention, soft logic, conformal calibration, equivariant representations, causal discovery, object-centric representation, physical parameter estimation, group verdict fusion—**all have mature work**.

**Only three places come close to originality** (see 2.5):

> 1. **Making "a word's definition domain" into a computable, verifiable representation in signal space** (a prototype set + veto boundary + three-state localization), and letting rules act directly on that representation;
> 2. **Putting adjudicating authority on the perceptual side, and making "undecidable" an external protocol that carries a gap list**;
> 3. **Group consensus that does not converge to a single model**—laws unchanged, the domain of applicability grows.

The first is a genuine blank, and **the hardest** (it requires paired corpora, cross-regime coverage, and human participation in naming). The second is an institutional choice that needs no new algorithm, but it requires **holding the line against "making the LLM say less will degrade the experience".** The third is the easiest to misread as "not engineering enough", because what it delivers is **a register of disagreements**, not **a unified answer**.

### 5.4 The project narrative must change its wording

This section is a discipline, not a suggestion.

**Do not say**: "We propose to identify objects by conditional response functions." AP-SysID has already completed the first half of that, and cleanly (four scalars, feasible-assembly projection, weights frozen at deployment, a paired benchmark). Writing that sentence invites the reviewer's first reaction—"the authors have not read the 2026 work"—and the whole argument depreciates with it.

**Say instead**:

> Physical parameter estimation already has several mature routes. **Within the scope of this survey, no one treats θ as a word's definition domain, and no one gives adjudicating authority to the signal layer.**

The difference is not who estimates more accurately; it is **what the estimated θ is then used for**: they hand it to a planner as state, we turn it back into "under what conditions this word holds, and where it fails". The former improves control; the latter produces reference.

---

## Part VI　Three Recommended Actions

### Action one: absorb three tools immediately (zero cost, pure benefit)

| Tool | Source | Benefit |
|---|---|---|
| Conformal calibration | CIC / AR-NECP | The three-valued verdict gains a statistical guarantee; acceptance becomes quantifiable |
| Soft logic instead of hard binary | SATURN | Robustness under noise on the order of +10.5 points |
| AU/EU decomposition | NeurIPS 2026 | The routing criterion changes from heuristic to computable |

### Action two: change one design decision (has a cost, must be changed)

**A discrete function must not be made purely binary.** Change it to "soft verdict → three-valued projection". This increases implementation complexity (confidence propagation must be maintained), but not changing it makes the system brittle under noisy regimes.

### Action three: run one controlled experiment (the only experiment that can prove domain binding useful)

**3a primary: compare two grounding methods on an existing paired benchmark** (lowest cost; samples and ground truth already exist)

The VIP-Bench shipped with AP-SysID constructs exactly the samples we most need: **visually identical, physically different** (the same T-shaped block, counterweight visible vs hidden). It was built for manipulation, but converting it into a **classification task** costs almost nothing:

```
Data     : VIP-Bench paired samples (T-Vis / T-Hid), same shape, different counterweight
Task     : decide "are these two the same kind?" — i.e. "does one handling policy apply to both?"
Control  : cosine grounding — kind membership decided by embedding proximity (the NS-CL approach)
Treatment: θ-domain grounding — kind membership decided by θ's domain of applicability and boundary distance
Metric   : the incidence of "compliant error"
           judged same kind → the rule executes as written → but the physical response differs → wrong result
```

**Why this metric is decisive**: it does not measure accuracy, it measures whether the error is *compliant*. Cosine grounding must score high here—the two objects' embeddings nearly coincide (same appearance), so it confidently judges them the same kind, and the rule then runs all the way to the end. **The error is entirely compliant and entirely undetectable.**

**Criterion**: if the treatment's compliant-error rate is significantly lower than the control's, domain binding has value; if not, the value of the whole "vocabulary engineering" effort must be reassessed. This is the only experiment in the programme that can settle the question in one blow, and it should be scheduled first, because it requires nothing to be built beforehand.

**3b secondary: pure symbolic rules vs domain binding** (must be built, but a cleaner contrast)

```
Control group: a SOAR-style pure symbolic rule system (rules written by hand, no domain binding)
Experimental group: the same rules + domain binding (word → signal domain + boundary + veto)
Task: rule execution under the same batch of regimes
Metric: the same incidence rate of "compliant error"
```

3a tests the **grounding method** (embedding proximity vs definition domain); 3b tests the **presence of domain binding**. They ask different questions and cannot substitute for each other: 3a is cheap and can start now; 3b is expensive, but only it answers how much difference it makes for a rule engine to be wired to the signal layer.

---

## Appendix: Bibliography

**Diagnosis and architectural claims**
1. *From Anchoring Deficiency to Embodied Anchoring: Native-Understanding-Driven Real-World Large Models*, 2026, Zenodo preprint, DOI 10.5281/zenodo.20611661 (self-declared as a system challenge paper)
2. LeCun, Y., public talk, 2026 (the end of the LLM revolution / Physical AI / world models)
3. Rani, M., Mishra, B.K., Thakker, D., *Neurosymbolic Large Language Models: A Survey of Symbolic Integration, Reasoning and Explainability*, Information Systems Frontiers, 2026

**Neuro-symbolic**
4. Cheng, F., *Empowering LLMs with Symbolic Representation and Reasoning*, AAAI 40(48): 41040–41041, 2026
5. Taxonomy of the four neuro-symbolic coupling modes (a survey based on 178 papers, 2026)
6. DeepProbLog (Manhaeve et al.); Logic Tensor Networks (Badreddine et al.); Scallop—the probabilistic / differentiable-logic route
7. Huang & Raza, *Neuro-Symbolic JEPA* (RbJEPA / RiJEPA / continuous rule manifold), 2026

**Cognitive architectures**
8. Laird, J.E., Newell, A., Rosenbloom, P.S., *SOAR: An architecture for general intelligence*, Artificial Intelligence, 1987
9. Anderson, J.R. et al., *An Integrated Theory of the Mind*, Psychological Review, 2004 (ACT-R)
10. Sumers, T. et al., *Cognitive Architectures for Language Agents* (CoALA), arXiv, 2023
11. Kotseruba, I. & Tsotsos, J.K., *A Review of 40 Years of Cognitive Architecture Research*, Artificial Intelligence Review, 2020 (84 architectures)

**Uncertainty and abstention**
12. TAPS, arXiv:2610.16318 (abstention decisions delegated to an out-of-model confidence estimator)
13. AU/EU decomposition, arXiv:2611.18453, NeurIPS 2026
14. CIC, arXiv:2607.04430 (conformally calibrated abstention with finite-sample guarantees)
15. Geometrically calibrated conformal abstention, arXiv:2604.27914 (embedding-cone deviation detection)
16. Phillips et al., *Entropy Alone is Insufficient for Safe Selective Prediction*, arXiv:2603.21172, 2026
17. Kuhn et al., semantic entropy, 2023; Farquhar et al., Nature, 2024

**Space and perception**
18. SATURN, multi-view symbolic spatial reasoning (soft logic vs binary symbols, +10.5 points)
19. The SpatialText 2026 benchmark (LLM spatial hallucination, performance drop 42%–80%)
20. Context Rot (performance degradation with long context, attention budget dilution)

**Foundations in cognitive science (cited earlier)**
21. Harnad, S., *The Symbol Grounding Problem*, Physica D, 1990
22. Yu, A. & Dayan, P., *Uncertainty, Neuromodulation and Attention*, Neuron, 2005 (the two classes of uncertainty, ACh/NE)
23. Ernst, M.O. & Banks, M.S., *Humans integrate visual and haptic information in a statistically optimal fashion*, Nature, 2002

**Pipeline-layer check (cited in 2.5)**
24. Chen, W., Chen, Y., Cai, T., Pu, T., Liu, Y., Lin, L., *Same Look, Different Physics: Active Online Physical Identification for Precise Manipulation*, arXiv:2612.07122 [cs.RO], 2026. Proposes the concept of **physical ambiguity**; estimates friction and planar centre of mass and outputs a four-scalar physical state (`[m, μ*, c_x*, c_y*]`); feasible-assembly projection; estimator weights frozen during deployment; ships **VIP-Bench** (Visually Identical objects with different Physics, paired T-Vis / T-Hid conditions); code at https://hcplab-sysu.github.io/AP-SysID
25. *Knowing When to Trust a Fused Answer — Federated Verdict Fusion: Combining Heterogeneous Sensors by Their Reliability, Not Their Votes*, Zenodo, DOI 10.5281/zenodo.20707586, 2026. Each sensor carries its own epistemic supervision layer; fusion does not vote but **counts grounded reliability certifications**; abstains when no sensor can vouch; demonstrates empirically that majority voting treats a unanimous-but-wrong case as correct; concludes that what distinguishes a trustworthy sensor is **reliable coverage**, not certified accuracy
26. Mao, J., Tenenbaum, J.B., Wu, J., *Building Intelligent Agents with Neuro-Symbolic Concepts*, Communications of the ACM 69(2): 69–79, 2026 (DOI 10.1145/3715316; arXiv:2505.06191). Concepts formalised as `c = ⟨parameter, program, neural-nets⟩`, supporting composition, continual learning and zero-shot transfer; **grounding is implemented by cosine similarity over embeddings**

---

*This paper only assigns and positions; it does not restate conclusions. All class-B citations use the limitations the sources state themselves, and no target has been set up on their behalf. All class-C revisions are annotated with where they land.*
