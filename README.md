# VeloChem

Predict 100 ADMET and related molecular properties from SMILES. VeloChem runs locally on a CPU and works offline after installation.

[Try the demo](https://huggingface.co/spaces/ym59/velochem) | [Usage guide](https://github.com/ym59/velochem/blob/v1.0.2/USAGE.md) | [Model card](https://github.com/ym59/velochem/blob/v1.0.2/MODEL_CARD.md) | [License](https://github.com/ym59/velochem/blob/v1.0.2/DISTRIBUTION_RIGHTS.md)

## Quick start

Use Python 3.11 or 3.12.

    python -m pip install velochem==1.0.2
    velochem --smiles "CCO" --format table

This example displays predictions for ethanol. Use the Python API or a CSV file to screen multiple molecules.
