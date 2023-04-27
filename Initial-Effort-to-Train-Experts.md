# Models to train
We want to start with 1B Pythia

# Domains
Let's aim for 5 experts by end of next week and just use the PILE:
https://the-eye.eu/public/AI/pile_preliminary_components/
* Python (github subset)
* Arxiv
* Stories (Books1?)
* Law (Freelaw)
* Patents (USPTO)

# Dataset details
To start, let's take one shard of the pile https://the-eye.eu/public/AI/pile/train/ just take shard1. Subsample to be similar size as the dataset above ^. And create a mixture of the dataset. 

# Hyperparameters
Layers to train: 9-13 and/or 9-16.

Learning rate: 1e-4

For the full list go [here](https://docs.google.com/spreadsheets/d/1Ao83Kot9oc4qgSbg-SE6nLAy9xgsQa9yYMDv-e3FCTY/edit?usp=sharing).


# Who is training what
@Kshitij Gupta (On SUMMIT)
* Python (github subset)
* Arxiv
* Stories (Books1?)
* Law (Freelaw)
* Patents (USPTO)

@Victor May (On 8GPU Box)
* USPTO
* Phil

