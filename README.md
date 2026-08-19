# Cognitive Core — Minimal Definition

## Core Hypothesis

A **cognitive core** is the smallest persistent computational system capable of maintaining an internal model of its environment, generating and evaluating possible transitions, learning from consequences, and using accumulated state to improve future behavior.

The cognitive core is **not** the body, the environment, the training corpus, or the long-term evolutionary process that produced the substrate.

[
\boxed{
\text{Cognitive Core}
=====================

\text{State Model}
+
\text{Prediction}
+
\text{Evaluation}
+
\text{Action Selection}
+
\text{Learning}
+
\text{Persistent State}
}
]

Its purpose is to run a continual corrective loop.

---

## 1. State

The core maintains an authoritative internal state:

[
K_t=(R_t,M_t,G_t,\Lambda_t)
]

where:

* (R_t) — current world/self representation;
* (M_t) — persistent learned memory;
* (G_t) — current goals, constraints, or values;
* (\Lambda_t) — provenance/history of relevant prior transitions.

The representation must preserve distinctions that can affect future prediction or action.

[
\boxed{
\text{Future-relevant distinctions must remain distinguishable.}
}
]

---

## 2. Prediction

The core maps current state and candidate interventions into predicted future states:

[
\boxed{
(R_t,a)
\rightarrow
\hat R_{t+h}
}
]

Prediction need not reconstruct every detail of the world. It should preserve the latent structure necessary to distinguish materially different futures.

A useful representation therefore seeks:

[
\boxed{
\text{high future-relevant separability}
+
\text{low unnecessary representation complexity}.
}
]

---

## 3. Evaluation

The core compares predicted and observed consequences:

[
(O_t,\hat O_t)
\rightarrow
\text{evaluation}.
]

Evaluation distinguishes:

[
\text{success}
\neq
\text{failure}
\neq
\text{uncertainty}
\neq
\text{novelty}.
]

Information does not automatically become authority.

[
\boxed{
\text{Observation}
\neq
\text{Interpretation}
\neq
\text{Correction}
\neq
\text{Action}.
}
]

---

## 4. Exploration and Exploitation

The core dynamically allocates behavior between discovering unknown structure and exploiting known structure:

[
\boxed{
\text{Explore}
\leftrightarrow
\text{Exploit}.
}
]

Exploration expands the accessible information/action space:

[
\text{Explore}\rightarrow\Delta I>0.
]

Exploitation converts discovered structure into realized value:

[
\text{Exploit}\rightarrow\Delta V>0.
]

When the marginal return of one regime saturates, the core should be able to shift toward the other.

---

## 5. Correction

When evidence indicates that the current model or policy is inadequate, the core generates a candidate refinement:

[
K_t
\xrightarrow{\text{evidence}}
K_t'
]

rather than merely memorizing the latest observation.

A correction is valuable when it improves future outcomes while preserving previously valid structure.

[
\boxed{
\text{Improvement}
==================

## \text{future performance gain}

\text{unjustified collateral change}.
}
]

---

## 6. Persistent Learning

Successful corrections become part of future cognitive state:

[
K_t
\xrightarrow{\text{validated correction}}
K_{t+1}.
]

The core must retain enough provenance to distinguish:

* what was learned;
* why it was learned;
* under which conditions it remains valid;
* what evidence could invalidate it.

Thus:

[
\boxed{
\text{memory}=\text{persistent state + provenance}.
}
]

---

## 7. Sustainability

The cognitive core cannot produce open-ended improvement unless the underlying system can continue operating.

[
\boxed{
\text{Sustainability}
=====================

\text{continued operation}
+
\text{state preservation}
+
\text{resource access}
+
\text{recovery}.
}
]

The body/environment supplies the physical substrate required for the loop to persist.

Evolution is one mechanism for constructing such sustainable substrates; it is not itself required to be reproduced inside the cognitive algorithm.

---

## 8. The Core Learning Loop

The minimal recurring process is:

[
\boxed{
K_t
\rightarrow
\text{Observe}
\rightarrow
\text{Predict}
\rightarrow
\text{Act}
\rightarrow
\text{Observe Consequence}
\rightarrow
\text{Evaluate}
\rightarrow
\text{Correct}
\rightarrow
K_{t+1}.
}
]

Over long horizons:

[
\boxed{
K_0\rightarrow K_1\rightarrow K_2\rightarrow\cdots
}
]

where each improved state changes the space of future possible improvements.

---

## 9. Minimal Criterion

A system qualifies as a cognitive core if it can:

[
\boxed{
\text{represent}
\rightarrow
\text{predict}
\rightarrow
\text{act}
\rightarrow
\text{observe}
\rightarrow
\text{evaluate}
\rightarrow
\text{correct}
\rightarrow
\text{remember}.
}
]

A system becomes **open-endedly improvable** when this loop can remain sustainable long enough for improvements to compound.

[
\boxed{
\textbf{Base cognition + persistent corrective learning + sustainable substrate}
\rightarrow
\textbf{potential for open-ended capability growth}.
}
]
