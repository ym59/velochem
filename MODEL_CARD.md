# VeloChem B100 CPU model card

- **Release:** VeloChem 1.0.2, CPU inference package
- **Model:** selected B100 seed-11, epoch-20 student
- **Representation:** FP32 ONNX; ONNX Runtime CPU provider
- **Outputs:** 100 in frozen order (68 classification, 32 regression)
- **Training checkpoint SHA-256:** `806c7d220dac89040530e1bf99e4c05e0dedcd903636b05e164b959bcf2c6311`
- **ONNX SHA-256:** `ceeb2ee754181139aac545408fdaecfaeb7b1818833d3b28c9ab719109026f0f`
- **Catalog:** bundled `velochem/catalog.json`; endpoint order SHA-256 `9ef03e69933d41d33b58b5871c2937e7b7014de46b1fcebdae225d6be1d15b85`

The endpoint digest uses the UTF-8 identifiers in model order, with a line feed after each ID, including the last.

## Intended use

Research inference of the admitted molecular ADMET endpoints from SMILES. The package is not a clinical, regulatory, or experimental substitute. Predictions should be interpreted with the endpoint definitions and provenance in the catalog and manuscript supplement.

## Outputs and interpretation

Classification heads return probabilities for numeric source class 1. Biological polarity is unresolved for 14 outputs in the saved metadata and is not guessed. Regression heads return values after the saved inverse transform to their recorded source scales; the catalog marks any unit ambiguity. `blank_smiles` and `invalid_smiles` rows carry no prediction values.

## Validation evidence

The saved CPU PyTorch/ONNX comparison covered 25,600 values over the approved public 256-molecule fixture at `atol=1e-5`, `rtol=1e-4`, with zero failing endpoints. The package smoke tests do not establish generalization beyond the reported development and retrospective evaluations. Official-test and external-validation outcomes are not redistributed in this model package.

## Data and licensing

[SOURCES.md](SOURCES.md) maps the 100 outputs to their data sources. The underlying datasets and record-level results are excluded. The original software uses MIT. The model weights and original catalog material use CC BY 4.0. See [component terms](DISTRIBUTION_RIGHTS.md).

## Changes in 1.0.2

This revision replaces provider prose with compact assay descriptions. The source-label quotation field for BCRP is null because the prior text described an assay and did not establish the coding direction. The presentation catalog now stores the recomputed endpoint-order SHA-256. Catalog file hashes have changed. The ONNX file, preprocessing, regression transformations, endpoint order, class labels and 0.50 display threshold are unchanged from 1.0.1.
