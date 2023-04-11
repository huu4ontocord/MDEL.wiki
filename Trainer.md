# Requirements
1. The training will be done with MLM loss
1. The base model is GPT-Neo or Pythia
1. All GPT-Neo sizes should be supported, up to 20.
1. The user will be able to specify which transformer block to train, leaving the rest frozen
1. The user will be able to upload the trained model to HF hub

# Questions
1.  Are we going to train a base model from scratch?
1.  Which framework are we going to use for training?
1.  On which compute provider are we going to train and does it have special requirements?
1.  What data size are we going to train on?

# Compute Providers
There are 4 providers that are relevant to us
* [SUMMIT](https://www.doeleadershipcomputing.org/)
* LUMI
* Jean Zay
* Riken 
