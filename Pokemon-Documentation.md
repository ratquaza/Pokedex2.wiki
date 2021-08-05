# Pokemon Dcumentation

## Properties

`Name` - Display name of the Pokemon (e.g. "Mr. Mime").

`IsDefault` - Whether the Pokemon is the default form for the species.

`IsBaby` - Whether the Pokemon is a baby or not.

`Arctype` - The '[Arctype](https://github.com/ratquaza/Pokedex2/wiki/Arctype-Enum)' of the Pokemon.

`Types[]` - The Pokemon's typing. If it is monotype, both values are the same.

`ID` - The Pokemon's Pokedex ID.

`Generation` - The Pokemon's originating Generation.

`FrontDefault` - URL to the Pokemon's front-facing sprite.

`FrontShiny` - URL to the Pokemon's front-facing shiny sprite.

## Methods

`GetForms()` - Returns a `KeyValuePair<string, Pokemon>[]` that holds all the Pokemon's forms by name. Returns an empty array on Pokemon with no forms, or Pokemon that are not the default form.

`GetForm(string)` - Returns a `Pokemon` by the form name, if it exists. 