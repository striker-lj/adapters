# Oracle results of the CL-bench Life adapter

The oracle agent on all 397 tasks: 397 rewards of 1, no exceptions. Harbor 0.31.0, Docker, linux/amd64, 2026-12-30.

11 of these tasks were left out of the dataset later, because some of their rubrics are wrong. The other 386 haven't changed since (same checksums).

The run used `ORACLE_MODE=true`, so the verifier accepted the reference replies without asking the judge. It shows that the containers, the answer file and the reward file work. It does not show that GPT-5.1 accepts every reference reply, or that every task can be solved.

- `results.csv` has one row per task: reward, whether the check for tampering was on, the verifier's note and the task checksum.
- `result.json` and `config.json` are Harbor's files for the job.
- `trials.tar.gz` holds all trial folders with their logs, without the replies. Those are in `reference_replies.jsonl` in the adapter.
- `oracle.png` is a screenshot of the final table.

In all files, the path of the home folder has been replaced by `/home/user`.
