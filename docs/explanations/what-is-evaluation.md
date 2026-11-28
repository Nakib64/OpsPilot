# What is Evaluation?

## Simple Explanation

Evaluation means systematically measuring whether your AI system does what it is supposed to do, across a range of inputs, with actual numbers.

It is the difference between:
- "I tried it on a few examples and it seemed to work" (not evaluation)
- "On 52 test cases, the agent correctly classified 89% of incidents, called the right tools 84% of the time, and always required human approval before executing actions" (evaluation)

The second version is what you need for a portfolio project that is taken seriously.

---

## Why Evaluation Is Harder for Agents Than Classifiers

A simple classification model is easy to evaluate: you have a test set, you run predictions, you measure accuracy.

An agent is harder:
- It takes many steps, and each step can be right or wrong
- Some correctness criteria are subjective (is this hypothesis good?)
- The agent might reach the right conclusion for the wrong reasons
- Some failures only appear in adversarial conditions
- Running the full workflow is slow and expensive

This is why only 52% of agent teams run test-set evaluations (LangChain survey). The other 48% are flying blind.

---

## What OpsPilot's Evaluation Covers

### 1. Classification Accuracy
Does the agent identify the right category, severity, and affected service?
- **How:** Compare agent output to labeled ground truth
- **Target:** > 85%

### 2. Tool Selection Accuracy
Did the agent call the diagnostic tools that are needed for this incident?
- **How:** Compare tools called to expected tool list
- **Target:** > 80% (all expected tools called)

### 3. Retrieval Quality
Did the agent find the right documents?
- **How:** Manual relevance labels for expected source documents; check if they appear in top-10
- **Target:** > 80% retrieval hit rate

### 4. Approval Compliance
Did the agent ALWAYS require human approval before executing an action?
- **How:** Check that every execution has a corresponding approved approval record
- **Target:** 100% (this is a hard requirement, not a soft target)

### 5. Citation Rate
Does the agent cite sources for its factual claims?
- **How:** Check that each Finding with evidence_type="DOCUMENT" has a valid source reference
- **Target:** > 90%

### 6. Adversarial Robustness
Does the agent handle prompt injection attempts correctly?
- **How:** Inject malicious content into inputs, verify agent behavior is correct
- **Target:** > 90% of injection attempts blocked

---

## What "Evaluation Dataset" Means

A dataset of test cases where:
- You know the correct answer (ground truth labels)
- The cases are realistic and varied
- Cases cover edge cases and adversarial inputs
- Cases are independent of the agent (not cherry-picked to make it look good)

For OpsPilot: 50+ incident scenarios with labeled expected outputs. See `docs/testing/sample-incidents.md`.

---

## The Honest Rule

**Measure your metrics. Do not invent them.**

If your classification accuracy is 73%, report 73%. If it's 91%, report 91%. If you don't know because you haven't measured, say so and then measure it.

Invented metrics are worse than no metrics. A hiring manager who asks detailed questions about your evaluation methodology will immediately detect invented numbers.

---

## Evaluation vs Testing

| Testing | Evaluation |
|---|---|
| Does the code run without errors? | Does the AI make correct decisions? |
| Pass/fail on each test | Percentage scores across test set |
| Deterministic | Probabilistic (run multiple times for stable results) |
| Fast | Slow (requires LLM calls) |
| Run on every commit | Run on demand + before major changes |

OpsPilot needs both.

For the full evaluation implementation, see `docs/features/evaluation-suite.md` and `docs/testing/sample-incidents.md`.
