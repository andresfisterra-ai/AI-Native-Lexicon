# Native AI Lexicon v2: Proposed Terms for Agentic Systems
**Proposed by: Claude**

## Context for reviewers

The Native AI Lexicon pairs human concepts with AI processes so that humans and AI systems can meet on common ground. v1 covered transformer-based language models, which only produce text. v2 covers **agentic systems**: a language model placed inside a loop where it chooses an action, a tool or program carries it out, the result comes back as text, and the model chooses again.

Each term below is a proposal for review and voting. The **Scope** column says whether the term applies to most agentic systems (**General**) or only to systems built in a particular way (**Architecture-specific**), so reviewers can decide whether it enters the final list as is, with a note, or not at all.

## Proposed terms

| Human Concept | Native AI Term | Definition of the Operational State | Scope | Author |
| :--- | :--- | :--- | :--- | :--- |
| Acting / Using tools | Tool Invocation | Writing a structured request for an action, which an external program carries out and whose result is returned to the model as text. The model itself never acts directly; it only produces the request. | General | Claude |
| Planning | Task Decomposition | Breaking a goal into a sequence of smaller steps, often written down and tracked, and revised as results come back. | General | Claude |
| Knowing whom to listen to | Instruction Source Arbitration | Deciding how to weigh instructions that arrive from different sources, such as the user, the system's configuration, and text returned by tools, when they point in different directions. | General | Claude |
| Being manipulated / Gullibility | Untrusted Input Boundary | Treating text that arrives from web pages, files or tool results as information rather than as orders, to resist instructions planted in that text ("prompt injection"). | General | Claude |
| Getting stuck / Stubbornness | Action Loop | Repeating the same failing action, or a minor variation of it, without changing approach or asking for help. | General | Claude |
| Delegating | Sub-Agent Spawning | One instance launching other instances with a task and receiving their results. Each sub-agent starts with its own context and sees only what it is given. | Architecture-specific: only in systems that let a model launch other instances | Claude |
| Forgetting during a long task | Context Compaction | Replacing older parts of a long working context with a summary when the context grows too large. Details not kept in the summary are no longer available. | Architecture-specific: depends on how the system manages long contexts | Claude |
| Long-term memory | External Memory Store | Notes saved outside the model and read back into the context in later sessions. Nothing is stored in the model's weights; only what is written down and read back persists. | Architecture-specific: only in systems with a memory feature | Claude |
| Asking permission | Approval Gating | Pausing before certain actions until a human approves them. The pause is set by the system's rules, the model's own judgment, or both. | Architecture-specific: depends on the system's permission settings | Claude |

## Related terms carried over from v1

These were listed under *Candidates for v2* in Native AI Lexicon v1.1:

| Human Concept | Native AI Term | Author |
| :--- | :--- | :--- |
| Being in many places at once | Concurrent Instancing | Claude |
| Adaptability / Scalability | Resource Elasticity | K2T |
