# Scholera Find-a-Bug: API log analysis
 
Take-home for the **AI Evals & Platform QA Intern** role at Scholera. I analysed `api_call.json` (about 3.8k model calls, 5 to 10 Oct 2026) against what `flows.md` says people were doing, and looked for places where the log disagrees with the flow.
 
## What's here
 
| File | What it is |
|---|---|
| `ScholeraAudit.ipynb` | Colab notebook with the checks |
| `Report on Scholera.pdf` | Write-up of the findings |
| `Scholera_findings_final.xlx` | Excell sheet of the findings |

The data files (`api_call.json`, `flows.md`) are Scholera's, so they are **not** included.
 
## What I checked
 
1. **People:** 4 professors and about 60 students, across 3 courses
2. **Grading:** one submission at a time, ok means saved, failures redone, why calls failed
3. **Tutor:** evening peak, follow-ups, repeated questions
4. **Extras:** quiz edits, tenant isolation, cache use, basic contradictions in the data
## Main findings
 
- Tutor thread IDs span several courses (115 threads, 52 students)
- All 84 failures are on `gemini-2.5-pro` and last about 30 s; every one was retried and succeeded
- Grading runs several submissions in parallel, not one at a time
- Tutor follow-ups show no conversation history in the prompt
- `title_suggest` (not in `flows.md`) fires about 20 calls per title typed, 34% of all calls
- `cached_tokens` is 0 on every call
- A fifth user, `u_system`, makes 63 identical calls and is not a professor
## Run it
 
1. Open the notebook in Google Colab.
2. Run the cells top to bottom and upload `api_call.json` when asked.
3. Edit the settings cell if needed: `OK_VALUES`, `FEAT` (feature names), `TZ`.
## Notes
 
- Timestamps are in UTC.
 
