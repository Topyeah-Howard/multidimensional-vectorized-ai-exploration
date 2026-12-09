# Phase 1: Three-Objective Joint Training Algorithm Design v1.0

## — Spatial Sense / Temporal Sense / Object Recognition: An Implementable Algorithm Specification

**(This document is the algorithm realisation layer of `Phase1_Spatiotemporal_Training_Engineering_Spec_v1.0`. The specification document states *what must exist*; this document states *how it is actually computed*. All symbols follow the specification document.)**

---

## 0. Algorithm Overview

```
Three input channels (strictly time-aligned)
  V: {v_t}, v_t ∈ R^{H×W×3}          visual frames
  I: {i_t}, i_t ∈ R^6                 acceleration (3) + angular velocity (3)
  τ: {τ_t}, Δτ_t = τ_t − τ_{t−1}      timestamps (**take scalar parameters and discrete events; no continuous differential regression**)

      ↓ ① encoder (dimension-agnostic tokenization)

  unified token sequence X ∈ R^{N×d} (with modality / provenance / resolution embeddings)

      ↓ ② backbone (factorized spatiotemporal self-attention)

  spatiotemporal representation Z ∈ R^{N×d}

      ↓ ③ three heads (**what is listed here is the internal intermediate representation**; for external delivery see §3.4)
  ┌────────────┬────────────┬────────────┐
  spatial head  temporal head  object head
  D̂, ĝ, f_eq    z_time, α     prototype library + e
  (internal)    (internal)     (internal)
  └────────────┴────────────┴────────────┘
  external delivery: θ_SH + shape locator | θ_time (3~5 dims) | material-property parameter set + e_track

      ↓ ④ physics-constraint residual (threaded throughout; simultaneously a loss and a diagnostic)

  total loss L = λ_s·L_space + λ_t·L_time + λ_o·L_obj + λ_p·L_phys + λ_r·L_reg

      ↓ ⑤ class extraction and regime / failure-mode assignment (§7: offline pre-check A-1/A-2, online extraction A-3/A-4/A-5/A-5′)

  class signature { name, composition, regime, failure mode, θ_o, π-group, admissible group G, bridge availability, bound type, granularity, gap, evidence, version }
  regime verdict { regime, failure mode, grounds, distance, gap }

      ↓ ⑥ analogy and construction (§7.6 lateral A-6: compute π → retrieve class table → transfer / reject; §7.7 vertical A-7: fix layer → construct candidates → narrow)

  transfer verdict { class membership, π tolerance, failure-mode check, source=analogy }
  construction product { candidate space C, gap U, convergence state, source=constructed }   ← candidate, must not enter the verdict chain

      ↓ ⑦ anchoring (§7.8 algorithm A-8: signature becomes an anchor, name becomes an alias, unanchored items diverted)

  anchor A { id, condition axis, response signature, granularity, evidence, gap }   ← knowledge-base primary key (addressable)
  name binding { name → A.id, config, source=LLM proposal }      ← alias; one name may map to many anchors / one anchor to many names

  unanchored diversion → UNANCHORED (emotion / tone / aesthetics: handed to the language layer, not entering the verdict chain)

  ⇒ the deliverable is three tables + one construction rule + one anchor index, not a signature library:
     ① dimensionless-class table (π-group → mechanics family)  ② representation correspondence table (family → what it looks like in observation)
     ③ transfer rule (lateral, same layer different object)    ④ construction rule (vertical, same object different resolution)
     ⑤ anchor index (anchor ID as primary key, name as foreign-key alias)
```

---

## 1. Encoder: Dimension-Agnostic Tokenization

> **Terminology note**: the title of this section uses "dimension" rather than "modality". "Modality" (vision / smell / touch) is a classification label that humans assign after the fact; it is not something primary. What is primary is **multi-dimensional sampling + provenance + statistical properties**. Type labels do not enter the network; they enter documents only (see 1.5).

### 1.0 A Note Against Misreading (Must Read)

The visual entry point uses pixel patches, and this **does not violate P1 (knowledge can only be constituted by difference)**. There are three reasons:

1. **P1 constrains how the representation structure and attention are formed, not the input format.** The biological visual entry point is likewise intensity sampling (photoreceptors record light intensity; V1 simple cells are linear weightings over local receptive fields) — in organisms, difference arises **at the next layer** (centre–surround, lateral inhibition), not by discarding pixels at the entry point.
2. **Differential encoding is the periphery's responsibility, not the core system's obligation.** If the periphery (ADC / acquisition side) has already performed eventisation or differential encoding, then the core system encodes according to the event format; if the periphery delivers a pixel stream, then the core system encodes pixels. Requiring the tokenizer to perform the differencing itself amounts to making the core system **presuppose what the periphery has done** — which violates the dimension-agnostic principle.
3. If common-mode suppression is needed, the correct posture is to prepend a **fixed local contrast normalisation** (LCN / centre–surround operator: one line, non-learned, near-zero cost), which is an optional enhancement; it is not a matter of replacing pixels with difference values.

**In one sentence**: difference is a property of the representation layer, not an obligation of the input layer.

### 1.1 Visual Tokens

Fixed sampling of K frames (the span covers one clip), each frame cut into P×P patches (P=16):

```
x^{vis}_{k,n} = W_v · patch(v_k, n) + e_pos(n) + e_time(k) + e_src(src) + e_stat(src) + e_meta(k,n)
```

