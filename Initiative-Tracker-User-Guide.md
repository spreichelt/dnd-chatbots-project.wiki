# General Usage
When invoking commands for the initiative tracker all invalid input that at least signals the `!roll4` intent should be received over a private message. Before using an initiative tracker you should configure your user profile using the `!roll4 config` commands. Once configured the information persists...hopefully.

# Glossary
| Term | Meaning |
|:-:|:-|
main character | refers to the initial character a user sets when first configuring.
managed characters | refers to all character the user owns/manages, including their main character

# Input Parameters
For commands that include input of the form `anything:[#]` this is a parameter that the command accepts. The `[#]` section is a placeholder for the argument you want to provide. Some examples of supplying arguments:

- `!roll4 name: SomeGuy`
- `!roll4 name:SomeGuy`
- `!roll4 name: "Some Guy With Spaces"`

Note that quotes are required for arguments that include spaces. Additionally arguments may assume a type of a value like a number, any text, text matching one of a specific set of values, etc.

# Command Alias
In the Command column of the command specification text enclosed in square brackets separated by pipes are aliases meaning that any of the words separated by a pipe are valid and mean the same thing. As an example:

`!exampleIntent [someCommand|alias|alias2]`

Would mean that all of the following invocations are equal:

- `!exampleIntent someCommand`
- `!exampleIntent alias`
- `!exampleIntent alias2`

# Commands
|Command| Effect | Notes
|:--|:--|:--|
`!roll4` | Rolls initiative for ALL users __managed characters__ |
`!roll4 name:[1] roll:[2]` | Adds the users __managed character__ matching `[1]` to initiative using `[2]` as their roll. | Arguments are optional, if no name is provided uses __main character__ if no roll is provided uses configured modifier to roll.
`!roll4 init`| Initializes a new tracker in the channel the command was invoked owned by the user who invokes it.
`!roll4 start` | Begins an initialized tracker, indicating whose turn it is. | requires you to be the owner of the tracker
`!roll4 end` | Ends the tracker. | requires you to be the owner of the tracker
`!roll4 [next\|done\|endturn]` | Progresses to the next character. | requires that you own the character whose turn it is
`!roll4 config` | Provides current configuration information for the user. | requires config
`!roll4 config name:[1] mod:[2]` | Adds a __managed character__ to the users config with name `[1]` and initiative modifier `[2]`. | If this is a new config the added character is the users __main character__
`!roll4 config edit:[1] mod:[2] name[3]` | Edits the user's managed character named `[1]` to use the values specified in `[2]` and/or `[3]`. | The mod and name arguments are optional
`!roll4 add name:[1] mod:[2] roll:[3] hidden:[4]` | Adds an unmanaged character to the initiative named `[1]` using either `[2]` to roll or `[3]` as initiative | hidden is optional, default is true meaning the character will not be seen until their first turn. Only mod OR roll (not both) are allowed.
