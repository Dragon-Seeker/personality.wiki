## Personality Commands Section
| Command | Description | Mod | Admin |
|-|-|:-:|:-:|
| /p reveal \<small\|medium\|large\|range\> \<range> \<info_level> | Command allows for revealing information about a character rather than using the GUI version by selecting your target(Range or Direct Player) and what info level you want to reveal | N/A | N/A |
| /p reveal \<players> \<info_level> | Command works the same as the above mentioned but now with per player targetting  | ✔️ | ✔️ |
| /p screen view \<self\|player\|character_uuid> | Command will attempt to open the Chararacter View Screen for personality on the person you ran it inwhich such will show the targetted character | ✔️ | ✔️ |
| /p screen edit \<self\|player\|character_uuid> | Command will attempt to open the Chararacter Edit Screen for personality on the person you ran it inwhich such will show the targetted character | ❌ | ✔️ |
| /p screen creation \<self\|target_player> | Command will attempt to open the Character Creation Screen for personality on the person you ran it or the targetted player | ❌ | ✔️ |

## Character Manager Commands Section
| Command | Description | Mod | Admin |
|-|-|:-:|:-:|
| /cm list-all | Command Lists all the characters found within the Registry | ✔️ | ✔️ |
| /cm create \<name> \<gender> \<description> \<biography> \<age> | Command for making a given character with certain character values and default addons | ❌ | ✔️ |
| /cm associate <character_uuid> <player> | Command used to associate a given character thru there UUID to a given player active on the server | ✔️ | ✔️ |
| /cm disassociate \<player\|character_uuid> | Command used to disassociate either a character or player from its corresponding pair. | ✔️ | ✔️ |
| /cm get \<self\|player\|uuid> \<player\|character_uuid> | Command used to look at a selected players character or a character based on its UUID | ✔️* | ✔️* |
| /cm set \<self\|player\|uuid> \<player\|character_uuid> \<name\|gender\|description\|biography\|age> | Command used to edit certain base character properties based on the  player's character or a character based on its UUID | ❌ | ✔️ |
| /cm kill \<player\|character_uuid> | Commands will kill a targeted character and disassociate such from the linked player | ❌ | ✔️ |
| /cm revive \<character_uuid> | Commands will revive a targeted character after they have died | ❌ | ✔️ |
| /cm delete \<character_uuid> | Command will permanently remove the targeted character from the character reference registry and will be deleted from the server forever | ❌ | ✔️ |
| /cm known list | Command lists all the given known characters for the client using the command | N/A | N/A |
| /cm known add \<info_level> \<player\|character_uuid> \<player\|character_uuid> | Command adds a given character either via the player link to their character or a character uuid to another characters known character list at the selected info level | ❌ | ✔️ |
| /cm known remove \<player\|character_uuid> \<player\|character_uuid> | Command removes a given character either via the player link to their character or a character uuid to another characters known character list | ❌ | ✔️ |

