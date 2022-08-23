## Required Properties
| Property| Type | Description |
| --- | ---- | ----------- |
| id | String | ID used for tracking this challenge |
| name | String | Display name for challenge |

##  Information Properties
| Property | Type | Description |
| --- | ---- | ----------- |
| description | String | Short description for this challenge |
| author | String | Who created this challenge |

## Perquisite Properties
| Property| Type | Description |
| --- | ---- | ----------- |
| requiredMods | String Array | Mods required for this challenge to work. Use the GUID of the mod |
| requiredChallenges | String Array | Challenges required for this challenge to be revealed. Use ID of the other challenges |

## Blacklist/Whitelist Properties
Whitelist Keys will always take priority. If you have both, only the whitelist ones will be used
| Property | Type | Description |
| --- | ---- | ----------- |
| blacklistOrbs | String Array | What orbs are not allowed to be given as a battle reward. Does not affect Scenarios. See [Orb Internal Names](https://github.com/ruiner189/CustomChallenges/wiki/Orb-Internal-Names#internal-names) for list of valid names
| whitelistOrbs | String Array | What orbs are allowed to be given as a battle reward. Removes all others. Does not affect Scenarios. See [Orb Internal Names](https://github.com/ruiner189/CustomChallenges/wiki/Orb-Internal-Names#internal-names) for list of valid names
| blacklistRelics | String Array | What relics are not allowed to be given as a battle reward. Does not affect Scenarios. See [Relic Effect Names](https://github.com/ruiner189/CustomChallenges/wiki/Relic-Interal-Names#relic-effect-name) for list of valid names
| whitelistRelics | String Array | What relics are allowed to be given as a battle reward. Removes all others. Does not affect Scenarios. See [Relic Effect Names](https://github.com/ruiner189/CustomChallenges/wiki/Relic-Interal-Names#relic-effect-name) for list of valid names
| blacklistScenarios | String Array | What Scenarios are not allowed to occur. See [Forest Scenarios](https://github.com/ruiner189/CustomChallenges/wiki/Forest-Internal-Names#forest-scenarios), [Castle Scenarios](https://github.com/ruiner189/CustomChallenges/wiki/Castle-Internal-Names#castle-scenarios), and [Mine Scenarios](https://github.com/ruiner189/CustomChallenges/wiki/Mines-Internal-Names#mines-scenarios) for list of valid names
| whitelistScenarios | String Array | What Scenarios are allowed to occur. Removes all others. See [Forest Scenarios](https://github.com/ruiner189/CustomChallenges/wiki/Forest-Internal-Names#forest-scenarios), [Castle Scenarios](https://github.com/ruiner189/CustomChallenges/wiki/Castle-Internal-Names#castle-scenarios), and [Mine Scenarios](https://github.com/ruiner189/CustomChallenges/wiki/Mines-Internal-Names#mines-scenarios) for list of valid names
| blacklistBattles | String Array | What Battles are not allowed to occur. See [Forest Battles](https://github.com/ruiner189/CustomChallenges/wiki/Forest-Internal-Names#forest-easy-battles), [Castle Battles](https://github.com/ruiner189/CustomChallenges/wiki/Castle-Internal-Names#castle-easy-battles), and [Mine Battles](https://github.com/ruiner189/CustomChallenges/wiki/Mines-Internal-Names#mines-easy-battles) for list of valid names
| whitelistBattles | String Array | What Battles are allowed to occur. Removes all others. See [Forest Battles](https://github.com/ruiner189/CustomChallenges/wiki/Forest-Internal-Names#forest-easy-battles), [Castle Battles](https://github.com/ruiner189/CustomChallenges/wiki/Castle-Internal-Names#castle-easy-battles), and [Mine Battles](https://github.com/ruiner189/CustomChallenges/wiki/Mines-Internal-Names#mines-easy-battles) for list of valid names
| blacklistEliteBattles | String Array | What Elite Battles are not allowed to occur. See [Forest Elite Battles](https://github.com/ruiner189/CustomChallenges/wiki/Forest-Internal-Names#forest-elite-battles), [Castle Elite Battles](https://github.com/ruiner189/CustomChallenges/wiki/Castle-Internal-Names#castle-elite-battles), and [Mine Elite Battles](https://github.com/ruiner189/CustomChallenges/wiki/Mines-Internal-Names#mines-elite-battles) for list of valid names
| whitelistEliteBattles | String Array | What Elite Battles are allowed to occur. Removes all others. See [Forest Elite Battles](https://github.com/ruiner189/CustomChallenges/wiki/Forest-Internal-Names#forest-elite-battles), [Castle Elite Battles](https://github.com/ruiner189/CustomChallenges/wiki/Castle-Internal-Names#castle-elite-battles), and [Mine Elite Battles](https://github.com/ruiner189/CustomChallenges/wiki/Mines-Internal-Names#mines-elite-battles) for list of valid names

## Starting Properties
| Property | Type | Description |
| --- | ---- | ----------- |
| startingOrbs | String Array | What orbs the player starts with. Use [Orb Prefab Names](https://github.com/ruiner189/CustomChallenges/wiki/Orb-Internal-Names#prefab-names) for list of valid names |
| startingRelics | String Array | What relic the player starts with. Use [Relic Effect Names](https://github.com/ruiner189/CustomChallenges/wiki/Relic-Interal-Names#relic-effect-name) for list of valid names |
| startingAct | Integer | What act the player starts on. Valid Entries: 1 2 3 |
| startingRefreshes | Integer | How many refreshes the board starts with |
| startingCrits | Integer | How many crits the board starts with |
| skipStartingRelic | Boolean | Setting to true will skip the starting relic |
| maxHealth | Integer | Max Health the player starts with |
| enemyHealthMultiplier | Float | How much the enemy health should increase/decrease. |

## Win Condition Properties
Please go to https://github.com/ruiner189/CustomChallenges/wiki/Win-Condition-Example for setup
| Property | Type | Description |
| --- | ---- | ----------- |
| remainingPegs | Integer | If the remaining pegs is equal or less than this value, the player automatically wins. Does not count bombs and durable pegs |
| battleTimeLimit | Integer | Value is in seconds. How long the player has per battle. If the timer reaches 0, the player dies. |
| globalTimeLimit | Integer | Value is in seconds. How long the player has for ALL battles. If the timer reaches 0, the player dies. |

## Special Properties
### Damage
| Property | Type | Description |
| --- | ---- | ----------- |
| permanentDamage | Boolean | Setting to true will make the player lose max health when damaged |
| immuneScenarioDamage | Boolean | Setting to true will make all scenario damage do 0 damage |
| riggedBombSelfDamage | Integer | How much self-damage rigged bombs do to the player |

### Rewards
| Property | Type | Description |
| --- | ---- | ----------- |
| preventNewOrbs | Boolean | Setting to true will make it so  the player no longer gets orbs as a battle reward. Does not affect scenarios |
| preventOrbUpgrades | Boolean | Setting to true will make it so the player no longer gets an upgrade option as a battle reward. Does not affect scenarios |
| preventPegMinigame | Boolean | Setting to true will remove all peg pachinko minigames from event spaces |

### Prediction
| Property | Type | Description |
| --- | ---- | ----------- |
| predictionBounces | Integer | How many prediction bounces are used |

### Map
| Property | Type | Description |
| --- | ---- | ----------- |
| battleToEliteConversionChance | Float | Between 0.0 and 1.0. Converts regular battles to elite battles. Does not affect the first three spaces |

### Battle Mechanics
| Property | Type | Description |
| --- | ---- | ----------- |
| enrageThreshold | Integer | Minimum amount of damage the player needs to deal to an enemy. If met, increases the enemy damage |
| enrageAmount | Integer | Amount of damage to increase the enemy when enrageThreshold is met |

## Cruciball Properties
| Property | Type | Description |
| --- | ---- | ----------- |
| allowCruciball | bool | Allows the player to continue the challenge with cruciball levels. Cruciball Levels are challenge dependant. |
