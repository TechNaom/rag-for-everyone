<a href="https://github.com/TechNaom"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TechNaom/TechNaom/main/assets/brand/logo-dark.svg">
  <img src="https://raw.githubusercontent.com/TechNaom/TechNaom/main/assets/brand/logo-light.svg" alt="TechNaom AI R&amp;D Lab" height="44">
</picture></a>

# RAG for Everyone

Free, interactive RAG course and build-in-public engineering track for
new-age learners: visual lessons, prompt-testing labs, retrieval experiments,
evaluation practice, interview prep, and portfolio projects.

<img src="https://raw.githubusercontent.com/TechNaom/TechNaom/main/assets/icons/link.svg" width="16" height="16" align="center" alt=""> **RAG for Everyone Live UI:** <https://technaom.github.io/rag-for-everyone/>

This course should follow the same philosophy as `python-for-everyone`:

- Plain-language first, without hiding the real engineering.
- One chapter at a time, validated before scaling.
- No signup required.
- Browser-first learning pages.
- Hands-on code and projects.
- Interview-ready explanations.
- Strong architecture and trade-off thinking.

The reference repo is used only for course design and engineering structure,
not for lesson content. All examples, stories, exercises, projects, and
thought-process journals in this course must be original to RAG, GenAI systems,
prompt testing, retrieval, evaluation, and production AI engineering.

## How to use this course

**Just want to learn?** Nothing to install, no sign-up.

