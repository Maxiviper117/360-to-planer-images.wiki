# Option 1: Using the Compiled Executable

Provided is a compiled executable panorama_to_plane.exe for Windows users, attached to the [latest GitHub release](https://github.com/Maxiviper117/360-to-planer-images/releases). This option allows you to use the converter without installing Python or any dependencies.

**Steps to Use the Executable:**

1. **Download the Executable:**

   - Visit the [latest release page](https://github.com/Maxiviper117/360-to-planer-images/releases) and download `panorama_to_plane.exe`.

2. **Prepare Your Images:**

   - Place your panoramic images in a folder, e.g., `input_images`.

3. **Open Command Prompt:**

   - Navigate to the directory containing `panorama_to_plane.exe`.

4. **Run the Executable with Desired Options:**

   ```bash
   panorama_to_plane.exe --input_path <INPUT_PATH> [OPTIONS]
   ```

   Replace `<INPUT_PATH>` with the path to your input images folder, and include any optional arguments as needed.

**Example Command:**

```bash
panorama_to_plane.exe --input_path ./input_images --output_path ./output_images --FOV 120 --pitch 45 --yaw_angles 0 90 180 270
```

**Notes:**

- Ensure that you have the necessary permissions to execute the file.
- The executable supports the same command-line arguments as the Python script.

**Adding the Executable to Windows PATH (Optional):**

To run `panorama_to_plane.exe` from any directory in the terminal, you can add its folder to the Windows system PATH.

1. **Locate the Folder** containing `panorama_to_plane.exe`.
2. **Copy the Path**:
   - Right-click the folder, then select **Properties**. Copy the folder path shown in the **Location** field.
3. **Edit System Environment Variables**:
   - Open the **Start Menu**, search for "Environment Variables", and select **Edit the system environment variables**.
4. **Update the PATH**:
   - In the **System Properties** window, click on **Environment Variables**.
   - In the **System variables** section, scroll down and select **Path**, then click **Edit**.
   - Click **New**, paste the folder path, and click **OK** to save.
5. **Verify**:
   - Open a new command prompt and type `panorama_to_plane.exe`. If it runs, you've successfully added it to PATH.

---

### Option 2: Running the Python Script

This option is for users who want to run the script directly or make modifications.

#### Prerequisites

- **Python Version:** Python 3.7 or higher is required.
- **Operating System:** Cross-platform (Windows, macOS, Linux).

#### Installation

1. **Clone the Repository**

   ```bash
   git clone https://github.com/Maxiviper117/360-to-planer-images.git

   cd 360-to-planer-images
   ```

2. **Create a Virtual Environment (Recommended)**

   Creating a virtual environment ensures that project dependencies are isolated.

   ```bash
   python -m venv venv
   ```

   Activate the virtual environment:

   - **On Windows:**

     ```bash
     venv\Scripts\activate
     ```

   - **On macOS and Linux:**

     ```bash
     source venv/bin/activate
     ```

3. **Install Dependencies**

   Install the required Python libraries using `pip`:

   ```bash
   pip install -r requirements.txt
   ```

   _If a `requirements.txt` file is not provided, install dependencies individually:_

   ```bash
   pip install pillow numpy scipy opencv-python tqdm
   ```

#### Usage

The script is executed via the command line using `app/panorama_to_plane.py`. It supports both single and batch processing of panoramic images.

Use the following command:

```bash
python app/panorama_to_plane.py --input_path <INPUT_PATH> [OPTIONS]
```

Replace `<INPUT_PATH>` with the path to your input images folder, and include any optional arguments as needed.