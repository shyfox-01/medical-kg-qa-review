# Medical GraphRAG: source snapshot for review

This repository is a read-only snapshot of a private project, shared so reviewers can read
the code. It has a single commit. Development history stays in the private repository.
Research demo, not medical advice.

## What it is

Question answering over a medical knowledge graph (PrimeKG in Neo4j, 42,975 entities and
1.72M relations) plus MedlinePlus and openFDA text, running on a local LLM. Common
questions go to parameterised Cypher templates. Anything else goes to a reasoning chain
that calls one guarded tool at a time. Every generated query passes a static guard,
`EXPLAIN` and a read-only transaction. Answers are built only from retrieved evidence and
are checked against it.

The README has the results. In brief: on a sealed, held-out test, 248 of 260 in-scope
questions passed (95.4%). On the v2 test the graph hybrid scored 87.9% against 33.3% for a
pure-vector control.

## Where to start reading

- `src/medkg/qa/`: the pipeline. Start with `pipeline.py`, then `router.py`, `chain.py`,
  `safety.py` and `verify.py`.
- `src/medkg/graph/guard.py`: the static Cypher guard.
- `eval/`: the black-box evaluator and scorers. `eval/runs/` holds aggregate run summaries.
- `docs/evaluation.md`, `docs/architecture.md`, `docs/decisions.md`.

## Run the tests

Python 3.12. The unit tests need no database and no LLM.

```
pip install -e ".[dev]"
ruff check .
pytest -m "not integration"
```

CI also runs the integration tests against a Neo4j service loaded with synthetic data.

## What is left out

No graph, embeddings, raw downloads or per-question research results are in this
repository. See `NOTICE.md` for the upstream data terms.

## Who built it

I built this project on my own. I chose the scope and architecture, made the design
trade-offs, designed and ran the evaluations, and analysed the failures. Most of the
implementation was written with AI coding agents (Codex and Claude Code). I reviewed the
changes and chose between designs on the evaluation results.

## License

All rights reserved. See `LICENSE`. You may read, download and run the code to evaluate it.
