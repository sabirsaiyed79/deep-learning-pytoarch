# Deep Learning

PyTorch project for this machine (Intel Mac, x86_64, CPU).

PyTorch stopped publishing Intel Mac wheels after 2.2.2, so this project pins that release and uses Python 3.12.

## Setup

```bash
uv sync
```

## Verify

```bash
uv run python -c "import torch; print(torch.__version__); print('MPS:', torch.backends.mps.is_available()); print('CUDA:', torch.cuda.is_available())"
```
