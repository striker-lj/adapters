# Oracle results of the CL-bench Life adapter

The oracle agent on all 405 tasks: 405 rewards of 1, no exceptions. Harbor 0.31.0, Docker, linux/amd64, 2026-12-27.

The run used `ORACLE_MODE=true`, so the verifier accepted the reference replies without asking the judge. It shows that the containers, the answer file and the reward file work. It does not show that GPT-5.1 accepts every reference reply.

The computer was asleep for about 1 h 47 min during the run. That is why the total runtime is 2 h 13 min instead of 26 min, and why 16 tasks have about 6,460 seconds in `results.csv`.

- `results.csv` has one row per task: reward, whether the check for tampering was on, the verifier's note and the task checksum.
- `result.json` and `config.json` are Harbor's files for the job.
- `trials.tar.gz` holds all trial folders with their logs, without the replies. Those are in `reference_replies.jsonl` in the adapter.
- `oracle.png` is a screenshot of the final table.

In all files, the path of the home folder has been replaced by `/home/user`.
