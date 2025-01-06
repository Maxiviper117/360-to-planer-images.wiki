# Using `panorama-to-plane-pitch.py`

This script, part of the [360-to-planer-images](https://github.com/Maxiviper117/360-to-planer-images) repository, converts equirectangular (panorama) images in a folder into planar projections at specified yaw (horizontal) and pitch (vertical) angles. The updated version includes support for optional file logging.

---

## Table of Contents

- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
  - [Basic Command](#basic-command)
  - [Arguments](#arguments)
  - [Examples](#examples)
- [Logging](#logging)
- [Contributing](#contributing)
- [License](#license)

---

## Features

- **Batch processing** of all images in a specified folder.
- **Parallel processing** for faster execution using worker threads.
- **Yaw and pitch transformations** to extract multiple views from panoramas.
- **Field of View (FOV)** and output dimensions are fully configurable.
- **Optional file logging** for better debugging and monitoring.

---

## Installation

1. **Clone this repository**:
   ```bash
   git clone https://github.com/Maxiviper117/360-to-planer-images.git
   cd 360-to-planer-images
   ```

2. **Set up a virtual environment** and **install dependencies**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Create a `logs` directory** if file logging is enabled:
   ```bash
   mkdir logs
   ```

---

## Usage

### Basic Command

Run the script:
```bash
python app/panorama_to_plane-pitch.py --input_path <FOLDER_PATH> [other arguments...]
```

> **Note**: The `--input_path` argument must point to a folder containing panorama images. Single image input is not supported.

### Arguments

| Argument              | Type       | Default               | Description                                                                                                                           |
|-----------------------|----------- |-----------------------|---------------------------------------------------------------------------------------------------------------------------------------|
| `--input_path`        | `str`      | **Required**          | Path to a folder containing one or more panorama images. Supported formats: `.jpg`, `.jpeg`, `.png`.                                  |
| `--output_path`       | `str`      | `output_images`       | Output directory to save the generated planar projections.                                                                            |
| `--output_format`     | `str`      | `png`                 | Image format of output files. Supported: `png`, `jpg`, `jpeg`.                                                                        |
| `--FOV`               | `int`      | `90`                  | Field of View (in degrees). Determines the perspective projection of the output image.                                               |
| `--output_width`      | `int`      | `800`                 | Width of the output image (in pixels).                                                                                                |
| `--output_height`     | `int`      | `800`                 | Height of the output image (in pixels).                                                                                               |
| `--pitch_angles`      | `int[]`    | `30 60 90 120 150`    | List of pitch angles (in degrees) within the range `[1-179]`. Example: `--pitch_angles 30 60 90`.                                      |
| `--yaw_angles`        | `int[]`    | `0 90 180 270`        | List of yaw angles (in degrees) within the range `[0-360]`. Example: `--yaw_angles 0 90 180 270`.                                      |
| `--num_workers`       | `int`      | *Auto (~90% of cores)*| Number of worker threads for parallel processing of yaw angles.                                                                       |
| `--enable_file_logging` | `bool`    | `False`               | Enable logging to a file (`logs/app.log`). Use `--enable_file_logging` to turn this on.                                               |

---

## Examples

### 1. Process a Folder of Images

Process all images in `./test-images` and save output in `./output_images`. Generate planar slices at yaw angles `[0, 90, 180, 270]` and pitch angles `[30, 60, 90, 120, 150]`:
```bash
python app/panorama_to_plane-pitch.py \
    --input_path "./test-images" \
    --output_path "./output_images" \
    --output_format "png" \
    --output_width 800 \
    --output_height 800 \
    --pitch_angles 30 60 90 120 150 \
    --yaw_angles 0 90 180 270
```

### 2. Adjust Field of View (FOV)

Set a custom FOV (e.g., 120 degrees):
```bash
python app/panorama_to_plane-pitch.py \
    --input_path "./test-images" \
    --output_path "./output_images" \
    --FOV 120
```

### 3. Enable File Logging

Log all operations to `logs/app.log`:
```bash
python app/panorama_to_plane-pitch.py \
    --input_path "./test-images" \
    --output_path "./output_images" \
    --enable_file_logging
```

### 4. Limit Worker Threads

Use exactly 4 threads for processing:
```bash
python app/panorama_to_plane-pitch.py \
    --input_path "./test-images" \
    --output_path "./output_images" \
    --num_workers 4
```

---

## Logging

- By default, logging is displayed in the console.
- Use the `--enable_file_logging` flag to write logs to `logs/app.log`.
- Logs include details about processing progress, warnings, and errors.
