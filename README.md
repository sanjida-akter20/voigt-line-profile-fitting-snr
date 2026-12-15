# Spectroscopic Voigt Line-Profile Fitting Across SNR Regimes

Synthetic emission and absorption spectral line modeling using Voigt profiles in Python (`NumPy`, `SciPy`, `Matplotlib`), evaluating parameter recovery, fit residuals, and line-width uncertainties across signal-to-noise ratios (`SNR = 50, 25, 10`).

## Overview
A Voigt profile models the convolution of Gaussian (Doppler/instrumental) broadening ($\sigma$) and Lorentzian (natural/collisional) broadening ($\gamma$) via the Faddeeva function (`scipy.special.wofz`). Using non-linear least-squares optimization (`scipy.optimize.curve_fit`), this repository investigates how accurately line widths and spectral parameters are recovered as noise increases across `SNR = 50, 25, 10`.

## Methodology
- **Synthetic Spectra:** Emission and absorption Voigt profiles generated on a continuum with Gaussian noise scaled to `SNR = 50, 25, 10`.
- **Non-Linear Least-Squares Fitting:** Weighted `curve_fit` (`absolute_sigma=True` with parameter bounds) applied to recover line parameters, fit residuals, and reduced chi-squared ($\chi^2_\nu$).
- **Monte Carlo Error Analysis:** 100 independent noise realizations per SNR level for both emission and absorption lines, comparing empirical parameter scatter (`spread`) against formal covariance uncertainties (`err`).

## Monte Carlo Summary (100 Trials per SNR)

| Case | SNR | $\Delta \sigma$ (bias) | $\sigma$ Spread | $\sigma$ Mean Err | $\Delta \gamma$ (bias) | $\gamma$ Spread | $\gamma$ Mean Err | Mean $\chi^2_\nu$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Emission** | 50 | `+0.005` | `0.035` | `0.036` | `-0.008` | `0.050` | `0.051` | `1.01` |
| **Emission** | 25 | `-0.010` | `0.074` | `0.073` | `+0.009` | `0.096` | `0.101` | `1.01` |
| **Emission** | 10 | `-0.057` | `0.202` | `0.188` | `+0.049` | `0.253` | `0.249` | `1.01` |
| **Absorption** | 50 | `-0.000` | `0.039` | `0.036` | `-0.002` | `0.056` | `0.051` | `1.00` |
| **Absorption** | 25 | `-0.007` | `0.069` | `0.073` | `+0.011` | `0.097` | `0.102` | `1.00` |
| **Absorption** | 10 | `+0.006` | `0.198` | `0.184` | `-0.024` | `0.257` | `0.255` | `0.99` |

### Key Takeaways
- **Higher Lorentzian uncertainty ($\gamma$ vs. $\sigma$):** $\gamma$ carries slightly higher uncertainty than $\sigma$ across all SNRs in both emission and absorption profiles (for example, at `SNR = 10` for Emission, $\gamma$ has a spread of `0.253` and mean error of `0.249` versus `0.202` and `0.188` for $\sigma$).
- **Linear-like scaling with noise from SNR 50 to 10:** Uncertainties and empirical spreads scale roughly linearly as SNR drops from `50` to `10` (increasing about fivefold across the fivefold noise increase), while biases remain small relative to the scatter at low SNR.
- **Unbiased error scaling ($\chi^2_\nu \approx 1.0$):** Reduced chi-squared values remain tightly centered around `0.99–1.01` across all regimes, confirming well-calibrated noise and unbiased error scaling from the non-linear least-squares fits.

## Figures
- **Emission Line Fits & Residuals:** `![Emission Voigt Fits](voigt_emission_snr_fits.png)`
- **Absorption Line Fits & Residuals:** `![Absorption Voigt Fits](voigt_absorption_snr_fits.png)`

## Repository Structure
- `voigt-line-profile-fitting-snr.ipynb` — Google Colab notebook with synthetic data generation, fit/residual plots, 100-trial Monte Carlo analysis, and summary tables.
- `figures/` — Diagnostic multi-panel plots for emission and absorption line fits across `SNR = 50, 25, 10`.
- `README.md` — Project documentation and summary of results.
