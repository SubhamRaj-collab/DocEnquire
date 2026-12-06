# NIST CSF 2.0 RAG evaluation

## Summary

This evaluation compares the baseline RAG prompt with prompt-v2 on the curated
NIST CSF 2.0 public-source corpus. Both runs completed against the same 56
questions: 44 answerable and 12 unanswerable. All 56 answers in each run were
manually reviewed by the project owner.

| Metric | Baseline | Prompt-v2 |
|---|---:|---:|
| Retrieval hit@5 | 38/44 (86.36%) | 38/44 (86.36%) |
| Human-reviewed answer accuracy | 42/56 (75.00%) | 38/56 (67.86%) |
| Human-reviewed answers with unsupported claims | 13/56 (23.21%) | 16/56 (28.57%) |
| Automatically detected abstention on unanswerable questions | 12/12 (100%) | 12/12 (100%) |

Retrieval hit@5 counts an answerable question as a hit when at least one of its
expected document IDs appears among the retrieved document IDs. Answer accuracy
and unsupported claims are project-owner judgments. The abstention metric is
automatically detected by the evaluation script's response-text checks; it is
not a human judgment.

## Interpretation

Prompt-v2 did not improve the measured results in this experiment. Compared with
baseline, it had four fewer answers labeled correct (75.00% to 67.86%) and three
more answers labeled as containing unsupported claims (23.21% to 28.57%).
Retrieval hit@5 and detected abstention were unchanged. This is one controlled
comparison on one small question set, not evidence that the baseline prompt is
generally superior.

## Evaluation setup

- **Corpus:** 17 curated NIST documents across PDF, DOCX, PPTX, XLSX, HTML,
  Markdown, and TXT, isolated in the `nist-csf-2-0-eval` collection.
- **Question set:** [`questions.jsonl`](./questions.jsonl), with 44 answerable
  and 12 unanswerable questions. Its SHA-256 digest in both run files is
  `0e79a75cb82f0205b83a0be1c51d0c2fedad8f1df0607f06ba9e59edb3772b50`.
- **Retrieval:** `top_k=5` for both runs.
- **Human review:** all 56 outputs per run received labels for answer
  correctness and unsupported claims. Citations were not scored.
- **Run files:** raw outputs and reviewed outputs are retained under this
  directory as `baseline.json`, `baseline.reviewed.json`, `prompt-v2.json`, and
  `prompt-v2.reviewed.json`.
- **Visual evidence:** the final baseline score screenshot and two Grafana
  dashboard viewport captures are indexed in
  [`evaluation/evidence/README.md`](../evidence/README.md). The reviewed JSON files
  are authoritative for metric values.

The run metadata records the same API URL and question-set digest, as well as
`top_k=5`. It does not record the model identifier or application/container
revision. Exact model and software-version reproducibility therefore cannot be
established from these run files alone.

## Limitations

- The corpus is a curated collection of public NIST materials, not a standardized
  benchmark dataset. Several documents are text-only local conversions of
  official PDFs, so layout, figures, and some formatting are not preserved.
- The question set has 56 items and covers this corpus only. Results may change
  with different documents, question distributions, models, or retrieval
  settings.
- Human labels were produced by one project owner; there was no independent
  second annotator or inter-rater agreement measurement.
- Unsupported-claim labels are manual judgments, not an automated factuality
  benchmark. The abstention result is based on phrase detection.
- Citation correctness was intentionally excluded from scoring.
- The model and application revision were not captured in run metadata.

## Reproduce scoring

From the repository root in PowerShell:

```powershell
.\.venv\Scripts\python.exe evaluation\evaluate.py --score evaluation\nist_csf\baseline.reviewed.json
.\.venv\Scripts\python.exe evaluation\evaluate.py --score evaluation\nist_csf\prompt-v2.reviewed.json
```

The raw files preserve model outputs; reviewed files add the human labels and
calculated metrics. Do not replace raw outputs with reviewed files.
