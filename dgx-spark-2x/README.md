# ERNIE 5.5 Flash k4 on 2x DGX Spark

Experimental EXLR8 k4 across 2x DGX Spark, 3.0M BF16 KV pool, 128K context, 4 slots, custom ERNIE chat template.

## Run it

Requires `tesserax` 0.6.7 or newer.

```bash
# On each of the 2 DGX Spark nodes (start worker ranks first, rank 0 last):
tesserax --recipe git+https://github.com/adapt-ai-systems/ernie-5.5-flash-exlr8-tessera#68542085e38eefeadd3b6d37d9089ab37b61a907 serve --rank <0..1> --ranks 2 --peers "$PEERS" --verbs "$VERBS"
```

Or from a local clone of this repository:

```bash
tesserax --recipe ./dgx-spark-2x serve --rank <0..1> --ranks 2 --peers "$PEERS" --verbs "$VERBS"
```

## Configuration

- **Weights:** `kindlingai/ernie-5.5-flash-exlr8-k2-k3-k4@68d2a1425566db649c9b5ec300e9920271d34886`
- **Manifest:** `k4`
- **Context / Slots:** 128K max context, 4 slots
- **KV Cache:** 3,000,000 tokens (BF16)
- **Peak Memory:** 114.05 GiB peak / 123.79 GiB total (9.74 GiB min free)

## Measured Results

Tested 2026-12-10 with `tesserax` 0.6.7 on 2x DGX Spark.

| Metric | Result |
|---|---|
| Decode (1 session, code) | 17.1 tok/s |
| Decode (1 session, prose) | 17.4 tok/s |
| Decode (1 session, structured) | 17.5 tok/s |
| Decode (1 session, JSON) | 16.1 tok/s |
| Concurrency aggregate (C=2 / C=4) | 30.0 / 49.0 tok/s |
| Cold prefill (8K / 32K / 64K) | 595 / 487 / 402 tok/s |
| SparkDash Quality v2 | 93.1% |
| SparkDash Tool Eval | 84/100 |

Catalog: [adaptaisystems.com/recipes](https://adaptaisystems.com/recipes/)
