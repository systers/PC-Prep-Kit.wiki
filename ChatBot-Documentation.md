## About

*PC-Prep-Kit* is a web app that aims to teach **Peace Corps** volunteers Malaria Prevention techniques before they
go for remote missions. App has many interactive games to ensure that. It was realised that a ChatBot which would answer
Malaria-related queries would be further fulfilling the purpose.

## Bot Domain

The bot would be context specific. In our case, it would be *everything related to Malaria*. We may not care about questions
other than malaria. 

## Setting up Local Environment

### Requirements

 - Python 2 or 3 (Recommended Python3, as support for 2 would stop eventually)
 - Tensorflow, Version >= 1.7 and < 1.9 (Project uses 1.8)
 - [Rasa Core](http://rasa.com/docs/core/)
 - [Rasa_NLU](http://rasa.com/docs/nlu/)
 
### Recommended Installation Pathway

 - Install [Anaconda](https://conda.io/docs/user-guide/install/index.html).
 - Install Tensorflow
    `conda install tensorflow==1.8`
 - Install Pip
    `conda install pip`
 - Install Rasa_Core
    `pip install rasa_core`
 - Install Rasa_NLU
    `pip install rasa_nlu`
 - Install Tensorflow Embedding layer for intent classification.
 
    `pip install rasa_nlu[tensorflow]`
 - Install MNITIE backend for entity extraction.
 
    `pip install git+https://github.com/mit-nlp/MITIE.git`
    
    `pip install rasa_nlu[mitie]`
 - Download the MITIE models from [here](https://github.com/mit-nlp/MITIE/releases/download/v0.4/MITIE-models-v0.2.tar.bz2).
    We require this file,`total_word_feature_extractor.dat`. Save it somewhere and make a note of its path.
    

## Getting Started

 - Fork [PC-Prep-Kit](https://github.com/systers/PC-Prep-Kit) repository and clone it locally.
 - Go to the directory, */ChatBot/* and copy the above downloaded file, i.e `total_word_feature_extractor.dat` here.
 - Open the terminal here, i.e. in */ChatBot/* and you can type `make run`. It will open the bot in the terminal. 
 And, that's it. You can now start interacting with it.
 
 To ease out the development process, we have a **MakeFile** in place that maps *Make* commands to *Python* commands. 
 
 
 List of available commands:
 
 | Command | Description |
 | ------- | ------------|
 | `make run`   | Launches bot in the terminal. Only text *Input/Output* supported.       |
 |`make train-nlu`| Trains the NLP model using the backend installed above. Uses dialogues stored in *data/nlu_data/* directory.|
 |`make train-dialogue`|Trains the Dialogue model using custom functions created in */bot.py/*|
  |`make train-dialogue-default`|Trains the Dialogue model using the default configuration.|
 |`make describe`|Exports the current design to the */graph.png* to help visualise the current design.| 
 |`make learn`|Starts the Reinforcement Learning mode.|
 |`make server`|Starts serving the API on port 5005.|
  
 ## Working
 The framework is based on this research [paper](https://arxiv.org/pdf/1712.05181.pdf).
 
 Broadly, we have two components.
 ### Rasa_NLU
 
 A framework to apply Natural Language Processing on the users' dialogues. The user can say a particular thing in many different ways.
 We'll end up responding in the same way or taking the same action. Example,
 
 > how do I prevent malaria
 
 > any way of preventing malaria?

So, to find the ***Intent*** of what the user is saying, we are using **Rasa_NLU**. **Intent classification** is not the alone aim here, we also want to extract
information based on what the user is saying. Example

> I am 18 years old.

I should be able to extract **18** from the statement in order to respond to query better. This is called **Entity Extraction**. 

We are not doing this whole thing i.e Intent classification, Entity Extraction etc. in one go! Rather, we have a processing pipeline for that. That is, all these
things happen step by step. The output of one component becomes the input of other and so on. We are free to choose all the components of our choice.
All components have been listed in */nlu_model_config.yml*. In simple terms, this act as the config file for the command `make train-nlu`.

Current pipeline is like this,
```yaml
language: "en"

pipeline:
- name: "nlp_mitie"
  model: "total_word_feature_extractor.dat"
- name: "tokenizer_mitie"
- name: "ner_mitie"
- name: "ner_synonyms"
- name: "intent_entity_featurizer_regex"
- name: "intent_featurizer_count_vectors"
- name: "intent_classifier_tensorflow_embedding"
```
For entity extraction, out of options from MITIE, crfsuite, spaCy and duckling. MNITIE worked best for our case. It performed well in extracting intent from
dialogues that were not used for training.

For intent classification, Tensorflow embedding performed very well. Other alternatives like spaCy were giving the classification accuracy of 80% or below even for the exact training examples. This was not the case with Tensorflow embedding. 

Also, MITIE may be used for intent classification. But training becomes very slow while using it.

Other options may also be tried. They are listed [here](https://rasa.com/docs/nlu/pipeline/).

### Rasa_Core

In progress.


 
 
 
 
  
 
 
