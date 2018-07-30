#PC-Prep-Kit: ChatBot

##About

*PC-Prep-Kit* is a web app that aims to teach **Peace Corps** volunteers Malaria Prevention techniques before they
go for remote missions. App has many interactive games to ensure that. It was realised that a ChatBot which would answer
Malaria related queries would be further fulfilling the purpose.

##Bot Domain

Bot would be context specific. In our case it would be *everything related to Malaria*. We may not care about questions
other than malaria. 

## Setting up Local Environment

##Requirements

 - Python 2 or 3 (Recommended Python3, as support for 2 would stop eventually)
 - Tensorflow, Version >= 1.7 and < 1.9 (Project uses 1.8)
 - [Rasa Core](http://rasa.com/docs/core/)
 - [Rasa_NLU](http://rasa.com/docs/nlu/)
 
##Recommended Installation Pathway

 - Install [Anaconda](https://conda.io/docs/user-guide/install/index.html)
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
    We require this file,`total_word_feature_extractor.dat`. Save it somewhere and make a note of it's path.
    

##Getting Started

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
  |`make train-dialogue-default`|Trains the Dialogue model using default configuration.|
 |`make describe`|Exports the current design to the */graph.png* to help visualise the current design.| 
 |`make learn`|Starts the Reinforcement Learning mode.|
 |`make server`|Starts serving the API on port 5005.|
  
 
 
 
 
 
  
 
 
