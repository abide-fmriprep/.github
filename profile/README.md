# ABIDE-fMRIPrep derivatives

Minimally preprocessed [ABIDE I][abide1] and [ABIDE II][abide2] data with
[fMRIPrep][fmriprep] 25.2.4.

**2,194 subjects** from **43 acquisition sites** across **24 institutions**,
output in `MNI152NLin2009cAsym` volumetric and `fsLR` (`91k`) CIFTI-2
spaces, with FreeSurfer reconstructions.

Every run is recorded with
[`datalad containers-run`][datalad] for full computational provenance.

## Repositories

Each repository is a self-contained [BIDS Derivatives][bids-deriv] dataset
for one acquisition site.
Large imaging files are managed with [git-annex][annex]; metadata
(JSON sidecars, TSV files) is tracked directly in git.

### ABIDE I (24 sites, 1,112 subjects)

| Repo | Site | *N* | Repo | Site | *N* |
|------|------|----:|------|------|----:|
| [`v1s0`][v1s0] | CMU_a | 14 | [`v1s12`][v1s12] | Olin | 36 |
| [`v1s1`][v1s1] | CMU_b | 13 | [`v1s13`][v1s13] | Pitt | 57 |
| [`v1s2`][v1s2] | Caltech | 38 | [`v1s14`][v1s14] | SBL | 30 |
| [`v1s3`][v1s3] | KKI | 55 | [`v1s15`][v1s15] | SDSU | 36 |
| [`v1s4`][v1s4] | Leuven_1 | 29 | [`v1s16`][v1s16] | Stanford | 40 |
| [`v1s5`][v1s5] | Leuven_2 | 35 | [`v1s17`][v1s17] | Trinity | 49 |
| [`v1s6`][v1s6] | MaxMun_a | 18 | [`v1s18`][v1s18] | UCLA_1 | 82 |
| [`v1s7`][v1s7] | MaxMun_b | 6 | [`v1s19`][v1s19] | UCLA_2 | 27 |
| [`v1s8`][v1s8] | MaxMun_c | 17 | [`v1s20`][v1s20] | UM_1 | 110 |
| [`v1s9`][v1s9] | MaxMun_d | 16 | [`v1s21`][v1s21] | UM_2 | 35 |
| [`v1s10`][v1s10] | NYU | 184 | [`v1s22`][v1s22] | USM | 101 |
| [`v1s11`][v1s11] | OHSU | 28 | [`v1s23`][v1s23] | Yale | 56 |

### ABIDE II (19 sites, 1,082 subjects)

| Repo | Site | *N* | Repo | Site | *N* |
|------|------|----:|------|------|----:|
| [`v2s0`][v2s0] | BNI_1 | 58 | [`v2s10`][v2s10] | OHSU_1 | 93 |
| [`v2s1`][v2s1] | EMC_1 | 54 | [`v2s11`][v2s11] | ONRC_2 | 59 |
| [`v2s2`][v2s2] | ETHZ_1 | 37 | [`v2s12`][v2s12] | SDSU_1 | 58 |
| [`v2s3`][v2s3] | GU_1 | 106 | [`v2s13`][v2s13] | TCD_1 | 42 |
| [`v2s4`][v2s4] | IP_1 | 56 | [`v2s14`][v2s14] | UCD_1 | 32 |
| [`v2s5`][v2s5] | IU_1 | 40 | [`v2s15`][v2s15] | UCLA_1 | 32 |
| [`v2s6`][v2s6] | KKI_1 | 211 | [`v2s16`][v2s16] | UCLA_Long | 21 |
| [`v2s7`][v2s7] | KUL_3 | 28 | [`v2s17`][v2s17] | UPSM_Long | 17 |
| [`v2s8`][v2s8] | NYU_1 | 78 | [`v2s18`][v2s18] | USM_1 | 33 |
| [`v2s9`][v2s9] | NYU_2 | 27 | | | |

### Merged overlay

| Repo | Description |
|------|-------------|
| [`fmriprep-25.2`][overlay] | Read-only merged overlay across all sites (DataLad superdataset view) |

## Accessing the data

Each repository stores imaging derivatives (NIfTI, CIFTI, GIfTI, HDF5)
via [git-annex][annex]. To retrieve actual file content:

```bash
# Clone a site dataset
datalad clone https://github.com/abide-fmriprep/v1s10.git
cd v1s10

# Fetch specific subjects
datalad get sub-v1s10x0050954/

# Or fetch everything
datalad get -r .
```

