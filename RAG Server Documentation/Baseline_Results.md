# Retrieval baseline — Inclusive_customer_lifecycle_mapping_and_flow

Source pin: `40486bb304cf1ae4e856f81aaddecbf93e186c33`. 8 selected sources, 89 chunks in 1 compressed JSONL shard(s); 1 soft-target oversize chunks retained intact, 7 sources lack YAML frontmatter. See manifest for source-by-source metadata gaps. All remain review-only.

V1 development measured top-five chunk-hit floor: 23/28. V2 uses separate mandatory evidence groups. V1 and v2 use the same questions, not independently sampled evaluations.

## Development

| Engine | Any hit@5 | Recall@5 | Complete@5 | MRR@10 | Paired complete@5 |
| --- | ---: | ---: | ---: | ---: | ---: |
| bm25 | 82.1% | 78.6% | 75.0% | 0.705 | 57.1% |
| fielded_lexical | 71.4% | 67.9% | 64.3% | 0.500 | 35.7% |
| lexical_fusion | 82.1% | 80.4% | 78.6% | 0.607 | 57.1% |

28 evidence-bearing and two unavailable cases; explicit answer decisions: zero.

## Challenge

| Engine | Any hit@5 | Recall@5 | Complete@5 | MRR@10 | Paired complete@5 |
| --- | ---: | ---: | ---: | ---: | ---: |
| bm25 | 87.5% | 56.2% | 25.0% | 0.483 | 0.0% |
| fielded_lexical | 87.5% | 50.0% | 12.5% | 0.421 | 0.0% |
| lexical_fusion | 87.5% | 62.5% | 37.5% | 0.436 | 0.0% |

8 evidence-bearing and two unavailable cases; explicit answer decisions: zero.

Observed floors are regression diagnostics, not targets or release criteria. The public challenge set is small. Complete evidence scores reflect initial, incomplete judgements; unjudged passages may be relevant. No model inference, answer generation, actual abstention, runtime permissions, conformance or participant outcomes evaluated. Run python eval_v2.py --json /tmp/rag-eval.json for full per-case rankings and slices.

Environment: Python 3.12.16 and PyYAML 6.0.3. Existing repository tests run independently; only synthetic fixtures and local preview/export checks, no real publication.
