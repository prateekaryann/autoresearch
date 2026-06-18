# autoresearch

My fork of [trevin-creator/autoresearch-mlx](https://github.com/trevin-creator/autoresearch-mlx), the Apple Silicon (MLX) port of [Karpathy's autoresearch](https://github.com/karpathy/autoresearch). Used as the basis for a portfolio writeup on running autonomous overnight LLM-research loops on a single Mac.

## Lineage

- [karpathy/autoresearch](https://github.com/karpathy/autoresearch) — original NVIDIA-only loop (March 2026)
- [trevin-creator/autoresearch-mlx](https://github.com/trevin-creator/autoresearch-mlx) — MLX port, no PyTorch or CUDA
- this fork — overnight runs and tuning on M5 Pro / 48 GB

## Quick start

Requirements: Apple Silicon Mac, Python 3.10+, [uv](https://docs.astral.sh/uv/).

```bash
# install uv if needed
curl -LsSf https://astral.sh/uv/install.sh | sh

# install dependencies
uv sync

# one-time data + tokenizer prep
uv run prepare.py

# run one 5-minute training experiment
uv run train.py
```

Then point Claude Code or another coding agent at `program.md` and let it run the loop.

## What matters

- `prepare.py` — data prep, tokenizer, dataloader, and evaluation. Treat as fixed.
- `train.py` — model, optimizer, and training loop. This is the file the agent edits.
- `program.md` — the autonomous experiment protocol (human-edited).
- `results.tsv` — logged experiment history.

The loop is the same as upstream: edit `train.py`, run a fixed-budget experiment, read `val_bpb`, keep the change if it wins, revert if it loses, and repeat.

## Baseline on M5 Pro

M5 Pro MacBook Pro, 48 GB unified memory, MLX 0.31.0:

| Metric | Value |
|---|---:|
| val_bpb | 2.076444 |
| training_seconds | 301.2 |
| total_seconds | 339.8 |
| peak_vram_mb | 21,706 |
| steps | 141 |
| params_M | 11.5 |
| depth | 4 |

Per `program.md`, val_bpb is hardware-specific. Compare against this baseline, not numbers from other machines.

## Notes on the MLX port

Inherited from `autoresearch-mlx`:

- **MLX instead of PyTorch/CUDA.** Native Apple Silicon training with unified memory.
- **AdamW-only public path.** Muon is flagged in `train.py` as future work.
- **~6–7 minutes per experiment.** Five minutes of training plus compile and eval.
- **MFU reporting is placeholder.** No Apple Silicon equivalent to the H100 FLOPs reference used upstream.

## Acknowledgments

- [Andrej Karpathy](https://github.com/karpathy) — autoresearch and nanochat
- [trevin-creator](https://github.com/trevin-creator) — the MLX port this fork is based on
- [Apple MLX team](https://github.com/ml-explore/mlx)

## License

MIT. See [LICENSE](LICENSE).
