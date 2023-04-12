# Requirements
1. The training will be done with MLM loss
1. The base model is GPT-NeoX or Pythia (both have the same architecture)
1. A model size of up to 20b params is to be supported
1. The user will be able to specify which transformer block to train, leaving the rest frozen
1. The user will be able to upload the trained model to HF hub

# Questions
1.  Is the trainer for internal use only or also for the end-user?
1.  Are we going to train a base model from scratch?
1.  Which framework are we going to use for training?
1.  On which compute provider are we going to train and does it have special requirements?
1.  What data size are we going to train on?

# Compute Providers
## [SUMMIT](https://www.doeleadershipcomputing.org/)
EleutherAI + MILA + LAION and a Japanese lab (What's their name?) were the people who got the SUMMIT/INCITE compute grant.

There is a DeeperSpeed [version](https://github.com/EleutherAI/DeeperSpeed/tree/v2.0-summit) that can be used to train on SUMMIT.

There is an effort to train LLAMA 1.5b on SUMMIT and we would like to train a few MDEL experts based on this model to test on SUMMIT.
## LUMI
There is a BigScience fork of Megatron that can be used to train on LUMI, which can be found [here](https://github.com/TurkuNLP/Megatron-DeepSpeed).

Unlike the other providers, this one is AMD based.

## Jean Zay
This is a supercomputer that was used to train the BLOOM model. There are some details on [this](https://huggingface.co/blog/bloom-megatron-deepspeed) Huggingface blog post.

## JUWELS
We can get a few GPU thousands hours there.

## Riken 
There is a big CPU cluster and a smaller GPU cluster.