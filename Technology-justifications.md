# Create your own MOT-Bot in a docker-container

To create a docker-based MOT follow the following steps:
[Setting up MOT in docker](https://github.com/NoWo2000/MOT-Multi-Functional-Bot#how-to-start-your-own-mot-bot)

# Why a wiki and not write all the content in the README?

In principle, GitHub offers two ways of documenting, either with the help of a README or with the GitHub-integrated wiki. We have chosen the wiki because it allows us to use lexicographical order and content can be found more easily.

To improve usability for the user, and their experience when working with this repository, what has been implemented in this repo is defined within certain topics separated by headings.

# Description of the tools and justification of their use.

## Technology Flexibility

The project started and finished in the programming language python. In the development, the topic "outside developers contributing their own game" came up. In which case, the developer has to know how to code in python to add his own game.
Because we want to support many programming languages, the concept of microservices was considered. In the further course of the project, the architecture of python can be extended to microservices in order to offer developers an easy way to add their own games.

## Python

We decided to use Python for the development of this project, because there is a large community and a very extensive set of functions and libraries available in python for the development of a Telegram bot.

## Scaling of the bot

At the moment, the bot is not multiprocessed, which means that performance suffers when there are 20 players in parallel. In the future, one could try to design the code in such a way that it is multiprocessed, so that several CPU cores with several threats could be used, which would increase usability. [(Multiprocessing Issue)](https://github.com/NoWo2000/MOT-Multi-Functional-Bot/issues/53)

## Python Package

We decided to publish our own package. Including all our 4 games, because we wanted to open the opportunity for everyone to include our games into their own bot. With the package it is possible for everyone to include our games into their bot. For any further information visit the [Package site](https://test.pypi.org/project/MOT-Bot-Games/) or our [games folder](https://github.com/MOT-Multi-Functional-Bot/MOT-Multi-Functional-Bot/tree/main/games).
