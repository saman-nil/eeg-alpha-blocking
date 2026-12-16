# eeg-alpha-blocking
# Eyes closed, alpha up: replicating the Berger effect in 109 people

Closing the eyes raised occipital alpha power (8 to 12 Hz) in **108 of 109 people** in open EEG data. On average, alpha was about **4.8 times as high** with eyes closed (paired t(108) = 15.74, p < 0.001, dz = 1.51). Analysed in Python with MNE.

*Change in 8 to 12 Hz power, eyes closed vs eyes open, averaged over 109 subjects. Red means more alpha with eyes closed. The scale is centred on zero, so white means no change.*

## Question

Does closing the eyes increase occipital alpha power in open EEG data? Hans Berger first reported this "alpha blocking" in 1929. This project checks whether the effect shows up in a modern public dataset, how consistent it is across people, and where on the scalp it is strongest.

## Data

- **Dataset:** EEG Motor Movement/Imagery Dataset (PhysioNet), recorded with the BCI2000 system.
- **Subjects:** 109, all included.
- **Recording:** 64 channels, 160 Hz.
- **Runs used:** baseline run 1 (eyes open, 1 minute) and run 2 (eyes closed, 1 minute).
- **License:** Open Data Commons Attribution License v1.0.
- **Access:** the notebook downloads the data with `mne.datasets.eegbci`. No data files are stored in this repo.
- **Cite:**
  - Schalk G, McFarland DJ, Hinterberger T, Birbaumer N, Wolpaw JR. BCI2000: a general-purpose brain-computer interface (BCI) system. *IEEE Trans Biomed Eng.* 2004;51(6):1034-1043.
  - Goldberger AL, et al. PhysioBank, PhysioToolkit, and PhysioNet. *Circulation.* 2000;101(23):e215-e220.

## Methods

- Loaded each subject's two baseline runs with MNE-Python and standardised channel names (`eegbci.standardize`).
- Computed the power spectrum from 1 to 40 Hz with MNE's `compute_psd` (Welch method, default settings).
- **Alpha power:** mean power from 8 to 12 Hz over O1, Oz and O2. This occipital region was chosen before looking at any results.
- **Main measure:** log10(alpha eyes closed / alpha eyes open) for each subject. 0 means no change, 0.3 is about 2 times, 1.0 is 10 times. A ratio within each person cancels person-specific scale such as skull thickness and electrode contact.
- **Control:** relative alpha (alpha divided by total 1 to 40 Hz power), to check the effect isn't just a broadband power change between runs.
- **Statistics:** paired t-test and Wilcoxon signed-rank test on the per-subject log values, plus the paired effect size dz.
- **Topography:** the same log ratio for every channel, averaged over subjects, plotted as a topomap.
- **Exclusions:** none. Subjects were checked only for loading errors and finite, positive power values, never for the size or sign of their result.

## Results

| Measure | Value |
|---|---|
| Subjects with more alpha, eyes closed (absolute power) | 108 of 109 |
| Subjects with more alpha, eyes closed (relative power) | 104 of 109 |
| Mean log10 ratio | 0.68 (95% CI 0.59 to 0.76), about 4.8 times |
| Paired t-test | t(108) = 15.74, p = 1.0e-29 |
| Wilcoxon signed-rank | W = 18, p = 2.1e-19 |
| Effect size | dz = 1.51 |

- The direction was almost universal, but the size varied a lot between people. In the first 20 subjects the log ratio ran from about 0.02 to 1.46.
- The effect survives the relative alpha control, so it isn't only a change in overall power.
- The topomap shows the increase is strongest over posterior sites (occipital and parietal), not frontal ones. That argues against eye movements or other frontal artifacts driving it.
   
  <img width="105" height="111" alt="image" src="https://github.com/user-attachments/assets/8111d551-0d5f-4e14-8b80-cfedd0ba3ed5" />


## Limitations

- **This is a replication.** Berger described alpha blocking in 1929. What this repo adds is a pipeline anyone can rerun on open data.
- **Short runs.** Each condition lasts one minute per subject, so the spectra are noisier than they would be from longer recordings.
- **Eye artifacts.** I didn't run ICA or blink rejection. In subject 1, the eyes-open run showed extra power below 5 Hz at frontal sites, most likely from eye movements. The posterior topography suggests this doesn't explain the alpha effect, but I haven't tested it directly.
- **Fixed band.** 8 to 12 Hz for everyone. Individual alpha peaks vary, so a per-person band could change effect sizes.
- **Default spectral settings.** I left the Welch parameters at MNE's defaults and didn't test how sensitive the result is to them.

## How to run

1. In Google Colab, go to **File → Open notebook → GitHub**, paste `saman-nil/eeg-alpha-blocking` and open `alpha_blocking.ipynb`.
2. **Runtime → Run all.** The notebook installs MNE, downloads the data from PhysioNet, and reproduces every number and figure here. The full 109-subject loop takes a while because it downloads each subject.

## Next

- In subject 1, the eyes-closed occipital spectrum showed a second raised region at 15 to 22 Hz. Check whether the other subjects show it too.
- Repeat the analysis after ICA-based eye-artifact removal and compare the effect sizes.
- Use each person's individual alpha frequency instead of a fixed 8 to 12 Hz band.

## Author

Saman Nilforoushan, BSc Biomedical Sciences, University of Birmingham Dubai. Part of a self-directed neuroscience and EEG learning track: [neuro-track](https://github.com/saman-nil/neuro-track).

## License

Code: MIT. Data: see the PhysioNet license above.
