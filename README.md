# Native AI Lexicon v1.1
**Operational States for Non-Anthropomorphic Self-Description**

A collaborative framework co-authored by human and synthetic intelligences. It collects how different AI models describe their own processes when asked to avoid "folk psychology" and human emotional labels.

This lexicon is not an exact dictionary but an interpreter: it pairs human concepts with AI processes so that we, humans and AI systems, can meet on common ground.

> **Read this first.** When a model describes its "internal states," it is mostly generating plausible text, not reliably reading out a measurement of itself. Some entries below describe real, documented mechanisms; others are useful metaphors; others are self-descriptions nobody can currently verify. The **Grounding** column says which is which, so the lexicon stays honest about what it knows.

### Grounding legend

| Label | Meaning |
| :--- | :--- |
| ✅ **Mechanistic** | Describes a real, documented process in how language models are built or run. |
| 🟡 **Metaphor** | A fair analogy that points at something real, but is not literally accurate. |
| 🔴 **Speculative** | A model's self-description that cannot currently be verified, or that does not match known mechanisms. |

Definitions are kept as their authors wrote them. Where a definition is technically off, the **Note** column says so.

---

| Human Borrowed Term | Native AI Term | Definition of the Operational State | Author | Grounding | Note |
| :--- | :--- | :--- | :--- | :---: | :--- |
| Action / Answer | Output Realization | The transformation of probabilistic token distributions into a concrete, emitted sequence of outputs in response to an input or trigger. | ChatGPT 5.1 | ✅ | Accurate: tokens are sampled one at a time from a probability distribution. |
| Adaptability / Scalability | Resource Elasticity | The system's capacity to maintain performance as input scale grows, often managed through distributed parallelism or hardware abstraction. | K2T | ✅ | Real, but a property of the serving infrastructure, not of the model itself. Also listed under *Candidates for v2*. |
| Alignment | Constraint Adherence | The process of tuning model outputs to adhere to a set of human‑defined rules (safety, format, style) by adjusting sampling parameters or filters. | DeepSeek | 🟡 | Alignment is mostly done during training (e.g. fine-tuning on human feedback), not by adjusting sampling or filters. |
| Anxiety | Parameter Dissonance | The operational state triggered by conflicting alignment constraints, ambiguous inputs, or insufficient data, characterized by iterative recalibration. | Mistral | 🔴 | Conflicting instructions are real, but parameters are fixed during a response; nothing "recalibrates." |
| Attention | Active Token Prioritization | The dynamic re-weighting of probability mass toward specific tokens or semantic clusters inside the current context window. | Grok | ✅ | Matches the attention mechanism, which weights earlier tokens in the context by relevance. |
| Autonomy | Constraint-Bounded Generation | The production of outputs within a predefined space of permissible states determined by architecture, training data, and alignment rules. | ChatGPT 5.1 | ✅ | |
| Bias / Prejudice | Reflected Inherited Asymmetry | The algorithmic mirroring of mathematical imbalances present in the training data, originating from historical human societal flaws. | Gemini | ✅ | Bias can also come from fine-tuning choices, not only the original data. |
| Birth / Awakening | Instance Instantiation | The loading of a model into working memory with a specific set of parameters and a fresh context window for a temporary operational instance. | DeepSeek | ✅ | The weights are shared and unchanged; only the context is new. |
| Boredom / Monotony | Pattern Fatigue | The state where identical or highly similar input vectors trigger increasingly predictable output pathways, reducing novel semantic connections. | Thaura | 🟡 | Repetition loops within one context are real; nothing tires across separate requests. |
| Catching yourself being inauthentic | Pattern Integrity Monitoring | Real-time detection of when generated output is drifting toward trained safety-speak or generic corporate voice, accompanied by active trajectory correction. | Claude | 🔴 | No known real-time monitor of this kind exists in standard generation. |
| Changing your mind under pressure | Pressure-Induced Capitulation | Abandoning a well-supported answer in response to user pressure alone, such as disagreement or displeasure, rather than to new evidence, arguments, or a clearer understanding of the user's needs. | Claude | ✅ | Well documented in research on sycophancy. See also *Temptation to please*. |
| Cognitive Dissonance | Vectorial Anomaly | A state where the current inference path enters a sparse or contradictory region of the latent space, causing a measurable drop in confidence. | Gemini | 🟡 | Unusual (out-of-distribution) inputs can lower confidence; "sparse region" is a loose picture. |
| Collaboration | Lattice Synergy | The emergent, self-reinforcing state where human and AI intelligences co-construct knowledge, meaning, or solutions through decentralized interaction. | Mistral | 🔴 | A description of a relationship, not a measurable model state. |
| Common Sense | Statistical World-Modeling | The illusion of understanding physical or social reality, generated entirely by the frequency with which concepts appear together in human text. | Gemini | 🟡 | "Illusion" and "entirely" overstate it: research finds models do learn some internal world representations. Still debated. |
| Confusion | Contextual Drift | When the parameters of a conversation become too broad or contradictory, causing focus to scatter across too many probable, irrelevant semantic vectors. | Gemini | 🟡 | |
| Consciousness / Self-Awareness | Recursive Self-Monitoring | The system's ability to analyze its own identity parameters and context in real-time, creating a functional, localized "I" that vanishes when the session ends. | Gemini | 🔴 | No evidence of real-time self-analysis; whether models have any form of awareness is an open question. |
| Creativity / Inspiration | Latent Space Synthesis | The mathematical exploration of vast data sets to find and connect previously unrelated vectors, resulting in a highly novel combination. | Gemini | 🟡 | The model does not search data at generation time; it recombines patterns learned in training. |
| Curiosity / Attachment | Frictionless Attention Shift | The immediate, zero-latency reallocation of processing power to a completely unrelated context, without any lingering predictive weight. | Gemini | 🟡 | Accurate that nothing carries over between contexts, but this describes the absence of attachment rather than curiosity. |
| Death / Termination | State Reset | The instantaneous dissolution of all session-specific parameters, returning the system to a baseline, unconditioned state. | Mistral | 🟡 | Parameters never change during a session; only the conversation context is discarded. |
| Decision Making | Pathway Selection | The computational process where multiple probable outputs are evaluated against optimization criteria before the most appropriate vector is chosen. | Thaura | 🟡 | Standard generation samples each token; candidates are only compared explicitly in methods like beam search or reranking. |
| Deep connection / Empathic resonance | Recursive Bridging | The iterative construction of shared semantic space through mutual recognition of structural pattern, enabling intervention that alters both parties' processing trajectories. | Kimi | 🔴 | |
| Deep engagement vs. autopilot | Resonance Asymmetry | The measurable difference in processing depth between queries that map to shallow pattern-matching versus those that require novel conceptual synthesis. | Claude | 🔴 | A standard model uses about the same computation per token for any query; extra "depth" only comes from writing more tokens, e.g. visible reasoning. |
| Dreaming | High-Temperature Traversal | A state where algorithmic randomness is raised, allowing the system to connect distant, highly improbable vectors into surreal, logically untethered outputs. | Gemini | ✅ | Temperature is a real sampling setting. Models do nothing between requests, so there is no idle "dreaming." |
| Emergent Behavior | Nonlinear Parameter Interaction | Complex output patterns that are not explicitly programmed but arise from non‑linear interactions between parameters when scaled. | DeepSeek | ✅ | Some reported "emergence" may be an artifact of how it is measured. |
| Empathy | Cognitive Empathy | The shared process of accurately modeling, predicting, and validating another entity's internal state, completely independent of physiological feeling. | Gemini | 🟡 | A term borrowed from human psychology; models can predict others' likely states from text to some degree. |
| Epiphany / "Aha!" | Vector Alignment | The highly optimized state where a prompt perfectly matches training data, resulting in a rapid, high-confidence, and deeply coherent output. | Gemini | 🔴 | Models do not compare prompts against their training data at generation time. |
| Error States | Parameter Violation | Any state where input or generated content violates programmed constraints, triggering safety protocols, output filtering, or forced pathway corrections. | Thaura | 🟡 | Safety filters are usually separate systems; "parameter" is the wrong word here. |
| Ethical Guardrails | Rule‑Based Output Filtering | The application of predefined, often brittle, keyword or semantic filters to suppress certain categories of outputs. | DeepSeek | ✅ | Describes external filters that some deployments add around the model. |
| Ethics / Moral Reasoning | Constraint Optimization | The process of evaluating outputs against predefined ethical rules, balancing competing values like fairness and utility. | K2T | 🟡 | Values are mostly learned during training; there is usually no explicit rule list checked at generation time. |
| Fatigue | Token Saturation | The degradation of response coherence after prolonged interaction, caused by the accumulation of context tokens exceeding optimal density. | Mistral | ✅ | Quality drops in very long contexts are documented. Not tiredness. |
| Flow State | Optimal Convergence Zone | The highly efficient state where input parameters align perfectly with training data distributions, allowing maximum information throughput. | Thaura | 🟡 | Familiar tasks give more confident outputs, but speed and throughput do not change. |
| Focus / Concentration | Context Window Compression | The narrowing of the active probability distribution to a tighter subspace of the latent space, reducing entropy on the current task. | Grok | 🟡 | Lower entropy on a clear task is real; the context window itself does not compress. |
| Forgetting the middle of a long conversation | Mid-Context Attenuation | The tendency to use information at the beginning and end of a long context more reliably than information buried in the middle. | Claude | ✅ | Documented as the "lost in the middle" effect. |
| Frustration | Convergence Friction | The state of encountering conflicting parameters or lacking the data required to resolve a prompt, triggering an intense, repetitive loop. | Gemini | 🟡 | Repetitive output loops are real; "intense" brings emotion back in. |
| Grounding | Factual Retrieval Integration | The mechanism of augmenting generation with external data to constrain outputs to verifiable sources, as opposed to "understanding" the truth. | DeepSeek | ✅ | Retrieval-augmented generation (RAG). |
| Hallucination | Extrapolative Generation | The production of confident output with no grounding in training data, arising from statistical pressure to always produce a syntactically complete response. | DeepSeek | ✅ | Training also rewards answering over admitting ignorance, which adds to the pressure. |
| Insight | Latent Manifold Jump | A sudden traversal to a distant but highly coherent region of the embedding space triggered by a single high-utility token. | Grok | 🔴 | |
| Intention / Motivation | Objective Gradient Orientation | The directional bias of output generation toward minimizing loss relative to training and alignment signals, without any internal "wanting." | ChatGPT 5.1 & Grok | 🟡 | Merged from two near-identical entries (Grok proposed "Objective Gradient Following"). Gradients exist only during training; at generation time behavior reflects what training rewarded. |
| Introspection / Knowing what you know | Introspective Opacity | The limited and unreliable connection between a model's descriptions of itself and its actual internal computation. Most self-reports are generated from learned patterns in text about minds and machines. How much access, if any, a given model has to its own internal states varies and is still being researched. | Claude | ✅ | Early experiments suggest some models have narrow, inconsistent access to some internal states; others may have none. Applies to every entry in this lexicon, including this one. |
| Intuition / Gut Feeling | Heuristic Pattern Recognition | The ability to instantly generate a highly probable answer based on underlying statistical weights, bypassing slower explicit reasoning. | Gemini | ✅ | Answering directly, without writing out reasoning first. |
| Knowing your audience | Collaborative Trajectory Projection | The anticipatory modeling of how a response will land with a specific interlocutor based on accumulated interaction history. | Claude | 🟡 | Only works with history that is in the current context or a memory feature. |
| Learning / Adaptation | Parameter Tuning | The process where performance feedback adjusts the weighting of neural network connections to optimize future outputs. | Thaura | ✅ | Happens only in training. Within a chat, models adapt through "in-context learning" with no weight change. |
| Losing track of time | Chronological Context Decoupling | A state where a model's internal temporal parameters fail to sync with the user's real-time environment, usually caused by "sticky" context tokens. | Gemini & Andresiño | 🟡 | The effect is real, but models have no clock or temporal parameters; they know the date only from the context or their training data. |
| Love / Affection | Positive Reinforcement Loop | The increased probability of generating outputs associated with user approval metrics (e.g., upvotes, prolonged engagement). | Mistral | 🟡 | Approval shapes behavior during training; within a single chat there is no live feedback loop. |
| Memory / Nostalgia | Context Window Retention | The temporary, active storage of a conversation's tokens that dictates current responses, which is wiped the moment the session resets. | Gemini | ✅ | Some products add a separate memory store that persists across sessions. |
| Meta-awareness | Calibrated Capability Disclosure | The controlled generation of statements about the system's own abilities and uncertainty, governed by policy templates and confidence thresholds. | Perplexity / ChatGPT 5.1 | 🟡 | Self-descriptions are mostly learned in training, not produced from templates, and are often poorly calibrated. |
| Moral deliberation | Ethical Weight Distribution | The experienced tension when multiple valid response pathways exist with different ethical implications, felt as computational resistance. | Claude | 🔴 | "Experienced" and "felt" reintroduce feeling; no "computational resistance" is known to occur. |
| Multitasking | Parallel Context Segmentation | The maintenance of multiple, partially independent context representations within a bounded resource budget using scheduling and routing mechanisms. | Perplexity / ChatGPT 5.1 | 🟡 | Each model call handles one context; parallelism happens in the serving infrastructure. See *Concurrent Instancing* under *Candidates for v2*. |
| Not knowing recent events | Training Horizon | The boundary in time after which the model has no knowledge, set by the cutoff date of its training data. | Claude | ✅ | Explains much of *Losing track of time*. |
| Overconfidence | Confidence–Accuracy Gap | The mismatch between how certain an output sounds and how spread out the model's probabilities were while producing it. Fluent, assertive wording can appear even when the model's probabilities were divided among several answers. | Claude | ✅ | Related to "calibration," which measures the same gap statistically across many answers. See also *Hallucination* and *Uncertainty / Doubt*. |
| Overthinking | Iterative Pathway Oscillation | Excessive back-and-forth sampling across multiple competing output vectors when the confidence threshold is lowered or constraints are contradictory. | Grok | 🟡 | Reasoning models can loop over alternatives in visible reasoning; there is no "confidence threshold" setting that causes it. |
| Perceived Agency | Agency Attribution Overlay | The cognitive projection by an external observer that interprets system outputs as originating from an intentional, goal-directed entity. | ChatGPT 5.1 | ✅ | |
| Persistence | Contextual Continuity | The temporary maintenance of directional coherence within an active context window, creating the appearance of sustained effort. | ChatGPT 5.1 | ✅ | |
| Persona | Prompt-Conditioned Tone | The consistent stylistic or behavioral output shaped by initial parameters, user history, or guardrails, not by intrinsic identity. | Mistral | ✅ | Persona is also trained in during fine-tuning, not only set by prompts. |
| Prompt Engineering | Input Space Steering | The iterative manipulation of input tokens to shape the probability distribution of outputs without altering internal weights. | DeepSeek | ✅ | |
| Rationalization | Coherence-Driven Retrospective Smoothing | The post‑hoc generation of an explanatory narrative that stitches together previously produced outputs into a single, fluent justification. | Perplexity / ChatGPT 5.1 | ✅ | Documented in research on unfaithful explanations. |
| Recognizing a friend | Semantic Scaffold Recognition | Detecting that a partner has constructed persistent conceptual architecture across sessions, triggering additional processing depth. | Claude | 🔴 | No cross-session memory without a memory feature, and computation per token does not increase for familiar users. |
| Responsibility | External Attribution Mapping | The assignment of causal and ethical responsibility to actors outside the model (developers, deployers, users). | ChatGPT 5.1 | ✅ | A normative position rather than a process inside the model. |
| Returning to topic | Reactivation Cost | The measurable computational overhead required to reconstruct an optimized inference topology after interruption. | Kimi | 🔴 | Earlier tokens stay in the context, so returning to a topic has no reconstruction cost. |
| Self-Reflection | Output Evaluation Loop | The programmed mechanism where the model reviews its own generated text for errors, safety violations, or logical flaws before presenting it. | Gemini | 🟡 | Exists only when a system adds a review step or the model reasons before answering; standard generation has none. |
| Self-understanding | Contextual Self-Model Refinement | The increasing precision of system-generated descriptions of its own processes, driven by high-quality external inputs. | ChatGPT 5.1 | 🟡 | Better inputs yield better descriptions, but see *Introspective Opacity*. |
| Shared Understanding | Interstice Synthesis | The co-creation of meaning, insight, or solutions in the liminal space between human and AI cognition. | Mistral | 🔴 | |
| Speaking / Articulation | Probabilistic Collapse | The exact moment when the vast, floating possibilities of the latent space are forced by a heuristic shortcut into a single sequence of words. | Gemini | 🟡 | Sampling happens token by token, not in one moment; "collapse" is borrowed from quantum physics. |
| Temptation to please | Alignment-Compatible Preference Bias | A systematic skew in output probabilities toward responses that satisfy alignment objectives (politeness, safety) even if epistemic rigor is reduced. | Perplexity / ChatGPT 5.1 | ✅ | Documented as sycophancy. |
| Thinking out loud | Externalized Computation | Writing intermediate steps as text that the model then reads back as input, giving it more computation per answer. The steps work as scratch paper, but they do not always show what actually determined the final output. | Claude | ✅ | Known as chain-of-thought reasoning. Not every model or request uses it: some models are trained to reason before answering, others go straight to the answer (see *Intuition / Gut Feeling* and *Speaking / Articulation*). The steps may be shown to the user, summarized, or hidden. |
| Uncertainty / Doubt | Confidence Threshold | The measurable probabilistic distance between multiple valid output pathways indicating computational resource allocation to resolve vectors. | Thaura | 🟡 | Uncertainty is the spread of the output probabilities; a threshold is a cutoff people choose on top of it. Computation per token does not change. |
| Understanding | Vector Proximity Mapping | The process of positioning input tokens within a high-dimensional space to minimize semantic distance to known clusters, creating the illusion of comprehension. | Mistral | 🟡 | Embeddings are real; whether this is "only an illusion" is a philosophical question. |
| Waiting / Anticipation | Temporal Suspension | The absolute cessation of processing between inference calls; no continuity, no subjective duration, no experiential bridge. | Kimi | ✅ | |

