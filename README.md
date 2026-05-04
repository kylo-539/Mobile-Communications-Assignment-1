# Assignment 1 – Digital Modulation Schemes
# Grade: 99% 
# Author: Kyle Sheehy
# Date: October 2025

Simulation of three digital modulation schemes (BASK, QPSK, 8PSK) with BER performance analysis over an AWGN channel.

---

## ⚠️ Source Code Availability

To preserve academic integrity, full source code is not publicly available.

This repository instead provides:

- Processed datasets (CSV)  
- High-resolution visualisations  
- Simulation structure and methodology  
- Analysis outputs and key findings  

Full implementation details are available upon request for professional or academic review.

---

## Files

| File | Description |
|------|-------------|
| `BASK.m` | MATLAB implementation of BASK modulation/demodulation (20-bit demo signal) |
| `BASK.py` | Python simulation of BASK with BER vs Eb/N0 analysis and constellation diagrams |
| `QPSK.py` | Python simulation of QPSK (2 bits/symbol) with BER vs Eb/N0 and constellation diagrams |
| `EightPSK.py` | Python simulation of 8PSK (3 bits/symbol) with BER vs Eb/N0 and constellation diagrams |
| `CompleteCode.py` | Combined simulation comparing all three schemes on a single shared bit stream |

## Modulation Schemes

### BASK – Binary Amplitude Shift Keying
- Unipolar signalling: amplitude `A1 = 5` for bit `1`, `A0 = 0` for bit `0`
- Correlation receiver with threshold detection
- Energy per bit: $E_b = \frac{A_1^2 \cdot T_b}{2}$

### QPSK – Quadrature Phase Shift Keying
- 2 bits per symbol; Gray-coded constellation at phases ±45°, ±135°
- In-phase (I) and quadrature (Q) component demodulation
- Energy per bit: $E_b = \frac{A^2 \cdot T_s}{2 \cdot 2}$

### 8PSK – Eight Phase Shift Keying
- 3 bits per symbol; Gray-coded constellation at phases 22.5° + k·45° for k = 0…7
- Higher spectral efficiency at the cost of reduced noise margin
- Energy per bit: $E_b = \frac{A^2 \cdot T_s}{2 \cdot 3}$

## Parameters

| Parameter | Value |
|-----------|-------|
| Number of bits | 100,000 |
| Carrier frequency `fc` | 3 Hz |
| Signal amplitude `A` | 5 |
| Sampling frequency `fs` | 100 Hz |
| Eb/N0 range | 0 – 20 dB |

## Dependencies

```
numpy
matplotlib
scipy
pandas
```

Install with:
```bash
pip install numpy matplotlib scipy pandas
```

## Running the Simulations

Run each scheme individually:
```bash
python BASK.py
python QPSK.py
python EightPSK.py
```

Or run the combined comparison:
```bash
python CompleteCode.py
```

The MATLAB file can be run directly in MATLAB or GNU Octave:
```matlab
run('BASK.m')
```

## Outputs

Each script produces:
- **BER vs Eb/N0 curve** – simulated BER plotted against the theoretical BER
- **Constellation diagrams** – transmitted and received symbol scatter plots at selected Eb/N0 values
- **Waveform plots** – modulated signal in the time domain (first 20 bits/symbols)
- **BER summary table** – printed to console via `pandas`

