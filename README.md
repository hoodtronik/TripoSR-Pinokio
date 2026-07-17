# TripoSR — Pinokio 1-Click Launcher

A [Pinokio](https://pinokio.computer) launcher for **[TripoSR](https://huggingface.co/spaces/stabilityai/TripoSR)**, the state-of-the-art open-source model for **fast feedforward 3D reconstruction from a single image**, developed by [Tripo AI](https://www.tripo3d.ai/) and [Stability AI](https://stability.ai/).

Upload one image → get a textured 3D mesh (`.obj` and `.glb`) in seconds, through a local Gradio web UI.

---

## What this does

This repository is **not** the model — it's a launcher that installs and runs TripoSR locally for you with one click. On install it:

1. Clones the TripoSR app (`git clone https://huggingface.co/spaces/cocktailpeanut/TripoSR app`).
2. Creates an isolated Python virtual environment (`app/venv`).
3. Installs PyTorch for your platform/GPU and the app's dependencies.
4. Builds [`torchmcubes`](https://github.com/cocktailpeanut/torchmcubes) (the marching-cubes CUDA extension) from source with the correct toolchain.

On start it launches the Gradio app and surfaces the local web UI inside Pinokio.

## Install (recommended: Pinokio)

1. Install [Pinokio](https://pinokio.computer).
2. In Pinokio, **Discover → Download from URL**, paste this repo's git URL:
   ```
   https://github.com/hoodtronik/TripoSR-Pinokio.git
   ```
3. Click **Install**, then **Start**, then **Open Web UI**.

The launcher menu (`pinokio.js`) exposes **Install**, **Start**, **Update**, and **Reset**.

## Requirements

- **Windows / Linux with an NVIDIA GPU (CUDA)** is the recommended path. A CPU-only path exists but 3D reconstruction is slow.
- **Windows + NVIDIA** additionally needs, for the one-time `torchmcubes` CUDA build:
  - **CUDA Toolkit 12.8** (at the default location or via `CUDA_PATH_V12_8`), and
  - **MSVC C++ Build Tools** (Visual Studio Build Tools). The build script (`build_torchmcubes.ps1`) auto-detects a compatible MSVC toolchain.
- macOS runs CPU-only.

The install declares the Pinokio `ai` bundle, so Pinokio provisions common local-AI prerequisites automatically.

## How to use

1. Open the Web UI.
2. **Upload an image** (a single object works best).
3. Optionally toggle **Remove Background** and adjust **Foreground Ratio** (try lowering it if results look cropped).
4. Click **Generate**. The output mesh appears under the **obj** and **glb** tabs and can be downloaded.

## Launcher files

| File | Purpose |
|------|---------|
| `install.js` | Clone app, install torch + deps, build `torchmcubes` |
| `start.js` | Launch the Gradio server and capture its URL |
| `update.js` | `git pull` the launcher and the app |
| `reset.js` | Delete the installed `app/` folder to start clean |
| `pinokio.js` | Dynamic launcher menu + metadata (title/description/icon) |
| `build_torchmcubes.ps1` | Windows+NVIDIA CUDA build of `torchmcubes` with MSVC |
| `patch_gradio.py` | Gradio compatibility patch applied before launch |

> The `app/` folder is intentionally **not** committed — it is cloned from HuggingFace at install time, keeping this launcher self-contained and lightweight.

## Programmatic API

Once started, TripoSR runs as a **Gradio** app (default `http://127.0.0.1:7860`). The processing functions are `preprocess` (background removal / framing) and `generate` (image → mesh). Discover the exact endpoints at runtime with `view_api()`.

### Python (`gradio_client`)

```python
from gradio_client import Client, handle_file

client = Client("http://127.0.0.1:7860/")

# Inspect available named endpoints / fn indices:
client.view_api()

# Run the full example pipeline (preprocess + generate) on one image:
processed, obj_path, glb_path = client.predict(
    handle_file("input.png"),
    api_name="/run_example",   # if unnamed, use fn_index=... from view_api()
)
print("OBJ:", obj_path)
print("GLB:", glb_path)
```

### JavaScript (`@gradio/client`)

```js
import { Client, handle_file } from "@gradio/client";

const app = await Client.connect("http://127.0.0.1:7860/");
console.log(await app.view_api()); // discover endpoints

const result = await app.predict("/run_example", [
  handle_file("input.png"),
]);
console.log(result.data); // [processedImage, objFile, glbFile]
```

### cURL (Gradio REST)

Gradio exposes a two-step REST call per endpoint. Replace `run_example` with the endpoint name from `view_api()`:

```bash
# 1) Submit the job — returns an EVENT_ID
curl -s -X POST http://127.0.0.1:7860/call/run_example \
  -H "Content-Type: application/json" \
  -d '{"data":[{"path":"input.png"}]}'

# 2) Stream the result using the returned EVENT_ID
curl -N http://127.0.0.1:7860/call/run_example/$EVENT_ID
```

## Credits

- **Model:** TripoSR by Tripo AI × Stability AI — https://huggingface.co/stabilityai/TripoSR
- **App/space & torchmcubes Windows fork:** [cocktailpeanut](https://github.com/cocktailpeanut)
- **Marching cubes:** [torchmcubes](https://github.com/tatsy/torchmcubes)

## License

The launcher scripts in this repo are provided as-is. TripoSR, its weights, and its dependencies retain their own respective licenses — review them before commercial use.
