# Sample Wizard

A desktop application for exploring signal sampling, reconstruction and additive noise.

## Overview

Sample Wizard is a PyQt5 application for studying how a continuous-time signal is sampled and recovered. The user loads a signal (about 1000 points) from a CSV file, or composes one from sinusoidal components, and then samples it at a chosen rate. The signal is reconstructed from the samples with the Whittaker–Shannon interpolation formula, and the difference between the original and the reconstruction is plotted. Noise can be added at a chosen signal-to-noise ratio (SNR) to see how it affects sampling and recovery.

## Key features

### 1. Sample & Recover

- Load a mid-length signal (around 1000 points) and sample it at various frequencies.

![Sample](assets/sample.jpg)

- Use Whittaker–Shannon interpolation formula to recover the original signal.

![Recover](assets/recovery.jpg)

- Display the original signal with sampled points, the reconstructed signal, and the difference between them.

![Difference](assets/difference.jpg)

- The sampling rate can be set in Hz or as a multiple of the signal's maximum frequency (Fmax) through the sampling-frequency slider and the unit selector.

### 2. Load & Compose

- Load signals from a file or create composite signals with multiple sinusoidal components.

![Load & Compose](assets/import.gif)

- Customize the frequencies and magnitudes of sinusoidal components using mixer.

![mixer Components](assets/mixer.gif)

- Remove or modify components during signal composition.

![Customize Components](assets/customize.gif)

### 3. Additive Noise

- Add noise to the loaded signal with a controllable Signal-to-Noise Ratio (SNR).

![Additive Noise](assets/noise.gif)

- Observe how noise affects the signal, including its dependency on the signal frequency.

![Noise Effect](assets/customize.gif)

## Tech stack

- Python 3
- PyQt5 (GUI, with the layout defined in a Qt Designer `.ui` file)
- pyqtgraph (plotting)
- NumPy and pandas (signal processing and CSV loading)

## Repository structure

```
Sample-Wizard/
├── main.py            # Application logic: sampling, recovery, mixer, noise
├── mainWindow.ui      # Qt Designer layout loaded at startup
├── data/              # Two example signals (signal1.csv, signal2.csv)
├── assets/            # Screenshots and GIFs used in this README
├── requirements.txt   # Python dependencies
└── README.md
```

## Installation

```bash
git clone https://github.com/Ziyad-HF/Sample-Wizard.git
cd Sample-Wizard
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Usage

Start the application from the repository root:

```bash
python main.py
```

1. Click **Import Signal** and choose a CSV file (the file dialog opens in `data/`), or add sinusoids in the mixer (title, magnitude, phase in degrees, frequency up to 500 Hz) and click the import-from-mixer button.
2. Move the sampling-frequency slider to change the sampling rate; the original signal with sample points, the recovered signal and the difference are plotted.
3. Toggle **Noise** and move the SNR slider (1 to 50 dB) to add Gaussian noise.

CSV files must have two columns: time in seconds, then the signal value, with a header row (see `data/signal1.csv`).

## Data

The repository includes two example signals, `data/signal1.csv` and `data/signal2.csv`, each with 1001 samples at 0.008 s intervals. Any CSV with the same two-column layout can be loaded.

## Team / Credits

- [Ziyad ElFayoumy](https://github.com/Ziyad-HF)
- [Amgad Atef](https://github.com/amg-eng)
- [Mahmoud Mohamed](https://github.com/Mahmoudm007)

## Contact

Ziyad ElFayoumy: [LinkedIn](https://www.linkedin.com/in/ziyad-el-fayoumy)
