## DataBridge

Convert Excel / CSV / JSON files into a normalised, populated SQL database using an LLM-orchestrated pipeline with human review at critical steps.

## What 

A CLI tool (Python package) that takes a flat file as input and produces a populated SQL database as output.
 
The user does not write SQL. They review proposals and approve or reject them at two checkpoints.
 
**Input formats:** `.csv`, `.xlsx` (including multi-sheet), `.json` (nested or flat), scanned documents (via OCR)
 
**Output:** populated MySQL / PostgreSQL / SQLite database + migration audit log + GDPR PII report

## Pipeline — 5 Stages
 
```
[File] → Stage 1 → Stage 2 → Stage 3 → [Human Gate 1] → Stage 4 → [Human Gate 2] → Stage 5 → [SQL Database]
```
 
### Stage 1 — Data Understanding (`data_analyser`)
- Parse the file: detect headers, infer column types, handle encoding
- For JSON: flatten nested structures into rows/tables
- For Excel: handle multi-sheet, merged cells, blank columns
- Detect and mask PII fields **before** any LLM call
- Normalise dates, booleans (0/1 → True/False), nulls
- Output: structured model of the data passed to Stage 2
### Stage 2 — DB Normalisation (`db_normaliser`)
- Propose a normalised relational schema (1NF → 3NF)
- Define table boundaries, primary keys, sort keys, foreign keys
- Detect many-to-many relationships → propose junction tables
- Flag edge cases: circular refs, nullable FKs, ambiguous enums
- Estimate likely query patterns → recommend indexes
- Output: schema proposal stored in session context
### Stage 3 — DDL Generation (`sql_agent`)
- Translate approved schema → `CREATE TABLE`, `INDEX`, `CONSTRAINT` statements
- Dialect-aware: MySQL / PostgreSQL / SQLite syntax differences handled
- LLM Judge reviews generated DDL internally before surfacing to user
- Output: DDL file + judge verdict
> **Human Gate 1** — user reviews the schema + DDL diff. Can approve, reject, or revise with feedback. On reject, loops back to Stage 2.
 
### Stage 4 — Test Run (`qa_agent`)
- Acquire data lock + create local copy (safe rollback point)
- Execute migration against a sandboxed SQLite copy, not production
- Check: row counts, type casting errors, FK integrity, null propagation
- Run internal diff: source file vs migrated DB
- LLM summarises the diff into plain English for the user
- Generate GDPR PII field inventory report
- Output: test run report presented to user
> **Human Gate 2** — user reviews test run results. Final sign-off before production write.
 
### Stage 5 — Production Migration (`production_agent`)
- Write to the real database in phases, one table at a time
- Checkpoint after each table — failure mid-run restarts from last committed table, not from scratch
- Append-only audit log captures every stage decision, LLM call, and human sign-off with timestamps
- Output: populated production database + audit log + GDPR report
---


## Key Design Decisions
 
**Session state is persisted between stages.**
Each stage reads from and writes to a `SessionContext` object that is serialised to disk. A crash at Stage 4 does not require re-running the LLM calls from Stage 1.
 
**PII masking runs before any LLM call.**
The detector and masker run locally on the raw file. Cloud LLM APIs never see raw personal data. For fully air-gapped runs, a local Ollama model can be used instead.
 
**Prompts are versioned `.md` files, not f-strings in code.**
All LLM prompts live in `prompts/`. They are version-controlled separately from the Python code so regressions are traceable.
 
**The LLM is an abstraction.**
All agents call a common `LLMClient` interface. Swapping OpenAI for Claude or Ollama is a config change, not a code change.
 
**Human gates are structural, not optional.**
The pipeline cannot proceed past Stage 3 or Stage 4 without explicit user approval. This is enforced in `pipeline/runner.py`, not left to the individual agents.
 
---
 
## What It Is Not
 
- Not a GUI tool (Phase 1 is CLI only)
- Not a real-time sync tool — one-shot migration only
- Not handling SQL → SQL migrations (that is Phase 2)
- Not handling NoSQL targets (that is Phase 2)
- Not a fully automated migration — human review is intentional and required
---
