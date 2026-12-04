<p align="center"><img src="docs/assets/localrouter-hero.png" alt="LocalRouter" width="100%"></p>
<p align="center"><a href="https://x.com/jayleaton"><img src="https://img.shields.io/badge/Follow-%40jayleaton-000000?logo=x&logoColor=white" alt="Follow @jayleaton"></a> <a href="https://buymeacoffee.com/jayleaton"><img src="https://img.shields.io/badge/Buy_Me_a_Coffee-Support-FFDD00?logo=buymeacoffee&logoColor=black" alt="Buy Me a Coffee: Support"></a></p>

> [!WARNING]
> **Early preview.** LocalRouter is new and under active development: expect bugs and breaking changes. Please [open an issue](https://github.com/jayleaton/localrouter/issues) if something doesn't work.

**This repository is the [SMF Works](https://github.com/smfworks) port of [LocalRouter](https://github.com/jayleaton/localrouter) for AMD Strix Halo (Ryzen AI Max+ 395 / Radeon 8060S, `gfx1151`).** One Zig daemon on the APU serves chat, speech, and transcription over a loopback OpenAI-compatible API and MCP. Image and video on this port go through ComfyUI. The profile is a preview.

**Start here:** [Run it on AMD Strix Halo](#run-it-on-amd-strix-halo).

The rest of this page is upstream's README, kept intact. It describes the NVIDIA DGX Spark and Apple Silicon installs. Do not run `tools/install/bootstrap.sh --profile jarvis-gb10` on Strix Halo: that profile's chat and Drama 3 engines are GB10 builds, and their qualification refuses other GPUs. Upstream's hardware section says no other profile is tested; the Strix Halo profile lives on the branch named below, not on this fork's `main`.

## Run it on AMD Strix Halo

A preview install of this fork on an AMD Ryzen AI Max+ 395 with a Radeon 8060S (Strix Halo, `gfx1151`), Linux, and ROCm. Every command, model, port, and version below is taken from `amd-split/5-minimax-workflows` at [`7f9f28a`](https://github.com/smfworks/localrouter/commit/7f9f28a842a1907cd841eca3f2dfeb35a4d3c363) (`deploy/strix-halo/`, `deploy/profiles/strix-halo-gfx1151.json`, `tools/gufo/`, `tools/speech/whisper/rocm/`). This fork's default branch does not contain those files. Check out that commit before you run anything in this section.

**Tested machine** (recorded in the profile and in [deploy/strix-halo/README.md](https://github.com/smfworks/localrouter/blob/7f9f28a842a1907cd841eca3f2dfeb35a4d3c363/deploy/strix-halo/README.md), 2026-11-15): Ryzen AI Max+ 395 / Radeon 8060S, 128 GB LPDDR5X, `amdgpu.gttsize=98304` (96 GiB GTT), kernel 7.2, ROCm 7.2.4, Podman 6.1 with runc, Omarchy 4.5.0, `x86_64`. Other AMD GPUs and other ROCm releases are not what that profile was measured on.

**Upstream pull requests** against [jayleaton/localrouter](https://github.com/jayleaton/localrouter), as of 4 Dec 2026. [#153](https://github.com/jayleaton/localrouter/pull/153) (AMD detection) and [#154](https://github.com/jayleaton/localrouter/pull/154) (the OpenAI-compatible audio worker) are merged. [#156](https://github.com/jayleaton/localrouter/pull/156) (the ComfyUI worker) is merged. [#155](https://github.com/jayleaton/localrouter/pull/155) (the Strix deployment) and [#157](https://github.com/jayleaton/localrouter/pull/157) (MiniMax workflows) are closed without a merge commit. Upstream `main` has a shorter `deploy/strix-halo` that does not install the MiniMax tools. Use the commit above for the recipe here.

### Prerequisites

The profile's `prereqs` are what `tools/install/doctor.sh` checks. The installer never changes kernel parameters, firmware, or the bootloader.

| Check | What the profile requires | Fix recorded in the profile |
| --- | --- | --- |
| Commands | `jq`, `curl`, `git`, `tar`, `xz`, `sha256sum`, `python3`, `podman`, `systemd-run` | the distribution's packages (Arch/Omarchy: `sudo pacman -S jq curl git tar xz python podman`) |
| Python | `/usr/bin/python3` 3.11 or newer | install Python 3.11 or newer |
| GPU | `rocminfo` lists a `gfx1151` agent; ROCm 7.2 or newer | install ROCm 7.2 or newer (`rocminfo`, the HIP runtime); add yourself to `video` and `render`, then log in again |
| Devices | `/dev/kfd` and `/dev/dri/renderD*` usable by this user | `sudo usermod -aG video,render $(id -un)`, then log in again |
| GTT | a pool of 90 GiB or more | a host setting: `amdgpu.gttsize=98304 ttm.pages_limit=25165824` on the kernel command line, then reboot. The installer does not do this |
| Podman | rootless Podman can run a container | `podman run --rm docker.io/library/alpine true` |
| Session | a systemd user session | log in through ssh or a desktop session |
| Network | HTTPS to huggingface.co, github.com, ghcr.io, ziglang.org, and also download.pytorch.org and pypi.org | outbound HTTPS to those hosts |

`tools/install/doctor.sh` prints `== box:` from `hw_summary` (the marketing name and `gfx` target come from `rocminfo`) and, on an AMD GPU, `GTT in use`. The profile's hardware block requires `gfx1151` and at least 90 GiB of GTT. `hw_gtt` reads `mem_info_gtt_total` on the AMD card. If memory is short, the doctor's warning names `mem_info_gtt_used`, `podman ps`, and `rocm-smi --showpids`.

### Install

`tools/install/bootstrap.sh` reads `deploy/profiles/strix-halo-gfx1151.json` and runs each step. `doctor.sh` and `bootstrap.sh` default `--prefix` to `$HOME/jarvis` and `--unit` to `localrouter-jarvis`. `deploy/strix-halo/env.sh` defaults `J` to `$HOME/localrouter-amd` and `UNIT` to `localrouter-amd`. Pass the same prefix and unit on every doctor and bootstrap command so the service and the files land in one place.

```bash
git clone https://github.com/smfworks/localrouter.git
cd localrouter
git checkout 7f9f28a842a1907cd841eca3f2dfeb35a4d3c363
```

```bash
tools/install/doctor.sh --profile strix-halo-gfx1151 \
  --prefix "$HOME/localrouter-amd" --unit localrouter-amd
tools/install/bootstrap.sh --profile strix-halo-gfx1151 \
  --prefix "$HOME/localrouter-amd" --unit localrouter-amd --dry-run
```

`--dry-run` changes nothing. It prints each step, the download and disk the remaining steps need (the profile's `disk_margin_gib` is 30), the memory of the models, each prerequisite as `ok` or `MISSING` with a `fix:`, and a **needs acceptance** list. The only model that needs acceptance is `minimax` (MiniMax H3 and MiniMax H3-Image). Read that list, including the licence links, before you add `--accept`. Without `--accept`, the run stops at the MiniMax steps.

Host steps the manifest runs, in order: Zig 0.17.0, uv 0.13.4, `zig build -Doptimize=ReleaseSafe` (no `-Dnvcc`: the CUDA engines build with empty kernel images), pull of the Gufo image pinned in `tools/gufo/IMAGE` (`ghcr.io/gufo-org/toolboxes/gufo-runtime:0.34.0` at `sha256:49b1fce4…`, ROCm 10.1 inside the image), then `gufo diagnose` (a GPU step; `--no-gpu` skips it).

```bash
tools/install/bootstrap.sh --profile strix-halo-gfx1151 \
  --prefix "$HOME/localrouter-amd" --unit localrouter-amd --accept
```

To install everything except MiniMax, leave `minimax` out and do not pass `--accept`:

```bash
tools/install/bootstrap.sh --profile strix-halo-gfx1151 \
  --prefix "$HOME/localrouter-amd" --unit localrouter-amd \
  --models chat,chat-q3,tts,stt,whisper
```

A step that is already done prints `ok <id> (done)` and is skipped. On failure it prints `FAILED <id>`, the last 15 lines of the log path it just printed (under `$HOME/localrouter-amd/install/logs/`), `next:` set to that step's `fix`, and the same command to run again. It resumes at the failed step.

### Model and runtime choices

Profile status: `preview`. Keys are what `--models` takes.

| Key | Tool | Runtime | Port | Memory the profile books |
| --- | --- | --- | --- | --- |
| `chat` | `qwen3.8-flash-next` (default chat) | Gufo `serve llm` in rootless Podman, UD-Q4_K_XL + MTP, context 32768 | `127.0.0.1:8081` | 88 GiB GTT |
| `chat-q3` | `qwen3.8-flash-next-q3` (the voice loop's chat) | llama.cpp `llama-server`, Unsloth fork `b12347-mix-241a0f3`, Vulkan, UD-Q3_K_XL + MTP | `127.0.0.1:8080` | 62 GiB GTT |
| `tts` | `qwen3-tts-customvoice` | Gufo `serve tts` behind `tools/speech/openai_audio`. Nine voices, 24 kHz. Default voice `serena` | `127.0.0.1:8091` | 6.5 GiB GTT |
| `stt` | `qwen3-asr` (default transcription) | Gufo `serve asr` behind `tools/speech/openai_audio` | `127.0.0.1:8092` | 5.5 GiB GTT |
| `whisper` | `whisper-large-v3-turbo` | `tools/speech/whisper/worker.py` in the ROCm venv (Python 3.12, torch `2.13.0+rocm7.2`, transformers 5.19.0, FP16, `device` stays `cuda` because that is the HIP device) | none (in-process worker) | 2.5 GiB resident |
| `minimax` | `minimax-h3` and `minimax-h3-image` | ComfyUI `e9afbcc` and ComfyUI-GGUF `6ea2651`, Python 3.13, PyTorch `2.14.1+rocm7.2` from `deploy/strix-halo/comfyui/requirements-rocm7.2.txt` | video `127.0.0.1:8188`, image `127.0.0.1:8189` | the whole GTT budget |

The daemon listens on `127.0.0.1:8190`. Q3 + TTS + ASR fit the 96 GiB GTT pool together, so the voice loop uses the Q3 chat tool. Q4 + TTS + ASR do not: a `/v1` chat on the Q4 model unloads the speech models, and the voice loop swaps back. Each MiniMax tool is booked at the whole budget (`H3_RESIDENT=budget`), so a MiniMax request unloads every other model first. Weights are pinned by commit, size, and sha256 (`deploy/strix-halo/pins/*.json`). The Whisper venv is pinned by `tools/speech/whisper/rocm/uv.lock`.

`budget_bytes` is the GTT pool less 2 GiB. A GPU allocation past GTT fails even when `MemAvailable` has room.

MiniMax licences grant nothing in the United States, the European Union, the United Kingdom, or South Korea. The profile's `accept` text points at the [H3](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE) and [H3-Image](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image/blob/main/LICENSE) licences. LocalRouter shows the licence and enforces nothing.

Not in this profile: the compiled-in Qwen-Image, MiniMax H3, and Kandinsky-6 engines (CUDA kernels), and Drama 3 (GB10 and Metal builds only). H3's last frame and H3-Image prompt expansion are not wired. Image to video on gfx1151 crashes in ComfyUI's vision-tower Conv3d unless the tool env sets `LOCALROUTER_CONV3D_PATCHIFY=rocm`. That switch is off by default: the matrix-product stand-in is not bit-exact with PyTorch, and no GPU baseline has been accepted.

### Config

`deploy/strix-halo/start.sh` runs `render.sh`, which writes `$J/deploy/config.json` from `deploy/strix-halo/config.json.in` and the variables in `env.sh`. A site file overrides any of them:

```bash
SITE=path/to/site.env deploy/strix-halo/start.sh
```

The site file is sourced after `env.sh`. Defaults when you do not set them: `J=$HOME/localrouter-amd`, `PORT=8190`, `UNIT=localrouter-amd`, `CHAT_DEFAULT=qwen3.8-flash-next`, `VOICE_CHAT=qwen3.8-flash-next-q3`, `STT_DEFAULT=qwen3-asr`, `VOICE=serena`. `render.sh` sets `budget_bytes` from the live GTT pool minus `GTT_MARGIN_BYTES` (2 GiB) unless `BUDGET_BYTES` is already set.

### Start and stop

Bootstrap's last step is `render.sh` then `start.sh`. After that, from the same checkout:

```bash
deploy/strix-halo/start.sh     # refuses if localrouter-amd is already active
deploy/strix-halo/status.sh    # unit, /health, each tool's state, lr-gufo-* containers, GTT
deploy/strix-halo/stop.sh      # stop the user unit, then any leftover lr-gufo-* containers
```

`start.sh` runs a transient systemd user unit (`systemd-run --user --unit=localrouter-amd`). It does not install a unit file and does not use sudo. The doctor says this unit is not started at boot: run `deploy/strix-halo/start.sh` again after a reboot. Logs: `journalctl --user -u localrouter-amd`. The daemon is `zig-out/bin/localrouter serve --config "$J/deploy/config.json" --host 127.0.0.1 --port 8190`. There is no API key. It binds loopback only.

### Verify

```bash
curl -fsS http://127.0.0.1:8190/health
deploy/strix-halo/status.sh
tools/install/doctor.sh --profile strix-halo-gfx1151 \
  --prefix "$HOME/localrouter-amd" --unit localrouter-amd
```

`/health` answers, `status.sh` prints `health: ok`, and the doctor ends with nothing missing.

The profile's smoke, which the 2026-11-15 note says passed (warm turns, first audio 1217 ms and 1376 ms):

```bash
python3 -I tools/spark/jarvis/voice_e2e.py --smoke --skip-barge --leak-probe 0 \
  --url http://127.0.0.1:8190 --out "$HOME/localrouter-amd/smoke" \
  --tts qwen3-tts-customvoice --stt qwen3-asr --chat qwen3.8-flash-next-q3
```

Measured the same day on the tested machine, from `deploy/strix-halo/README.md`: chat on `qwen3.8-flash-next`, cold load 17.5 s, 56 tokens in 1.69 s; speech, first audio 226 ms; Qwen3-ASR 2.4 s cold and 0.58 s warm on a 5.9 s clip; Whisper ROCm 9.8 s cold and 0.52 s warm. With MiniMax installed, the same page records a 1024×1024 image at 47.4 s, a 512×288 2 s video with audio at 56.0 s, a masked edit at 104–111 s, and a whole-scene edit at 384 s.

### Troubleshooting

| What you see | What the scripts and the profile say to do |
| --- | --- |
| `start.sh: no …/zig-out/bin/localrouter` | From the checkout: `zig build -Doptimize=ReleaseSafe` (the profile's build step uses `$J/bin/zig`). Do not pass `-Dnvcc`. |
| `start.sh: localrouter-amd is already running` | `deploy/strix-halo/stop.sh`, then start again. |
| `start.sh: no /health after 60 s` | `journalctl --user -u localrouter-amd -n 50`. |
| `doctor.sh` prints `MISSING` | Run the `fix:` line it prints, then the doctor again. A `sudo` fix needs your agreement. |
| `STOP … needs the user's acceptance` | The dry-run listed MiniMax licences. Re-run with `--accept`, or drop `minimax` from `--models`. |
| `gufo diagnose` fails | The profile's fix is the `gpu-devices` and `gtt` prerequisites. The image must be the digest in `tools/gufo/IMAGE`. |
| Image to video crashes inside ComfyUI on this GPU | Expected while `LOCALROUTER_CONV3D_PATCHIFY` is unset. The deploy README describes the opt-in `rocm` switch and why it is off. |
| A MiniMax job cannot fit beside the voice models | Those tools are booked at the whole GTT budget, so the other models unload first. If GTT is under 90 GiB the profile's `gtt` check fails before install. |
| Doctor looks at `$HOME/jarvis` and the service is under `$HOME/localrouter-amd` | Pass `--prefix "$HOME/localrouter-amd" --unit localrouter-amd`. |

### Known limits

- This fork's `main` does not contain the profile or `deploy/strix-halo/`. The recipe is the one commit above.
- Drama 3, the CUDA image and video engines, and Kandinsky-6 are not part of `strix-halo-gfx1151`.
- The Conv3d image-to-video workaround is off, and no GPU baseline has been accepted for it.
- H3 last frame and H3-Image prompt expansion are not wired.
- The Strix deploy kit does not set up `tailscale serve`. The daemon listens on `127.0.0.1:8190` only.
- The draft admission change on `cursor/scheduler-loading-pin-3de7` is not in `7f9f28a`.

## Upstream README

**LocalRouter turns one NVIDIA DGX Spark into a full-duplex "Jarvis" box.** You talk to it and it talks back. You can
interrupt it mid-sentence, and it can make a picture or a video while you talk. Everything runs on the box:

- **Chat:** Qwen3.8 27B on TensorFold, with the DFlash2 drafter.
- **Voice:** Fish Audio Drama 3, streamed as it speaks, with six fixed voices.
- **Hearing:** Whisper large-v3-turbo with the Silero VAD.
- **Images:** Qwen-Image 2.1 Turbo: text to image, and edits of one or two input images (an instruction, optionally a mask).
- **Video with audio:** MiniMax H3: text to video, and image to video (the input image as the first frame), up to 1280x704 and 8 s.

One small Zig daemon owns the machine. It keeps the voice loop and chat warm, loads the other models when asked,
makes room for them, and hands every tool to your agents over MCP and an OpenAI-compatible API.

## Quick start

Tell your coding agent (Claude Code, Codex, T3, ...):

> *Read INSTALL.md and set up LocalRouter Jarvis on this box.*

[INSTALL.md](INSTALL.md) is written for agents. It is a deterministic sequence of commands, with what to check at each
step and what to ask you: which licences you accept, and whether the GPU may be used. To run it yourself:

```bash
git clone https://github.com/jayleaton/localrouter && cd localrouter
tools/install/bootstrap.sh --profile jarvis-gb10 --dry-run   # the plan: steps, downloads, disk, memory, licences
tools/install/bootstrap.sh --profile jarvis-gb10 --accept    # after reading the licences the plan lists
```

**What it does.** It installs every model of [deploy/profiles/jarvis-gb10.json](deploy/profiles/jarvis-gb10.json), checks
every download against its pin and qualifies chat and Drama 3 on the GPU. It leaves one systemd user service on
`127.0.0.1:8190`, which starts at boot and is reachable on your tailnet through `tailscale serve`. It is resumable: after
a failure, do what it says and run it again. Models already on the box are reused, not downloaded again.
`tools/install/doctor.sh --profile jarvis-gb10` lists anything missing, with its fix.

**On an Apple Silicon Mac (preview).** `tools/install/bootstrap.sh --profile mac-apple-silicon --dry-run`, then
`--accept`, installs and qualifies chat, Drama 3, Whisper, KnowLine and Qwen-Image on Metal. It leaves one launchd
user agent on `127.0.0.1:8190`, which starts at login, and `deploy/mac/` scripts to start, stop, check and pair it.
[docs/dev/MAC-PORT.md](docs/dev/MAC-PORT.md#installing-on-a-mac) has the steps and the measured memory and speed.

**A fresh install on DGX-01** (measured 2026-10-22):

| Part | Measured |
| --- | --- |
| Downloads and builds | 31.5 min, 175.7 GB downloaded |
| Chat qualification on the GPU | 113 s |
| Drama 3 qualification on the GPU | 20.5 min |
| Image and video pack builds | not yet timed end to end |

## What you get

| Where | What |
| --- | --- |
| `/voice` | The web app. A full-duplex voice conversation: barge-in, spoken picture requests, and a voice picker with previews |
| `/v1` | OpenAI-compatible API: chat completions (whole or streamed, with tools), audio speech and transcriptions, images, videos, and the Realtime API at `/v1/realtime` |
| `/mcp` | Every tool over MCP: `chat`, `synthesize_speech`, `transcribe_audio`, `generate_image`, `generate_video`, `list_models`, `list_voices`, jobs. Setup for Claude Code, Codex, Cursor and any client: [docs/MCP.md](docs/MCP.md) |

```bash
claude mcp add --transport http localrouter http://127.0.0.1:8190/mcp
```

## Desktop app (beta)

**LocalRouter for desktop** brings Jarvis to your Mac, Windows or Linux computer: chat and calls with your box's
models, and, after your approval, control of that computer. **[Download it from the Releases
page](https://github.com/jayleaton/localrouter/releases)**: a `.dmg` for Apple silicon or Intel Macs, an installer for
Windows, an AppImage or `.deb` for Linux. The builds are not notarized (macOS) or code-signed (Windows); each release's
notes say how to open them. More in [apps/companion](apps/companion/README.md).

## Measured on a DGX Spark

DGX-01, NVIDIA GB10, 2026-10-22. Only figures we measured are listed.

| What | Measured |
| --- | --- |
| Voice turn: end of speech to first audio | about 0.9 s median (916 to 959 ms across today's smoke runs); 0.72 to 0.95 s for the first turn after an image or a video |
| Drama 3: first audio | 0.14 s p50, 0.18 s p95. Real-time factor 0.68. From its GPU qualification |
| Chat: first content | 0.15 s for a short prompt, streamed |
| "Generate a picture of a dog", spoken | picture done 8.1 to 10.2 s after the end of speech; spoken confirmation 8.8 to 11.4 s |
| Image: Qwen-Image 2.1 Turbo, 1024x1024 | 6.3 s warm |
| Image edit: Qwen-Image 2.1 Turbo, one input at 1024x1024 | 11 to 12.5 s (a 1024x576 edit 7.2 s; two inputs 15.9 s) |
| Video: MiniMax H3 with audio, the engine alone | 864x480, 5.17 s: 83 s warm. 1280x704, 5.17 s: 244 s. 1280x704, 8 s: 397 s |
| Video through the API (load included) | a 2.3 s clip at 768x448, text or image to video: 33 to 39 s |
| Memory with chat, Drama 3, Whisper and the image model warm | 24 + 42 + 3.6 + 35.2 GiB resident; 13.7 GiB still available after a start, 11 to 12 GiB in use, of 121.7 GiB |

A video job unloads only the image model while it runs, and the image model comes back after it. Chat, Drama 3 and
Whisper are never unloaded for an image or a video.

## Hardware

| Need | jarvis-gb10 (the tested profile) |
| --- | --- |
| Box | NVIDIA DGX Spark (GB10, `aarch64`): 128 GB unified memory, at least 110 GiB visible to the OS |
| Software | DGX OS / Ubuntu 24.04, NVIDIA driver 580 or newer, CUDA 13 (`nvcc`), Docker with the NVIDIA runtime (for the image and video packs), systemd user services |
| Disk | about 250 GiB free for a fresh install (216 GiB plus a 30 GiB margin). `--dry-run` prints the exact figure |
| Network | HTTPS to huggingface.co, github.com, ziglang.org, pypi.org, download.pytorch.org and nvcr.io during the install |

No other profile is tested yet. `mac-apple-silicon` is a preview: an Apple Silicon Mac with at least 64 GiB,
[docs/dev/MAC-PORT.md](docs/dev/MAC-PORT.md#installing-on-a-mac). The GB10 profile's chat and Drama 3 engines are GB10
builds, and their qualification refuses other GPUs.

## How it works

- **One door for every agent.** Add one MCP server, or point any OpenAI client at `/v1`.
- **Memory is managed for you.** Each model says what it needs before it loads. If it does not fit, idle models of
  lower priority give way. Kept-warm models (the voice set and chat) come back by themselves, and only with room to
  spare.
- **Correct.** The image and video engines are LocalRouter's own, written in Zig with their own GPU kernels. They are
  verified operation by operation against a Python reference of each model, then from prompt to pixels and audio
  samples. Chat and Drama 3 are qualified on the box's own GPU before the service serves them.
- **Small.** One Zig binary. Every loaded model is its own process, so unloading returns all of its memory and a crash
  costs one job.

## Image and video only (Docker)

`bash tools/spark/install.sh` installs just the image and video models as a Docker service. The script's header
documents it: `MODELS`, `PRECISIONS` (FP8 by default, NVFP4 optional), `IMAGE_MODELS`, and binding with
`LOCALROUTER_BIND=localhost|tailscale|all`. Prebuilt Qwen-Image 2.1 packs are optional, from
[Hugging Face](https://huggingface.co/jayleaton/localrouter-qwen-image-2.1), for non-commercial research or evaluation
only under the Qwen Research License.

## Connect an agent

Any MCP client: `{"mcpServers": {"localrouter": {"type": "http", "url": "http://<host>:8190/mcp"}}}`. For clients that
only speak stdio: `localrouter mcp-stdio --url http://<host>:8190`.

| MCP tool | Does |
| --- | --- |
| `list_models`, `list_voices` | the models (what each can do, `default_for`, state, memory) and the speech voices |
| `reserve_for`, `unload_model`, `load_model` | make room for a heavy job (what it unloads comes back after it), unload or load one model; never the chat model. The procedure is a skill: [skills/jarvis-model-manager](skills/jarvis-model-manager/SKILL.md) |
| `generate_image` | text to image. Waits up to `wait_s`, returns the PNGs inline and as links, or a job id |
| `edit_image` | an edit of one or more input images by an instruction, optionally with a mask; the same reply as `generate_image` |
| `generate_video` | text to video, or image to video with `image`. Waits up to `wait_s`, then returns the MP4's link or a job id |
| `chat` | a chat completion from the chat model: the reply's text (or its tool calls), then the whole completion. `reasoning: false` answers without thinking |
| `synthesize_speech`, `transcribe_audio` | speech as WAV (inline and a link) in any listed voice; the transcript of a URL, base64 audio or a file on the box |
| `get_job`, `cancel_job` | follow or stop a long job |
| `release_models` | unload everything now |

Config snippets for every client, an example call for every tool and the security note are in [docs/MCP.md](docs/MCP.md).
The HTTP API, field by field, is in [docs/AGENTS.md](docs/AGENTS.md), and an agent skill is in
[skill/localrouter](skill/localrouter/SKILL.md). What a harness on another device may rely on (versioned, with
`GET /v1/capabilities` to discover it and what is not offered) is [docs/HARNESS.md](docs/HARNESS.md).

## Configuration

`localrouter serve --config tools.json` (the installer writes one):

```json
{
  "reserve_bytes": 8589934592,
  "defaults": {"text_to_image": "qwen-image-2.1-turbo"},
  "tools": [
    {"id": "qwen-image-2.1-turbo", "kind": "image", "engine": "qwen_image_turbo", "weights": "/models/qwen-image-2.1",
     "priority": 10, "keep_loaded": true, "options": {"precision": "fp8s"}},
    {"id": "qwen-image-2.1", "kind": "image", "engine": "qwen_image", "weights": "/models/qwen-image-2.1",
     "priority": 5, "options": {"precision": "fp8s"}},
    {"id": "qwen-image-2.1-nvfp4", "kind": "image", "engine": "qwen_image", "weights": "/models/qwen-image-2.1",
     "priority": 10, "options": {"precision": "nvfp4"}},
    {"id": "minimax-h3", "kind": "video", "engine": "minimax_h3", "weights": "/models/minimax-h3",
     "idle_ttl_s": 30, "options": {"max_width": 768, "max_height": 448, "max_seconds": 5}}
  ]
}
```

| Key | Default | Meaning |
| --- | --- | --- |
| `host`, `port` | `127.0.0.1`, `8190` | where the API listens. `host` is an IP, `localhost`, `all` (`0.0.0.0`) or `tailscale` (this machine's tailnet IPv4); `--host` takes the same |
| `data_dir` | `/data` | job inputs and outputs (`jobs/`) and worker logs (`logs/<tool>.log`) |
| `reserve_bytes` | 8 GiB | memory always left free for the OS and other services |
| `budget_bytes` | 0 (none) | a cap on what loaded models and running jobs may use |
| `keep_outputs_s` | 86400 | how long outputs stay (in `data_dir`/jobs; on start the daemon also removes older ones left from before a restart) |
| `defaults` | none | the model a request that names none gets, per capability: `{"text_to_image": "qwen-image-2.1-turbo"}`. Unset: the first model (in config order) that can do it. Each must name a configured model with that capability, or `serve` refuses to start. `localrouter models` and `list_models` show the result |
| `gpu_lock` | none | the host's GPU lock file, the one GPU jobs outside LocalRouter take exclusively. LocalRouter holds it once, shared and without waiting, while any of its models is loaded, and releases it when none is; while someone else holds it nothing loads (503). LocalRouter's own models never take it: they are admitted by memory alone, so chat, speech and transcription stay loaded side by side |
| `allow_private_urls` | false | let input image URLs (edits, image to video) name loopback, private and link-local hosts; by default they are refused, redirects are never followed, and only the daemon's own output URLs are fetched from the machine itself |
| `tools[].engine` / `cmd` | | a compiled-in engine, or any program speaking the [worker protocol](docs/ARCHITECTURE.md#any-program-the-cmd-adapter) |
| `tools[].priority` | 0 (chat: 100) | higher is unloaded later when memory is needed |
| `tools[].keep_loaded` | false (chat: true) | load at start, never unload for idleness, reload as soon as the scheduler is idle (unloading idle tools of lower priority) |
| `tools[].qualification` | none | a file the model's qualify script writes on this machine. Until it exists and says `"qualified": true` the model is listed (`"qualified": false` in `/v1/models`) and refused with a 503 saying it is not GPU-qualified on this host |
| `tools[].idle_ttl_s` | 120 | unload after this long unused (0: right after each job) |
| `tools[].capabilities` | from the engine | `text_to_image`, `image_edit`, `text_to_video`, `image_to_video`, `text_to_speech`, `speech_to_text`, `chat_completion` |
| `tools[].engine` | | `qwen_image` (Qwen-Image 2.1, 25 steps), `qwen_image_turbo` (Qwen-Image 2.1 Turbo, its checkpoint's 8 steps; other step counts are refused), `minimax_h3`, `kandinsky6` (refuses to load until qualified; its options `fp32_linear`, `clip_linear`, `qwen_rope_freq`, `qwen_inv_freq` and `audio` are required; the exact `audio` values are in `kernels/cuda/kandinsky6/audio/QUALIFICATION.md`), `openai_server` (a model's own OpenAI-compatible server run as the worker: chat), `testpattern` |
| `tools[].options` | | engine settings (precision: `fp8s`, the default, or `nvfp4`; `max_side`; `max_pixels`, the largest width x height, which sizes the image engines' scratch (about 4.6 KiB a pixel on GB10 FP8); default steps; the Qwen engines' `dit`: the DiT pack directory, default `<precision>` or `turbo-<precision>`) |

There is no authentication: it listens on localhost unless you choose otherwise; use a private network or a tailnet
(the Jarvis install puts `tailscale serve` HTTPS in front of it; `--host tailscale` binds the tailnet address) and never
`all` on an untrusted network.

## Build and test

Zig 0.17.0; ffmpeg for video output. The GPU engines need nvcc and an NVIDIA GPU (sm_120 / sm_121); without `-Dnvcc` the
binary builds without embedded CUDA kernels, and the GPU-free test engine runs the tests. The model engines
remain registered but cannot generate without their kernels. To check a running box from any machine as a client:
`tools/harness/nemo_check.sh --url http://<box>:8190` ([HARNESS.md](docs/HARNESS.md#harnesses)).

```bash
zig build                                    # zig-out/bin/localrouter
zig build test                               # unit + integration tests (a real daemon and real workers)
zig build integration-exe && zig-out/bin/integration-test   # the integration tests one at a time, each named as it runs
zig build -Dnvcc=/usr/local/cuda/bin/nvcc -Dsm=121,120   # with the GPU engines
localrouter check selftest                   # a private daemon, one image and one video, no GPU
```

## How it was built

The engines are ports, not wrappers. Each model was first reproduced in Python on the project's own kernels (the
"twin", in `tools/twin`), measured against the reference implementation, then rewritten in Zig and gated against the
twin: every operation alone and chained, then the whole generation, on the target GPU. The measured results and the
milestones are in [docs/dev](docs/dev/).

## Credits

LocalRouter stands on the work of these projects and teams:

- [**TensorFold**](https://github.com/ashhart/TensorFold) by **Ash Hart**. Its CUDA runtime, NVFP4 kernels and Python
  model implementations were the baselines our image and video engines were ported from and verified against. Its
  native server runs the chat model, and Drama 3 runs on it. Thank you, Ash; we expect to contribute parts of the Zig
  work back upstream.
- **Qwen** (Alibaba): Qwen3.8 27B for chat, and Qwen-Image 2.1 and 2.1 Turbo for images.
- **z-lab**: the [DFlash2](https://huggingface.co/z-lab/Qwen3.8-27B-DFlash2) speculative drafter for Qwen3.8 27B.
- **Fish Audio**: [Drama 3](https://huggingface.co/fishaudio/drama-3), the voice. Built with Fish Audio.
- [**drama-tensorfold**](https://github.com/plotarmordev/drama-tensorfold) by **plotarmordev** (Apache-2.0), which ports
  Drama 3 to TensorFold.
- **OpenAI**: [Whisper](https://github.com/openai/whisper) large-v3-turbo, for speech to text.
- [**Silero VAD**](https://github.com/snakers4/silero-vad): voice activity detection.
- **MiniMax**: MiniMax H3, video with audio.
- **Kandinsky Lab**: Kandinsky-6 Pro distilled, video with coupled audio (built in; it refuses to load until its GPU
  qualification passes).
- **NVIDIA**: the DGX Spark (GB10) and the NGC PyTorch container the packs are built in. The INT8 attention kernels
  are SageAttention's, as shipped in NVIDIA's comfy-kitchen.

The weights are downloaded from their publishers under their own licences. Check these terms before installing or
using a model (a summary, not legal advice; the licence text is what binds):

| Model | Licence | Use | Restrictions / notice |
| --- | --- | --- | --- |
| Qwen3.8 27B (chat; TensorFold's MLX 4-bit checkpoint and z-lab's DFlash2 drafter) | [Apache 2.0](https://huggingface.co/TensorFold/Qwen3.8-27B-MLX-4bit) | any, commercial included | |
| KnowLine-4B Gen5.5 (decisions) | [Apache 2.0](https://huggingface.co/PelaAI/KnowLine-4B-Gen5.5) | any, commercial included | |
| Whisper large-v3-turbo (speech to text) | [MIT](https://huggingface.co/openai/whisper-large-v3-turbo) | any, commercial included | |
| Fish Audio Drama 3 (speech) | [Fish Audio Community License v1.0](https://huggingface.co/fishaudio/drama-3/blob/e0a9218aa48888270f06ef1ed9ea67622c0e17d2/LICENSE) | research and non-commercial; commercial only under USD 500,000 annual revenue | no Hosted Service (third parties generating speech, e.g. through an API) without a separate licence from Fish Audio, so keep LocalRouter on loopback or your tailnet for it ([details](docs/dev/DRAMA3.md#licences)). "Built with Fish Audio" |
| Kitten TTS 2 (optional speech tool) | [Stellon Labs Community License](https://huggingface.co/KittenML/kitten-tts-2/blob/f2eee74f4467855ad58fe16f1fb7b7df473263fd/LICENSE.md) | research, non-commercial; commercial after registering with Stellon Labs, until USD 1,000,000 annual revenue or total funding | outputs may not train another model. "Powered by Stellon Labs" ([details](docs/dev/KITTEN-TTS2.md#licences)) |
| Qwen-Image 2.1 and 2.1 Turbo (images) | [Qwen Research License](https://huggingface.co/Qwen/Qwen-Image-2.1/blob/main/LICENSE) | non-commercial research or evaluation only | commercial use needs a separate licence from Qwen |
| MiniMax H3 (video) | [MiniMax H3 Community License](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE) | outside the excluded territories, under its Acceptable Use Policy; commercial included, over USD 20 million yearly revenue with MiniMax's written authorization | the model and its outputs are not licensed in the US, EU, UK or South Korea. Content published to the public must be disclosed as machine-generated; a commercial product shows "MiniMax H3" in its interface |
| Kandinsky-6 Pro distilled (video; not yet available) | [MIT](https://huggingface.co/kandinskylab/Kandinsky-6.0-Pro-distill-5s-Diffusers) | any, commercial included | |

`GET /v1/models` lists each model's licence as `license` (from the tool's config, else its engine's), and
`GET /v1/capabilities` lists them all. LocalRouter informs; it does not enforce any of these terms, and installing
locally does not waive them.

The Apache-2.0 licence below covers the software. See [NOTICE](NOTICE).

## License

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
