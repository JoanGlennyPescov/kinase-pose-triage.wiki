### Page: Installation

#### 1. Check your Python version (must be 3.10 or newer)

**Windows**
1. Open **Command Prompt**.
2. Type:
   ```
   python --version
   ```
3. The app requires **Python 3.10 or newer**.  
   If you see 3.10, 3.11, 3.12, or higher, continue.  
   If the version is lower than 3.10 or you get an error, go to [python.org/downloads](https://www.python.org/downloads/) and install the latest version.  
   During installation, check the box **“Add Python to PATH”**.

**Mac**
1. Open **Terminal**.
2. Type:
   ```
   python3 --version
   ```
3. The app requires **Python 3.10 or newer**.  
   If you see 3.10 or higher, continue.  
   If the version is lower, install a newer version from [python.org/downloads](https://www.python.org/downloads/).

#### 2. Download the tool

1. Go to the GitHub page of the project.
2. Click the green **Code** button → **Download ZIP**.
3. Unzip the folder.
4. Open Command Prompt (Windows) or Terminal (Mac).
5. Move into the unzipped folder:
   ```
   cd Downloads/kinase-pose-triage
   ```
   (Adjust the path if you saved the folder somewhere else.)

#### 3. Install the required packages

Type:
```
pip install -r requirements.txt
```
(On Mac you may need `pip3` instead of `pip`.)

#### 4. Start the app

Type:
```
python -m kinase_pose_triage.app
```
(On Mac you may need `python3` instead of `python`.)

A link will appear (usually `http://127.0.0.1:7860`). Open it in your browser.