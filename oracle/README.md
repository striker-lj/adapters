# Oracle results of the BabyVision adapter

The oracle agent on all 388 tasks: 388 rewards of 1, no exceptions. Harbor 0.31.0, Docker, linux/amd64, 2026-12-24.

- `results.csv` has one row per task: reward, reference answer, the judge's reply, tokens, cost and the task checksum.
- `result.json` and `config.json` are Harbor's files for the job.
- `trials.tar.gz` holds all trial folders with their logs.
- `oracle.png` is a screenshot of the final table.

The verifier asks GPT-5.2, BabyVision's own judge model, whether an answer matches the reference. This run reached it through OpenRouter as `openai/gpt-5.2`; the 388 verdicts cost $0.36.

In all files, the path of the home folder has been replaced by `/home/user`.
