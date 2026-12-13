# Verification record

## Offline checks

Run `python scripts/verify.py` from the installed Python environment. It runs Ruff lint, Ruff formatting checks, and pytest with Gemini calls blocked. The frontend checks are `npm run typecheck`, `npm test`, and `npm run build` from `frontend/`.

The 2026-11-16 poster release passed 247 Python tests and 29 frontend tests, along with lint, formatting, type checking, and the frontend build. Those counts predate the removal of the development-only hook suite. An earlier release passed the Windows and Linux jobs in [GitHub Actions run 43734746690](https://github.com/evnjeremy-maker/job-posting-analyzer/actions/runs/43734746690).

The offline evaluation produced 12 simulated records across six cases and two prompt variants. It exercises the scoring pipeline without measuring model accuracy. [Saved offline results](../evaluation/results/offline-2026-11-15.json)

## Live extraction and comparison, 2026-11-15

The session used 23 Gemini SDK attempts on fictional data, including diagnostics and failures. The legacy `response_schema` field rejected `additional_properties` with HTTP 400. Sending the same Pydantic schema through `response_json_schema` resolved the transport error. Earlier comparison outputs omitted evidence for a self-reported SQL gap and were rejected. The comparison prompt was then clarified using a development example.

| Result across six cases per variant | Zero-shot | Few-shot |
| --- | ---: | ---: |
| Valid output schemas | 6/6 | 6/6 |
| Exact source quotes | 34/34 | 35/35 |
| Complete normalized label matches | 2/6 | 3/6 |
| Reported total tokens | 2,738 | 7,910 |
| Mean observed wall time (seconds) | 11.837 | 2.187 |

Exact-label scoring counts some valid paraphrases as differences. Wall times include retry and transport delays. The conflict case still received a work-arrangement value, and the few-shot variant also extracted office attendance as a requirement absent from the expected labels. The saved live comparison marks Python basics as matched where the intended status is partial. Its schema and quotes passed validation. The holdout cases were kept out of prompt tuning. [Saved live results](../evaluation/results/live-2026-11-15.json) · [Live profile comparison](../examples/output/live-profile-comparison.json)

## Poster and browser checks, 2026-11-16

One live Gemini SDK attempt transcribed the fictional 1,200 × 1,500 poster. The response was HTTP 200, contained no warnings, and matched the reference after whitespace normalization. Gemini reported 1,193 input tokens and 148 output tokens. The check covered one clean synthetic poster. [Saved poster results](../evaluation/results/poster-smoke-2026-11-16.json)

Browser checks used a local fictional provider. They covered separate Picture and Text drafts, preview, explicit transcription, review before analysis, review reset after editing, keyboard tab navigation, evidence display, and sanitized errors. Desktop preview and transcript appeared side by side. The 390 px mobile viewport stacked them without horizontal overflow. Focus outlines were visible. Reduced-motion CSS was inspected in source. OS reduced-motion mode was untested. Transcript download behavior is covered by automated tests.
