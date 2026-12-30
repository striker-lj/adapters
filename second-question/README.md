# The second question on upstream's published replies

Upstream's `data/mllm_results.zip` has three full runs of one model: 1,164 replies with the judge's verdicts. The judge accepted 569 of them. 68 of these are not literally the reference answer, so the adapter's verifier would ask its second question about them.

All 68 were sent to `openai/gpt-5.2` on OpenRouter on 2026-12-30, with the verifier's own prompt and request code. It cost $0.05.

| Reply, compared with the reference answer | Kept | Refused |
|---|---:|---:|
| right | 61 | 0 |
| wrong, but accepted by upstream's judge | 0 | 7 |

`verdicts.csv` has one row per reply: upstream's run, the question's ID, whether the reply is right, GPT-5.2's answer to the second question, tokens and cost.
