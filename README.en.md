# Fly MOT

[简体中文](./README.md) | **English**

Fly MOT detects and tracks individual fruit flies in video, links detections across frames, repairs trajectories, identifies tracking events, and evaluates tracking accuracy. The recommended workflow uses the modular pipeline in `src/`. A local web GUI provides a visual console for running the pipeline and inspecting results. Fly MOT accepts MP4, AVI, MKV, and MOV input and writes output video as `.mp4` using the `mp4v` codec.

## Features

- **Detection.** The YOLO detector can recover missed flies using low-confidence detections, region-of-interest (ROI) crops, and additional detection passes on enhanced images.
- **Multi-object tracking.** The tracker uses motion gating and combines appearance, shape, spatial, and temporal features to associate detections. Identity slots and slot stickiness help maintain consistent IDs across frames.
- **Trajectory repair.** Post-processing includes global re-identification (ReID), bridging long gaps, interpolation, filtering short and weak tracks, and filtering tracks that rely heavily on recovered detections.
- **Event diagnostics.** Fly MOT flags crossings, interactions, merged states, and possible ID swaps.
- **Evaluation.** The pipeline reports basic tracking metrics, point-matching results, and individual Point-HOTA metrics. It also summarizes difficult tracking cases.
- **ReID training.** Tools are included for preparing ReID datasets and training an appearance encoder.
- **Local web GUI.** A FastAPI backend and an HTML, CSS, JavaScript, and Three.js frontend let you launch jobs, inspect logs, download results, play rendered videos, and explore trajectories in 3D.
- **Ground truth annotation.** The OpenCV tool `GT_generator.py` saves point annotations in the `coords/*.csv` format.

## Project Layout

```text
.
├─ main.py                    # Compatibility entry point for the default pipeline in src/main.py
├─ src/
│  ├─ main.py                 # Main MOT pipeline entry point: run_pipeline(cfg)
│  ├─ config.py               # Configuration dataclasses and fields the GUI can override
│  ├─ association/            # Cascade matching, cost fusion, global ReID, interpolation, and slot stickiness
│  ├─ core/                   # Core data structures including Track, Detection, and FrameResult
│  ├─ detector/               # YOLO wrapper, low-confidence detection recovery, and ROI cropping
│  ├─ evaluation/             # Metrics, benchmarks, ID switches, and conflict diagnostics
│  ├─ events/                 # Diagnostics for crossings, interactions, and merged states
│  ├─ identity/               # Appearance, shape, spatial, and temporal features and ReID encoders
│  ├─ io_utils/               # CSV, video, cache, and log I/O
│  ├─ local_gui/              # Local Electron desktop GUI
│  ├─ motion/                 # Kalman filtering and kinematic features
│  ├─ preprocessing/          # Detection normalization, quality filtering, and preprocessing
│  ├─ qt_gui/                 # Native PyQt6 desktop GUI
│  ├─ render/                 # Tracking video rendering and color schemes
│  ├─ tracklet/               # TrackBuilder, trajectory features, splitting, merging, and post-processing
│  ├─ training/               # ReID data preparation, samplers, loss functions, and encoder training
│  └─ web/                    # FastAPI backend, job runner, parser, and static frontend
├─ tests/                     # Unit and smoke tests
├─ coords/                    # Ground truth annotations and intermediate trajectories in CSV format
├─ outputs/                   # Default output directory
├─ class.txt                  # YOLO class names, one per line
├─ data.yaml                  # YOLO dataset paths, class count, and class names
├─ package.json               # npm scripts and dependencies for the Electron GUI
├─ package-lock.json          # npm dependency lockfile
├─ pyproject.toml             # Python dependencies and project metadata
├─ uv.lock                    # uv lockfile
├─ GT_generator.py            # OpenCV point annotation tool
└─ train.py                   # YOLO training script
```

## Requirements

- Python 3.10 or later
- `uv`
- Windows or Linux for the core Python pipeline
- Optional CUDA support. An NVIDIA GPU can significantly speed up training and inference.

The project declares its dependencies in `pyproject.toml`. The main packages are `ultralytics`, `torch`, `torchvision`, `opencv-python`, `numpy`, `scipy`, `pandas`, `fastapi`, `uvicorn`, `python-multipart`, and `PyQt6`.

