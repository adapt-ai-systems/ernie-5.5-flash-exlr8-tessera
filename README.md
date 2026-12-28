# ERNIE 5.5 Flash Recipes for Tessera

Experimental Tessera recipe for ERNIE-5.5-Flash EXLR8 k4 across 2x NVIDIA DGX Spark with 3.0M BF16 KV pool.

**Track:** Experimental / Lab | **Catalog:** [adaptaisystems.com/recipes](https://adaptaisystems.com/recipes/) | **Engine:** [Tessera](https://github.com/kindlingai/tessera)

Each recipe pins its Hugging Face weights to an exact 40-character commit SHA and declares its verified KV cache and memory budget.

## Measured Speed

| Hardware | Variant | 1 Session (Code / Struct) | Multi-Session | Prefill (32K) | Context | Peak Memory |
|---|---|---:|---:|---:|---:|---:|
| 2x DGX Spark | [k4](dgx-spark-2x/) | **17.1** / 17.5 | **49.0** (C=4) | **487** | 128K | 114.0 GiB |

Speeds are tokens/sec measured on Adapt AI Systems hardware. A hyphen (`-`) means not measured yet.

## Run a Recipe

Install Tessera first:

```bash
curl -LsSf https://tessera.kindlingai.dev/install | sh
```

### 2x DGX Spark: ERNIE 5.5 Flash k4

Experimental EXLR8 k4 across 2x DGX Spark, 3.0M BF16 KV pool, 128K context, 4 slots, custom ERNIE chat template.

```bash
# On each of the 2 DGX Spark nodes (start worker ranks first, rank 0 last):
tesserax --recipe git+https://github.com/adapt-ai-systems/ernie-5.5-flash-exlr8-tessera#68542085e38eefeadd3b6d37d9089ab37b61a907 serve --rank <0..1> --ranks 2 --peers "$PEERS" --verbs "$VERBS"
```

Tested 2026-12-10 (`tesserax` >= 0.6.7). Full breakdown: [dgx-spark-2x/README.md](dgx-spark-2x/README.md)

## Connect Any OpenAI-Compatible Client

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "ernie-5.5-flash", "messages": [{"role": "user", "content": "Hello!"}]}'
```

## Evaluation & Quality Receipts

| Variant | Quality v2 | Tool Eval | RealMark | BusinessMark | 128K Needle |
|---|---:|---:|---:|---:|---|
| 2x DGX Spark (k4) | 93.1% | 84/100 | - | - | - |

## Links

- All Adapt AI Systems recipes and numbers: [adaptaisystems.com/recipes](https://adaptaisystems.com/recipes/)
- Tessera inference engine: [github.com/kindlingai/tessera](https://github.com/kindlingai/tessera)
- Open EXLR8 weights: [huggingface.co/kindlingai](https://huggingface.co/kindlingai)

## License

Recipe files and documentation are Apache-2.0 (see [LICENSE](LICENSE)). Model weights follow the upstream license (See Hugging Face model card).
