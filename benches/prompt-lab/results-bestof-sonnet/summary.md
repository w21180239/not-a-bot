# Prompt lab summary

p_ai = desklib/ai-text-detector-v1.01 (higher = more AI-like). Facts: exact, case-sensitive token match. Judge: haiku, 1-5. `fact loss` = texts missing at least one fact token / texts.

| variant | n | mean p_ai | median | <0.5 | src mean | fact loss | token ret. | len ratio | same_meaning | reads_human | added_facts | meaning: no major, minor/text (judged) | err |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| tx-preset-standard@r1 | 12 | 0.994 | 1.000 | 0% | 0.999 | 0/12 | 100.0% | 0.98 | nan | nan | 0/0 | 100%, 0.00 minor/text (12) | 0 |
| tx-preset-standard@r2 | 12 | 0.994 | 0.999 | 0% | 0.999 | 0/12 | 100.0% | 0.97 | nan | nan | 0/0 | 100%, 0.17 minor/text (12) | 0 |
| tx-preset-standard@r3 | 12 | 0.995 | 0.999 | 0% | 0.999 | 0/12 | 100.0% | 0.98 | nan | nan | 0/0 | 100%, 0.33 minor/text (12) | 0 |
| tx-preset-standard | 12 | 0.996 | 0.999 | 0% | 0.999 | 0/12 | 100.0% | 0.97 | nan | nan | 0/0 | 100%, 0.08 minor/text (12) | 0 |
| tx-preset-standard@r4 | 12 | 0.996 | 1.000 | 0% | 0.999 | 0/12 | 100.0% | 0.97 | nan | nan | 0/0 | 100%, 0.00 minor/text (12) | 0 |

## Pooled over samples

Mean over samples; range = min-max of the per-sample means.

| variant | samples | mean p_ai (range) | <0.5 | fact loss (range) | same_meaning | reads_human | no major err |
|---|---|---|---|---|---|---|---|
| tx-preset-standard | 5 | 0.995 (0.994-0.996) | 0% | 0.0 (0-0) / 12 | nan | nan | 100% |

## Hops

- tx-preset-standard@r1: preset=standard
- tx-preset-standard@r2: preset=standard
- tx-preset-standard@r3: preset=standard
- tx-preset-standard: preset=standard
- tx-preset-standard@r4: preset=standard

## Fact losses

- tx-preset-standard@r1: none
- tx-preset-standard@r2: none
- tx-preset-standard@r3: none
- tx-preset-standard: none
- tx-preset-standard@r4: none