## Related resources

| Resource | Link |
|----------|------|
| Superdataset (YODA analysis project) | [`oesteban/abide_fmriprep`](https://github.com/oesteban/abide_fmriprep) |
| Merged BIDS input (ABIDE I + II) | [`oesteban/abide-merged`](https://github.com/oesteban/abide-merged) |
| ABIDE I raw data | [datasets.datalad.org/abide](https://datasets.datalad.org/abide/RawDataBIDS/) |
| ABIDE II raw data | [datasets.datalad.org/abide2](https://datasets.datalad.org/abide2/RawData/) |
| fMRIPrep | [nipreps.org/fmriprep](https://fmriprep.org) |

## License

Derivatives are distributed under the
[CC BY-NC-SA 4.0][license] license, following the upstream ABIDE data use
terms.

<!-- repo links -->
[v1s0]: https://github.com/abide-fmriprep/v1s0
[v1s1]: https://github.com/abide-fmriprep/v1s1
[v1s2]: https://github.com/abide-fmriprep/v1s2
[v1s3]: https://github.com/abide-fmriprep/v1s3
[v1s4]: https://github.com/abide-fmriprep/v1s4
[v1s5]: https://github.com/abide-fmriprep/v1s5
[v1s6]: https://github.com/abide-fmriprep/v1s6
[v1s7]: https://github.com/abide-fmriprep/v1s7
[v1s8]: https://github.com/abide-fmriprep/v1s8
[v1s9]: https://github.com/abide-fmriprep/v1s9
[v1s10]: https://github.com/abide-fmriprep/v1s10
[v1s11]: https://github.com/abide-fmriprep/v1s11
[v1s12]: https://github.com/abide-fmriprep/v1s12
[v1s13]: https://github.com/abide-fmriprep/v1s13
[v1s14]: https://github.com/abide-fmriprep/v1s14
[v1s15]: https://github.com/abide-fmriprep/v1s15
[v1s16]: https://github.com/abide-fmriprep/v1s16
[v1s17]: https://github.com/abide-fmriprep/v1s17
[v1s18]: https://github.com/abide-fmriprep/v1s18
[v1s19]: https://github.com/abide-fmriprep/v1s19
[v1s20]: https://github.com/abide-fmriprep/v1s20
[v1s21]: https://github.com/abide-fmriprep/v1s21
[v1s22]: https://github.com/abide-fmriprep/v1s22
[v1s23]: https://github.com/abide-fmriprep/v1s23
[v2s0]: https://github.com/abide-fmriprep/v2s0
[v2s1]: https://github.com/abide-fmriprep/v2s1
[v2s2]: https://github.com/abide-fmriprep/v2s2
[v2s3]: https://github.com/abide-fmriprep/v2s3
[v2s4]: https://github.com/abide-fmriprep/v2s4
[v2s5]: https://github.com/abide-fmriprep/v2s5
[v2s6]: https://github.com/abide-fmriprep/v2s6
[v2s7]: https://github.com/abide-fmriprep/v2s7
[v2s8]: https://github.com/abide-fmriprep/v2s8
[v2s9]: https://github.com/abide-fmriprep/v2s9
[v2s10]: https://github.com/abide-fmriprep/v2s10
[v2s11]: https://github.com/abide-fmriprep/v2s11
[v2s12]: https://github.com/abide-fmriprep/v2s12
[v2s13]: https://github.com/abide-fmriprep/v2s13
[v2s14]: https://github.com/abide-fmriprep/v2s14
[v2s15]: https://github.com/abide-fmriprep/v2s15
[v2s16]: https://github.com/abide-fmriprep/v2s16
[v2s17]: https://github.com/abide-fmriprep/v2s17
[v2s18]: https://github.com/abide-fmriprep/v2s18
[overlay]: https://github.com/abide-fmriprep/fmriprep-25.2

<!-- external links -->
[abide1]: http://fcon_1000.projects.nitrc.org/indi/abide/abide_I.html
[abide2]: http://fcon_1000.projects.nitrc.org/indi/abide/abide_II.html
[fmriprep]: https://fmriprep.org
[datalad]: https://handbook.datalad.org
[bids-deriv]: https://bids-specification.readthedocs.io/en/stable/derivatives/introduction.html
[annex]: https://git-annex.branchable.com
[license]: https://creativecommons.org/licenses/by-nc-sa/4.0/
