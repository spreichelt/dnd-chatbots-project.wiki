# Welcome to the dnd-chatbots-project wiki!

The chatbot described in this wiki are implemented in C# using Discord.net. More information about how (in general) the bot works can be found in that libraries documents.

## Intents
The chatbot supports multiple "intents." An "intent" is a logical grouping of functionality that is signaled by invoking the bot: `!intent`. The intents current in development are:

- `!roll4` An initiative tracker / combat management tool
- `!npc` An npc random generator including name, race, gender, job, and some personality quirks
- `!tavern` A random tavern generator including the tavern name and 3 npcs that operate the tavern.

## Commands
Commands exist to augment an intent. A command is a single string that must occur directly after an intent e.g. `!intent command`

## Parameters / Arguments
A parameter is a placeholder for an argument, and an argument is variable information that a user passes into a command. A parameter is always a named entity that is linked to an argument when invoked, as an example:

`!intent command param:text`

is saying that the command expects a parameter called param and we are passing the string "text" to that parameter. Parameters may require specific types (e.g. a positive integer, a decimal value, true/false, etc) that will be described in this wiki for the specific parameter. Parameters by default accept only one argument, the next word encountered. If you need to pass text with spaces as an argument it must be encased in quotes, e.g. `!intent command param:"some argument with spaces"`.

# FAQ

## How do I report a bug?
If you find a bug feel free to [create an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/creating-an-issue) in this repository. Please include enough information to reproduce the bug.

## I am an ideas guy, how can I bless you with feature suggestions?
If you would like to request a feature [create an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/creating-an-issue) in this repository describing the desired feature, why it should be done, and how much money I can expect from you to implement it.

## Where is the code?
Code for this bot is not current open source. The bot includes some data that WoTC would consider proprietary. Until I can generate names, encounters, loot, etc. in a way that WoTC would not sue about the code will remain private. If a day ever comes that I would not be sued about it I will still probably keep the code private.

## Can I contribute to the bot?
Not currently actively seeking contributions to this project. 
