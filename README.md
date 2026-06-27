# howdy-openvino-igpu

Patch for [howdy](https://github.com/boltgolt/howdy) that replaces the CPU-bound dlib face detection and encoding pipeline with OpenVINO inference on Intel integrated GPUs (Iris Xe, UHD, etc.).

## What it does

- **Face detection**: OpenVINO `face-detection-adas-0001` on iGPU (replaces dlib HOG/CNN)
- **Face encoding**: OpenVINO `face-reidentification-retail-0095` on iGPU (replaces dlib ResNet)
- **Model caching**: Compiled GPU models cached to disk — first run ~10s, subsequent runs <500ms
- **Automatic fallback**: Falls back to dlib if OpenVINO is unavailable
- **Camera compatibility**: Fallback for V4L2 backend issues in PAM environments

## Performance (Dell Latitude 7420, i7-1185G7, Iris Xe)

| Metric | dlib CPU (HOG) | dlib CPU (CNN) | OpenVINO iGPU |
|--------|---------------|----------------|---------------|
| Detection+Encoding FPS | ~15 | <1 | **~30** |
| CPU usage | 1 core 100% | 1 core 100% | **minimal** |
| Total auth time | ~3s | timeout | **~1.6s** |
| Angle tolerance | poor | better | **good** |

## Requirements

- [howdy](https://github.com/boltgolt/howdy) (built from source)
- Python 3.10+
- Intel GPU with OpenCL support (Gen9+: UHD/Iris/Xe/Arc)
- `openvino` Python package
- `intel-compute-runtime` (Intel GPU OpenCL driver)
- IR camera (for security; works with RGB cameras too)

## Installation

### 1. Install dependencies

```bash
# Fedora
sudo dnf install intel-compute-runtime
pip install openvino dlib face_recognition opencv-python

# Ubuntu/Debian
sudo apt install intel-opencl-icd
pip install openvino dlib face_recognition opencv-python
```

### 2. Apply the patch

```bash
cd /path/to/howdy   # your howdy source directory
git apply /path/to/howdy-openvino-igpu.patch
```

### 3. Build and install howdy

```bash
meson setup builddir --prefix=/usr -Dpam_dir=/usr/lib64/security
ninja -C builddir
sudo ninja -C builddir install
```

### 4. Download OpenVINO models

```bash
sudo bash /usr/share/howdy/openvino-models/install.sh
```

### 5. Enable CNN mode in howdy config

```bash
sudo howdy config
```

Set `use_cnn = true` under `[core]`. This activates the OpenVINO pipeline (with automatic dlib fallback).

### 6. Enroll your face

```bash
sudo howdy add
```

Note: Face models from dlib are incompatible with OpenVINO encodings (128-dim vs 256-dim). If upgrading from vanilla howdy, clear old models first:

```bash
sudo howdy clear
sudo howdy add
```

### 7. Warm up the GPU model cache

```bash
sudo howdy test   # first run compiles models for your GPU (~10s)
# Close and run again — should be fast now
sudo howdy test
```

Fix cache permissions if needed:

```bash
sudo chmod 644 /var/cache/howdy/openvino/*.blob
```

## Files changed

| File | Change |
|------|--------|
| `howdy/src/openvino_face.py` | **New** — OpenVINO face detector and encoder classes |
| `howdy/src/compare.py` | Use OpenVINO pipeline for PAM authentication |
| `howdy/src/cli/add.py` | Use OpenVINO pipeline for face enrollment |
| `howdy/src/cli/test.py` | Use OpenVINO pipeline for test mode |
| `howdy/src/recorders/video_capture.py` | Camera open fallback for PAM environments |
| `howdy/src/meson.build` | Include `openvino_face.py` in install |
| `howdy/src/openvino-models/install.sh` | **New** — Model download script |

## How it works

The patch adds `openvino_face.py`, a shared module that loads two OpenVINO models onto the Intel iGPU:

1. **FaceDetector** — runs `face-detection-adas-0001` (SSD-based) for face localization
2. **FaceEncoder** — runs `face-reidentification-retail-0095` for 256-dim face embedding

Results are converted to dlib-compatible rectangles so the rest of howdy's pipeline (PAM integration, model storage, UI) works unchanged.

Key design decisions:
- OpenVINO is imported lazily (not at module load time) to avoid interfering with OpenCV's V4L2 camera backend in PAM environments
- GPU model compilation is cached to `/var/cache/howdy/openvino/` for fast startup
- Camera is opened before OpenVINO initializes to prevent backend conflicts

## Tested on

- Dell Latitude 7420 (i7-1185G7, Iris Xe, Microdia IR camera)
- Fedora 44, kernel 7.0.x
- howdy beta (commit d3ab993)

## License

Same as howdy — MIT
