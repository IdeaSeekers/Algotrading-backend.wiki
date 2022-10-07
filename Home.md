# Welcome to the Algotrading project wiki!
## Contents
* [Basic terminology](https://github.com/IdeaSeekers/Algotrading-backend/wiki/Basic-terminology)
* [High level architecture](https://github.com/IdeaSeekers/Algotrading-backend/wiki/High-level-architecutre)

## What is it about?
This project is a service that provides access to certain "agents" who will do all the dirty work on the stock for you. All you have to do is choose a strategy, set the parameters, launch the executor and wait for your pockets to be filled with gold and diamonds.

And now more seriously. This project allows you to automate the process of trading on the stock exchange. This is done, as mentioned above, with the help of predefined strategies that can be configured through hyperparameters. Instantiating a strategy creates a "bot" that will follow this strategy and either make a profit or spend money without profit. *C'est la vie*.

The bot will also provide information about its actions and successes or failures so that you, as a user, have the opportunity to understand whether it is worth terminating it.

Naturally, it is implied that you can have a lot of bots, but be careful! We are responsible for those who have been tamed.