- `e_pos`: 2D spatial position encoding
- `e_time`: frame-order position encoding (**use accumulated Δτ rather than the frame index**, see 1.3)
- `e_src`: provenance identifier embedding (non-enumerated, see 1.5)
- `e_stat`: statistical fingerprint embedding of that channel (see 1.5)
- `e_meta`: resolution stamp + dimension-integrity flag + health status (the specification's three-piece set)

Optional prefix: `LCN(v) = (v − μ_local) / (σ_local + ε)`, a fixed operator, non-learned, near-zero cost.

**The boundary with P2 swept-angle illumination (if this is not stated clearly it will be misread as "common-mode suppression conveniently removed the illumination response as well")**:

| | Object handled | Nature of operator | Result |
|---|---|---|---|
| **LCN (common-mode suppression)** | **The channel's own pathology**: exposure / gain / ambient-light slow drift | Local, per-block normalisation | Cancels global uniform drift, **leaves directional structure untouched** |
| **P2 swept-angle illumination (illumination response)** | **The object's BRDF**: specular lobe width, highlight position, rate of movement with viewing angle | Active excitation | What is acquired is **signal**; it is not suppressed |

The key difference: a specular highlight has extremely high contrast and strong directionality within a local neighbourhood, and **LCN will not flatten it** — what it flattens is the non-directional drift of the kind where "a whole block grows brighter or darker together". The two therefore do not conflict: **one targets the channel, the other targets the object.** If after LCN the P2 highlight response is found to be markedly weakened, that means the LCN window was opened too wide (treating directional structure as common mode); that is a parameter error, not a conflict of principle.

**But Phase 1 cannot "enable it only when the measured drift is significant" — that sentence is empty at the synthetic-data stage.** Raw pixels rendered by a physics engine have no common-mode drift (constant illumination, no gain drift, no thermal drift), so **Phase 1 has no training signal for common-mode suppression at all**; the capability can only grow at the real-data stage, at which point it will surface in the form of "performance suddenly drops after transfer", with no visible cause.

The data pipeline must therefore **actively inject common-mode perturbation** (on the synthetic side, independent of ground truth):

| Perturbation type | Injection method | Corresponding real-world source |
|---|---|---|
| Global illumination gradient | Ambient light intensity / colour temperature drifting slowly over time | Cloud cover, diurnal variation, indoor lamps |
| Exposure / gain drift | Random gamma and gain per clip | Auto-exposure, sensor ageing |
| IMU bias and thermal drift | Constant offset + slowly varying term | Gyroscope / accelerometer drift |
| Clock jitter | `Δτ` given 1~5% **zero-mean** random jitter, **without altering the true rate of change** | Transmission latency, jitter in sampling arrival time |

**The injection in this row must be kept strictly separate from the "true rate of change"** (otherwise the capability trained is exactly the opposite): inject only jitter without touching the sampling rate, and the model learns "the jitter of Δτ is unrelated to the phenomenon and should be ignored"; randomise the rate of change as well, and the model learns "any change in Δτ is untrustworthy", discarding genuine dropped frames and genuine speed changes along with it — that is suppressing the very signal to be retained as though it were noise. **Rate-of-change injection is therefore a separate matter**; see §1.3 and the layered acceptance in §9.

Injection amplitude is set according to the range of real variation that P2 swept-angle illumination in §4.6 can produce. **This does not conflict with "reducing interference"**: common-mode perturbation is **the channel's own pathology**, not object signal; only by cancelling it can the object be seen — and §1.0 item 3 says precisely "cancel it", not "ignore it".

### 1.2 IMU Tokens

Aggregated over a short window, synchronised with visual frames:

```
x^{I}_t = MLP( [i_{t−w}, …, i_t] ) + e_src(src) + e_stat(src)     w = 8~16
```

**Key point: do not decompose into "gravity component + motion component"; let the network learn it itself.** Gravity lies at the low-frequency end and motion at the high-frequency end, and attention can separate them on its own — decomposing them by hand robs the network of the opportunity to discover "this channel has a nearly invariant component" (and "stability emerges as anchor" depends precisely on that discovery).

### 1.3 How Time Is Introduced: A Scalar Parameter, Not a Signal Channel

**First, fix the position.** In normal acquisition `Δτ` is essentially constant. **A constant quantity is discrete and stable, and therefore it should be introduced as a parameter rather than as a segment of signal.**

The value of a signal channel lies in "varying with the observation", whereas `Δτ` precisely does not vary. Pushing it into a per-token channel admits only two outcomes: the weights go to zero (there is no content to speak of), or the network fits the jitter (it learns noise). Neither is "temporal sense". The primary form is therefore **one scalar parameter per segment**:

```
e_rate = MLP( [ Δτ̃, σ_jitter, drop_rate, intra-segment span, calibration state ] )        # one per segment

Δτ̃ = quantize( median Δτ )        # discrete levels: 33ms / 16ms / 8ms … (given by the channel's sampling rate)
```

**Discrete levels rather than continuous values, for two reasons**: ① `Δτ` constant ⇒ quantisation accumulates no error, **the discrete form is a stable representation**; ② continuous values induce the network to learn the jitter as a feature (see below). This is also consistent with the "indifference veto": a constant quantity ought to exist in parametric form from the outset, rather than speaking through its variance.

**Still prohibited**: `x = MLP(τ_t)` (treating normalised absolute time as a token feature → learning spurious correlation). The absolute origin is a human convention, unrelated to the phenomenon.

**Per token, only discrete event markers are retained**; no continuous differential regression:

```
m^τ_t = embed( event_type )     event_type ∈ { none, dropped, rate_change, cross_clip }
```

What it carries is **anomaly** (dropped frames, rate changes, cross-clip seams), not "graduations". Events are discrete, sparse, and semantically explicit — exactly suited to a sparse channel; whereas "the continuous Δτ of every frame" carries almost no information under constant sampling.

**Fourier families are enabled only under event cameras** (microsecond-scale unequal intervals, where `Δτ` itself is a genuine signal and the "graduation" is indeed distinguishable):

```
φ(Δτ_t) = [ sin(2π f_j Δτ_t), cos(2π f_j Δτ_t) ]_{j=1..J}   , only when Δτ is a genuine signal
x^τ_t = MLP( φ(Δτ_t) ) + e_src(src) + e_stat(src)
```

**This is a conditional enablement, not a default path.** Enabling it on a uniformly sampling camera amounts to giving the network a channel dedicated to fitting jitter — it will certainly learn something, and that something has nothing to do with physical time.

**When "change" is signal and when it is noise (this distinction is mandatory under event cameras)**:

```
Δτ_t = Δτ^true_t + ε^jitter_t

  change in Δτ^true : sampling-rate switching, dropped frames, cross-clip intervals, unequal intervals of event cameras   → signal
  ε^jitter          : transmission latency, arrival-time jitter (zero-mean, 1~5%)                                        → noise (the object of suppression in §1.1)
```

**The difference is not in magnitude but in whether it is consistent with the phenomenon**: jitter is uncorrelated with any independent channel; a true rate of change is always accompanied by the time advance of IMU integration and by the rate of change of visual displacement. The discriminating quantity is computable, and requires no separate mechanism — it is precisely `σ²_{τ→q}` from §2.1:

```
σ²_{τ→q} ≈ Var( Δτ_t − Δτ^indep_t )        Δτ^indep is given independently by IMU integration / visual rate
```

That is: **the uncertainty of τ's contribution to q = "elapsed time" equals its degree of inconsistency with independent temporal evidence.** Jitter enlarges it (weight falls), a genuine rate of change reduces it (weight rises). Thus "jitter must be suppressed" and "rate of change must be treated as signal" coexist under one and the same weighting scheme.

**Is "τ channel constant ⇒ weights go to zero" right or wrong**: right — but two distinct σ must not be conflated, or the conclusion will be inverted:

```
✗ the reasoning chain that inverts it: Δτ constant ⇒ channel statistical variance small ⇒ σ²_τ → 0 ⇒ from w ∝ 1/σ² we get w_τ → maximal
✓ the reasoning chain of this design: Δτ constant ⇒ the channel carries no information about q ⇒ σ²_{τ→q} → ∞ ⇒ w_τ → 0
```

The consequence of the former is precisely what §2.1 exists to prevent: **a constant, information-free channel receives the highest attention weight and squeezes out vision and IMU** — a hotbed of spurious correlation, and it raises no error.

**Note that "weights go to zero" does not mean "time is discarded"**: a constant `Δτ` is vetoed **at the representation layer only** (it genuinely carries no difference), but unit conversion is another matter — as **one piece of per-segment metadata** (`e_rate`, §1.4) it is archived with the record, entering neither attention nor the signature. **"Not carrying difference" and "not needing conversion" are two different things: the former is judged by veto, the latter is looked up in metadata.** This division is set out in §1.6.

**Where the unit comes from (this is the true anchor of "temporal sense", but it is calibration, not a feature)**

`Δτ̃` can only say "how long this step is"; it cannot establish whether that length is 1/30 s or 1/120 s — **that is the unit, not the phenomenon**. The only thing in physics that can pin down "the second" is **dynamics involving acceleration**:

```
free fall  h = ½ g t²          simple pendulum  T = 2π√(L/g)          the curvature of a projectile trajectory
```

So the conversion chain is: **vision supplies scale (metres) + IMU supplies acceleration (m/s²) ⇒ jointly solved for seconds.** In this chain `g` is **the conversion constant between space and time** — and this is the hardest reason why "spatial sense and temporal sense must be trained jointly": not to make the two reinforce each other, but because **neither alone can fix the scale**. `Δτ` answers "how many steps this segment has"; `g` answers "how many seconds one step is". The former comes from the clock, the latter from physics.

**Crucially: this chain holds only when "there is change to be seen", and it is itself a difference that must be observed.** Free fall requires falling, a pendulum requires swinging, and `g` must be readable by the accelerometer **as a change in direction or magnitude**. When everything is constant — no attitude change, no acceleration, no displacement — the chain likewise obtains nothing, and the system can then only give relative time "in units of steps". **This is not a defect; it is the honest conclusion of "nothing was observed".**

`e_rate` therefore carries a **calibration state**, and the three states must be distinguishable in the output:

| State | Basis | What it can give | What to do when absent |
|---|---|---|---|
| **calibrated** | Consistent with IMU-integrated displacement / rate, or with a known periodic source (turntable, oscillation) | Physical seconds (two-sided bound) | — |
| **uncalibrated** | No independent temporal evidence (no visible change in that segment) | **Only relative time in units of "steps"** | Must be stated explicitly; "steps" must not be used as seconds |
| **suspect** | Persistently inconsistent with independent evidence | Unit untrustworthy | Raise a calibration-anomaly event; `σ²_{τ→q}` grows accordingly and is written into the gap |

**"In units of steps" is not a second-class result**: it supports every verdict about relative time (which came first, relative comparison of rates of change, periodic structure); it merely cannot be compared across devices. **Acknowledging this is far safer than pretending to have absolute seconds** — the latter will silently rescale everything when the sampling rate changes. This is another form of the same discipline as "a one-sided bound must not be used for ranking": **the bound type must be declared, and so must the unit type.**

### 1.4 Sequence Assembly

All tokens are interleaved by time index → a single sequence X, each entry carrying `(src_id, stat_fp, meta)`. This is the algorithmic form of "the core system interface is dimension-agnostic": the backbone does not care which organ a token came from, nor what that organ is called.

**The injection point of time is the sequence-level global condition `e_rate`** (the primary form of §1.3): one vector per segment — the quantised `Δτ̃`, jitter amplitude, drop rate, intra-segment span, calibration state. It is not a token and does not compete in attention; rather it is injected as a **global condition** (prepended to every token, or used as a modulation parameter for layer normalisation). The reason is structural: **a sequence-level constant cannot be expressed within attention** — its key is identical at all positions and can only appear as a constant value, distinguishing neither positions nor being weighted; it must therefore take a bypass.

**But its identity must be stated clearly: `e_rate` is metadata (conversion factor + calibration state), not a dimension of the signature.** It answers "how many seconds one step of this segment converts to, and how trustworthy that conversion is"; it does not answer "what properties this object has". It is therefore archived with the record, participates in cross-observation conversion and in the definition of spans, and **does not participate in constituting the dimensions of the class signature** — the signature contains only observed difference (§1.6). If the sampling rate really does change within some observation, it is that **change** which enters the signature, via the event marker and the temporal-scale feature.

Engineering constraint: `e_rate` must be archived together with the clip and bound to the `Δτ̃` level. **Span prediction for cross-clip stitching (§3.2) depends on the two sides having consistent `Δτ̃`, or on having been normalised by `e_rate`**; otherwise "30 ms against 5 s" and "8 ms against 5 s" will be treated as the same span, and the time alignment of negative samples will fail with it.

### 1.5 Dimension Rather Than Type (Core Design Decision)

**Problem**: if a **discrete enumeration** such as `e_mod(vis/imu/time)` is used as the embedding, the implicit premise is "type is primary and dimensions are instances under a type". This is the opposite of how the brain actually works, and it has a hard engineering consequence — once the enumeration is fixed, **a measurement dimension that has not yet been named has no slot**, and can only wait for someone to name it and add an enumeration entry. That is not pluggability.

**Solution**: split it into two things, and remove the type label from the network entirely.

| Item | Content | Nature |
|---|---|---|
| `e_src` | Embedding of an arbitrary provenance identifier (string / ID) | Fact, infinitely extensible, not enumerated |
| `e_stat` | **Statistical fingerprint**: noise spectrum, autocorrelation time, update rate, dynamic range, quantisation step | Physical property, continuous, computable |

**Why the statistical fingerprint is superior to a type label**:

1. **Extensible**: a new dimension is connected simply by filling in a fingerprint; it need not first be named
2. **Grouping can emerge**: several channels from the same physical source have similar fingerprints → attention forms groups naturally. **"Modality" turns from a given label into an emergent clustering** — which is precisely the brain's situation: it does not know what a "visual pathway" is; it only knows that this heap of signals is statistically similar and mutually predictive
3. **Isomorphic to existing mechanisms**: a stability score emerges as an anchor, attention weights emerge as acquisition scheduling, and "grouping emerges from fingerprint similarity" is the third isomorphic example, introducing no new principle

**Fusion is weighted by reliability** (see 2.1): weight ∝ 1/σ², where σ is estimated from each dimension's own reliability (linked to the "bias model / resolution stamp"). Biological basis: the visual–haptic size-estimation experiments of Ernst & Banks (2002) show that fusion weights approximate the inverse variance of each cue strictly — this is Bayesian optimal integration, not a heuristic. It simultaneously explains the McGurk effect and the ventriloquism effect: it is not that "vision beat audition", but a composite after reliability weighting.

**Boundary**: differences among tokenizers are **legitimate** — the encoding schemes for visual patches, IMU short windows, and temporal event markers really are different. But that is a difference of **data structure** (sampling rate, dimensionality, units, update rhythm), not a difference of **type**. Hence: **the encoding scheme may differ according to data structure, but it must not be assumed semantically that "these several belong to one class".**

**Terminological consequence**: there is no "cross-modal fusion", only **cross-dimensional joint inference**. This is self-consistent with translation-style alignment — alignment occurs at the referent layer and does not require dimensions to be partitioned into types first.

### 1.6 There Is No Category Called "Ruler": Every Dimension Is an Observed Difference

**First, correct an illusion that designers readily manufacture for themselves**: it is wrong to carve out certain quantities as "rulers / coordinate systems" and grant them exemption from veto. **There is no class of dimension called "ruler"; there are only channels whose difference is large or small under this config.** The so-called ruler is merely a state description — "the channel that varies very little in the current observation" — not its identity.

There are three reasons, each harder than the last:

**First, direction, temperature and time are all perceptual capabilities, not constants.** An IMU contains accelerometers, so "the direction of gravity" is a component **observed by them**; the same holds for a thermometer. They appear constant only because the observation condition has not yet made them vary — **as soon as the carrier rotates, as soon as the environment changes temperature, they immediately become difference**. Defining them as "constants / references" amounts to excising them from the perceptual system and turning them into externally injected constants. **That precisely violates the first principle of this system: no privileged channel, no external reference.**

**Second, the availability of a reference comes from relative change, not from its own constancy.** The direction of gravity can determine attitude because **it changes relative to the body when the body rotates**; if the attitude never changes, it is constant over that observation, and that observation provides no attitude information — this is the correct conclusion, not a defect. Likewise, `Δτ` can determine rate because it **covaries** with the change in the phenomenon (Δx/Δt); if neither varies, there was never any rate there to learn. **"Constant" never constitutes availability; covariation does.**

**Third, and the most binding: retaining constant dimensions directly breaks alignment with language.**

Words in language are **products of compression**, and what compression discards is precisely "the quantities that do not vary in that usage scenario". The definition of the word "stone" therefore **contains no direction of gravity, no 25 °C, no sampling rate** — not an omission of language, but because these quantities are so natural and so constant in the scenarios where humans observe stones that the indifference mechanism naturally ignores them.

Hence:

> **If our signature retains one dimension of constant, it has one dimension more than the word's definition domain; co-reference alignment is then bound to be misaligned.**
>
> **Veto is not an obstacle to be circumvented when aligning; it is the necessary condition for alignment.**

This connects to the compression theory of §7.1: what language compression discards is **the dimensions that are indifferent at that moment**; if the machine retains the indifferent dimensions as well, it can never compress back to the same word. So "constants are filtered out" is not an engineering compromise; it is **the very mechanism that makes the machine and language compress to the same granularity**.

**Then what about the unit problem? — It belongs to the scale layer, not to knowledge.**

Sampling rate, dimensional conversion, temperature reference scales belong to **human conventions** (the scale layer of §0.5.1); they are not checkable, and they enter neither the definition domain nor the signature. Their correct location is **the metadata of the observation record**: archived with the data, read when **comparing across observations or converting physical quantities**, participating in neither representation nor verdict. **This is the same matter as "the kilogram does not need to be learned as a feature".**

Only when a change **is genuinely observed** does it upgrade to a feature and enter the signature:

| Case | Handling | Enters the signature? |
|---|---|---|
| Sampling rate constant and uniform throughout | As metadata (per-segment unit conversion) | **No** — the word does not contain it either |
| Sampling-rate switching / dropped frames observed | As event marker + temporal-scale feature | **Yes** — this is an observed difference |
| Attitude unchanged throughout | No difference in gravity direction, no attitude information produced | **No** (that segment supplies no data for spatial sense) |
| Attitude change (carrier rotation) | Change of gravity direction relative to the body | **Yes** — this is the source of spatial sense |

**One sentence to fix this section: it is not that "rulers may be exempt from veto", but that "the word ruler itself points at the wrong thing — it is the channel whose difference is too small under this config, and a difference too small ought to be filtered out".** When a unit conversion is needed, read the metadata; when a verdict is needed, recognise only observed difference.

---

## 2. Backbone: Factorized Spatiotemporal Self-Attention

Full spatiotemporal joint attention has complexity O((K·N_p)²), which is infeasible. Use a **factorized** form (space and time alternating, each taking half the compute):

```
for l in 1..L:
    Z ← Z + SA_space( LN(Z) )        # among patches within the same frame
    Z ← Z + SA_time ( LN(Z) )        # same position across frames + across dimensions (each layer carries 1/σ² reliability weighting)
    Z ← Z + FFN( LN(Z) )

L = 8, d = 384, heads = 6
```

**Temporal attention must carry a strict causal mask** (a query at t may only see t' ≤ t) — this yields the structural guarantee of the arrow of time directly, without extra teaching.

### 2.1 Reliability Weighting (The Only Legitimate Form of Cross-Dimensional Fusion)

Both numerator and denominator of the attention score are scaled by each dimension's reliability, rather than letting the network freely learn a weight for "which dimension matters more":

```
s(i,j) = ( q_i · k_j / √d ) · w_src(j)
w_src(j) = ( 1/σ²_{src(j)} ) / Σ_{k} ( 1/σ²_{src(k)} )        ← Bayesian optimal fusion
```

`σ²_src` is reported by the channel itself (resolution stamp + bias model + current health status), **enters no gradient and is not learned by attention**.

**σ must be defined on a shared task space**: the σ² here is **not** "the noise variance of that channel's raw signal", but **the uncertainty of that channel's contribution to some shared estimand**.

The reason is hard: the σ of IMU acceleration is in m/s², the σ of a visual patch is in grey levels or depth metres — the dimensions are not comparable; placing the two directly into the same `1/σ²` weighting gives **no comparability** across vision and IMU. The visual channel does not even have a "natural scalar σ" — "the noise variance of this image" is not equal to "the uncertainty of the depth estimate".

```
σ²_{src→q} = the estimation variance of that channel for the shared quantity q (after projection onto q)
w_src(j) uses σ²_{src(j)→q}, where q is the quantity the current attention head is estimating
```

**Engineering practice**: each head declares the shared quantity `q` it estimates (for example "the 3D position of this point" or "some direction"), and the σ of each channel is estimated from **the residuals of that channel's past predictions of q** — obtainable in a single forward pass, still entering no gradient.

**The τ channel is an exception and cannot self-certify**: it is itself supplying time, so using its own historical residuals to estimate "its uncertainty about elapsed time" is circular. The `σ²_{τ→q}` of τ must therefore be supplied by **independent temporal evidence** — the time advance of IMU integration and the visual rate; the degree of inconsistency of these two with `Δτ` is precisely it (see §1.3). **Whenever "a channel defines the measure itself", it must be calibrated by another channel** — and this applies equally to future new dimensions.

Only in this way does the inverse-variance weighting of Ernst & Banks become comparable: in their experiments, vision and touch estimate **the same size**, so the variances are comparable. **Our q must likewise be a shared quantity, not each channel's own raw reading.**

Reasons:
- Reliability is an **externally estimable physical quantity** (resolution, noise, health) and should not be guessed by the network from data
- Weight ∝ 1/σ² is Bayesian optimal and has biological evidence (Ernst & Banks 2002)
- When a channel degrades, σ² grows automatically → the weight falls automatically → **no separate "ignore it on failure" logic needs to be written**; fault degradation and normal fusion share the same formula

This simultaneously gives the concrete form of "dimensional grouping emerges": similar fingerprints + good mutual prediction → effective σ falls → weights naturally merge into one group.

**It does not contradict "no weight averaging", because the levels of operation differ (this must be distinguished first, or the two will appear to contradict each other)**:

| Formula | Object of operation | When | Legitimate? |
|---|---|---|---|
| `w_src ∝ 1/σ²` (this section) | The dimensions **at the same instant, within the same observation** | Every forward pass | **Legitimate** — this is observation fusion; inverse variance is Bayesian optimal |
| The prohibited "parameter averaging" (§7.4 / methodology 7.9) | θ **between different observations across configs** | Merging stage | **Illegitimate** — averaging across conditions points at no real condition; it is a type error |

**In one sentence: dimensions within one observation may be weighted by reliability; parameters between different observations cannot be averaged, only transformed or kept coexistent.**

### 2.2 The Algorithmic Identity of Temporal Sense Here (Core Design)

Define, for layer l and attention head h, the **look-back distribution** and the **expected look-back distance**:

```
α^{(l,h)}(t, t')  = softmax_{t'≤t}( q_t · k_{t'} / √d )
Λ^{(l,h)}(t)      = Σ_{t'≤t} α^{(l,h)}(t,t') · (t − t')
```

**Λ is the computable form of "temporal sense"** — it is the expectation of "how far back I looked in order to make the current judgement". Three quantities can be read off:

| Temporal-sense dimension | Read from α / Λ |
|---|---|
| Scale stratification | The distribution of Λ magnitudes across different (l,h) (**some heads look at 1~2 frames, some at a full clip**) |
| Direction | α has mass only at t' < t (guaranteed by the causal mask) |
| Rhythm | The periodicity of α along t' (a periodic entity makes attention look back periodically at the same phase) |

**The upper bound of Λ's range is the clip length, and this must be fixed hard**: attention operates **within the sequence of a single clip** (causal mask `t' ≤ t`, all inside the clip), and `Λ ≤ Λ_max ≈ 80% of the available look-back distance`. So "looking at a full clip" is already the physical upper limit of Λ — about 0.5~1 s when K=16~32 frames (determined by the sampling rate). **Λ never looks back 100 frames, nor 5 seconds.**

**Temporal sense is therefore a division of labour between two mechanisms, not one mechanism stretched longer**:

| Mechanism | Scale carried | Implemented by | What it cannot do |
|---|---|---|---|
| **Λ (attention look-back distance)** | **Sub-second** scale stratification (within milliseconds~1 s) | Intra-clip temporal attention + the `L_div` diversity regulariser | Cannot cross clips, cannot reach 5 s |
| **Multi-span contrastive prediction (§3.2)** | Second~minute scale | **Cross-clip stitching**: align the representations of the same track by absolute timestamp, then compare | Does not change Λ, nor require Λ to lengthen |

This division is the only barrier preventing an implementer from raising K above 100 in order to "implement scale stratification" — **to use long scales is the business of the multi-span objective; to make the heads divide labour is business inside the clip**. Mixing the two will bring back the already-rejected formulation of "treating frame count as span".

### 2.3 Automatic Emergence of Scale Stratification: Head Diversity Regularisation

Rather than manually designating "head 3 handles the second scale", **add a diversity loss** to force a division of labour among heads:

```
L_div = − Var_{l,h}( log Λ^{(l,h)} )  +  λ_u · Σ_{l,h} max(0, Λ^{(l,h)} − Λ_max)²

Λ^{(l,h)} = Λ_max · σ(a^{(l,h)})          # structurally bounded: sigmoid compression makes overshoot impossible
```

**Why an upper bound is mandatory**: with only `−Var(log Λ)` written, the network has a shortcut — **push one head to the far end of the sequence**, the variance immediately grows, but this is not stratification, it is a collapse in which "one head sees the whole sequence and the rest see what is near". Its loss value looks excellent, while behaviourally it amounts to discarding the middle scale. The variance term must therefore be paired with a **structural upper bound** (`Λ_max` set to 80% of the clip's available look-back distance), penalising any overshoot. Criterion: **after training, if the distribution of Λ has mass only at the two ends (very near / very far) with nothing in between, this shortcut was taken**.

Together with multi-span prediction (3.2) — **the multi-span objective supplies the pressure of "needing different fields of view", and the diversity regulariser prevents all heads collapsing onto the same scale**. Without either one, scale stratification will not appear.

---

## 3. Loss Design for the Three Heads

### 3.1 Spatial Head L_space

Three outputs: the depth map D̂, the gravity direction ĝ ∈ S², and the SO(3)-equivariant feature field f_eq.

**First distinguish "internal intermediate quantities" from "externally delivered quantities" (otherwise it will be read as there being two sets of spatial-head outputs)**:

| Category | Quantity | Role |
|---|---|---|
| **Internal intermediate** | `D̂`, `ĝ`, `f_eq` | Carrier of training, geometric locator, input to downstream tracklets; **does not enter the signature** |
| **External delivery** | `θ_SH` (the bottleneck parameters at the end of §3.1) + shape locator | Condition–response parameters that **enter the class signature** |

`D̂/ĝ/f_eq` are the means; `θ_SH` is the product. The two do not conflict: the former is "pressed through" the latter, and the bottleneck reconstruction at the end of §3.1 is precisely this compression action (9 numbers reconstruct an entire normal field). **`D̂` and `f_eq` do not appear in the signature** — they are quantities that vary continuously with the scene (first-order quantities), not parameters reusable across instances (second-order quantities, §3.4).

```
L_depth = (1/|Ω|) Σ_Ω ( log D̂ − log D* )²  +  β·(1/|Ω|) Σ_Ω |∇D̂ − ∇D*|
          └ scale-invariant log loss          └ gradient term preserves edges (prevents over-smoothing)
```

`D*` comes from synthetic ground truth. The first term is scale-invariant (monocular depth is inherently scale-deficient); the second preserves structure.

```
L_grav  = 1 − cos( ĝ , g* )
```

`g*` is taken from the low-frequency component of the IMU (gravity sits at the DC end of acceleration):

```
g*_t = normalize( LPF_{f<0.5Hz}( i^{acc}_t ) )
```

**This is the algorithmic form of the "gravity anchor"** — absolute supervision, and independent of vision. Note that `g*` is itself computed from the channel, not an external constant, so it is simultaneously constrained by cross-validation (if the IMU drifts, it will be caught by the visual horizon).

**Domain of applicability**: the premise for `g*` to hold is "gravity at DC, motion at high frequency". **Low-frequency / sustained acceleration** of the carrier — a vehicle pulling away, a lift ascending, slow pitching — makes the low-frequency band a composite of "gravity + motion", and `g*` is contaminated. And it happens to be **the only absolute supervision source**: when contaminated, the entire spatial head errs with it, without raising any error.

```
Quasi-static gating:
  w_g(t) = 1[ ‖ω_t‖ < ω_th ] · 1[ ‖Δi^acc_t‖ < a_th ] · 1[ |‖i^acc_t‖ − g₀| < ε ]
  L_grav uses only frames with w_g(t)=1; the remaining frames are **not supervised and not penalised**
```

**A more stable form (recommended for combined use)**: treat "the gravity direction is fixed in the world frame" as a **long-window consistency constraint**, rather than as per-frame LPF sampling. Gating gives per-frame supervision, long-window consistency gives drift correction — the two are complementary; lacking the former introduces contaminated samples, lacking the latter accumulates drift.

**This is also a self-check point**: if our own anchor has an implicit domain of applicability that is left unannotated, then the principle "boundaries must be annotated" applies only outward, not inward. Any supervision quantity must state "under what conditions it fails".

```
L_reproj = Σ_t Σ_u ρ( P_cam( T_{t→t+1} · P_cam^{-1}(u, D̂_t) ) − u'_{t+1} )
```

`u` is the pixel coordinate, `P_cam` is the **camera projection operator** and `P_cam^{-1}` its inverse projection (**deliberately not written as `π`: in this document `π` refers exclusively to the Buckingham dimensionless group**, see §4.5.4 / §7.2 / §7.6; both symbols appear at key points of alignment and verdict, and a collision would make "π matching" and "projection T" cross-contaminate each other), `T_{t→t+1}` takes its initial value from IMU integration plus a residual pose learned by the network (**IMU gives the initial value, vision gives the correction — this is the loss form of VIO**), `u'` is the corresponding point from optical flow / feature matching, and `ρ` is Huber.

**Equivariance term** — two implementation paths; B is recommended:

**A (strict)**: vector neurons / spherical-harmonic features, requiring `f(R·x) = ρ(R)·f(x)`:
```
L_equiv = E_{R~SO(3)} ‖ ρ(R) f(x) − f(R·x) ‖²
```

**B (engineering approximation, recommended)**: **pose normalisation**. First estimate the object's / scene's reference pose q̂, rotate the features into the canonical pose, then compare:
```
L_equiv_B = ‖ Rot( q̂(x) ) · f(x) − Rot( q̂(R·x) ) · f(R·x) ‖²
```
Reason: strictly equivariant networks have limited expressiveness and high implementation cost; normalisation is equivalent to "performing mental rotation in representation space", which is exactly the re-identification capability required by the specification, and requires no change to the network architecture.

**Bootstrap collapse risk and three lines of defence**: `q̂` is itself an output of the spatial head and is unconverged early in training. If it collapses to a constant, `Rot(q̂(x))·f(x)` and `Rot(q̂(Rx))·f(Rx)` will **both land in the same trivial reference frame**, making `L_equiv_B ≡ 0` while no equivariance is learned at all — the loss looks beautiful, the capability is zero.

| Defence | Method | What it guards against |
|---|---|---|
| ① **Independent supervision of q̂** | `q̂` is constrained **separately** by reprojection / photometric consistency (not sharing the same path as the equivariance loss); when synthetic data has pose GT, regress it directly | Giving q̂ a convergence direction independent of equivariance |
| ② **stop-gradient** | `q̂` in `L_equiv_B` goes through stop-grad, so only f learns equivariance | Blocking f from taking the shortcut of changing q̂ |
| ③ **Trivial-solution detection** | Monitor `Var(q̂)` and the rotation robustness curve; a variance tending to zero indicates collapse | Making collapse **detectable**, rather than merely suspected |

**Criterion**: `L_equiv_B` decreasing while the rotation robustness curve of §9 **shows no improvement** is the signature of collapse. These two metrics must be read together — looking at the loss alone yields the illusion that "training went very well".

**The θ-parameterisation bottleneck of the spatial head (this is the only way the declaration in §3.4 that "θ is output" can be honoured)**

All four preceding losses act on `D̂ / ĝ / f_eq` — what they teach is a **feature field**, not extrapolable parameters. To genuinely output θ, a **bottleneck + reconstruction** structure must be added:

```
θ_SH   = E_pos( f_eq )                 # low-dimensional bottleneck: SH order 2 = 9 coefficients (BRDF components may be added)
n̂_recon = D_pos( θ_SH, u )             # reconstruct the entire normal field from the parameters + pixel coordinates u
L_θspace = ‖ n̂_recon − n̂_geom ‖²        # n̂_geom obtained by taking the gradient of D̂ (self-consistent supervision, no ground-truth normals needed)
```

**Why use bottleneck reconstruction rather than regressing θ ground truth directly**:

| Approach | Label requirement | Consequence |
|---|---|---|
| Regress SH ground truth directly | Required (only synthetic data has it) | Fails at the real-data stage; and what is learned is "fitting the annotation" |
| **Bottleneck + reconstruction** | **Not required** (geometric self-consistency suffices) | 9 dimensions must reconstruct the entire field ⇒ the representation is forced to be parametric, and is usable throughout |

Reconstructing the whole normal field from just 9 numbers is precisely the engineering meaning of "parameters are first-order quantities, vectors are second-order quantities" (§3.4). **The dimensionality of θ is the bottleneck width, and the width is the direct expression of "whether this is worth measuring at this granularity"**, sharing its origin with reverse water-filling allocation.

At the synthetic stage, if SH ground truth is available, a low-weight auxiliary term `λ_sh·‖θ_SH − θ_SH*‖²` may be added, but it **must not replace** bottleneck reconstruction — otherwise the capability will vanish at the real-data stage.

### 3.2 Temporal Head L_time

Five items, each governing one temporal dimension:

**① Multi-span contrastive prediction (primary signal)** — CPC-style, predicting future representations rather than pixels:

```
For Δτ ∈ H = {Δτ₁, Δτ₂, Δτ₃, Δτ₄} (**physical time spans, not frame counts**):
  t' = argmin_{t'} | τ_{t'} − (τ_t + Δτ) |          ← locate by timestamp, not by frame index
  If t' falls within this clip:   take the intra-clip representation
  Otherwise:                     take the **adjacent clip** of the same track (global time index)
  s_Δτ(t) = z_t^T W_Δτ z^+_{t'} / ‖·‖              positive pair
  Negative samples = representations of other tracks in the same batch at **the same instant**
  L_multi = Σ_Δτ InfoNCE( s_Δτ )
```

**The strict definition of "the same instant" (without this, cross-clip negative samples cannot be implemented)**

Different tracks have different τ origins; "the same instant" can be aligned neither by frame index nor by intra-clip offset, but only by **absolute timestamp**:

```
For an anchor (instant t of track i):
  target instant t* = τ_t + Δτ
  negative pool = { representations in track j satisfying |τ_{j,k} − t*| ≤ tol }
  tol is the sampling period of that channel (not a fixed number of milliseconds)
  if a track has no frame near t* → it does not enter this negative pool, and a "sampling misalignment" is recorded
  if the number of tracks in the pool < min_neg → skip this span for this batch
```

**The last line is a hard constraint**: when negative samples are insufficient, **skip that span**; "some other instant" must not be substituted. Using a misaligned instant as a negative sample amounts to teaching the model "timestamps are unrelated to representations" — exactly opposite to the training objective, and the loss curve will look perfectly normal.

**Spans must be defined by physical time, not by frame count**: the clip has K=16~32 frames; if spans are counted in frames, `h = 100` does not exist within this clip — the implementation will inevitably raise an index-out-of-range, or degenerate into using only short spans, and **long-scale temporal sense can never be learned**. Defined by physical time:

| Span | Coverage | Implementation |
|---|---|---|
| Short (milliseconds~seconds) | Intra-clip | Located via Δτ |
| Long (seconds~minutes) | **Cross-clip stitching** | Global time index of the same track; negative samples taken at the same instant from other tracks |

**This must be aligned with the division of labour in §2.2, or K will be stretched**: `Λ` (attention look-back distance) operates **only within a single clip**, with an upper bound of about 0.5~1 s, and carries **sub-second scale stratification**; second~minute long spans are carried by **the multi-span contrastive prediction of this section**, via cross-clip stitching, and **Λ is neither required nor allowed to lengthen**. To make "temporal sense longer", change the target spans here; do not change the clip frame count.

This is also self-consistent with the design principle that "a timestamp is a natural phenomenon, and only its difference is used": **a span ought to be defined by Δτ in the first place; the frame index is merely what sampling provides.**

**Crucially, the ratios between spans must be spread out (shortest : longest ≈ 1 : 100 or more, i.e. 30 ms to 5 s).** If all spans are too short, the network learns "copy the previous frame" (identity shortcut), and temporal sense never grows. **What is being discussed here is the "ratio", not "frame indices 1 to 100".**

**② Order discrimination (building the arrow of time)**

```
L_order = BCE( g_order([z_{t1..t1+k} , z_{t2..t2+k}]) , 1[t1 < t2] )
```

Take two clips and judge which comes first. This task **is solvable only from temporal-direction information**; feeding them in reverse order collapses it — in principle it cannot be cheated by texture.

**③ Rate / acceleration regression (acceleration anchor)**

```
L_rate = ‖ v̂_{t→t+h} − v*_{t→t+h} ‖² ,   v* obtained from IMU integration + scale alignment
```

An accelerometer is inherently a sensor of the "time dimension" (it measures the rate of change of velocity) — this single IMU block supplies two anchors at once: gravity (space) and acceleration (time).

**④ Periodic autocorrelation (rhythm)**

```
p_t = periodicity salience: ACF main-peak height − secondary-peak height        ← no gradient, purely a gating quantity
L_period = 1[ p_t > p_th ] · ‖ ACF( z_{t−W:t} ) − ACF( z_{t:t+W} ) ‖²
```

**Gating is mandatory; otherwise the information "no rhythm" is suppressed.** The ACF of a non-periodic sequence (a static object, a random walk, a one-off event) drifts by nature, and without gating this term penalises them continuously — whereas **"no rhythm" is itself a criterion** (static, uniform-velocity and random motion each correspond to a different ACF shape); flattening it amounts to erasing this discriminating dimension.

After gating, the division of labour is clean: `p_t` decides "whether this segment has rhythm", and `L_period` constrains, only when "there is rhythm", "whether the rhythm is translation-invariant". **The former is a criterion, the latter a regulariser — the two must not be merged into one term.**

The representation's autocorrelation structure is required to be preserved under time translation — the identity of periodic entities (wheels / gaits / heartbeats) **is defined in the temporal pattern itself**, and this term is the basis on which they can be recognised.

**⑤ Event boundaries (the discretisation of time)**

```
e_t = ‖ z_t − z_{t−1} ‖             rate of change of the representation
L_event = Σ_t ‖ e_t − ê_t ‖²         ê is the predicted rate of change
```

A sudden increase in prediction error = an event boundary = the tokenisation of time. This connects directly to "the scheduler bursts compute only on conflict".

**The anti-degeneration trio (lacking any one, it collapses)**:

1. Stretch spans to 5 s (**physical time, not frame count**; frame count is determined by the sampling rate)
2. **Mask intermediate frames**: randomly remove 30~50% of the visual tokens in the clip, forcing inference from both ends
3. CPC rather than pixel reconstruction (reconstruction is dragged off course by texture detail and learns no temporal structure)

**The θ-parameterisation bottleneck of the temporal head (isomorphic to the spatial head; without it, the "extrapolation test" has no carrier)**

The five losses above all act on `z / ACF / rate`; what they learn is a temporal representation, not temporal response parameters. Add one more:

```
θ_time  = E_time( z_{t−W:t} )          # 3~5: {τ_relax, power-law exponent n, amplitude A, …}
ẑ_{t+Δτ} = D_time( θ_time , Δτ )       # evaluate from the parameters at an arbitrary Δτ (including untrained Δτ)
L_θtime = Σ_{Δτ ∈ H} ‖ ẑ_{t+Δτ} − sg(z_{t+Δτ}) ‖²
```

**Key constraint: the same set of `θ_time` must be evaluable at all spans.** This is the definition of "extrapolable" — if the network can only evaluate at trained Δτ, what it has learned is still a lookup table, not a response function.

Three incidental benefits, each corresponding to an existing principle:

1. **`sg` (stop-grad) prevents collapse**: no gradient flows on the target side, avoiding the trivial solution of "flatten z to make prediction easy"
2. **A low-dimensional θ_time ⇒ stable extrapolation**: 3~5 parameters fit one curve; with more parameters it diverges outside the domain — sharing its origin with reverse water-filling
3. **It is precisely the carrier of the extrapolation test in §9**: extrapolation = `D_time(θ_time, Δτ_new)`, `D_pos(θ_SH, u_new)`, **not interpolation over z**. Without these two decoders, the "extrapolation test" can only degenerate into "guessing in embedding space" — which is exactly what it claims to avoid in being "harder than classification accuracy"

**The loop for form-family mismatch (without it, a large `L_θtime` residual will send things the wrong way)**

`θ_time` has only 3~5 dimensions yet must regress a 384-dimensional `z` at all spans — this holds only for objects whose "response is indeed governed by a low-dimensional relaxation spectrum". Multimodal time series (simultaneously exhibiting periodic rhythm + slow drift + a step) will **underfit**, and underfitting has no corresponding handling in the existing losses, so the default action will be "widen θ_time" — **which is precisely the explicitly prohibited "adjusting parameters to disguise the missing dimensions"** (the isomorphic form on the time axis of the discipline in A-7). A criterion must therefore be given, so that mismatch can be identified and, once identified, points to the correct next hop:

```
Mismatch criterion (statistics per object, per window; not per frame)
  relative residual  ρ_t = ‖ẑ_{t+Δτ} − z_{t+Δτ}‖ / ‖z_{t+Δτ}‖ , median across Δτ
  if ρ_t > ρ_th for N consecutive windows (N ≈ 3~5), judge FAMILY_MISMATCH
```

| Verdict | Correct action | Wrong action (silently loses capability) |
|---|---|---|
| `FAMILY_MISMATCH` | **Return to §3.2④ and check "whether there is a component not covered by the exponential + power law"** (rhythm / step / double relaxation); once confirmed, **add a form family** (e.g. one more rhythm term or a second relaxation time), or judge the object as "temporal form undetermined" and report only the domain of applicability of `θ_time` | Widen the dimensionality of `θ_time` to force a fit → parameters diverge outside the domain, and the missing component henceforth produces no residual at all |

Three accompanying constraints:

1. **Adding a form family ≠ adding parameter dimensions**. The former extends "what shape the function can take" (form-family selection); the latter merely bends the same curve further. Widening dimensions makes extrapolation diverge; adding a form family does not — because the new components each have physical meaning and an upper bound
2. **`ρ_th` must be set by the scatter of repeated observations of that object** (the saturation criterion for the same config, §7.2), not by a global empirical value; otherwise clean time series will be misjudged as mismatched, and noisy ones will be missed
3. **Mismatch is a product, not a failure**: for an object judged `FAMILY_MISMATCH`, its `θ_time` **must carry, when entering the signature, a manifest of "form families tried / components not covered"** — this shares its origin with the "gap" field of §3.4, and turns "we have not described this object's temporal response well" from an implicit error into an explicit record

**Corresponding acceptance item in §9**: `temporal form-family mismatch detection rate` — construct objects known to contain rhythm (e.g. periodic oscillation); if `L_θtime` grows while the system does not report `FAMILY_MISMATCH`, or reports it but merely widens the dimensions, the item is judged non-conforming.

### 3.3 Object Head L_obj

**Stage a: tracklet construction**

Using the spatial head's depth + reprojection, perform inter-frame association (Hungarian matching):

```
cost(i, j) = ‖ e_i − e_j ‖² + λ·‖ p̂_i − s_ij·T·p̂_j ‖²

s_ij = argmin_s ‖ p̂_i − s·T·p̂_j ‖²        ← scale factor estimated explicitly per pair (closed-form solution, no gradient)
```

Appearance distance + 3D position distance **after scale alignment**.

**Why s_ij must be estimated explicitly (this is not an optional optimisation)**: the depth loss of §3.1 is a **scale-invariant** log loss, so the absolute scale of monocular depth is inherently undetermined; the scale factor differs between frames and between clips. If `‖p̂_i − T·p̂_j‖²` is used directly, the position term will **systematically mismatch** — and the direction of the mismatch depends on whether the scale is too large or too small; it is not random noise and cannot be absorbed by threshold tuning.

**Priority of scale sources** (take the anchor in this order when estimating s):
1. IMU displacement integration (trustworthy over a short window) → absolute scale
2. A reference object of known size (the reference sphere / grey card of §4.6) → absolute scale
3. With no anchor, s can still be estimated, but only **relative scale** is obtained: sizes within that track are comparable, **absolute sizes across tracks are not**, and `scale: relative` must be noted in the tracklet record. Output a set of tracklets, each containing (3D structural features, temporal-signature statistics, survival length, number of cross-view recurrences).

**Stage b: identity embedding**

```
e_track = Fuse( mean_pool(f_eq over tracklet) , [scale, phase, direction] )
```

**The concatenation of spatial structure + temporal signature is identity** — this is the actual algorithmic form of "spatiotemporal joint".

**Stage c: contrastive learning**

Different view frames / different time segments of the same tracklet serve as positive samples, and different tracklets as negative samples:

```
L_id = InfoNCE( e_track )
```

**Stage d: prototype library (three-level promotion)**

```
When a new tracklet arrives:
  d_min = min_k dist(e_track, proto_k)
  if d_min < τ_new:      → attach to the nearest prototype (candidate count +1)
  else:                  → create a new candidate prototype

Promotion criteria (dual threshold):
  candidate → verified:  cross-view recurrence ≥ N and survival length ≥ L
  verified → consolidated:  **A-3 passes (T∈G, r small, conf good, see §7.4)**
                + high stability (small scatter of recent r_ij / conf_ij) + intervention consistency
  long-term non-recurrence: prototype strength decays as exp(−Δt/τ_decay), sleeps at zero
                (the form of the indifference veto at the memory layer)
```

**Note that "verified → consolidated" is the only threshold with a cross-chapter precondition**: it must first pass the A-3 alignment of §7.4, rather than relying solely on the prototype library's own statistics. The reason is that the prototype library only looks at "similar or not" (embedding distance), whereas consolidation requires "holds" (transformable within G) — only A-3/A-4 can judge the latter. **The definitions and thresholds of the four states (cluster → candidate → verified → consolidated) follow the comparison table at the end of §7.4; this section does not establish a separate set.**

**This layer is a candidate stage, not the final form.** A prototype answers only "whether this cluster looks like the same one"; it **does not answer "what the condition dependence of this cluster is"**. The latter requires the alignment and merging of §7.3–§7.4, whose product is the signature of §7.4. **The two are two stages of one mechanism; for the comparison see the end of §7.4.**

**Spatiotemporal joint distance (the complete formula of "feature signal strength")**:

```
S(a,b) = exp( −( d_SO3(z_a, z_b)/τ_s  +  d_time(sig_a, sig_b)/τ_t ) )

d_SO3 = ‖ z_a − ρ(R̂_a)ᵀ ρ(R̂_b) z_b ‖         ← hot path: Euclidean distance after pose normalisation
d_SO3_offline = min_{R∈SO(3)} ‖ z_a − ρ(R) z_b ‖   ← for offline diagnosis / acceptance only (rotation robustness curve)
d_time = w1|Δscale| + w2(1−cos Δφ) + w3·1[dir≠]
```

**The hot path does not perform continuous group minimisation.** `min_{R∈SO(3)}` is the dominant cost of every comparison, is prone to local minima on high-dimensional representations, and cannot be guaranteed real-time. The correct approach is **the same path as option B of §3.1**: use the pose `R̂` already estimated by the spatial head to rotate both sides into the same reference frame, then take the Euclidean distance — this is in any case the engineering form of "mental rotation", and no further optimisation need be solved.

**The division of labour between the two paths**: the hot path (online comparison) uses normalisation; the offline path (drawing the "rotation robustness curve" at acceptance) alone uses continuous minimisation, because what it must give is an **upper bound** — namely "how much remains even at the best-matching angle". The two numbers mean different things: normalisation gives "how similar they are after aligning by the estimated pose", minimisation gives "how similar they could be under some pose". **Using the latter as the former systematically overestimates identity.**

**This quantity is the computable version of "the decay of feature signal strength after rotation"**: how much of the feature remains after an object has turned through a certain angle is now a scalar whose curve can be plotted.

### 3.4 Output Form: From "Feature Vector" to "Response-Function Parameters θ" (Key Definitional Correction)

The preceding three sections assume by default that each head outputs a feature vector z. According to the core type definition of this specification (framework 2.6), **the output should be the parameters θ of a condition–response function**:

**But "declaring that θ is output" is not in itself outputting θ** — the declaration layer and the formula layer must be connected, or else the three heads will still learn feature fields, and the "extrapolation test" will have no carrier. There is only one way to connect them: **θ must be the bottleneck between the representation and the observation**.

```
z / f_eq  ──E──▶  θ (low-dimensional)  ──D──▶  evaluate at an arbitrary condition
             bottleneck              decoder
```

The two corresponding losses have already been written into §3.1 and §3.2: `L_θspace` (9 SH coefficients reconstruct the entire normal field) and `L_θtime` (3~5 relaxation parameters evaluated at all spans). **The criterion is direct: if the segment `E→θ→D` is removed, the extrapolation test should fail** — if extrapolation still holds after removal, θ is decoration and the real information is still in z.

```
θ ≜ Param[ f : condition → response ]
```

**Redefinition of the three head outputs**:

| Head | Original output | Changed to |
|---|---|---|
| Spatial head | Depth map / 3D features z | **Angular response parameters** (SH coefficients) + shape locator |
| Temporal head | Temporal signature vector | **Temporal response parameters** (exponential / power-law coefficients) + scale domain |
| Object head | Identity embedding e | **Material-property response parameter set** + individual-identity components (shape / texture / continuity) |

**Two classes of quantity that must be kept apart** (corresponding to framework 2.8):

```
Class-identity component  = material-property response θ_phys (external force / optical class / time / environment)   ← contains no shape
Individual-identity component = shape + texture + spatiotemporal continuity                    ← must contain shape
```

**Verdict and comparison are rewritten accordingly (but only half of it — do not read this as "distance is abandoned")**:

- **Material-property / class comparison**: `S_θ = exp(−D(f_a, f_b)/τ)`, where `D` is the **response-function overlap** (evaluate point by point on the same condition grid, then compare)
- **Individual identity**: **still uses `S(a,b)` from §3.3** (`d_SO3` + `d_time`); not abandoned

What is abandoned is "using embedding distance to judge **class**", not embedding distance itself — individual identity has, after all, only one pose and only one instant, and distance is an appropriate metric there.

**The division of labour among four kinds of comparison (this table resolves the "distance vs transformation" question that recurs throughout the document)**:

| What is judged | What is used | Precondition |
|---|---|---|
| Individual identity | `S(a,b)` (SO(3) normalisation + temporal-signature distance) | Same instant or short window, same individual |
| Same class, **same config** | `D` (response-function overlap, compared pointwise) | The condition grids are identical, so direct alignment is possible |
| Same class, **across configs** | `T_ij` (solve for the transformation, §7.3) | The condition coordinates differ; **pointwise comparison is not possible** |
| Class membership, across objects | π-group matching (§7.6 A-6) | The class table has been built |

**The key distinction**: `D` is usable only when "both sides stand on the same condition grid"; as soon as the configs differ, `T` must first be solved to bring the coordinates into correspondence, and only then can comparison be made. Using `D` for cross-config comparison is exactly the "mistaking different coordinates for different sources" criticised in §7.3.

**Starting suggestions for parameterisation**: begin with SH of order 2 (9 coefficients), add up to order 4 when refining at L1/L2; use a simplified model for BRDF (diffuse + specular + emissive components); for the external-force response estimate only two discriminants, "slope of the linear region + whether it recovers on unloading" (enough to separate rigid / elastic / plastic); for the temporal response use two terms, a single exponential plus a power law.

**θ must carry a config (a hard constraint added here)**:

```
θ = Θ(config),   config = (dimension set, precision, time window, spatial scale)
```

The same object has different θ under different configs — that is not a contradiction but a difference of index (see methodology 7.9 in detail). **Any θ at this layer must therefore be stored and compared together with its config; a θ without a config is comparable with no other θ, and it is impossible to tell whether it should coexist or be corrected.**

**Knock-on changes brought by this correction**:

1. The identity embedding is no longer used for class comparison (it is an appearance projection, not an invariant); it serves only individual identity;
2. Prototype-library entries become **a stored set of θ slices + config index + admissible transformation group G + scale domain of applicability + refinement routing** — **they do not store a "θ distribution"**. A distribution (mean / variance) is a variant produced by averaging across slices and is a prohibited item: averaging across configs is a type error, and the mean points at no real condition. (**Note the distinction**: the individual embedding `e_track` may use EMA; that is streaming smoothing inside the same config bucket, see §10 item 5; **θ slices may not use any averaging, EMA included**.)
3. Refinement becomes "adding higher-order coefficients", with the lower-order result retained and superposed (not recomputed).

**S(a,b) and the T of §7.3 are not the same kind of quantity, and their uses are not interchangeable**:

| Quantity | What it judges | Method | Why |
|---|---|---|---|
| `S(a,b)` (3.3) | **Individual identity** (is it the same one) | Solve for a **distance** (including the nearest point on the SO(3) orbit) | One object has only one pose at one instant; distance is usable |
| `T_ij` (7.3) | **Class co-origin** (is it the same class) | Solve for a **coordinate transformation** | The two observations are different slices of the same function; solving for a distance systematically misjudges "different coordinates" as "different sources" |

**In one sentence: to judge "is it the same one", use distance; to judge "is it the same class", use transformation.** Mixing the two is the most easily misread point of this layer, and the main divergence from mainstream practice.

---

## 4. Physics-Constraint Residual (Dual Use: Training Signal + Fault Diagnosis)

```
R_kin   = ‖ Δp_visual − ∫∫ a_imu dt² ‖²           kinematics (visual displacement vs IMU double integration)
R_event = Σ_events ‖ t_visual − t_imu − t_clock ‖²  the three agree on event instants
R_period= ‖ P_visual − P_imu − P_clock ‖²           period agreement

L_phys = Σ R²
```

**The same set of residuals has two uses**: suppress it during training (forcing the representation to satisfy physics), monitor it during inference (exceeding the threshold → trigger channel localisation: which channel is wrong). This conforms to the economy of "one mechanism, two uses".

---

## 5. Total Loss and Three-Stage Training

```
L = λ_s L_space + λ_t L_time + λ_o L_obj + λ_p L_phys + λ_r L_div
```

| Stage | Training content | λ_s | λ_t | λ_o | λ_p | λ_r | Reason |
|---|---|---|---|---|---|---|---|
| **One** | Space + time (the two hardest anchors) | 1.0 | 1.0 | 0 | 0.3 | 0.01 | First steady the backbone with the two absolute supervisions, gravity and acceleration |
| **Two** | Connect the object head | 0.5 | 0.5 | 1.0 | 0.3 | 0.01 | Spatial structure and temporal signature have taken shape; clustering is accurate only then |
| **Three** | Joint fine-tuning | 0.3 | 0.3 | 0.5 | 0.5 | 0.005 | Physics-residual weight raised, forcing physical consistency |

**Why three stages are mandatory**: the object head depends on the **metric space** supplied by the first two (velocity = distance / time; identity = structure + signature). Training all three together from scratch leaves the object head's clustering objective at a loss while the metric is undetermined, and it readily collapses into "merge everything" or "split everything".

---

## 6. Training-Loop Pseudocode

```python
for epoch in range(E):
    for clip in loader:              # clip = (V, I, τ, truth)
        ###############################################
        # ① encode (dimension-agnostic: attach only provenance and statistical fingerprint, no type enumeration)
        ###############################################
        xv = vis_tokenize(V)                       # [K, Np, d] + e_src + e_stat
        xi = imu_tokenize(I)                       # [T, d]
        xt = time_tokenize(events(τ))              # [T, d] discrete event markers (none/dropped/rate_change/cross_clip)
        e_rate = seq_rate_embed(τ)                 # [d] temporal scalar parameters: Δτ̃ level / jitter / drop rate / calibration state
        X  = interleave(xv, xi, xt, src_id, stat_fp, meta)   # [N, d]
        X  = inject_global_cond(X, e_rate)         # e_rate takes the bypass (prepend / modulate); it does not compete in attention

        ###############################################
        # ② backbone + reinforced masking (prevents the identity shortcut)
        ###############################################
        X_masked = mask_visual_tokens(X, p=MASK_P)
        Z = backbone(X_masked, w_src=reliability_weights(src_sigma))  # factorized spatiotemporal attention + causal mask + 1/σ² weighting
        Z = unmask_restore(Z)                      # fill back with visible-token representations (or compute the loss only on visible positions)

        ###############################################
        # ③ three heads
        ###############################################
        D_hat, g_hat, f_eq = space_head(Z)
        z_time, alpha, lam = time_head(Z)          # lam = expected look-back distance of each head
        tracklets = build_tracklets(f_eq, D_hat, I)
        e_track   = fuse_identity(tracklets)

        ###############################################
        # ④ losses
        ###############################################
        L_s = L_depth(D_hat, truth.D) + L_grad(D_hat, truth.D) \
            + L_grav(g_hat, gravity_from_imu(I)) \
            + L_reproj(D_hat, I, V) \
            + L_equiv(f_eq, V, pose_norm=True) \
            + L_theta_space(f_eq, D_hat)       # θ_SH bottleneck → reconstruct the normal field (§3.1)

        L_t = L_multi(Z, spans_ms=[30, 150, 1000, 5000]) + L_order(Z) \
            + L_rate(Z, I) + L_period(Z) + L_event(Z) \
            + L_theta_time(Z, spans_ms=[30, 150, 1000, 5000])   # θ_time evaluated at all spans (§3.2)

        L_o = L_id(e_track) if stage >= 2 else 0.0
        L_p = R_kin(V,I,τ)**2 + R_event(V,I,τ)**2 + R_period(V,I,τ)**2
        L_r = -variance([log(lam[l,h]) for l,h in heads])   # scale diversity

        L = λ_s*L_s + λ_t*L_t + λ_o*L_o + λ_p*L_p + λ_r*L_r

        L.backward(); clip_grad(1.0); optimizer.step()

        ###############################################
        # ⑤ prototype-library update (no gradient)
        ###############################################
        memory_bank.update(e_track, promote_rule=DUAL_THRESHOLD)
```

---

## 7. Class Extraction, Regime Assignment and Analogy: The Eight Algorithms

**This section is the direct downstream of §3.4**: having changed the object-head output there to θ, this section specifies how to compute the signature of "a class" from the sequence of θ over multiple observations, and how to perform regime assignment. For the motivation at the specification layer see `Phase 1 Spec` §4.5 (three axes, slices, alignment) and §4.6 (scene, protocol, samples); this section gives the algorithms only.

### 7.0 Symbol Conventions

```
O_k          the k-th observation (one spatiotemporal sequence)
C_k          the subset of conditions swept by that observation (config: viewpoint / illumination / external force / time / scale)
F(·; θ)      the form family of the response; the form is given by physics, θ are the parameters
f_k = F(·; θ_k)|_{C_k}   the slice of the k-th observation
G            admissible transformation group (the condition / shape changes admissible within a class)
overlap      C_i ∩ C_j
```

**`θ` has exactly one meaning in this document: the parameters of a condition–response function.** Wherever "the tolerance in the logarithm" is meant, write `λ_g` (granularity tolerance / water level) — never `θ_g` or `θ`: mixing the two makes the formula flip meaning within two pages, without raising an error. For the full symbol table see methodology 6.4 (`θ` / `Θ(config)` / `λ` / `g_t` / `S_j` / `σ²_j` / `D_j^spec` / `p_j`).

**One discipline that runs through the whole section: every cross-observation comparison acts on the "independent variable (condition)", never on the "response value".** That is, what is compared is "how the same function looks in different coordinate systems", not "whether two responses resemble each other".

### 7.1 Algorithm A-1: Three-Axis Sample-Pair Construction (No Labels Required)

**Purpose**: organise raw acquisition records into three classes of comparable observation pairs, for use by A-3.

```
Input:  record set R = { (id_obj, id_proto, config, O) }
Output: PairSets = { pairs_A, pairs_B, pairs_C }

① pairs_A: same id_obj, different config (any of protocol / viewpoint / illumination / time / external force differing)
     Use: measure condition dependence → obtain the response signature
② pairs_B: different id_obj, but the same material-property label (if human labels exist) or already judged co-origin by A-4;
     and the shape / size difference exceeds a threshold
     Use: measure shape invariance → decide whether that attribute is a true material property
③ pairs_C: different id_obj, identical shape (3D shell IoU > 0.95), different material-property labels
     Use: falsify "optics / shape is sufficient"
```

**Boundary on the use of labels (this does not conflict with §1.5, but the distinction must be made)**: the "material-property labels" here are used only **to organise validation sets and compute acceptance metrics**; they **enter neither the network nor the loss, nor serve as input features**. What §1.5 prohibits is "type enumeration entering the network", not "humans using labels to check the network" — these are different matters, and conflating them yields the wrong conclusion (believing that using labels violates the primacy of dimension). If no labels exist, follow the substitution rules below.

**Criterion (the substitute path when no labels exist)**: axes B and C cannot be constructed directly without labels; two substitution rules then apply:

1. **Substitute for axis B**: take "clusters whose shapes differ greatly but whose signatures are already stable under axis A" as candidate classes, and form pairs_B from their pairwise members
2. **Substitute for axis C**: form pairs_C from pairs with high appearance similarity but strongly divergent axis-A signatures (such pairs are themselves "suspect" and serve exactly as a falsification set)

**Failure mode**: if pairs_B is empty (all samples share one shape), the material-property qualification criterion is unavailable — every attribute can then only be marked "qualification unverified" and must not be written into the class signature. This is the algorithmic form of the prohibition in §4.5.9 item 5.

### 7.2 Algorithm A-2: Solvability Pre-Check (Executable Before Training)

**Purpose**: before training, turn "can this be solved" into a per-dimension computable judgement (corresponding to the reverse water-filling allocation of `Spec` §4.5).

```
Input:  noise variance σ²_j of each dimension (given by channel calibration, independent of the model)
        signal variance S_j of each dimension (**the variation actually observed under that config**, variance basis)
        channel-specification dynamic range D_j^spec (**prior upper bound only**; not a source of information)
        task granularity tolerance λ_g (given by the downstream decision equivalence class)
Output: solvable dimension set S, unsolvable manifest U, bits b_j each dimension can contribute

for each dimension j:
    # ① indifference veto: this dimension does not vary at all under this config (including constant channels)
    if S_j == 0:                    b_j = 0
    # ② noise threshold: noise already covers the difference required by the granularity
    elif σ²_j >= λ_g:               b_j = 0
    # ③ how many bits are needed (by granularity) vs how many can be obtained (by SNR): take the smaller
    else:
        b_j_need  = log2( S_j / λ_g )            # the maximum number of levels distinguishable at this granularity
        b_j_avail = 0.5 * log2( S_j / σ²_j )     # the bits genuinely obtainable at the current precision
        b_j = max(0, min(b_j_need, b_j_avail))
    if b_j == 0:  U ← U ∪ {j}
    else:         S ← S ∪ {j}

return S, U, {b_j}
```

**`b_j_need` and `b_j_avail` are two distinct constraints; taking the smaller is not a compromise but an intersection** (the same basis as methodology 6.4, where they are called `need` / `avail`):

| Constraint | Form | Answers | Where using it alone goes wrong |
|---|---|---|---|
| **Need** (rate–distortion, reverse water-filling) | `log₂(S_j/λ_g)` | To reach granularity `λ_g`, how many bits must this dimension transmit | Still gives the illusion of "obtainable" when noise covers the signal |
| **Available** (signal-to-noise ratio, the ceiling of noisy observation) | `½·log₂(S_j/σ²_j)` | How many bits this dimension can actually transmit | Allocates precision far beyond what the decision requires (water-filling) |

`min` takes the intersection of "what should be given" and "what can be given". These are not two mutually substitutable formulas but two constraints on one and the same allocation problem — **drop either one, and the criterion errs systematically in one direction, without raising an error**.

**Why the numerator must be the "observed" `S_j`, and must not be the specification dynamic range** (this is the easiest point to get wrong, and the consequence is exactly inverted): a specification saying that a channel has a range of ±100 does not mean it actually varied in this scene. **If `D_j^spec` is taken as the numerator, a constant channel will be judged highly solvable because "its range is large" — and the indifference veto fails completely.** A constant carries zero bits only when the numerator is the observed variance. `D_j^spec` has exactly one correct use: to supply a prior when observations do not yet exist, and to flag a calibration anomaly when `S_j > D_j^spec`.

**Constant ⇒ `b_j = 0` is the correct behaviour of this criterion, not a defect** — it is the form of the "indifference veto" at the dimension layer, and it has **no exception**: no "ruler-type dimension" is exempt (see §1.6). Direction, temperature and time graduations, when they do not vary under the current config, likewise provide no support for any verdict and likewise do not enter the signature; when a unit conversion is needed, read the metadata; it need not enter the representation.

**The direction must not be written the wrong way round (this is the only place where the criterion is silently inverted)**: if **noise is put in the numerator** (`½log2(σ²_j/λ_g)`), then the larger the noise, the more "solvable" the dimension is judged, while extremely small noise is written into the abandonment manifest `U`. **The result is that the system abandons clean dimensions and retains high-noise ones, and raises no error.** As written, noise appears only in the denominator (signal-to-noise ratio), with two gates in parallel (indifference, noise covering the granularity).

**The sources of the three quantities must be distinguished; this is the only implementation risk of the formula**:

| Quantity | Meaning | Supplied by | Must not come from |
|---|---|---|---|
| `S_j` | The **signal variance actually observed** for that dimension under that config (constant ⇒ 0) | The scatter of repeated observations, binned by config | Channel specification, training residuals |
| `σ²_j` | The **noise variance** of that dimension (same power basis) | Channel calibration (the scatter of repeated measurements of the same target) | Training residuals |
| `λ_g` | Granularity tolerance | The downstream decision equivalence class | Model self-selection |
| `D_j^spec` | Channel range (**prior upper bound; enters the formula only for clamping and anomaly reporting**) | Device specification | Must not substitute for `S_j` |

**Dimensional check (without it you obtain a false bit count that raises no error)**: both `log2(S_j/λ_g)` and `½log2(S_j/σ²_j)` require numerator and denominator to be **the same variance / power**. If any term is substituted as an "amplitude" (first power), the ratio has the dimension `1/amplitude`, the argument of `log2` is then not dimensionless, and **the computed "bits" are meaningless, and no error is raised** — the same nature as the "silent failure" repeatedly stressed in this document.

```
✓ S_j, σ²_j, λ_g all taken as variance (amplitude²)        →  the ratio is dimensionless
✗ any term taken as amplitude (first power)                →  the ratio carries dimensions; log2 is undefined
```

There is only one implementation rule: **all three on the same basis**. Specifications often state "dynamic range ±X units" (an amplitude); convert to variance first (`X²`, or `(2X)²/12` for a uniform distribution) before any comparison, and never plug in X directly.

**This criterion governs two things at once, so two sets of rules are unnecessary**: both constants (`S_j=0`) and high noise (`σ²_j≥λ_g`) land on `b_j=0`. **"No change" and "cannot be resolved" are, in engineering, the same conclusion — at this granularity the dimension provides no support for any verdict.**

**Three interpretations (which determine its use)**:

| Result | Meaning | Action |
|---|---|---|
| `b_j = 0` | This dimension carries no information at this granularity | **Change sensor or change granularity**; extra compute is useless |
| `b_j` small but non-zero | This dimension is only weakly solvable | Allowed into the signature, but must be marked low-weight with a gap |
| `b_j` large | This dimension is the main load-bearing one at this granularity | Prioritise acquisition, prioritise calibration |

**Key property**: the inputs of A-2 are independent of the model, so it is **the only algorithm that can answer "will this path work" before training**. It is also the first version of the gap manifest: `U` is written directly into the "gap" field of the class signature.

**Second companion: the π-group completeness check (specific to the mechanics domain; computable purely a priori)**

A-2 answers "whether this dimension is solvable", but it assumes the variable list is correct. In the mechanics domain there is a more upstream inventory — **requiring no observation at all, only dimensional analysis**:

```
Upper bound on independent π numbers   n_π = n_var − n_dim        (Buckingham)
π numbers actually used                k
gap                                    n_π − k
```

| Check | Criterion | Consequence of failure |
|---|---|---|
| Completeness of the variable list | Are all variables involved in the governing equations included | The π-number system is systematically short, and **the analogy is then certainly wrong, without raising an error** |
| Are there enough π numbers | `k ≥ n_π` | Insufficient dimensionality of the class space; write into the signature's "gap" |
| Are the π numbers independent | Rank of the Jacobian matrix = k | Redundant π numbers inflate the dimensionality and are **misjudged as "complete"** |

**This is the only place in the whole document where "a dimensional gap can be inventoried a priori".** In domains such as semantics and illumination, a missing dimension produces no residual and can only be stumbled upon by heterogeneous observers; in the mechanics domain a missing π number can be computed — because it has dimensions and can be counted.

**Its boundary must also be annotated honestly**: Buckingham gives an **upper bound**; it guarantees "at least this many are needed", not "these are enough once chosen". The selection of variables still depends on a judgement about the mechanism (if one variable is missed, the π count is one short, and this inventory itself cannot detect it). **So what it inventories is "whether the number suffices", not "whether the right ones were chosen".**

**Companion: the saturation criterion (when to stop for the same config)**. A-2 answers "whether this dimension can be solved", but not "how much more must be acquired". The latter follows methodology 7.9.1:

```
If, after N consecutive new acquisitions, the estimate of σ²_j changes by < ε
   (equivalently: the frequency increment no longer changes the achievable bits b_j of that dimension)
  → this dimension is saturated under that config; further acquisition is pure redundancy and should stop
  → switch config instead (extend the domain)
```

**Division of labour in one sentence: A-2 governs "whether to acquire"; the saturation criterion governs "when to stop".** Lacking the former, channels are built in vain for unsolvable dimensions; lacking the latter, sampling repeats indefinitely after saturation.

**Failure mode**: if σ²_j is estimated from "model residuals", it becomes coupled to the model and loses its pre-check meaning. **It must be estimated from channel calibration (the scatter of repeated measurements of the same target)**, never from training residuals.

### 7.3 Algorithm A-3: Slice Fitting and Cross-Slice Alignment (Solve for a Transformation, Not a Distance)

**Purpose**: for a pair of observations, fit each slice first, then solve for the transformation T_ij that aligns the two coordinate systems.

```
Input:  O_i, O_j (and their configs), form family F(·;θ), admissible transformation class T (see table below)
Output: T_ij, alignment residual r_ij, overlap size n_ij, conditioning κ_ij

① local fitting
   θ_i ← argmin_θ  Σ_{x∈C_i} ||F(x;θ) - O_i(x)||²
   θ_j ← likewise
①b overlap conditioning pre-check (new; precedes solving for the transformation)
   n_ij  = |C_i ∩ C_j|
   κ_ij  = (effective rank of the overlap points, condition number)      # identifiability relative to the number of free parameters
   if n_ij == 0         → return UNALIGNABLE
   if κ_ij ill-conditioned → return ILL_CONDITIONED (do not enter ②)
② solve for the transformation (only on the overlap C_i ∩ C_j)
   T_ij ← argmin_T  Σ_{x∈C_i∩C_j} || F(x;θ_i) - F(Tx;θ_j) ||²
③ output
   r_ij = the optimal residual of the above (normalised by n_ij)
   conf_ij = f(κ_ij)                    # confidence of the residual, monotonically decreasing with conditioning
```

**T admits only four parameterisations (corresponding to the four forms in `Spec` §4.5.4)**:

| Form | Parameterisation | Free parameters | When to use |
|---|---|---|---|
| Affine | `Tx = αx + β` | 2 | Same dimension, different sub-ranges (temperature range, intensity range) |
| Projection | `Tx = Px` (dimension deletion) | 0 | Different subsets of dimensions; the deleted dimensions must be proven indifferent — **the computable definition of "indifferent" is precisely `b_j = 0` from A-2** (that dimension carries no information at the target granularity). Otherwise "proving indifference" has no anchor and degenerates into verbal assertion |
| Coarsening | `Tx = window mean(x; w)` | 1 | Different resolutions |
| Scale | `Tx = x/λ` | 1 | Different time windows (the two images of viscoelasticity) |

**Why "solve for a transformation" rather than "compare distances"**: the two observations are two slices of the same F, and the correct relation is a coordinate transformation. Solving for a distance judges "co-origin but different coordinates" as "different sources" — this is the systematic error of every embedding-alignment method.

**Failure modes (four; all must be returned explicitly, never silently)**:

1. **n_ij = 0** (no overlap) → return `UNALIGNABLE`; make no inference
2. **Overlap non-empty but ill-conditioned** (`κ_ij` ill-conditioned) → return `ILL_CONDITIONED`. **This is the most dangerous tier**: `n_ij ≥ 3` does not imply that the parameters are identifiable — an affine map has 2 free parameters, and if the overlap points crowd into a narrow band (for example, two illumination scans overlapping only in a very narrow intensity interval), the covariance of α and β explodes, and the solved `T_ij` exists numerically but not meaningfully. The residual `r_ij` then appears small (it overfits those few points), and using it as a merging criterion will **merge two unrelated slices, with what looks like ample justification**. Handling: directly downgrade to "coexist without merging", and merge into the group-extension / extra-acquisition events (the same destination as the `G insufficient` case in §7.4)
3. **The `r_ij` of all four T classes (weighted by their `conf_ij`) exceed the threshold** → return `NOT_SAME_SOURCE`, flagged as suspected different classes or a dimensional gap
4. **The fitting itself fails to converge** (θ lands on the boundary) → return `FIT_FAILED`; that slice is registered only and does not enter merging

**How to judge conditioning (give an executable criterion, avoiding "by feel")**:

```
required points m = number of free parameters + 2          # affine m=4, scale/coarsening m=3, projection m=2
conditions: n_ij ≥ m and the covariance condition number of the overlap points cond < 1e3
      and the overlap points cover at least two segments along the parameter direction (no one-sided pile-up)
```

If not satisfied, `ILL_CONDITIONED`. **Note that the trustworthiness of `r_ij` decreases monotonically with `κ_ij`, so `r_ij` cannot serve alone as a merging criterion — it must be used together with `conf_ij`.** Using `r_ij` alone is the most likely source of false positives in this design.

### 7.4 Algorithm A-4: Consistency Merging / Coexistence Verdict

```
Input:  {T_ij, r_ij, n_ij} for all pairs, generators of the admissible group G
Output: merged signature set Sigs, coexistence records, gap events

For each pair (i,j):
    if n_ij == 0:                       → register, do not merge (UNALIGNABLE)
    elif κ_ij ill-conditioned (conf_ij below threshold):  → register, do not merge (ILL_CONDITIONED), merge into the extra-acquisition / group-extension event
    elif r_ij > r_thresh (rescaled by conf_ij):  → coexist, flag "suspected gap", trigger a gap event
    elif T_ij ∉ G (parameters beyond the range of G's generators):
                                        → coexist, flag "G insufficient", trigger a group-extension event
    else:                               → merge

Merge operation (key: not an average)
    Sigs[class] ← union(Sigs[class], slice_j)
    record overlap_divergence[i,j] ← the pointwise difference on the overlap (retained, not eliminated)
    update coverage ← coverage ∪ C_j
    update gap ← gap \ (the region newly covered this time)
```

**Three rules that must not be violated**:

1. **Parameter averaging is prohibited**: merging = union + retained divergence. Averaging θ across configs is a type error (`Spec` §4.5.9-1)
2. **Divergence at the overlap must not be smoothed**: it is the only beacon of a dimensional gap (7.7)
3. **Transformations outside G are neither merged nor discarded**: they coexist, and a "group-extension event" is recorded, for later judgement of whether a new dimension must be added

**Output signature (i.e. the class-signature record of §4.5.7)**:

```
signature = {
  name        : **bound by the interface layer** — this layer produces no name, only a signature that can be bound (see §11 boundary)
  θ_family    : a union description of the θ of each slice (not a mean, but a mapping of "which parameters at which conditions")
  admissible group G : the generators induced from the T_ij that have passed
  granularity : λ_g (a signature without a declared granularity is unusable; see methodology 7.8)
  undecidable intervals: outside the domain / inside the boundary band / at dimensional gaps / where evidence is incomplete
  gap         : U (the unsolvable set of A-2) ∪ uncovered intervals ∪ group-extension events
  evidence    : {slice list, T_ij records, r_ij, conf_ij, n_ij}
  version     : when overturned, **demote, do not delete** — keep the old version and the reason for the overturning; the old version becomes "held under which conditions"
}
```

**Relation to the prototype library of §3.3: two stages of one mechanism, not two parallel systems.**

| | §3.3 prototype | §7.4 signature |
|---|---|---|
| What it answers | Whether this cluster **looks like** the same one / the same class | What the **condition dependence of this class is, and over what range it holds** |
| Basis | Embedding distance `d_min < τ_new` | Transformation within the admissible group G, `T_ij` + alignment residual |
| Has a config? | No **self** config — but each member of the cluster carries its own θ config (see 3.4 item 2) | Yes: G and the coverage range have made the relations among configs explicit |
| Has a gap? | No | Yes (U ∪ uncovered ∪ group-extension events) |
| Maturity | cluster → candidate → verified → consolidated (four states; thresholds at the end of this section) | The formal record after consolidation (**only the consolidated state issues a signature**) |
| When overturned | Strength decays, sleeps | Demote, do not delete; keep the old version and the reason |

**The promotion path is a one-way arrow, and the four states and their thresholds must be defined in one place and referenced throughout** (otherwise "which maturity state runs A-3" will be answered differently by different readers):

```
① tracklet cluster (§3.3 stage a)
   ↓ threshold: cross-view recurrence ≥ N and survival length ≥ L
② candidate prototype
   ↓ threshold: as above (this is only a necessary condition for "multiple slices are available", not a sufficient one)
③ verified prototype            ← A-3 runs only in this state
   ↓ run A-3 (slice fitting + alignment to solve T) + A-4
   ├─ T ∈ G and r small and conf_ij good   → ④ consolidated → issue signature (this section) → formal record
   ├─ T ∉ G                        → no promotion; retain as "group-extension candidate", record a group-extension event
   └─ n = 0 (no overlap)            → no promotion; register only (a problem on the acquisition side, not a verdict problem)
```

**Final version of the three statements (the four states and thresholds follow this; the whole document references this table and establishes no other)**:

| State | Threshold | May run A-3? | May issue a signature? |
|---|---|---|---|
| ① tracklet cluster | — (inter-frame association only) | **No** | No |
| ② candidate | recurrence ≥ N and survival ≥ L | **No** (slices insufficient; alignment is bound to be ill-conditioned) | No |
| ③ verified | ② reached + awaiting alignment | **Only in this state** | No |
| ④ consolidated | A-3 passes (T∈G, r small, conf good) + high stability + intervention consistency | No longer runs (incremental observations go to A-4) | **Only this state issues a signature** |

**Why A-3 must be gated at "verified" rather than earlier**: the candidate state often has only a few slices, and the overlap `n_ij` is too small to satisfy the conditioning pre-check (the `ILL_CONDITIONED` of §7.3); the residual is then **small but untrustworthy** — letting it through yields a false merge that "looks like a successful alignment". So "A-3 must be run" and "sufficient data must be awaited" are two sides of the same sentence.

**Why issuing a signature must wait for "consolidated" rather than "verified"**: verification proves only that multiple slices can be aligned, not that they can be aligned **persistently**. Consolidation additionally requires stability (small scatter of recent `r_ij` and `conf_ij`) and intervention consistency — these two guard precisely against "this time it happened to line up". A signature is a formal record to be cited long-term, and demands more than a single alignment conclusion.

**Key rule: a prototype is only "similarity"; a signature is "holds".**

A prototype relies on distance (similar or not); a signature relies on transformation (whether they can intercommunicate within G). **The necessary condition for promotion from prototype to signature is having run A-3 with T falling inside G — "similarity" alone can never achieve promotion.** This is precisely why this design refuses "using clustering results directly as classes": clustering yields similarity, not holding.

**A consequence that must be remembered: the prototype library will have more clusters than there are signatures.** The difference is the part that "looks similar but has not been proven co-origin" — these are not garbage; they are **the target manifest for the next round of group extension or extra sampling** (corresponding to the dimensional-gap beacon of 7.7).

### 7.5 Algorithm A-5: Regime Assignment (Stress–Strain Curve Classification)

**Scope: Tier M.** Tier S (the default) has no controlled loading, so **the four-step reading that requires force calibration does not apply**; Tier S instead takes **A-5′ event-form reading** (see 7.5.1) — using only natural excitation events to judge "recovery / fracture / displacement / time scale", **without judging modulus or strength**.

**Purpose**: turn "rigid body / fluid / plastic / viscoelastic / undecidable" into a four-step reading of one curve. This is the most cost-effective step in the whole pipeline (`Spec` §4.6.5).

**Discipline: calibration values enter acceptance only; they enter neither training nor the signature.** A-5 / A-5′ are **rule-based reading**, not supervised learning — the criteria are curve shape (linearity, residual strain, hysteresis area, slope discontinuity), not a classifier learned from annotations. Human calibration values serve only as the reference answer at §9 acceptance, the same discipline as §7.1's "labels are used only to organise validation sets".

The consequence of not holding this line is concrete: once calibration values are used for training, regime assignment degenerates into a three-class network, and **the "grounds" field loses its meaning** (the network cannot say "which step supported this verdict"), whereas "grounds" is the entire warrant by which this verdict can be overturned and traced. **It is also the only place in the whole document where "using labels destroys the structure".**

```
Input:  loading curve {(ε_t, σ_t)}, including a loading segment and an unloading segment
Output: regime, grounds field, distance to boundary, gap

① linearity
   R² ← coefficient of determination of the linear regression σ = k·ε on the loading segment
② residual strain
   ε_res ← the ε when unloaded to σ=0
③ hysteresis area
   A_hys ← the area enclosed by the loading and unloading curves / work done during loading
④ slope discontinuity point (yield)
   ε_y ← the strain at which dσ/dε first falls below 0.1·k
```

**Criterion table (thresholds to be calibrated; only the form of the criteria is given here)**:

| Condition | regime | grounds field |
|---|---|---|
| `R² > 0.99` and `ε_res < 2%` | **elastic solid (rigid body)** | linear + recoverable |
| A plateau `dσ/dε ≈ 0` exists and `ε_res > 2%` | **plastic body** | yield plateau + unrecoverable |
| `A_hys > 5%` and `ε_res > 2%` | **elastoplastic / viscoelastic** | hysteresis + residual |
| No plateau, no hysteresis, ε keeps growing while σ does not | **fluid** | no fixed shape |
| The mutually exclusive conditions above hold simultaneously, or the curve is incomplete | **undecidable** | insufficient grounds |

**The output must carry four fields** (consistent with the signature of `Spec` §4.5):

```
{ regime, grounds (which step supports it), distance (e.g. ε - ε_y, or the margin of R² from its threshold), gap (missing loading segment / missing unloading segment / insufficient strain range) }
```

**Failure mode**: a loading segment only, with no unloading segment → "recoverability" cannot be judged, and `undecidable` must be returned; the default must not be elastic. This is the most common source of error, and the easiest way to manufacture a false positive that "looks like a rigid body".

#### 7.5.1 Algorithm A-5′: Event-Form Reading (The Default Path for Tier S)

**Tier S has no means of applying force, but it can "wait" for mechanical events.** This algorithm reads **form** from the event window, not **amplitude**.

```
Input:  the three-channel sequence of the event window (t_e − T_pre, t_e + T_post)
        the shell before and after the event (§3.1) and the track list (§3.3)
Output: form, grounds, confidence, gap

① shell change
   Δ_shell = pointwise deviation of the post-event shell from the pre-event one (normalised by the characteristic scale)
② recovery judgement
   does Δ_shell fall back below δ_shell within T_post
③ splitting judgement
   number of tracks after the event > 1, and each sub-track survives > N frames
④ displacement judgement
   centroid displacement after the event / characteristic scale
⑤ time scale
   if recovery occurs, record τ_rec = the time required to recover to δ_shell
```

**Criterion table**

| Condition | Judged form | Note |
|---|---|---|
| `Δ_shell` falls back | elastic / rigid (form) | Only "rebound" is seen; **the modulus is unknown** |
| `Δ_shell` does not fall back, no splitting | plastic (permanent deformation) | — |
| track splitting | **fracture** | This is the only brittleness evidence available to Tier S |
| no `Δ_shell`, but displacement | rigid + pushed | Used together with "movability" |
| `T_post` truncated | **undecidable** | Evidence incomplete; extrapolation is not permitted |

**Four hard limits**

1. **Judge form only, not amplitude**: modulus, strength and friction must not be inferred back from the event — the excitation is uncalibrated (spec §4.6.8)
2. **Must not be mixed with A-5 conclusions**: the "elastic form" of A-5′ cannot substitute for the "elastic modulus" of A-5
3. **An event must have both a preceding and a following segment**: only the preceding segment (nothing acquired after the event) means "undecidable"; this is the most common source of false positives
4. **The recovery time τ_rec must carry a window declaration**: saying "it recovered" must simultaneously say "it recovered within T_post"; otherwise it is unfalsifiable

**Division of labour with A-5**

| | A-5 (Tier M, controlled) | A-5′ (Tier S, events) |
|---|---|---|
| Excitation | Known force | **Unknown force** |
| Can judge | modulus, yield point, recoverability | recovery / fracture / displacement / time scale |
| Output | `regime + parameters` | `form + confidence` |
| Applicable targets | graspable small objects | **large, non-interactable targets (mountains, buildings, boulders)** |

**Why Tier S needs this algorithm specifically**: for large targets, "whether it deforms, whether it fractures" is itself a material-property criterion — landslides, building cracks, and boulder disintegration can all be read from event form, without needing to know force values. **This path does not depend on an actuator, yet it is the only force-family determination applicable to non-interactable objects.**

#### 7.5.2 The Second-Stage Verdict: Failure Mode (One More Layer Above Regime)

Judging the regime alone (rigid / fluid / granular / viscoelastic) is not enough. **Asking "will it collapse" asks about the failure mode, not the regime** — and two objects with the same regime can have entirely different failure modes.

| Failure mode | Criterion | Typical objects |
|---|---|---|
| **Material failure** | Stress exceeds strength; the fracture surface passes through the material body | A single stone, glass, a test specimen |
| **Structural instability** | Controlled by structural surfaces (joints / seams / connections); block kinematics admissible | A mountain, masonry, an assembly |
| **Fatigue / accumulated damage** | Stiffness degrades under cyclic loading; a single load is far from the limit | Bridges, shafts, blades |
| **Environmental degradation** | Dominated by chemistry / water / temperature change; mechanics is only the result | Freeze–thaw, corrosion, weathering |

Key criteria (each of the two-stage algorithms supplies half):

- **Material failure** → take the strength point of A-5, or the "fracture" form of A-5′
- **Structural instability** → take the **displacement acceleration** form of A-5′ (an accelerating segment appears in the Stage curve), **without looking at strength**; this is precisely how landslide early warning is done
- **The two coexisting is the norm** (a mountain has both crushed rock and slipping structural surfaces) → output two modes with their respective grounds, and **do not merge them into one**

**Hard rule: composition cannot imply failure mode.** Stone has the material-failure mode; a mountain has the structural-instability mode — **same composition, two modes**. So `composition` and `failure mode` must be separate fields in the signature, and the latter can only be judged from θ_o (spec §0.5.3). Treating composition as failure mode is exactly "it is made of stone, so it will fail like stone" — the very inference to be rejected.

### 7.6 Algorithm A-6: Analogical Transfer and Groundability (**Lateral**: Same Resolution, Different Object)

**Purpose**: transfer "known X belongs to class K" into "Y belongs to class K", without measuring Y. This is the algorithmic form of "mechanical cognition does not depend on measurement" — **measurement is concentrated at a reference point for each π class, and the rest is carried by transfer**.

> **This algorithm handles lateral transfer only (same resolution, different object).** Vertical cross-resolution transfer (stone → mountain) is another matter: its product is a **candidate** rather than a verdict; see A-7 in §7.7. Mixing the two commits two errors at once — treating a candidate as a conclusion, and treating a verdict as an over-strong prior.

```
Input:  Y's θ_o (representation + config), Y's π-group, class table (each class holds a π prototype + tolerance δ + failure mode)
Output: class membership / rejection / undecidable, with the π tolerance and the "analogy" flag

① compute π(Y)    by dimensional analysis, obtain the dimensionless groups from θ_o and config
② check completeness  k(Y) ≥ n_π ?
               no → INCOMPLETE_PI (not analogisable; add dimensions first; see the π completeness check of A-2)
③ match        for each class K: |π_i(Y) − π_i(K)| ≤ δ_i  ∀i
               none passes → NOVEL (enter the queue of classes to be built)
               several pass → AMBIGUOUS (take the one with the strictest δ, or return undecidable)
④ failure-mode check  is Y's form (A-5 / A-5′) of the same kind as K's failure mode
               not the same kind → MODE_MISMATCH, reject the transfer
⑤ transfer     transfer K's verdict to Y; the product is flagged source=analogy + π tolerance + weakest link
```

**Four hard limits**

1. **No analogy without a π-group.** Without π, one can only find neighbours by embedding similarity — that is probabilistic alignment, which this design rejects wholesale
2. **π matching ≠ same class; ④ must be passed.** "Both are beams" can mean bending-controlled or shear-controlled; the π-groups can be nearly identical while the criteria are entirely different
3. **The bound type must be inherited**: a one-sided bound remains one-sided after transfer and **must not be used for ranking** (spec §0.5.1). The most common error in analogy is reading "low stiffness excluded" as "stiffer than the other one"
4. **Analogy must not close the loop**: "Y belongs to K" must not be used in turn to prove "Y's π agrees with K's". This is the reasoning version of "wrong in a compliant way"

**This algorithm simultaneously performs the groundability check** (spec §0.5.6): if an entry lacks a "representation" field, return `UNGROUNDED` — it cannot be tested by any observation and can only serve as reference; **it must not enter the verdict chain**. This turns "injection must carry a representation" from a documentary discipline into an executable gate.

**The four criteria of `UNGROUNDED` (upgrading it from "does a field exist" to "can it be pointed at")**: the existence of a field does not mean the expression is valid, so each must be checked in turn — fail any one, and the flag is downgraded with the reason written into the gap:

| # | Check | How it is computed in the algorithm | Return when it fails |
|---|---|---|---|
| Q1 | Expression exists | The channel set corresponding to that name is non-empty, and the channel has `b_j > 0` (A-2) | `UNGROUNDED_NO_SIGNAL` — **the numerical value itself does not constitute an expression**; it can only be stored as scale-layer metadata |
| Q2 | Distinguishable | The difference on which the expression depends > that channel's noise (`S_j/σ²_j` above threshold) | `UNRESOLVABLE` — output as "undecidable", and write into the gap |
| Q3 | Counterexamples distinguishable | That expression genuinely differs on pairs_C (same appearance, different material property) | `EXPRESSION_INCOMPLETE` — the expression lacks dimensions; must not serve as a basis for verdict |
| Q4 | Can be overturned | There exists an observable contrary piece of evidence that would overturn it | `UNFALSIFIABLE` — dogma; downgrade to reference |

**Q1 is the gate most easily fudged**: giving `E = 50GPa` makes people think "the expression is sufficient", but it is a **measurement result** with no counterpart in vision / IMU / timestamps. The rule is: **physical properties come from measurement; appearance features come from observation; injection can only take the observation route.** A pure measurement result can only be archived as scale-layer metadata together with the record (the same treatment as `e_rate`, §1.6), and does not participate in the verdict.

**"Imperceptible" must be returned in three types, and must not be merged into a single "unknown"** (spec §0.5.7) — the remediation cost of the three differs by an order of magnitude, and merging them discards the only possible next action:

| Return code | Meaning | Criterion | Next step |
|---|---|---|---|
| `CONST_IN_CONFIG` | **Relatively indifferent**: constant under that config, varying when conditions change | `S_j = 0` and the quantity was non-zero in some other config | **Change conditions and acquire again** (attitude / temperature / time window / external force) — an acquisition-scheduling problem, doable on the spot |
| `NO_CHANNEL` | **Channel missing**: there is no channel for that quantity | No mapping; `S_j` cannot be computed | Changing conditions is useless; **a channel must be added or the carrier changed** — a hardware problem; judge "undecidable" for this period |
| `UNRESOLVABLE` | **Insufficient resolution**: visible but not separable | `σ²_j ≥ λ_g` | **Raise precision or change granularity** — a budget problem; the cost can be computed via A-2 |

Of the three, `CONST_IN_CONFIG` is most easily misjudged as `NO_CHANNEL`: treating "I did not see it vary this time" as "it can never be seen". The criterion is **whether a non-zero `S_j` has ever been observed under another config** — if yes, it is the former; only with no record does it fall back to the latter (and then flag "to be verified" rather than "does not exist").

**These four are verification, not specification** — the order must not be reversed. An expression is not something we write down and hand to the network to fit; it is something we **guide it to discover from the data**, and verify afterwards:

```
data + conditions + task  →  the network extracts some signal  →  bind a name afterwards
                          ↑ discovery (training)                ↑ binding (LLM proposal + A-6 verification)
```

In our pipeline, "conditions" are supplied by **the three axes of A-1** (same object under multiple conditions / same material property in multiple shapes / same shape with different material properties — precisely the set of observations that makes difference visible), and "task" is supplied by **the three-head losses of §3** (prediction, discrimination, cross-view consistency). **Only both together constitute "guidance"; data alone lets the feature be vetoed as constant, and conditions alone give it no chance to be raised on its own.**

Issuing the representation correspondence as a specification is equivalent to writing the answer for the network: it will either recite the wording, or learn the definition as a label-classification head. **Neither produces "understanding" — understanding is that this signal exists in its own representation and is used by the task.**

**Warning about the greatest failure mode**: when one π number is missed, ①②③④ can all pass, and ⑤ gives a **completely confident wrong transfer**, with no residual or anomaly whatsoever. The π completeness check of A-2 must therefore come first — **this is the only mechanism in the mechanics domain that can inventory gaps in advance; no other domain has one.**

**Difference from A-3/A-4 (easily confused; must be distinguished)**:

| | A-3/A-4 | A-6 |
|---|---|---|
| What it judges | Whether two observations **are co-origin** (the same class) | Whether a new object **can inherit** the existing verdict of some class |
| Basis | Transformation `T_ij` on the overlap | **π-group matching + the same failure mode** |
| Precondition | Overlapping conditions | A class table already built |
| Product | merge / coexistence | transfer verdict / rejection / class to be built |

The former builds classes; the latter uses them. **Without A-6, classes are built but cannot be used** — every object would have to be measured afresh, which falls back to enumeration.

**Cost implication (the entire reason this algorithm exists)**:

```
number of measurements required ∝ number of independent π classes          (not the number of objects)
a new object arrives → compute π → retrieve the class → transfer → measure only when π falls in an empty region
```

Human physics works exactly this way: nobody has measured the load capacity of every bridge, yet every bridge has been judged as to whether it can bear the load.

### 7.7 Algorithm A-7: Vertical Construction and Narrowing (**Vertical**: Same Object, Different Resolution)

**Purpose**: using the known parameters of a lower-resolution layer, **construct** a candidate parameter family for a higher-resolution layer, then narrow it with observations from the higher layer. This is the "stone → mountain" path, and the algorithmic form of an existing human method.

**The fundamental difference from A-6**: A-6 gives a verdict; A-7 gives only candidates. **A candidate cannot be used to answer directly; it must first be narrowed by observation.**

```
Input:  parameters of the lower-layer units (θ_m or θ_o) + hierarchical relations (composition / topology / scale ratio)
        the observation set of the upper layer O_upper (with config and resolution)
Output: candidate space C (feasible parameter domain) + gap U + convergence state

① fix the layer     declare the resolution layer of this run (continuum / block / granular), fixed into config
                  undeclared → return LAYER_UNSPECIFIED directly, perform no construction
② extract combination quantities  extract quantities that exist only at the upper layer from the hierarchical relations:
                  structural-surface spacing, block size distribution, connectivity, weak-zone fraction, scale ratio (b/L)
③ construct candidates    C₀ = lower-layer parameters × feasible ranges of the combination quantities
                  what is obtained is a **parameter domain**, not values
④ narrow            C₁ = C₀ ∩ { the domain permitted by the observations of θ_o }
                  narrowing can only be done by O_upper, not by re-tuning the lower-layer parameters
⑤ judge convergence |C₁| < |C₀| ? and the number of dimensions has not decreased ?
                  no → STALLED (the observations supplied no new constraint: a problem of acquisition or granularity)
⑥ conflict handling  O_upper rejects all of C₀ (C₁ = ∅)
                 → this is not "the lower-layer parameters are wrong", it is **a missing dimension** → propose a new dimension hypothesis → return to ②
                 → **prohibited** to go back and adjust the lower-layer parameters of ③ to fit
```

**Four hard limits**

1. **The product must be flagged `source=constructed` and marked "candidate"**. A candidate must not enter the verdict chain; it can only serve as the prior for the next observation
2. **Narrowing must not be skipped**: doing ③ without ④ amounts to pure deduction — downward inference alone cannot settle a case (spec §0.5.3)
3. **On conflict, add dimensions, do not tune parameters**: this is the hardest rule of the whole algorithm. Tuning parameters makes the candidate "fit", after which the missing dimension disappears permanently and an identification failure is disguised as a successful fit
4. **Construction is not permitted with an undeclared resolution**: mixing continuum and block descriptions misaligns the π space, without raising an error

**Convergence criterion (testable; the answer need not be right yet)**

```
per round: candidate volume ↓ and number of dimensions ↑ (increase only, never decrease)
K consecutive rounds with no decrease in volume and no increase in dimensions → STALLED
```

The value of this lies in the fact that **it does not depend on a reference answer**. Judging "whether this construction is effective" does not require knowing the mountain's true strength; it only requires seeing whether the candidate is narrowing — the same discipline as "monotonic improvement rather than approaching the true value".

**Interface with A-6**: only the upper-layer object after A-7 narrowing enters A-6 for lateral transfer (at which point it shares the same π space with other objects of that layer). **The order cannot be reversed**: fix the layer first, transfer second.

**Failure modes (four; all must be returned explicitly)**

| Return | Trigger | Consequence |
|---|---|---|
| `LAYER_UNSPECIFIED` | Resolution layer undeclared | Refuse construction (otherwise the π space is misaligned) |
| `STALLED` | Candidate volume not decreasing, dimensions not increasing | A problem on the acquisition side, not an algorithmic one |
| `EMPTY_WITHOUT_NEW_DIM` | C₁ = ∅ and no new dimension proposed | **Undecidable**; tuning the lower-layer parameters to force a fit is prohibited |
| `CANDIDATE_AS_VERDICT` | Downstream uses a candidate as a verdict | Acceptance judged non-conforming (spec §0.5.3 failure mode one) |

### 7.8 Algorithm A-8: Anchor Construction and Binding (Knowledge Keyed by Anchor)

**Purpose**: upgrade the signatures produced by A-4 into **addressable knowledge entries**, and downgrade names into their aliases. This step determines "what key the knowledge in the system exists under" (spec §0.6).

**Input**: signature records (produced by A-4), a list of name proposals (submitted by the LLM, possibly several candidates), the historical binding table for those names
**Output**: anchor records `A`, binding-table deltas, the classification of the three kinds of knowledge, **and the comprehension level of each name (L0–L3, spec §0.6.9)**

```
① anchor formation (extract fields from the signature; perform no rewriting)
   A.id       ← hash(condition axis, response-signature class, config digest)    # structural ID, not a hash of the name
   A.condition axis ← the condition dimensions and intervals covered by the signature
   A.response signature ← the shape of θ (how it changes, not numerical values)
   A.granularity ← λ_g
   A.evidence  ← {slice list, T_ij, conf_ij}
   A.gap       ← the manifest of the three kinds of imperceptibility (CONST_IN_CONFIG / NO_CHANNEL / UNRESOLVABLE)

② addressability check (the core of this section, and the step most easily skipped)
   address addr(A) = the coordinates in representation space at which it can be located
   implementation: addr = normalize( the low-dimensional encoding of θ ⊕ the intra-class mean of e_track ) ⊕ condition-axis labels
   checks:
     ├─ addr unstable (scatter of addr over repeated observations of the same anchor > τ_addr) → NO_ANCHOR_ADDRESS
     │   the cause is usually insufficient coverage of the condition axis: the anchor has not yet "grown solid"; return to A-3 to add slices
     └─ addr coincides with another anchor (intra-class distance < inter-class distance) → ANCHOR_MERGED
         this indicates it is really the same anchor; A-4 merging should apply, not binding two names

③ name binding (direction is unique: anchor → name)
   for each proposed name n:
     existing binding = bind(n)
     ├─ empty            → create a binding (n, A.id, config, source=LLM proposal, verification=A-6 result)
     ├─ already bound to an anchor with the same config → NAME_COLLISION
     │    this is not one name with two anchors, but "same name under the same config with different material properties" ⇒ must be resolved first
     │    handling: judge whether the two are two appearances of the same anchor (run A-3 to solve T); if not, **keep both anchors
     │          and flag the name as ambiguous**, write into the gap, and do not choose one
     └─ already bound to an anchor with a different config → legitimate (one name, many anchors)
          this is precisely the form of "names are layered by observation" from the overview in §7.0; queries must carry a config

④ unanchored diversion (three kinds of knowledge; see spec §0.6.5)
   ├─ has an anchor                                   → grounded    decidable
   ├─ no own anchor, but A-6 can find an anchor chain  → derived     can give interval / candidate, flagged one-sided / two-sided
   └─ no anchor and no chain can be built (interjections / emotion / politeness / aesthetics) → UNANCHORED  **can only be paraphrased, must not be judged**
       handling: build no anchor, do not downgrade into a "hypothesis", do not insert into any verdict chain; hand over entirely to the language layer

⑤ back-reference registration
   write A.id back into all downstream references of that name (rule entries, class table, transfer verdicts)
   rules referencing a non-existent A.id → UNANCHORED_RULE (explicable, not executable)

⑥ comprehension grading (one per name, for acceptance and capability statements)
   L0  no counterpart (falls in ker φ: emotion / tone / politeness / humour / aesthetics)      → UNANCHORED, not upgradable
   L1  has a channel, no anchor                                      → to be built; add three-axis acquisition
   L2  has an anchor, φ uncalibrated                                   → derived; can only give interval / candidate
   L3  anchor calibrated and φ testable                              → grounded, three-valued verdict + gap
   rules: no level-skipping (no direct L0→L3), downgrading permitted (demote on overturn, do not delete), L0 forms a separate table and does not enter the to-do list
```

**Criterion**: whether a name is "usable" requires three things to hold simultaneously — `addr` stable, `A.evidence` non-empty, `A.gap` stated. If any one is missing, that name can only output "undecidable" under that config, with the type of gap attached.

**Why `A.id` must not be a hash of the name**: names get rebound (merged when two words are found to denote the same material property; split when one word forks across configs), whereas the identity of an anchor should be stable with the **material-property response**. Using the name as the ID treats the alias as the entity — renaming would then require rebuilding the entire reference chain.

**Failure modes (four; all must be returned explicitly)**:

1. `NO_ANCHOR_ADDRESS` — the anchor has no stable position in representation space. **This is the only diagnostic code for "the knowledge was stored but cannot be used"**; do not treat it as noise
2. `ANCHOR_MERGED` — two anchors have coinciding addresses and are in fact the same one; they should be merged, not bound to two names
3. `NAME_COLLISION` — same name, different material properties, under the same config. **One must not be chosen and the other discarded**; keep both anchors and write into the gap
4. `UNANCHORED` — the third kind of knowledge. **Not a failure, but a classification result**; downgrading it into a "hypothesis" and then feeding it into the verdict chain amounts to asserting that a non-isomorphic observation dimension is "temporarily uncertain", which manufactures false positives that cannot be discovered

**Division of labour with A-6**: A-6 judges "whether this piece of knowledge can be tested by this observation" (the verification gate); A-8 judges "where this piece of knowledge hangs in the system" (addressing). The former governs admission, the latter representation. Only when both pass is knowledge both testable and usable.

### 7.9 Invocation Order of the Eight Algorithms

```
Offline (before training)
  A-2 solvability pre-check   → decides what to acquire, and which dimensions are abandoned at this stage
                              (also performs the π-group completeness check: whether the count suffices)
  A-1 three-axis sample construction → decides how samples are paired (substitution rules apply when no labels exist)

Online (after training, observation by observation)
  A-3 slice fitting + alignment → for each new observation, solve T against the existing records
  A-4 merge / coexist        → update signatures, trigger gap events or group-extension events
  A-5  regime assignment     → Tier M only: invoked when a controlled loading curve exists
  A-5′ event-form reading     → **the Tier S default**: invoked when natural excitation events exist
  A-6 analogical transfer    → once signatures exist: compute π for the new object → retrieve the class table → transfer or reject (**lateral**)
  A-7 vertical construction  → when crossing resolutions: fix the layer → construct candidates → narrow by observation → judge convergence (**vertical**)
  A-8 anchor construction and binding → signature becomes anchor, name becomes alias, unanchored diversion (**representation layer**)
```

**Four hard requirements on the order**:

1. **A-6 must come after A-4** — transfer is meaningless before the class table exists. Reversing the order degenerates into "using a single observation as the class prototype", which skips the entire work of A-3/A-4
2. **Step ② of A-6 must call the π completeness check of A-2** — otherwise an object missing a π dimension is taken to matching, and it **still matches** (the defect produces no residual). This is the precondition dependency most easily missed in the whole chain
3. **A-7 must fix the layer before transferring** — only the upper-layer object after A-7 narrowing enters A-6; otherwise objects from different resolution layers are used for lateral analogy, and the π space is directly misaligned
4. **A-8 must come after A-4 and be the sole entry point by which a name enters the system** — any path that bypasses A-8 and writes directly to the store by name will create entries with no address (unusable, and undiagnosable as to why)

**One engineering recommendation**: A-2 and A-1 should be run before the bench is built. Their conclusions affect how the bench is built (for example, if A-2 judges a dimension unsolvable, there is no need to build an acquisition channel for it). **Compute first, then build — far cheaper than discovering the shortfall after building.**

## 8. Key Hyperparameters (Starting Values; to Be Tuned to the Data)

| Item | Value | Note |
|---|---|---|
| d (hidden dimension) | 384 | A small model suffices; tens of millions of parameters |
| L (number of layers) | 8 | Factorized attention, compute controllable |
| heads | 6 | Gives Λ 6×8=48 scale observation points |
| patch P | 16 | Balances texture and compute |
| clip frame count K | 16~32 | **Determines only the observation density inside the clip, not the prediction span** |
| masking ratio MASK_P | 0.3~0.5 | Below 0.3 the shortcut is not blocked |
| prediction spans H | ≈{30ms, 150ms, 1s, 5s} by **physical time** | Must span two orders of magnitude; spans beyond the clip go to cross-clip stitching (§3.2) |
| consolidation thresholds N / L | 3 times / 30 frames | Dual threshold; starting values |
| prototype decay τ_decay | 10⁴ frames | Sleeps after long-term non-recurrence |
| `Δτ̃` quantisation levels | given by the channel sampling rate (33/16/8ms…) | Discrete and stable; keep the number of levels small, covering only sampling rates that actually occur |
| `e_rate` dimensionality | 16 | median Δτ level / jitter amplitude / drop rate / span / calibration state |
| Fourier J / f range (**event cameras only**) | 16 / 1Hz–1kHz | Covers microsecond-scale to second-scale events; not enabled on uniformly sampling cameras |

---

## 9. Correspondence with Acceptance Metrics

| Acceptance item | Algorithm-layer counterpart | Criterion |
|---|---|---|
| Identity retention rate | S(a,b) of 3.3 | Primary metric |
| Spatiotemporal dual perturbation | Viewpoint rotation + rate-change augmentation | A purely visual method should degrade markedly |
| **Anchor-removal test** | Remove the IMU at inference / remove `e_rate` and the temporal event markers | Retention of spatial / temporal judgements. **Two things must be checked on the temporal side**: relative time (order, rate comparison, periodic structure) should be essentially retained — it is learned from changes in the world; **the absolute second scale should degrade** (leaving only "steps"). If it still gives precise physical seconds after removal, the scale comes from elsewhere or from leakage, and must be investigated |
| False merge rate | False-positive merges in the prototype library | Guards against "merge everything" score-gaming |
| Rotation robustness curve | Decay of S(a,b) with viewpoint difference | Evidence of equivariance |
| Physics residual | R_kin/R_event/R_period | Also serves as fault diagnosis |
| **Extrapolation test** | θ of 3.4 evaluated at unseen conditions | Response prediction error at unseen viewpoints / illumination / instants. **Cannot be passed by memorising samples**; harder than classification accuracy. **Tier S form**: the criterion is not "whether the values are accurate" (Tier S gives only one-sided bounds / exclusion sets) but **whether outside the domain it correctly returns "undecidable" or a one-sided bound** — giving a precise value outside the domain is itself non-conforming |
| **Degradation invariance** | Artificially coarsen the observation granularity; require the output to be unchanged | Tests whether "low-precision acquisition + structural reconstruction" holds; a model with strong reconstruction should degrade gently |
| **Cross-calibration stability** | Same substance, different calibration / instrument / measurement point | The feature signature (shape of the response curve) should be stable; unstable ones can only serve as conventional projections, not as definitions |
| **Identity / individual separation accuracy** | Class verdict ignores shape; individual verdict must consider shape | After the shape changes, the class should still be recognised while the individual should not be — only when both hold is the structure correct. **Tier S judges class using only the optical family + scale + stability signature** (must not borrow the mechanical parameters of P3); Tier M may add P3 |
| **Regime assignment accuracy (Tier M)** | §7.5 algorithm A-5 (four-step stress–strain reading) | For P3 protocol samples, the agreement rate between the judged regime and the **human calibration value**; **a sample lacking an unloading segment must return "undecidable"** — returning "rigid body" is a false positive |
| **Event-form reading accuracy (Tier S)** | §7.5.1 algorithm A-5′ | For known event types (collision / drop / compression), the accuracy of the judged form (recovery / fracture / displacement / undecidable); **a missing post-event segment must return "undecidable"**; **any output that infers a modulus from form is non-conforming** |
| **Gap statability rate** | §7.2 algorithm A-2 (`b_j` and the unsolvable set U) | Whether the gap manifest of each output is non-empty and correct; whether a known unsolvable dimension is stably reported as "unsolvable" |
| **Granularity declaration completeness** | The `granularity` and `undecidable intervals` of the §7.4 signature | Every output must carry both the granularity and the undecidable intervals; **missing either one is treated as unfalsifiable, and acceptance is judged non-conforming** (methodology 7.8) |
| **Demotion traceability** | The `version` field of the §7.4 signature | An overturned signature must retain the old version and the reason for overturning; deletion is non-conforming — errors are boundary information, not garbage |
| **Alignment success rate** | §7.3 algorithm A-3 / §7.4 A-4 | Observations with overlap should merge successfully; **no overlap must return UNALIGNABLE, and an ill-conditioned overlap must return ILL_CONDITIONED**; neither may merge silently; and the "false merge rate of low-conditioning pairs" must be counted separately |
| **Common-mode perturbation robustness** | Common-mode injection in §1.1 (illumination gradient / gain drift / IMU bias / clock jitter) | The verdicts should be essentially unchanged after injecting the four perturbation classes; **the control group (trained without injection) must degrade markedly** — if both groups are stable, the injection is too weak, equivalent to not having built the capability |
| **Jitter / rate-change separation** (paired with the row above; both required) | `Δτ = Δτ^true + ε^jitter` in §1.3 and `e_rate` in §1.4 | Measure in two directions: **① inject zero-mean jitter only** → the temporal-scale verdict and the cross-clip span alignment **should be unchanged**; **② inject genuine sampling-rate switching / dropped frames** → the median `Δτ` and drop rate of `e_rate` **should change accordingly**, and the span conversion should be correct. **Testing ① alone would mistake "suppressing the genuine rate of change as well" for robustness; if ② is unchanged, the item is non-conforming** (it means the τ channel does not treat rate change as signal, or is using jitter as content) |
| **π completeness** | The π-group completeness check of A-2 | Before every analogy, `n_π` (the Buckingham upper bound) and `k` (the practical count) must be reported; **performing the analogy with `k < n_π` is non-conforming**; redundant π (insufficient Jacobian rank) is treated as "false completeness" |
| **Analogy compliance rate** | §7.6 algorithm A-6 | Every transfer must carry the π tolerance, the failure-mode check result, and the `source=analogy` flag; **transferring by similarity without a π-group = non-conforming**; an `UNGROUNDED` (missing representation field) entry entering the verdict chain = non-conforming |
| **Vertical construction convergence rate** | §7.7 algorithm A-7 | Every round of construction must report "candidate volume change + dimension-count change"; **K consecutive rounds with no decrease in volume and no increase in dimensions = STALLED** (recorded as an acquisition-side problem, not an algorithmic failure); **`CANDIDATE_AS_VERDICT` (a candidate entering the verdict chain) is non-conforming**; going back to modify the lower-layer parameters to fit after a conflict = non-conforming |
| **Anchor addressability rate** | §7.8 algorithm A-8 ② | Every knowledge entry must yield a stable `addr` (scatter over repeated observations of the same anchor ≤ τ_addr). The proportion of `NO_ANCHOR_ADDRESS` should fall as acquisition coverage rises; **a persistent failure to fall means the condition axis is not laid out broadly enough, not a model problem** |
| **Back-reference completeness** | §7.8 A-8 ⑤ + output protocol | Every verdict output must carry an anchor ID. **A verdict without an anchor ID is treated as non-conforming** — it cannot be asked "on which signal", and therefore cannot be overturned |
| **Unanchored diversion accuracy** | §7.8 A-8 ④ | Assessed in both directions: an `UNANCHORED` entry entering the verdict chain = non-conforming; **the reverse must be assessed too** — judging an entry that could have been grounded as `UNANCHORED` is equally non-conforming, otherwise the system could use "I am ungroundable" to evade all verdicts |
| **Comprehension grading accuracy** | §7.8 A-8 ⑥ / spec §0.6.9 | Three checks: ① **no level-skipping** (claiming L3 requires an anchor ID + a φ calibration record; missing either is a false claim) ② **L0 does not enter the to-do list** (a word falling in `ker φ` being listed as "anchor to be built" amounts to promising something impossible in principle) ③ **demotion traceability** (demote on overturn, do not delete) |
| **Temporal form-family mismatch detection rate** | The `FAMILY_MISMATCH` criterion of §3.2 | Construct objects known to contain rhythm / a step; when `L_θtime` grows, **`FAMILY_MISMATCH` must be reported together with the manifest of uncovered components**; reporting it but only widening the `θ_time` dimensions = non-conforming (that is "tuning parameters to disguise missing dimensions"); falsely reporting a mismatch on clean time series also loses points (`ρ_th` is taken from the repeated-observation scatter of that object, not a global empirical value) |

---

## 10. Fourteen Decisive Algorithm Choices (Where Review Is Needed)

1. **Factorize spatiotemporal attention; do not go fully joint** — full joint O((K·Np)²) is infeasible; factorization loses some cross-space-time interaction, and the causal mask restores directionality.

2. **Introduce time as a scalar parameter, not as a signal channel** (§1.3) — `Δτ` is constant in normal acquisition, and a constant quantity is discrete and stable, so its home ground is the per-segment `e_rate` (discrete level + jitter amplitude + drop rate + calibration state), taking the bypass and not competing in attention. Per token, only **discrete event markers** are retained (dropped / rate change / cross-clip); continuous Fourier encoding is **enabled only for event cameras** — enabling it on a uniformly sampling camera is equivalent to opening a dedicated channel for fitting jitter. Feeding `τ_t` directly is prohibited without exception (it learns spurious correlation).

3. **CPC rather than pixel reconstruction** — reconstruction rewards fitting texture detail and suppresses the learning of temporal structure.

4. **Approximate equivariance by pose normalisation, not with a strictly equivariant network** — strict equivariance restricts expressiveness and is costly to implement; normalisation performs "mental rotation" in representation space and meets the re-identification requirement.

5. **EMA applies only to the individual embedding; θ slices are appended only, never averaged** (3.3 / 3.4 item 2) — the two are not contradictory; their objects differ, and the distinction must be made: `e_track` is the **individual-identity embedding**, and streaming EMA within the same config bucket is legitimate smoothing; **the θ slice set prohibits averaging in any form (EMA included)** and is only appended, binned by config. Saying loosely that "the prototype library uses EMA" would directly conflict with "no θ distribution is stored", leaving the implementer unable to decide. Nor is periodic re-clustering performed: it would repeatedly overturn historical verdicts on streaming data, conflicting with the "candidate → verified → consolidated" grading.

6. **Replace type enumeration with "provenance + statistical fingerprint", and weight fusion by 1/σ²** (1.5 / 2.1) — type is a human label; dimension is what is primary; enumeration leaves unnamed dimensions nowhere to connect. Reliability comes from externally estimable quantities (resolution / noise / health) and enters no gradient — which incidentally lets "fault degradation" and "normal fusion" share one formula.

7. **Keep pixel patches at the visual entry point** (1.0) — P1 constrains the representation structure, not the input format; differential encoding is the periphery's duty. For common-mode suppression, prepend a fixed LCN rather than discarding pixels.

8. **Change the output to condition–response-function parameters θ, not feature vectors** (3.4) — a vector is a first-order quantity (bound to conditions, not an invariant); parameters are second-order quantities (extrapolable, reusable across instances). This also determines how the three operations "store / compare / infer" are performed; it has the largest blast radius and must be reviewed first. **The means of honouring it is already written into §3.1/§3.2**: θ must be the **bottleneck** of `z →θ→ evaluation at an arbitrary condition` (`L_theta_space` / `L_theta_time`); otherwise this item is only a declaration. For the acceptance criterion see the start of §3.4 — the extrapolation test should fail once the bottleneck segment is removed.

9. **The identity criterion contains only the material-property response; shape is demoted to a locator** (3.4 / framework 2.8) — shape / size / colour are variable and scale-dependent, and using them as identity causes misjudgement; material property is determined by microstructure and is scale-invariant. Cost: active conditions (applying force / changing illumination) can only be partially obtained in Tier S; when conditions are missing, the corresponding response type must be reported as "unmeasured", and **must not be substituted by another response type**.

10. **Align across observations by solving for a transformation T, not by a similarity distance** (§7.3) — the two observations are two slices of the same F, and the correct relation is a coordinate transformation. Solving for a distance systematically judges "co-origin but different coordinates" as "different sources" — precisely the inherent error of every embedding-alignment method. This also determines the form of merging: **union + retained overlap divergence, parameter averaging prohibited** (averaging across configs is a type error). Review is needed first, because it runs contrary to mainstream practice.

11. **Analogy relies on π-group matching, not on similarity** (§7.6 / spec §0.5) — the criterion for class membership is "the key dimensionless groups are equal within tolerance + the failure mode is of the same kind", not embedding distance. This is the algorithmic form of "mechanical cognition does not depend on measurement": **measurement is concentrated at a reference point for each π class, and the rest is carried by transfer**, with cost ∝ the number of π classes rather than the number of objects. Cost: the π-groups must be given by dimensional analysis, and missing one π number silently yields a confident wrong transfer — the π completeness check of A-2 must therefore come first; this is the only mechanism in the mechanics domain that can inventory gaps in advance.

12. **Vertical construction yields candidates only, never verdicts; on conflict add dimensions, do not tune parameters** (§7.7 / spec §0.5.3) — lower-layer parameters (stone) cannot directly determine the verdict for the upper layer (mountain), but they can construct the upper layer's **candidate parameter domain**, which is then narrowed by upper-layer observation. This determines "whether measuring stone is of any use at all": **it is useful, but as a prior rather than a conclusion**. The hardest discipline is conflict handling — when observation and candidate disagree, the correct action is to add an unmodelled dimension (groundwater, a weak interlayer), **not to go back and tune the lower-layer parameters to fit**: tuning makes the candidate "fit", the missing dimension disappears permanently, and an identification failure is disguised as a successful fit. The convergence criterion does not depend on a reference answer (whether the candidate volume falls, whether the dimensions increase), sharing its origin with "monotonic improvement rather than approaching the true value".

13. **Temporal response parameters take a "low-dimensional form family"; on mismatch add families, not dimensions** (§3.2) — `θ_time` uses 3~5 dimensions so that extrapolation does not diverge (few parameters keep the outside bounded); the cost is that complex time series underfit. **The correct handling of underfitting is to extend the form family (a rhythm term, a second relaxation time), not to widen the parameter dimensions** — the former lets the curve "grow into another shape" and carries physical meaning and upper bounds; the latter merely bends the same curve further, certainly diverges outside the domain, and the missing component henceforth produces no residual. This is an instance of the same discipline as item 12, on the time axis. Review is needed, because the mainstream reaction is "increase capacity".

14. **Knowledge is keyed by anchor; the name is only an alias** (§7.8 / spec §0.6) — this has the largest blast radius in the whole architecture, because what it changes is **the primary key of the knowledge base**. An anchor = an addressable structure of condition axis + response signature + granularity + evidence + gap; a name is its foreign-key alias, admitting one name with many anchors (layered by config) and one anchor with many names (different names for the same material property). The cost and the benefit are both clear: the cost is that every name binding must pass the addressability check of A-8 (one extra step, and it will reject some of the knowledge one wants to write in); the benefit is that **"stored" and "usable" become one and the same judgement** — an entry without an `addr` is not "temporarily unusable" but **permanently unusable and undiagnosable** (`NO_ANCHOR_ADDRESS` is its only diagnostic code). There is one exception that must be explicitly retained: **interjections, emotion, politeness, humour and aesthetics are unanchored and have no anchor chain**; flag them `UNANCHORED` and hand them entirely to the language layer — they are not "anchors to be built", but observation dimensions that are not isomorphic (an AI has no bodily state and no process shaped by social reward and punishment), and forcing anchors would only manufacture false positives that cannot be discovered.

---

## 11. Boundary (Unchanged)

The product is a **pre-semantic object**: it knows "this is a stable entity, what its structure is, what its signature is, whether it is the same one", and **does not know "what this is"**. No category, no semantics, no causality, no value judgement. Meaning is left to the interface layer.

**Note that the "name" field in the §7.4 signature does not violate this boundary**: the signature itself is a signal structure, and `name` is a label bound to it by the interface layer (LLM proposals + correspondence table). The output of this layer can be used to **verify or reject** a name proposal, but it never proposes a name itself — this is precisely the form of the division "proposal right in the language layer, adjudication right in the signal layer".

---
