<h1 align="center">Make Watershed BEM Surfaces</h1>

<p align="center">
  Computes watershed BEM surfaces (inner skull, outer skull, scalp) from a FreeSurfer reconstruction with MNE-Python make_watershed_bem, for MEG/EEG forward modelling.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.807"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.807-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Computes watershed BEM surfaces (inner skull, outer skull, scalp) from a FreeSurfer reconstruction with MNE-Python make_watershed_bem, for MEG/EEG forward modelling.**

Copies the FreeSurfer subject directory into `out_dir`, runs `mne.bem.make_watershed_bem` (which wraps FreeSurfer's watershed algorithm) to add the BEM surfaces to the copy, and builds an HTML QC report of the surfaces over the MRI. It also writes a `product.json` with a success message. Use it before computing a BEM solution and forward model for source localisation. Needs a completed `recon-all` directory and a FreeSurfer license.

| | |
|---|---|
| **Inputs** | `neuro/freesurfer` |
| **Outputs** | `raw` (tag `bem`) · `report/html` |
| **Container** | `brainlifemeeg/mne-freesurfer:1.12.1-7.4.1` |
| **Resources** | 8 CPUs · 20 GB memory · 10 h walltime |
| **Requires** | `FS_LICENSE` |
| **Run it** | [doi.org/10.25663/brainlife.app.807](https://doi.org/10.25663/brainlife.app.807) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `output` | `neuro/freesurfer` | yes | FreeSurfer `recon-all` subject directory to compute the watershed BEM surfaces from. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `raw` (tag `bem`) | Copy of the input FreeSurfer subject directory (subject folder `output`) with the generated watershed BEM `.surf` files added. |
| `out_report` | `report/html` | HTML QC report (`report.html`) showing the BEM surfaces over the MRI. |

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

Open the App at [doi.org/10.25663/brainlife.app.807](https://doi.org/10.25663/brainlife.app.807), choose a FreeSurfer `recon-all` dataset (`neuro/freesurfer`) from your project as the input (it is passed to the App as the config key `output`) and press **Execute**. The FreeSurfer subject directory with its new BEM surfaces (`out_dir`) is saved to your project.

### Locally

You need [Singularity/Apptainer](https://apptainer.org/) (the App runs in `brainlifemeeg/mne-freesurfer:1.12.1-7.4.1`) and a FreeSurfer license file; `main` passes the `FS_LICENSE` environment variable into the container.

1. Clone this repository together with its `brainlife_utils` submodule:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/make-watershed-bem.git
   cd make-watershed-bem
   ```

2. Create `config.json` with the path to the FreeSurfer subject directory (a folder named `output`):

   ```json
   {
       "output": "/path/to/freesurfer/output"
   }
   ```

3. Set `FS_LICENSE` to your FreeSurfer license file and run `./main`:

   ```bash
   export FS_LICENSE=/path/to/license.txt
   ./main
   ```

## Configuration Parameters

| key | type | default | description |
|-----|------|---------|-------------|
| `output` | string (path) | required | Path to the FreeSurfer subject directory (`recon-all` output) to compute the watershed BEM surfaces from. |

## Local Testing

To run `main.py` directly, MNE-Python and FreeSurfer must be installed in your environment and `FS_LICENSE` must be set:

```bash
# Create a config.json pointing to a FreeSurfer subject directory named "output", then:
python3 main.py
```

## Technical Details

- The input subject directory is copied into `out_dir` with `cp -r`, and `mne.bem.make_watershed_bem` is run on that copy with `overwrite=True`; the input directory is left untouched.
- The QC report is an `mne.Report` titled "Watershed BEM Report" with an "MRI & BEM" section built by `Report.add_bem` (`decim=40`, `width=256`).
- `product.json` holds a single success message naming the subject.

## Limitations

- The subject name is fixed to `output` in `main.py`, so the directory given in `output` must itself be named `output` (as in brainlife.io FreeSurfer datasets).
- The watershed algorithm is run by FreeSurfer, so a valid FreeSurfer license (`FS_LICENSE`) is required.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Make Watershed BEM Surfaces. brainlife.io App. [doi:10.25663/brainlife.app.807](https://doi.org/10.25663/brainlife.app.807)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Fischl. FreeSurfer. *NeuroImage* 62:774-781 (2012). [doi:10.1016/j.neuroimage.2012.01.021](https://doi.org/10.1016/j.neuroimage.2012.01.021)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Kami Salibayeva (https://github.com/KSalibay)

**Contributors**

- Maximilien Chaumon (https://github.com/dnacombo)
- Guiomar Niso (https://github.com/guiomar)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
