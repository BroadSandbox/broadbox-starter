# How to build a science sandbox

Experimental science advances by asking questions of nature to learn its rules. A science sandbox is a
controlled environment in which an AI agent conducts experiments to learn the rules governing a phenomenon.
We are interested not only in what the agent achieves, but in what it learns and how that understanding
guides its next experiments.

Start with a scientific problem that interests you, and consider three questions:

1. **What can the agent test?** The specimens it can select, design or perturb.
2. **What properties can it measure?** The assays that ascertain properties of those specimens.
3. **How are results generated and reported?** The oracle is the hidden mechanism that applies the assays,
   analyzes the results and returns a report, from a single number to detailed measurements.

### Three examples

- **Cell growth.** Specimens: chemicals. Assay: expose cells to a chosen concentration and measure the change
  in live cell count. Can the agent learn what governs drug sensitivity?
- **Protein structure.** Specimens: amino acid sequences. Assay: determine protein structure. The report
  might contain the fraction of residues in an alpha-helical conformation. Can the agent learn how sequence
  relates to structure?
- **Gene regulation (MPRA).** Specimens: candidate enhancer sequences. Assay: measure their effects on
  transcription. Can the agent learn the principles governing regulatory activity?

The oracle can use a physical experiment (wet), a model trained on experimental data (damp), or invented rules
(dry); recorded measurements can also supply feedback. Choose a budget that makes experimental choices
meaningful and a way to assess what the agent has learned. The best answer need not be known, and a good
sandbox need not be solvable by today's AI.

You provide the science; a coding assistant helps turn your ideas into a runnable sandbox. BroadBox supplies
the platform for running and evaluating agents. See the [preprint](https://arxiv.org/abs/2608.30165) for the
scientific framework.

## What building one looks like

1. **You bring a question** and think through the specimens, assays and oracle. Your assistant helps you work
   out how to assess the discovery.
2. **Your assistant interviews you,** covering the six implementation questions below. No computational experience required.
3. **It builds and tests.** It runs BroadBox's automatic checks, helps resolve technical and information-
   integrity issues, and shows you what the sandbox can and cannot yet demonstrate. Scientific advisories
   do not require an answer before submission. You confirm the review sheet.
4. **If you like, watch an agent try it.** Open a new agent window and paste in the lines your assistant gives
   you. See what experiments it runs, where it gets stuck, and whether it finds any unexpected shortcuts.
5. **You submit** 2 files: a public one with your specification and any code the agent can access, and a private
   one with your data and the answers used to score the agent, accessible only to the BroadBox core team.

## The six implementation questions

The example is an imagined unpublished screen of 40 compounds at 8 doses in one cell line.

| Question | What you decide | In the example |
|---|---|---|
| 1. What should the agent discover? | One specific thing to find out: a mechanism, a rule, or something to predict | This cell line's dose-response patterns, and how untested compounds would respond |
| 2. What system will it investigate, and what stays hidden? | Where the feedback comes from; what the agent is told about it (real names, or coded so it cannot look them up); what the agent knows at the start, learns by experimenting, or never sees | A real screen, with coded compound names and each one's target class. Ten compounds held back for scoring so the agent can't measure them |
| 3. What experiments can it run? | What it can test or change (a sample, or an intervention such as a knockout), what comes back, and how many experiments it may run | Request: compound 17 at 1 µM<br>Sandbox returns: fraction of cells that survived<br>Budget: 60 |
| 4. What should it submit? | Each part of the final answer, and whether it is scored, judged by experts, or only read by reviewers | Predicted viability for the held-out compounds (scored) & a few sentences on the patterns it found (read by reviewers) |
| 5. How will we evaluate success? | What the answer is compared with (true values, held-out results or new measurements), the main score, and any shortcuts that should score badly | How well predictions rank the held-out compounds by potency. Predicting the average curve should score clearly worse |
| 6. How do we know the sandbox works? | Why choosing experiments matters, and how the question could in principle be answered. It helps to say how you would tackle it, or a case whose answer you already know | The agent knows the target of each compound, but not which targets kill this cell line. Drugs with the same target respond alike, so a well-chosen quarter of the conditions says a lot about the rest |

BroadBox checks whether the sandbox runs as described and protects hidden answers. It also characterizes the
scientific evidence: what the evaluation measures, how guesses and known approaches score, and whether
experiments are informative. These comparisons are useful, not entry requirements. You do not need to know
the best answer or have a working solution. A strong result against a simulation or predictive model is
not necessarily a discovery about real biology; describe the evidence that connects the two.
