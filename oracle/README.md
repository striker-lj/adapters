# Oracle results of the ObligationBench adapter

The oracle agent on all 240 tasks (`--split full`): 240 rewards of 1, no exceptions. Harbor 0.31.0, Docker, linux/amd64, 2027-01-02 (UTC).

The oracle writes the reference obligations word for word. The verifier matches identical text without asking the judge, so no model was called in this run.

- `results.csv` has one row per task: reward, the verifier's two settings, number of reference, given and matched obligations, the score and the matches that count the second question, and the task checksum.
- `result.json` and `config.json` are Harbor's files for the job.
- `trials.tar.gz` holds all trial folders with their logs, without the answers. Those are upstream's reference obligations, and upstream has no license.
- `oracle.png` is a screenshot of the final table.

In all files, the path of the home folder has been replaced by `/home/user`.
