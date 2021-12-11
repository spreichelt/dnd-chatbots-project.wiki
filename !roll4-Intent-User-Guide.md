# `!roll4`
The intent is also interpreted as a command when an initiative tracker has been set up in the channel that this is invoked.

### Effect
Rolls initiative for __managed characters__ according to optional arguments. Providing no arguments rolls initiative for ALL __managed character__ using their configured initiative modifier.

### Optional Arguments
- `name` : specify a __managed character__ by name and only roll for that character.
- `roll` : specify an override for an initiative rolled outside of the chatbot.

### Possible Errors
- User does not have a config set up
- No initiative has started for the channel

### Examples
- `!roll4 name: "My Character" roll:15`
- `!roll4 roll:10`
- `!roll4`


# `init`
Used to initializes a tracker in a channel.

### Effect
Initializes a tracker in the channel that it is invoked. The user invoking this command becomes the __owner__ of the tracker.

### Possible Errors
- An initiative tracker already exists in the channel

### Examples:
- `!roll4 init`


# `next`
Used to progress initiative, ending the current characters turn.

### Aliases
`done` `endturn` `endmyturn`

### Effect
Ends the current characters turn.

### Possible Errors
- An initiative tracker does not exist in the channel
- The user invoking command does not own the character whose turn it currently is
- Initiative has not started for the tracker in channel

### Examples:
- `!roll4 next`
- `!roll4 endturn`

# `config`
Used to access, add, edit, etc user configuration information. Note that edits made to a configuration do not impact existing initiatives.

### Effect
With no optional arguments the `config` command displays information about the user's configuration. With optional arguments allows the user to create, add to, or edit information in their configuration.

### Optional Arguments
- `name` : Specify a name to use for a configured character
- `mod` : Specify the initiative modifier to use for a configured character
- `edit` : Indicate an existing character name to edit (replacing with values specified in other optional arguments)

### Possible Errors
- Argument passed to `edit` does not match a _managed character_ name for the user
- Argument passed to only `name` can not create a new __managed character__ without a `mod` and no character to `edit` specified
- Argument passed to only `mod` can not create a new __managed character__ without a `name` and no character to `edit` specified

### Examples
- `!roll4 config` Information sent over private message for current config
- `!roll4 config name:MyCharacter mod:5` MyCharacter with initiative modifier 5 added to __managed character__ collection.
- `!roll4 config edit:MyCharacter name:"My Character"` Character named MyCharacter now called My Character
- `!roll4 config edit:"My Character" name:"My Character 2" mod:3` Character named My Character now called My Character 2 and initiative modifier set to 3.
- `!roll4 config edit:"My Character 2" mod:1` Character named My Character 2 has initiative modifier set to 3.

# `add`
Used to add an un-managed character to initiative order. Used primarily by the DM.

### Effect
Adds a character to the initiative order according to optional arguments.

### Required Arguments
- `name` : The name to use for the character
- `mod` OR `roll` : Only one can be specified, and one is required. Use `roll` to specify a rolled initiative outside of bot use `mod` to have to bot roll 1d20 + mod argument.

### Optional Arguments
- `hidden` : Specify true/false (defaults to true). Characters added with hidden=true do not display in the initiative order until their first turn. Confirmation of the hidden characters roll and name are sent via private message to the user invoking this command.

### Possible Errors
- Required arguments not passed
- Character with provided name already exists, not if a configured character rolls initiative AFTER a character added in this way their character takes priority and deletes the un-managed character from the initiative.

### Examples
- `!roll4 add name:Kobolds-A mod:3` Adds a character named Kobolds-A to the initiative tracker without displaying them.
- `!roll4 add name:SomeAllyOfPlayers mod:3 hidden:false` Adds a character named SomeAllyOfPlayers to the initiative tracker, displaying them immediatly.