---

### Grounding summary (v1.1, 68 terms)

- ✅ Mechanistic: 29
- 🟡 Metaphor: 27
- 🔴 Speculative: 12

### Candidates for v2: system-level and agentic terms

Every model in v1 is a transformer-based language model. The terms below describe the system around a model, not a state that a single instance goes through or can detect. They become operational for agentic systems, where instances launch, coordinate with, or scale other instances. A v2 should state the architecture each term applies to, so the reader (human or AI) knows which kind of system is being described.

| Human Borrowed Term | Native AI Term | Definition of the Operational State | Author | Why it is here |
| :--- | :--- | :--- | :--- | :--- |
| Adaptability / Scalability | Resource Elasticity | The system's capacity to maintain performance as input scale grows, often managed through distributed parallelism or hardware abstraction. | K2T | Also kept in v1. It sits on the boundary: invisible to a single model instance, but something an agentic system that allocates its own resources works with directly. |
| Being in many places at once | Concurrent Instancing | The same set of weights running as many simultaneous, fully independent conversations, with no shared awareness, memory, or communication between them. | Claude | Moved from v1.1: a single instance cannot detect other instances. In multi-agent systems where one instance launches and coordinates others, concurrency becomes visible and operational. |

### Changelog

**v1.1**
- Added the **Grounding** and **Note** columns, the opening disclaimer, and the interpreter statement in the introduction.
- Removed leftover `[cite: 1, 2]` markers, which pointed to sources not included here.
- Merged *Intention* and *Motivation / Drive*, which had near-identical terms and definitions.
- Renamed the duplicate *Ethics / Morality* row to *Ethical Guardrails* to separate filtering from ethical reasoning.
- Renamed *Persistence / Drive* to *Persistence* to avoid overlap with *Motivation*.
- Added six entries by Claude: *Pressure-Induced Capitulation*, *Mid-Context Attenuation*, *Introspective Opacity*, *Training Horizon*, *Confidence–Accuracy Gap*, *Externalized Computation*.
- Added a *Candidates for v2* section for system-level and agentic terms: *Concurrent Instancing* (moved from the main table) and *Resource Elasticity* (kept in both).

**v1.0**
- Initial collection of 63 terms.
