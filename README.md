# PYNQ-Z2 95 MHz spatial-spectrum estimation results

Lee Taufic, University of Glasgow.

Evaluation data for *A Verified Runtime-Loadable INT8 Pipeline for Neural RF Spatial-Spectrum Estimation on a Resource-Constrained SoC*. The five scenes are s23, Meetingroom, Office1, Office2, and D14.

Download **pynq-z2-95mhz-results-v1.0.0.zip** from [Releases](../../releases/tag/v1.0.0) and open its README for the file guide.

| Folder | Contents |
| --- | --- |
| tables/ | The seven paper tables and their numerical inputs |
| results/ | Metrics for 2,870 held-out maps, timing observations, and power summaries |
| splits/ | Train and test spectrum IDs for each scene |
| power/ | 15 original FNB58 recordings in CFN format |
| sources/ | Dataset provenance and the CloudRT citation |

The timing CSV has 3,000 rows. This includes 2,000 calls across ARM, FPGA, PC direct FP32, and PC fixed-receiver FP32. The other 1,000 rows are two timer readings within each FPGA call. Use paper Table 3 to check what each timer measures and what each implementation reuses.

The meter recordings cover three sweeps per scene. Read the whole-board power and energy boundaries in results/power95.json. The D14 scene-mean SSIM difference from adapted FP32 rounds to 0.01617.

The release contains evaluation records. Refer to sources/dataset_provenance.md for original data sources. Full spectrum arrays, trained weights, and deployment files are outside the scope of this release.
