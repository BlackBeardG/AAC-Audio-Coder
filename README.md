# AAC Audio Coder

A from-scratch implementation of an MPEG-2/4 AAC-style audio coder in Python, built in three
incremental levels: a perfect-reconstruction filterbank, Temporal Noise Shaping, and a full
lossy coder with a psychoacoustic model, non-uniform quantization and Huffman entropy coding.

Course assignment for *Multimedia Systems* (2025–2026), School of Electrical and Computer
Engineering, Aristotle University of Thessaloniki.

**Authors:** Georgios Ioannidis (AEM 10833) · Panagiotis Charalampos Papadopoulos (AEM 10898)

---

## The three levels

### Level 1 — Sequence Segmentation Control & Filterbank

Builds the analysis/synthesis chain and verifies **perfect reconstruction**.

- **KBD windows** (Kaiser–Bessel Derived), α = 6.0 for long windows (N = 2048) and α = 4.0 for
  short ones (N = 256).
- **MDCT/IMDCT** (`mdct4` / `imdct4`) implemented through the time-domain folding operation
  followed by a DCT-IV.
- **Sequence Segmentation Control (`SSC`)** — a state machine that detects transients by
  high-pass filtering the next frame, splitting it into 8 segments of 128 samples and comparing
  segment energies against a threshold. It drives the transitions
  `OLS → LSS → ESH → LPS → OLS`, keeping window shapes consistent across the two channels.
- **Filterbank** (`filter_bank` / `i_filter_bank`) — applies the symmetric long/short windows,
  builds the asymmetric transition windows dynamically, and for `ESH` frames splits the signal
  into 8 overlapping subframes of 256 samples.

No quantization is applied at this level, so the chain is mathematically invertible.

### Level 2 — Temporal Noise Shaping (TNS)

Adds the TNS stage, which shapes quantization noise in time so that it stays hidden under the
signal envelope (avoiding pre-echo).

- TNS band tables are loaded from `TableB219.mat` (B219a for long windows, B219b for ESH).
- **Analysis (`tns`)**: normalization by a smoothed energy envelope, LPC coefficients from the
  autocorrelation via a Toeplitz system (`scipy.linalg.solve`), quantization of the coefficients
  with a step of 0.1 clipped to [−0.8, 0.8], a stability check on the polynomial roots, and FIR
  filtering to produce the residual.
- **Synthesis (`i_tns`)**: the exact inverse IIR filter, fed with the same quantized coefficients
  the encoder transmitted.

The system remains practically lossless at this level.

### Level 3 — Psychoacoustic Model & Quantization

Turns the chain into a full lossy coder.

- **Psychoacoustic model (`psycho`)** — spectral analysis with a Hann window and FFT,
  predictability estimated from the two previous frames, tonality index
  `tb = −0.299 − 0.43·ln(c)` setting the required SNR between 6 dB and 18 dB, spreading function
  precomputed once, and the Absolute Threshold of Hearing folded into the masking threshold.
  Returns the Signal-to-Mask Ratio (69 × 1 for long windows, 42 × 8 for ESH).
- **Non-uniform quantizer (`aac_quantizer`)** — implements equations (12)/(13) of the standard
  (including the 0.4054 magic number) and searches the scale factor α per band so that the
  quantization error stays below the masking threshold, with a zeroing criterion for silent bands
  and the standard's ≤ 60 limit on scale-factor differences.
- **Huffman coding** — scale factors are DPCM-coded with codebook 11; spectral symbols are coded
  with the codebooks in `huffCodebooks.mat` through `huff_utils.py`.

---

## Results

Measured on `LicorDeCalandraca.wav` (48 kHz, stereo).

| | Left | Right | Total |
|---|---|---|---|
| **Level 1** — SNR | 303.22 dB | 303.37 dB | **303.30 dB** |
| **Level 2** — SNR | 303.20 dB | 303.35 dB | **303.28 dB** |
| **Level 3** — SNR | 8.83 dB | 8.52 dB | **8.67 dB** |

Levels 1 and 2 reach practically infinite SNR, i.e. perfect reconstruction — the residual error
(≈ 10⁻¹⁵) is floating-point rounding, not algorithmic loss.

Level 3 compression:

| Metric | Value |
|---|---|
| Original bitrate | 1536 kbps |
| Final bitrate | **214.57 kbps** |
| Compression ratio | **7.16 : 1** |
| Data reduction | **86 %** |

The low SNR at Level 3 is the point, not a defect: the psychoacoustic model deliberately injects
quantization noise and shapes it in frequency so that it sits just below the masking threshold in
each band, which is why the reduction comes without perceptible distortion.

---

## Repository layout

```
level_1.py        Level 1 — filterbank and perfect reconstruction
level_2.py        Level 2 — + Temporal Noise Shaping
level_3.py        Level 3 — + psychoacoustic model, quantization, Huffman
huff_utils.py     Huffman encoder/decoder used by Level 3

data/   LicorDeCalandraca.wav   input audio (48 kHz, stereo)
        TableB219.mat           TNS band tables (levels 2–3)
        huffCodebooks.mat       Huffman codebooks (level 3)
report/ Report_EN.pdf
```

The scripts read their inputs from the current working directory, so they are run from `data/`.

## Running

Developed and tested in Google Colab. To run locally:

```bash
pip install numpy scipy matplotlib soundfile
cd data
python ../level_3.py        # or ../level_1.py, ../level_2.py
```

Each script runs a full encode/decode cycle on `LicorDeCalandraca.wav`, writes the decoded audio
(`output_lvl*.wav`), prints the SNR — and for Level 3 the bitrate and compression ratio — and
produces the diagnostic plots reproduced in the report.

To run in Colab, upload the contents of `data/` plus the level script (and `huff_utils.py` for
Level 3) to the session working directory and execute the script.

## Dependencies

`numpy` · `scipy` · `matplotlib` · `soundfile`
