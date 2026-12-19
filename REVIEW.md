<!-- openrabbit:review-template v1 -->
# Review rules for RESMP-DEV/RP_Filter

## What matters

- A change under `dataset_filter.py` keeps the positional CLI contract the README documents: input JSONL, output JSONL, then options.
- A change that touches scoring keeps the three criteria the README names: Vocabulary Diversity, Purple Prose Quality and Context Length Usage, each scored 1-10.
- A change that touches the request loop keeps the documented error handling: failed API calls retry with exponential backoff, and invalid JSON lines are skipped and logged.
- A change that touches selection keeps `--top-percentage` the share of highest-quality conversations kept, 0.05 by default.
- The input is ShareGPT JSONL and the output is filtered JSONL.

## Blocking

- A change that removes the exponential-backoff retry around a failed API call.
- A change that lets an invalid JSON line abort the run instead of skipping and logging it.
- A change that moves the output away from JSONL or drops a positional argument.
- A change that adds a dependency without listing it in `requirements.txt`.

## Accepted

- `--verbose` is off by default, so a default run without detailed logging is not a defect.
- The default `--top-percentage` of 0.05 keeps only the top 5%; a small output file is the intended behavior, not data loss.

## Severity calibration

- **critical:** Data loss, a credential or private data leaking, a guard bypassed.
- **high:** A contract the repository depends on is broken.
- **medium:** A real gap that does not break the contract: a missing test, a missing co-change.
- **low:** Clarity and maintainability with no behavioral defect.

## Verification

- The repository names no test command; the PR body records the exact command run and its exit code.
- A filtering run is exercised against a sample JSONL file, with the kept count in the PR body.
