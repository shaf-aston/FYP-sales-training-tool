# SOP review

Overview and shared words: [CORE-FLOW](../../CORE-FLOW.md) and [GLOSSARY](../../GLOSSARY.md).

`backend/routes/sop.py` `/read` turns a file (or pasted text) into blocks (`document.py`, one reader per format in
`READERS`), stages and steps (`outline.py`: each top-level heading is a stage, a lone title is skipped), and a
checklist of what a good call covers (`checklist.py`, `config/sop.yaml` `elements`): cues first, meaning only as a
strict fallback. `/check` takes that outline back with a call and says which steps the rep carried out
(`adherence.py`: each step searched for in the rep's lines with bge's query instruction, thresholds in
`sop.yaml`). Meaning comes from the shared embedder (`core/infra/embedder.py`), passed in as `embed`, so `core/sop` imports no mode.
