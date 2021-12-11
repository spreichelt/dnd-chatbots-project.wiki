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
|<span style="display: inline-block; width:500px">Command</span>| Effect |
|---|:--|
`!roll4` | Rolls initiative for ALL users __managed characters__
`!roll4 name:[1]` | Rolls initiative for a users __managed character__ matching `[1]`
`!roll4 roll:[1]` | Adds the users configured __main character__ to initiative using `[1]` as their roll.
`!roll4 name:[1] roll:[2]` | Adds the users __managed character__ matching `[1]` to initiative using `[2]` as their roll.
`!roll4 init`| Initializes a new tracker in the channel the command was invoked owned by the user who invokes it.
`!roll4 start` | Begins an initialized tracker, indicating whose turn it is.
`!roll4 end` | Ends the tracker.
`!roll4 [next\|done\|endturn]` | Progresses to the next character.
`!roll4 config` | Provides current configuration information for the user.
`!roll4 config name:[1] mod:[2]` | Adds a __managed character__ to the users config with name `[1]` and initiative modifier `[2]`. If this is a new config the added character is the users __main character__
`!roll4 config edit:[1] name:[2]` | Edits the user's managed character named `[1]` to use the name specified in `[2]`. <br> NOTE: Can be combined with `mod:`
`!roll4 config edit:[1] mod:[2]` | Edits the user's managed character named `[1]` to use the initiative modifier specified in `[2]`. <br> NOTE: Can be combined with `name:`