1. Open the [course website](https://technaom.github.io/rag-for-everyone/) and click **Start Chapter 1**.
2. In each chapter, read the lesson, take the quiz, then do the exercise, the practice and, where there is one, the project.
3. Finish with the interview questions, and say your answers out loud.
4. See all 28 chapters in the [roadmap](https://technaom.github.io/rag-for-everyone/docs/curriculum/index.html).

**Want to run the code too?**

1. Install [Python](https://www.python.org/downloads/) 3.10 or newer. On Windows, tick **Add Python to PATH**.
2. On this page, click **Code**, then **Download ZIP**, and extract it.
3. Open a terminal in the extracted folder and run:

```bash
cd chapters/chapter-01-why-rag-exists/exercises
python solution.py
```

On Mac or Linux, type `python3` in place of `python`. Every chapter works the same way: write your answer in `starter.py`, then compare it with `solution.py`.
The exercise solutions run with plain Python, so there is nothing more to install.

**Want to try a working RAG system?** From the main folder:

```bash
cd 01-policy-rag-poc
python -m pip install -r requirements.txt
python src/vectorstore.py
python src/main.py
```

Ask a question such as `How many days of annual leave do I get?` and you will see which policy
sections it found. For a written answer as well, run [Ollama](https://ollama.com) or add a Groq key. The
[project README](01-policy-rag-poc/README.md) shows how. Without either, you still see the sections, followed by an "Ollama request failed" line.

## Production depth standard

This is not a shallow intro course. It must be useful for senior professionals
who work in production environments while still being readable for motivated
learners. Every chapter should give people material they cannot easily find in
generic tutorials:

- Real production scenarios, not toy examples.
- At least 10 meaningful examples or checks when a chapter introduces a core
  concept.
- Practice banks with operational, product, compliance, latency, cost, and eval
  angles.
- Projects with multiple realistic scenario options.
- Clear trade-offs, failure modes, and architecture decisions.
- GenAI thought-process journals that show how strong builders frame, test,
  critique, and decide.

## Conversational clarity standard

Depth should not make the course hard to read. The voice should feel like a
helpful expert sitting beside the learner:

- Explain like a real conversation, not a textbook.
- Use simple sentences before advanced terms.
- Introduce jargon only when the learner needs it.
- Say why the concept matters before asking learners to memorize it.
- Use stories, scenarios, diagrams, and examples to carry the idea.
- Keep senior-level trade-offs, but unpack them patiently.
- Make beginners feel invited and senior engineers feel respected.

## What this is

`RAG for Everyone` is the learning layer on top of the existing
`01-policy-rag-poc` implementation. The Python project proves the pipeline;
this course explains it, visualizes it, tests it, and turns it into a guided
learning path.

Every chapter should follow a consistent format:

1. A real-world hook before any jargon.
2. A plain-language explanation of the concept.
3. A visual system walkthrough.
4. A hands-on lab tied to the `01-policy-rag-poc` project.
5. A prompt or retrieval testing exercise.
6. A fill-in-the-blank quiz with instant feedback.
7. Exercises, including at least one debugging or failure-analysis task.
8. A practice bank with scenario-based questions.
9. Interview questions using strong-answer, red-flag, and follow-up format.
10. A small portfolio project or project increment.
11. A GenAI thought-process journal: how to frame the problem, ask better
    questions, test model outputs, critique answers, and document decisions.
12. Textual and visual diagrams wherever architecture, flow, retrieval, or
    evaluation would be easier to understand visually.

## GenAI thought-process layer

This course should model how strong new-age builders work with AI:

- Frame the problem before prompting.
- State assumptions clearly.
- Ask the model for options, then compare trade-offs.
- Test outputs against evidence, not vibes.
- Turn failures into eval cases.
- Keep a decision journal so future learners can see why the system changed.
- Use AI as a thinking partner while still owning the engineering judgment.

The goal is not to expose hidden model chain-of-thought. The goal is to teach
visible, professional reasoning habits: prompts, hypotheses, checks, critiques,
evals, and architecture decisions.

## Status

28 chapters built and live, ending in a full production-RAG capstone
(Chapter 28), plus four working reference-implementation projects learners
can clone and study.

- RAG for Everyone Live UI: <https://technaom.github.io/rag-for-everyone/>
- Reference engine: [`01-policy-rag-poc`](01-policy-rag-poc/)
- Course architecture: `docs/course-architecture.md`
- Roadmap: `docs/curriculum/CURRICULUM_MAP.md`
- Capstone tracks: `docs/production-and-capstone-projects.md`

## Repo structure

```text
rag-for-everyone/
├── README.md
├── index.html                          -> course landing page
├── assets/                             -> shared CSS/JS, quiz engine, progress, playgrounds
├── docs/
│   ├── course-architecture.md          -> engineering and content architecture
│   ├── production-and-capstone-projects.md -> capstone tracks, mapped to the reference projects below
│   └── curriculum/
│       ├── CURRICULUM_MAP.md           -> plain-text roadmap
│       └── index.html                  -> styled roadmap page
├── chapters/
│   ├── chapter-01-why-rag-exists/
│   │   ├── lesson.html                 -> mini-textbook
│   │   ├── quiz.html                   -> instant-check quiz
│   │   ├── interview-questions.md
│   │   ├── interview-questions.html
│   │   ├── diagrams/                   -> text, Mermaid, and image-style diagrams
│   │   ├── exercises/
│   │   ├── practice/
│   │   └── project/
│   └── ... through chapter-28-end-to-end-production-rag-capstone/
├── assessments/
│   └── written-exams/
├── 01-policy-rag-poc/                  -> reference engine every chapter points back to
├── 04-multi-tenant-docs-copilot/       -> reference implementation: structural tenant isolation
├── 05-audit-grade-compliance-rag/      -> reference implementation: citation-support auditing
└── 06-realtime-oncall-copilot/         -> reference implementation: live-updating retrieval
```

## Relationship to the RAG project

The course does not stay detached from a working project. Every major
concept points back to a real implementation detail:

- Ingestion -> `01-policy-rag-poc/src/ingest.py`
- Embeddings -> `01-policy-rag-poc/src/embeddings.py`
- Vector store -> `01-policy-rag-poc/src/vectorstore.py`
- Retrieval and prompting -> `01-policy-rag-poc/src/rag_chain.py`
- Evaluation -> `01-policy-rag-poc/src/eval.py`

That connection is the differentiator: learners see both the explanation and
the code behind it.

## Reference implementations

The capstone (Chapter 28) and `docs/production-and-capstone-projects.md`
bridge learners into four real, runnable projects instead of asking them to
build everything from a blank file:

| | |
|---|---|
| **[01-policy-rag-poc](01-policy-rag-poc/)** | End-to-end RAG over a synthetic banking HR & compliance policy corpus — chunking, local TF-IDF/SVD embeddings, ChromaDB retrieval, generation via Ollama or Groq, and a golden-set retrieval evaluation. |
| **[04-multi-tenant-docs-copilot](04-multi-tenant-docs-copilot/)** | RAG-as-a-service with *structural* tenant isolation — a separate Chroma collection and independently-fitted embedder per tenant, with a pytest suite proving cross-tenant leakage is impossible. |
| **[05-audit-grade-compliance-rag](05-audit-grade-compliance-rag/)** | A 4-level citation-support auditor (L1-L4) that verifies a cited chunk is the current, non-superseded policy version, with a trace store and an audit-report generator. |
| **[06-realtime-oncall-copilot](06-realtime-oncall-copilot/)** | Retrieval over runbooks and incident notes that change mid-incident — incremental upsert re-indexing under a hard per-stage latency budget. |

## License

Code is under the [MIT License](LICENSE). Lessons and other course content are under [CC BY 4.0](LICENSE-CONTENT).

## Follow me

- Website: https://manoharpapasani.pages.dev
- LinkedIn: https://www.linkedin.com/in/manohar-papasani-b89916aa/
- GitHub: https://github.com/TechNaom
