All Character Based data found within Personality is stored within a custom Directory for each World Save and can be located using the following directory template: `{world folder name here}/mod_data/personality`. Within here you can find various JSON and characters folder that store various data about either character-to-player references or the edit history for all characters.

### reference.json
This file holds all the associations of players to characters for the given world based on each UUID that belongs to such.

### characterEditHistory.json
This file holds the entire Edit history for a given character after it has been created from scratch. The main `history` object will hold character objects containing an array of edit information with it being broken down as such:

* `"editorUUID"` : The UUID of the given player who edited the character
* `"dataOfEdit"` : The Data for the given edit broken down in the given format `[yyyy/mm/dd hh:mm:ss]`
* `"elementsChanges"` : Contains an array of elements that were modified which include base character info and addons

_Note: This file **does not** show what information was changed or removed from the given character!_

## Character Storage
All Characters created within a given World Save can be found in the `characters` folder within the personality mod data folder discussed above. Each character gets its own folder labeled by its UUID which was made on the initial creation with the folder containing a `info.json` and a `addons` folder which contains all information based on addons for Personality.

### info.json
This JSON file contains all the base information about a given Character and some internal values as well:

| JSON Key | Description | Value Type |
|--|--|--|
|`"isDead"`| This value just stores if a given character has died | Boolean
|`"uuid"`| The characters UUID that was generated on initial character creation | String
|`"playerUUID"`| The UUID for the given player who created the character | String
|`"name"`| The name of the given Character  | String
|`"gender"`| The Gender of the given Character | String |
|`"description"`| The Physical Description of the given character | String |
|`"biography"`| The Biography of the given Character | String |
|`"ageOffset"`| The Starting ageOffset given to characters on creation | Integer |
|`"created"`| The creation time and data represented in milliseconds | Long |
|`"totalPlaytime"`| Total amount of playtime that has been incurred by this Character | Integer |
|`"knownCharacters"`| Map containing all known Characters of the given Character | Map<String, KnownCharacter> |

### Known Character Data
The the JSON data of `"knownCharacters"` is broken down by the table below of values that can be found stored within:
| JSON Key | Description | Value Type |
|--|--|--|
|`"ownerCharacterUUID"`| The given Owner of the Known Character as a UUID | String |
|`"wrappedCharacterUUID"`| The given Wrapped Character as a UUID | String |
|`"level"`| The given info level of the Character being wrapped provided to the Owner | InfoLevel |
|`"dateOfDiscovery"`| The Date and time in which this Character was discovered | LocalDateTime |

