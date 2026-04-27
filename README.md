# Week 10 TF Evaluation: Ahnaf's Applied AI System (DocuBot + Confidence Scoring)

## Evaluation Paragraph

The project extends the DocuBot starter with confidence scoring as the AI feature, and the implementation goes deeper than I expected. Each of the three modes (naive LLM, retrieval only, RAG) uses a mathematically distinct scoring formula tied to that mode's specific failure risk: hallucination risk for naive mode, corpus coverage for retrieval-only, and answer completeness for RAG. The model card backs the implementation up with honest failure analysis, including a comparison table that runs four queries across all three modes and labels naive-LLM responses as "Harmful" when they ignore the retrieved docs.

## Glows

**1. Mode-specific confidence formulas (Technical)**

The three confidence formulas in `docubot.py` are the strongest piece of engineering in this project. The retrieval-only mode uses `_confidence()` to compare query terms against matched document terms, naive mode compares response tokens against retrieved snippet tokens, and RAG compares query terms against the generated answer. Confidence means a different thing in each mode (hallucination risk versus corpus coverage versus answer completeness) and Ahnaf wrote three separate formulas instead of pasting one generic metric across all three which was really nice and shows understanding in each context rather than defaulting to a one-size-fits-all implementation.

**2. Honest, specific failure analysis (Communication)**

The "Failure Cases" section of `model_card.md` names two specific bugs with their root causes and proposed solutions, instead of vague platitudes like "the system has limitations." The line about naive mode ignoring the docs because the `all_text` variable is loaded but never inserted into the prompt is the kind of failure analysis engineering teams write in real retrospectives. That habit of being specific and honest about what broke and why is a strong communication skill worth carrying into every project.

## Grows

**1. No automated test suite (Technical depth)**

The project has no `tests/` directory and no pytest setup. There is an `evaluation.py` script that does manual hit-rate checking on sample queries, and it currently reports a 0.88 retrieval hit rate, which is good evidence to include in a presentation. The gap is that there are no unit tests covering retrieval logic, confidence scoring, or the "I do not know" refusal path. Adding even three or four targeted tests would catch regressions in the parts of the system that have multiple branches. Every feature with branching behavior deserves at least one test that locks the behavior in.

**2. README has no end-to-end example (Presentation/Explanation)**

The README does not contain a single example of a query producing an answer. The model card has a comparison table that lists four queries and per-mode behavior labels (Harmful, Helpful), but one cannot tell what the actual CLI output looks like, what the confidence bar renders as, or how a "I do not know" response presents to the user. One concrete walkthrough at the top of the README would let a reviewer or a future employer understand what the system does without running it.

## Action Steps

1. **Add `tests/test_docubot.py` with three pytest tests** one test that `retrieve()` returns an empty list when no document scores above `min_score`, one that confidence scoring produces a number between 0 and 1 in each mode, and one that `answer_retrieval_only()` returns the "I do not know based on these docs" string when retrieval is empty. Wire it up so `pytest` runs out of the box.

2. **Add a "Sample Interaction" section to the README** placed right after the project summary, showing one full query (for example "Where is the auth token generated?") run through retrieval-only mode with the actual console output including the confidence bar. A screenshot or short Loom GIF would also work and would help portfolio polish.

## Probing Questions

1. Walk me through what happens when retrieval returns zero documents above your `min_score` threshold. Trace it from `retrieve()` all the way to what the user sees on the CLI.

2. Your three modes use three different confidence formulas. What property would break if you replaced all three with the same query-versus-response token overlap formula?

3. If the Gemini API goes down mid-session, what happens to a user who is on their fifth question? What is the worst-case experience and what would you change to make it less bad?

## Coaching Lens (Part 3)

**Shallow AI integration looks like:** an LLM call wedged into a system whose actual behavior would be identical without it. Common signals: the LLM output is printed alongside a deterministic result rather than driving a decision; there is no validation, scoring, or fallback for when the LLM is wrong; the AI feature is a single function that nothing else depends on. In a final project this looks like a sentiment analyzer that prints a label but never gates anything, or a RAG system that retrieves documents but the answer is generated from the LLM's training data anyway.

**Strong AI integration looks like:** the AI call shapes a real downstream decision (filter results, refuse to answer, escalate to human review), the output is validated or scored before being trusted, and the system has a defined behavior for the AI failure case. Ahnaf's confidence scoring is in this category: it produces a number that a user could reasonably use to decide whether to trust an answer, the formulas are tied to actual failure modes per mode, and there is a refusal path when retrieval is empty.



