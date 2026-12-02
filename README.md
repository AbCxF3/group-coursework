# MPHY0058 Signal and Image Processing — Group Coursework

Python analysis pipeline for estimating resting heart rate from fingertip photoplethysmography (PPG) recordings using two acquisition methods:

1. **Problem 1 (Optical sensor):** Loading a 1D optical sensor time series (`heart_beat_signal.csv`), plotting the raw waveform, estimating heart rate via Fast Fourier Transform (FFT), and cross-checking the result with time-domain peak detection (`scipy.signal.find_peaks`).
2. **Problem 2 (Smartphone camera):** Decoding a fingertip video (`video_of_finger.MOV`) with OpenCV, converting each frame to grayscale, extracting mean frame intensity over time, and estimating heart rate using the same FFT peak-selection pipeline.

## Repository Structure

```text
group-coursework/
├── data/
│   ├── heart_beat_signal.csv
│   └── video_of_finger.MOV        # Copy from the coursework data ZIP
├── project.ipynb
├── group final report.pdf
├── problem1_signal.png
├── problem1_spectrum.png
├── problem2_signal.png
├── problem2_spectrum.png
├── .gitignore
└── README.md
```

## Setup

Clone the repository and open its folder:

```bash
git clone https://github.com/AbCxF3/group-coursework.git
cd group-coursework
```

Install the dependencies in your Python environment:

```bash
python -m pip install numpy scipy matplotlib opencv-python jupyter
```

## Run the Notebook

1. Extract `video_of_finger.MOV` from the coursework data ZIP and place it in `data/` next to `heart_beat_signal.csv`. The video is excluded from the Git repository.
2. Open `project.ipynb` in VS Code or Jupyter and select the Python environment where you installed the dependencies.
3. Restart the kernel and run all cells in order. The notebook prints the heart-rate estimates and saves four figures in the repository root.