# Fourier Basic Tones - Interactive Explorer

Launch the interactive app (no install, runs in your browser via Binder + Voila):

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/borenw/Fourier_basic_tones/main?urlpath=voila/render/Fourier_basic_tones.ipynb)

Build a periodic tone from its Fourier harmonics and watch the time waveform and
spectrum update live - then add real-world non-idealities (clipping, slew, quantization,
noise, jitter, DC offset, duty-cycle skew, aliasing, windowing) and see what each does
to THD, SNR, and SFDR.

> The implementation is shipped as a compiled binary (`fourier_core`); the notebook
> is a thin front-end that calls it.
