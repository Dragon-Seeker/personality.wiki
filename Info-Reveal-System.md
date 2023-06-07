# General Info
Info Reveal System is designed as a way to allow for secrecy with what information is presented to each character thru differing Levels. Currently various ways of knowing characters in which each option has various configuration options for Datapack and Server creators.

All characters by default will be seen as "Obscured" with Chat or above there heads meaning the character has no knowledge of the given character. Once they use the methods below to learn about the given character, their name will change to either "Unknown" or the character's name based on the info level given to them.

A global config value for minimum information known about a character can be set with the only needed action being the discovery of the character to begin with.

## Info Levels

| Name | Description | Default Info Given |
|--|--|--|
| None | This is generally the default for most interactions with no user input and just gives knowledge that a character has seen this person before. | N/A |
| General | This level is just basic information that can be gathered from looking at a character | Description |
| Associate | This level is a step up of trust allowing for some more personal info to be given | Gender, Age |
| Trusted | This level is nearly at the top with more emphasis on trust in the information being given | Name |
| Confidant | This is the highest level meaning that this character has been thru thick and thin allowing for even the most important info to be seen | Biography |

Note: The default Info given can be modified with a Datapack as described below. This includes information that is found within addons

## Discovery Method

This method allows any player who has a character to look at any other player and attempt to gain info about their given Character. By default, this mechanic will be the info level of `None`. Discovery won't work if the given target has anything item with the tag `personality:obscures_identity` that fits within the Helmet Slot or if the target player has a potion effect that is within the `personality:obscuring_effects`. What's more, if the player attempting to discover the other has an effect within the `personality:reveal_blinding_effects`, then they will be unable to discover them.

_Note: A key bind exists to toggle such feature on or off depending on the user's wants._

## Revealing Method

This method allows any player to tell other players within range about themselves. The amount of information that can be given completely up to the player with the ability to choose from the given Info Levels.

| Range | Distance Info |
|--|--|
| Large | Roughly a 15 block radius around the Source Player |
| Medium | Roughly a 7 block radius around the Source Player |
| Small | Roughly a 3 block radius around the Source Player |
| Direct | Whoever is the player being looked at within a 128 block range |

Note: A config option exists for both methods on the minimum info level that can be gathered from such.

# Info Reveal Data Loader
Personality includes API for registering info that can be obscured based on the Info Reveal system but a data pack system allows anyone to adjust this info to different levels depending on their wants. An example format of the given JSON is below:

```json5
{
  "associate": [ //1. The given info reveals level as the key
    "personality:name" //2. The given array of Identifiers being moved to the selected levels
    //...
  ]
  //...
}
```

Note: It may be required to adjust the load order of datapacks for this data to be applied properly.

