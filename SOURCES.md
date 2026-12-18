# Sources for the 100 outputs

Positions start at 1 in this table and at 0 in the JSON files. The source of each training target can differ from the prefix of its original identifier. Dataset providers retain their own access and reuse terms.

| Source | Positions | Outputs |
| --- | --- | ---: |
| [Therapeutics Data Commons (TDC)](https://tdcommons.ai/) | 1 to 21, 63 | 22 |
| [Arab et al., cardiac channel data (version 5)](https://zenodo.org/records/8359714) | 22, 50 | 2 |
| [Daood et al., supplementary file S2](https://pmc.ncbi.nlm.nih.gov/articles/PMC12587445/) | 23 | 1 |
| [Deep-PK, training and validation data](https://biosig.lab.uq.edu.au/deeppk/data) | 24 to 42, 100 | 20 |
| Olker et al., deiodinase assays | 43 to 45 | 3 |
| [SangsterLogP, measured values](https://www.nature.com/articles/s41597-026-07357-2) | 46 | 1 |
| Experimental aqueous solubility data | 47 | 1 |
| [FreeSolv](https://github.com/MobleyLab/FreeSolv) | 48 | 1 |
| [Fang et al., MDR1 efflux data](https://doi.org/10.1021/acs.jcim.3c00160) | 49 | 1 |
| NICEATM ICE, curated high-throughput screening | 51 to 52 | 2 |
| [OpenADMET ExpansionRx, challenge training set](https://huggingface.co/datasets/openadmet/openadmet-expansionrx-challenge-train-data) | 53 to 61 | 9 |
| EPA thyroxine-binding globulin screen | 62 | 1 |
| [Tox21, PubChem AID 1224845](https://pubchem.ncbi.nlm.nih.gov/bioassay/1224845) | 64 | 1 |
| Tox21 10K data file | 65 to 76 | 12 |
| ToxCast, curated activity matrix | 77 to 97 | 21 |
| Measured transporter inhibition workbook | 98 to 99 | 2 |

Output 23 uses Daood et al. S2 and keeps the identifier `deeppk:bcrp`. Outputs 98 and 99 retain identifiers referencing ISTransBase. The measured BSEP and MRP1 targets come from [Abdulhameed et al., S1](https://pmc.ncbi.nlm.nih.gov/articles/PMC10286257/) and [Daood et al., S2](https://pmc.ncbi.nlm.nih.gov/articles/PMC12587445/), respectively.

Check each dataset's own access, citation and reuse terms. The TDC software license applies to its code. Deep-PK provides [endpoint documentation](https://biosig.lab.uq.edu.au/deeppk/theory). These links credit providers and do not imply endorsement.
