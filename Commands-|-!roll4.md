## Effect
Rolls initiative for __managed characters__ according to optional arguments. Providing no arguments rolls initiative for ALL __managed character__ using their configured initiative modifier.

## Possible Errors
- User does not have a config set up
- No initiative has started for the channel

## Optional Arguments
- `name` : specify a __managed character__ by name and only roll for that character.
- `roll` : specify an override for an initiative rolled outside of the chatbot.

## Examples
- `!roll4 name: "My Character" roll:15`
- `!roll4 roll:10`
- `!roll4`