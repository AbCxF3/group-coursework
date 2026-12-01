# MPHY0058 Signal and Image Processing — Group Coursework

Python analysis pipeline for estimating resting heart rate from fingertip photoplethysmography (PPG) recordings using two acquisition methods:

1. **Problem 1 (Optical sensor):** Loading a 1D optical sensor time series (`heart_beat_signal.csv`), plotting the raw waveform, estimating heart rate via Fast Fourier Transform (FFT), and cross-checking the result with time-domain peak detection (`scipy.signal.find_peaks`).
2. **Problem 2 (Smartphone camera):** Decoding a fingertip video (`video_of_finger.MOV`) with OpenCV, converting each frame to grayscale, extracting mean frame intensity over time, and estimating heart rate using the same FFT peak-selection pipeline.

## Repository Structure

```text
group-coursework/
├── data/
│   ├── heart_beat_signal.csv      # Optical sensor recording (time, amplitude)
│   └── video_of_finger.MOV        # Excluded from GitHub via .gitignore (see note below)
├── project.ipynb                  # Main Jupyter Notebook for Problems 1 and 2
├── group final report.docx        # Group coursework report
├── problem1_signal.png            # Problem 1 time-domain optical signal plot
├── problem1_spectrum.png          # Problem 1 FFT magnitude spectrum (0.5–3.0 Hz)
├── problem2_signal.png            # Problem 2 mean grayscale intensity over time
├── problem2_spectrum.png          # Problem 2 FFT magnitude spectrum (0.5–3.0 Hz)
├── .gitignore
└── README.md

Requirements:
Python 3.9+
numpy
scipy
matplotlib
opencv-python
jupyter (or VS Code with the Jupyter extension)

install the required packages with:
pip install numpy scipy matplotlib opencv-python jupyter

How to Run
Clone the repository:
git clone [https://github.com/AbCxF3/group-coursework.git](https://github.com/AbCxF3/group-coursework.git)
cd group-coursework

Ensure both input files are in the data/ folder:
data/heart_beat_signal.csv
data/video_of_finger.MOV

Open project.ipynb in VS Code or Jupyter Notebook and run all cells sequentially on a clean kernel (Restart & Run All).

Running the notebook reproduces all console outputs and saves the four 200 dpi figures (problem1_signal.png, problem1_spectrum.png, problem2_signal.png, and problem2_spectrum.png) in the project root directory.