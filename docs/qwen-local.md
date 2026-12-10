# Local Qwen (macOS MLX + `evo-gpu` tunnel)

Always-on local inference on Apple Silicon paired with a persistent SSH tunnel to `evo-gpu` for larger models (e.g. `Qwen4-35B-A3B`).

## What is installed

| Component | Path / Endpoint | Purpose |
| --- | --- | --- |
| `com.froppa.qwen-mlx` | `http://127.0.0.1:11435/v1` | Always-on `mlx_lm.server` serving `mlx-community/Qwen3.5-4B-4bit` (~3 GB unified memory) |
| `com.froppa.evo-inference-tunnel` | `http://127.0.0.1:18585/v1` | SSH tunnel to `evo-gpu` (`127.0.0.1:8585`, `evo-inference.service`) |
| `~/.local/bin/qwen` | `qwen` CLI | Zero-dependency Python wrapper for both endpoints |

## Setup on a fresh Mac

1. Install `mlx-lm` via `uv`:

   ```sh
   uv tool install mlx-lm
   ```

2. Ensure SSH alias `evo-gpu` works non-interactively (`ssh -o BatchMode=yes evo-gpu true`) if you want `--heavy`.
3. Apply dotfiles:

   ```sh
   chezmoi apply
   ```

   Chezmoi installs `~/.local/bin/qwen`, writes both LaunchAgents, and loads them automatically. On first boot, `mlx_lm.server` downloads `mlx-community/Qwen3.5-4B-4bit` (~3.06 GB) into `~/.cache/huggingface/hub/`.

4. For `--heavy`, export your `evo-inference` key in `~/.exports.local` (never commit secrets):

   ```sh
   export EVO_INFERENCE_API_KEY="..."
   ```

## Usage

```sh
# Fast local Qwen3.5-4B (thinking disabled by default for speed)
qwen "Summarize this error"

# Enable reasoning/thinking tokens
qwen --think "Compare two rebase strategies"

# Pipe stdin (diffs, logs, files)
git diff | qwen "Write a one-line commit message"

# Route to evo-gpu (heavy model, e.g. Qwen4-35B-A3B)
qwen --heavy "Resolve this merge conflict"

# List live models on either endpoint
qwen --models
qwen --heavy --models
```

### OpenAI-compatible tools & editors

Point any OpenAI-compatible client at:

- **Local fast:** `OPENAI_BASE_URL=http://127.0.0.1:11435/v1`, model `mlx-community/Qwen3.5-4B-4bit` (no key needed)
- **Remote heavy:** `OPENAI_BASE_URL=http://127.0.0.1:18585/v1`, Bearer token `$EVO_INFERENCE_API_KEY`

### Service management & logs

```sh
# Check status
launchctl list | grep -E "qwen-mlx|evo-inference-tunnel"

# Restart a service
launchctl kickstart -k "gui/$(id -u)/com.froppa.qwen-mlx"
launchctl kickstart -k "gui/$(id -u)/com.froppa.evo-inference-tunnel"

# Tail logs
tail -f ~/Library/Logs/qwen-mlx.log
tail -f ~/Library/Logs/evo-inference-tunnel.log
```
