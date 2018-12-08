Pokemon League Participation Manager REST API
=============================================

Introduction
------------

The Pokemon League Participation API is a HTTP-based RESTfull API. At the moment
it is provided as a demo API for the entity PokemonSpecies only. There is no
authorization implemented.

 

Usage 
------

The API runs at context `/pa165/rest/`. The PokemonSpecies entity uses a prefix
`pokemonSpecies`.

You can install the application using following commands (you must have *Git*
and *Maven* installed on your machine):

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
git clone https://github.com/rozsa117/PA165-Pokemon-league-participation-manager.git
cd PA165-Pokemon-league-participation-manager 
mvn clean install
cd pokemon-rest
mvn cargo:run
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

By default the REST API starts at `http://localhost:8080`

You can test the API using *Curl* by following command:

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
curl -i -X GET http://localhost:8080/pa165/rest/
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

You will get the list of available URIs (at the moment only *PokemonSpecies*):

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{"pokemon_species_uri":"/pokemonSpecies"}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Using following command you can get the root action **getPokemonSpecies**:

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
curl -i -X GET http://localhost:8080/pa165/rest/pokemonSpecies
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 

Please note that lower stated examples do not work in Windows shell. To use the
commands in Windows you have to substitute single quotes (`'`) with double
quotes (`"`) and double quotes (`"`) with escaped double quotes (`\"`).

 

Actions
-------

### getPokemonSpecies

Returns all Pokemon Species

**HTTP-method**: GET

**URI suffix**: none

**Parameters**: none

**Example call**:

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
curl -i -X GET http://localhost:8080/pa165/rest/pokemonSpecies
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

### findPokemonSpeciesById

returns Pokemon Species with the given id.

**HTTP-method**: GET

**URI suffix**: /{id}

**Parameters**:

-   *id* Id of the Pokemon Species.

**Example call**:

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
curl -i -X GET http://localhost:8080/pa165/rest/pokemonSpecies/1
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 

### createPokemonSpecies

Creates a new PokemonSpecies

**HTTP-method**: POST

**URI suffix**: none

**Parameters**:

-   *speciesName* Pokemon Species name

-   *primaryType* Pokemon Species primary type

-   *secondaryType* Pokemon Species secondary type

-   *evolvesFrom* Evolution predecessor

**Example call**:

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
curl -X POST -i -H "Content-Type: application/json" --data '{"speciesName":"Charmander","primaryType":"FIRE","secondaryType":"DRAGON","preevolutionId":null}' http://localhost:8080/pa165/rest/pokemonSpecies/create
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 

### removePokemonSpecies

removes selected Pokemon Species by Id

**HTTP-method**: DELETE

**URI suffix**: /{id}

**Parameters**:

-   *id* Id of the Pokemon Species to be deleted

**Example call**:

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
curl -i -X -DELETE http://localhost:8080/pa165/rest/pokemonSpecies/4
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 

### getAllEvolutionsOfPokemonSpecies

returns all evolutions of selected Pokemon Species by Id

**HTTP-method**: GET

**URI suffix**: /{id}/allEvolutions

**Parameters**:

-   *id* Id of the Pokemon Species to be deleted

**Example call**:

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
curl -i -X GET http://localhost:8080/pa165/rest/pokemonSpecies/1/allEvolutions
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 

### changePreevolution

changes evolvesFrom of selected Pokemon Species

**HTTP-method**: POST

**URI suffix**: /changePreevolution

**Parameters**:

-   *speciesId* changed Pokemon Species Id

-   *preevolutionId* Id of the new Preevolution Pokemon Species

**Example call**:

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
curl -X POST -i -H "Content-Type: application/json" --data '{"speciesId":"4","preevolutionId":"3"}' http://localhost:8080/pa165/rest/pokemonSpecies/changePreevolution
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 

### changeTyping

changes primary and secondary typesof selected Pokemon Species

**HTTP-method**: POST

**URI suffix**: /changeTyping

**Parameters**:

-   *speciesId* changed Pokemon Species Id

-   *primaryType* new primary type

-   *secondaryType* new secondary type

**Example call**:

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
curl -X POST -i -H "Content-Type: application/json" --data '{"speciesId":"4","primaryType":"FIRE","secondaryType":"DRAGON"}' http://localhost:8080/pa165/rest/pokemonSpecies/changeTyping
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
