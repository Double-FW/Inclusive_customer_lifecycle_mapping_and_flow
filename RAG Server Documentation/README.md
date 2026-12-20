# RAG review package — Inclusive_customer_lifecycle_mapping_and_flow

Review-only vendor-independent knowledge snapshot for designers, service owners, researchers, programme managers and AI agents. Default production retrieval is empty. The person's goal, experience, scope and decision drive retrieval.

## Source selection

Canonical C00–C10 framework and seven supporting shopping guides, including clearly labelled fictional examples and a blank service handoff record. Index original Markdown, not linked external sources.

Use the canonical C00–C10 lifecycle stages as owning records; cross-references are not additional ownership. Follow customer goals and actual channels, including physical shopping, email, handoffs and recovery. Keep scope, actual status, preferences and authorisation with the evidence. A proposed, submitted or unknown order is not confirmed; reconcile provider state before retry and never treat preferences or silence as purchase or disclosure authority. Compare functional access, satisfaction and emotional experience without assigning feelings or inferring disability. Fictional shopping journeys are hypotheses; a handoff form is a blank template. The canonical document declares licence_status as to be confirmed; the repository LICENSE is separately recorded, not a replacement for that source-specific qualification. Check rights before distributing an index.

Use [source selection](source_selection.json), [inventory](Source_Inventory.json), [chunk manifest](chunk_manifest.json) and [task routing](task_routing.json). The manifest lists compressed JSONL shards, counts, exact hashes and metadata gaps. Decompress the shards in listed order (standard gzip; Python library supported); use decoded text for evidence, search_text for retrieval. Index the shards or original sources, never both as independent evidence. Do not ingest operating instructions, prompts, evaluations or routing data as independent evidence, or any linked/private sources without separate approval. A combined manual reference is intentionally omitted: upload selected original pinned sources when needed.

Read [ingestion](RAG_Ingestion_Specification.md), [metadata](Source_Metadata_Specification.md), [answer governance](RAG_Answer_Governance.md), [deployment](RAG_Deployment_Guide.md), [evaluation](RAG_Evaluation_Framework.md), [v2 evaluation](Evaluation_V2.md), [baseline](Baseline_Results.md) and [task prompts](Task_Prompts.md).

## Rebuild and check

From this folder in a full Git clone (Python 3.12):

    python -m pip install -r requirements.txt
    python build_reference.py --freshness
    python build_reference.py --check
    python chunk_sources.py --check
    python eval_retrieval.py --validate --run
    python eval_retrieval.py --questions eval_holdback.json --validate --run
    python eval_v2.py --check-floor
    python -m unittest discover -s tests

If stale, review changed and newly eligible paths; rebuild with python build_reference.py --revision HEAD then python chunk_sources.py from the committed source revision. Commit inventory, manifest, shards (including removed obsolete shards) and routes together. If source pin is no longer ancestor after merge/squash/rebase, refresh from merged default branch using reviewed PR. Do not publish stale snapshot. Scheduled/manual refresh proposes a PR, never merges or deploys it. Allow GitHub Actions to create pull requests; workflow-token PRs may require manual validation. Existing Hugging Face workflows and allowlists remain unchanged. README and AGENTS are already allowlisted and their navigation edits may appear in the next scheduled export; the new package is not automatically exported. This PR does not publish to Hugging Face.

[Repository licence](../LICENSE); linked sources and third-party material retain their own rights. No current legal verification, semantic model run, live MCP/RAG service, answer-generation or real user outcomes are established here.
