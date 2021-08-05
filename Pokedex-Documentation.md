# Pokedex Dcumentation

## Properties

## Methods

`ByName(string)` - Attempts to retrieve a [Pokemon](https://github.com/ratquaza/Pokedex2/wiki/Pokemon-Documentation) by its name. If the data does not exist within the registry, it will attempt to make a GET request. If PokeAPI responds with `undefined`, an `ArgumentNullException` will be thrown.