## Installation

1. Install Python 3.10 or later. [Download Python](https://www.python.org/downloads/latest/python3.12/)
2. If you plan to use CUDA, install the NVIDIA driver for your GPU and operating system. [NVIDIA driver downloads](https://www.nvidia.com/Download/index.aspx)
3. If you plan to run the Electron desktop GUI from source, install Node.js 22.2.3 or later. On Windows, use the default options on the download page and select **Windows Installer**. [Download Node.js](https://nodejs.org/en/download/)

From the project root, install `uv` and the Python dependencies.

```powershell
pip install uv
uv python install
uv sync
```

For CUDA, make sure your PyTorch build is compatible with your local CUDA environment. The project’s `pyproject.toml` specifies the PyTorch CUDA 12.8 package index.

## Quick Start

Run the default multi-object tracking pipeline from the project root.

```powershell
uv run python main.py
```

The defaults in `src/config.py` are:

| Setting | Default |
| --- | --- |
| Input video | `min_test.mp4` |
| Detection model | `best.pt` |
| Ground truth (GT) annotations | `coords/gt.csv` |
| Output directory | `outputs/` |

The pipeline writes the following results:

```text
outputs/
├─ csv/
│  ├─ detections.csv # Main detection output
│  ├─ tracks.csv     # Main tracking output
│  ├─ track_stats.csv
│  ├─ events.csv     # Inspect frames flagged as interactions
│  ├─ metrics.csv
│  ├─ recall_audit.csv
│  ├─ stage_metrics.csv
│  └─ hard_case_summary.csv
├─ logs/run.log
└─ videos/result.mp4
```

## Local Web GUI

Start the local server, then open <http://127.0.0.1:8000> in your browser.

```powershell
uv run uvicorn src.web.server:app --host 127.0.0.1 --port 8000
```

Use the web GUI to:

- Select or upload a video and choose a `.pt` weights file.
- Set the confidence and intersection-over-union (IoU) thresholds, input size, maximum detections, number of flies, identity slots, and frame limit.
- Run `run_pipeline(cfg)` in the background and monitor progress and logs.
- Play the rendered video and inspect 3D trajectories in Three.js.
- Download CSV files, logs, and the result video.
- Switch between the Microscopy (`显微`), Light (`明亮`), and High Contrast (`高对比`) themes.

Each web GUI job writes to `outputs/gui/runs/{job_id}/`, keeping its results separate from the default pipeline outputs.

## Configuration

The main configuration is in `src/config.py`. Common settings include:

| Group | Fields |
| --- | --- |
| Detection | `DetectionConfig.model_path`, `DetectionConfig.conf_thres`, `DetectionConfig.iou_thres`, `DetectionConfig.imgsz` |
| Tracking | `TrackConfig.num_flies`, `TrackConfig.identity_slots` |
| Runtime | `RuntimeConfig.video_path`, `RuntimeConfig.output_root`, `RuntimeConfig.max_frames`, `RuntimeConfig.save_video` |
| Evaluation | `EvaluationConfig.enabled`, `EvaluationConfig.gt_csv_path` |

The web GUI backend uses `apply_overrides(cfg, overrides)` to apply changes to an explicit list of allowed fields.

## Ground Truth Annotation

Use `GT_generator.py` to annotate fly positions with OpenCV. Before starting, edit the constants at the top of the file to match your video, output path, and fly count.

```python
VIDEO_PATH = r"D:\fly\min_test.mp4"
OUTPUT_GT_CSV = r"D:\fly\coords\gt.csv"
NUM_FLIES = 6 # Number of flies in the video
```

Launch the annotation tool:

```powershell
uv run python GT_generator.py
```

| Control | Action |
| --- | --- |
| Left click | Select a point. |
| Number keys | Enter a fly ID from `0` to `NUM_FLIES - 1`. |
| `Enter` or `Space` | Assign the entered ID to the selected point. |
| `Backspace` | Edit the ID being entered. |
| `Esc` | Clear the ID being entered. |
| `n` / `b` | Move to the next / previous frame. |
| `f` / `r` | Fast-forward / rewind. |
| `i` | Copy annotations from the previous frame. |
| `x` | Remove a specified ID from the current frame. |
| `d` | Remove the ID most recently assigned in the current frame. |
| `c` | Clear all annotations in the current frame. |
| `s` | Save the CSV file. |
| `j` | Jump to a specified frame. |
| `h` | Hide or show the on-screen help. |
| `q` | Save and quit. |

Ground truth CSV format:

```csv
frame,id,x,y
0,0,1049.25,390.37
```

## Training

### YOLO detector

`train.py` uses hard-coded paths and parameters. Before training, check the `train` and `val` paths in `data.yaml`, the model name, and the number of classes. Review `epochs` (training epochs), `batch` (batch size), `imgsz` (input image size), and `device` (training device), then run:

```powershell
uv run python train.py
```

### ReID appearance encoder

Prepare the ReID dataset:

```powershell
uv run python -m training.prepare_reid_dataset
```

Train the ReID appearance encoder:

```powershell
uv run python -m training.train_encoder
```

The default output directories are `outputs/models/` and `outputs/reid_data/`.

## Local Desktop GUI

The Electron desktop console shares the web GUI’s HTML, CSS, JavaScript, and Three.js interface. It runs independently of FastAPI. The Electron main process runs jobs, reads logs, handles result files, and transcodes video locally.

You can use the packaged installer or run the desktop GUI from source. For a source installation on Windows, install the desktop dependencies once:

```powershell
npm.cmd install
```

Launch the desktop GUI:

```powershell
npm.cmd run local-gui
```

Select a video from the project or elsewhere on your computer, choose a `.pt` weights file, and optionally supply a ground truth CSV. You can adjust detection, tracking, rendering, and evaluation settings, then start or cancel a job. Use the console to play the result video, explore 3D trajectories in Three.js, open CSV files, logs, and videos, or switch between the Microscopy, Light, and High Contrast themes.

When run from source, the desktop GUI writes to `outputs/local_gui/runs/{job_id}/`, keeping its runs separate from the default pipeline and web GUI results.

The Windows installer uses `C:\Users\<USER>\Desktop\Fly MOT Electron` as its default installation directory. You can change this during installation. Double-click the **Fly MOT Electron** desktop shortcut to launch the installed app.

The installed GUI saves results to `C:\Users\<USER>\AppData\Local\FlyMOT\outputs\local_gui\runs\{job_id}` by default. You can change the output directory in the GUI. The data cache is under `C:\Users\<USER>\AppData\Roaming\fly-mot-electron-cpu`.

## Local PyQt6 GUI

The native PyQt6 console uses Qt Widgets and QSS. It runs without WebEngine or a backend service. It launches `src.web.runner` through `QProcess` and reads logs, CSV files, result videos, and trajectories locally.

Launch the PyQt6 GUI:

```powershell
uv run python -m src.qt_gui.app
```

If local cache permissions prevent `uv run` from starting, use the virtual environment’s Python interpreter directly on Windows:

```powershell
.venv\Scripts\python.exe -m src.qt_gui.app
```

The PyQt6 GUI supports the same basic workflow as the web GUI. Select a project or external video, choose a `.pt` weights file, and optionally supply a ground truth CSV. You can adjust detection, tracking, rendering, and evaluation settings, start or cancel jobs, inspect logs and metrics, play the result video, view locally rendered trajectories, and open output files. The Microscopy, Light, and High Contrast themes are available as QSS styles.

Each PyQt6 job writes to `outputs/qt_gui/runs/{job_id}/`.

## Testing

Run the full test suite:

```powershell
uv run python -m unittest discover -s tests
```

Run only the web GUI tests:

```powershell
uv run python -m unittest discover -s tests -p test_web_gui.py
```

The tests cover association, preprocessing, events, metrics, post-processing, ReID data preparation, pipeline smoke tests, and the web GUI parser and API helpers.

## Citation

If you use Fly MOT in a paper or report, record the following details:

- The project version
- The input video and ground truth CSV
- The weights used for each model
- The key configuration overrides
- The evaluation results in `outputs/csv/metrics.csv` and `outputs/csv/stage_metrics.csv`
