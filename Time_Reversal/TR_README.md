# Time Reversal (TR) Microwave Imaging

## 1. Overview

Time Reversal (TR) is a wave-based imaging technique that exploits the time-reversal invariance of wave propagation in reciprocal linear media.

In microwave imaging, TR uses the scattered electromagnetic signals recorded by an antenna array to reconstruct and localize scattering objects within an investigation domain.

## 2. Theoretical Background

The fundamental principle of Time Reversal is based on reversing the temporal evolution of recorded electromagnetic signals and retransmitting them into the propagation medium.

The procedure consists of three main stages:

1. **Wave Transmission:** Electromagnetic signals are transmitted into the investigation domain using an antenna array.
2. **Signal Recording and Time Reversal:** The scattered signals are recorded by the receiving antennas and reversed in time.
3. **Retransmission and Reconstruction:** The time-reversed signals are retransmitted into the medium, producing spatial focusing associated with the scattering targets.

In the frequency domain, time reversal of real-valued time-domain signals corresponds to complex conjugation of their frequency spectra, subject to the Fourier transform convention.

## 3. Imaging Procedure

The general TR imaging workflow includes:

- Acquisition of frequency-dependent scattering parameters.
- Background response subtraction.
- Transformation of frequency-domain data into the time domain.
- Time reversal of the recorded scattered signals.
- Numerical back-propagation through the background medium.
- Image reconstruction and visualization.

## 4. Input Data

The implementation supports electromagnetic scattering data obtained from numerical simulations or experimental measurements.

Expected input data include:

- Complex S-parameters.
- Frequency-dependent scattering responses.
- Background and target-loaded measurements.
- Background-medium propagation data for numerical field reconstruction.

## 5. Repository Structure

```text
Time_Reversal/
│
├── TR_README.md
├── TR_MATLAB/
├── TR_Python/
├── TR_Data/
└── TR_Results/
```

## 6. Applications

- Microwave imaging
- Electromagnetic inverse scattering
- Dielectric object detection
- Target localization
- Electromagnetic wave focusing
- Biomedical imaging

## 7. Implementation

The initial implementation focuses on frequency-domain electromagnetic scattering data obtained from CST simulations.

The algorithms will be developed in MATLAB and Python, with an emphasis on reproducible simulations and quantitative evaluation of reconstructed images.

## 8. Implementation Status

**Status:** Under Development

## 9. References

Scientific references and relevant publications will be added as the project develops.

## 10. License

See the main repository license for terms of use.
