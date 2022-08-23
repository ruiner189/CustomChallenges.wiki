Creating a challenge is easy!

First you need to decide where you want to put the challenge.

* %APPDATA%\LocalLow\Red Nexus Games Inc\Peglin\Custom Challenges\challenges
* Bepinex Plugin folder (This will change depending on how you installed BepInEx)

When using either directory, you can put your challenges in their own folder. The file must end with a .json extension.
You can have multiple files, or a single one for all your challenges.

Now we need to include some information so that the mod knows that this file is meant for challenges
```json
{
  "challenges": [

  ]
}
```

With the taken care of, now all we have to do is add the required properties from https://github.com/ruiner189/CustomChallenges/wiki/Challenge-Properties
```json
{
  "challenges": [
    {
      "id": "oneStone",
      "name": "The Mightiest Stone",
      "author": "Ruiner",
    }
  ]
}
```

And that's it! You now have made your own challenge. But right now it's a bit bare, so let's add some different [properties](https://github.com/ruiner189/CustomChallenges/wiki/Challenge-Properties) to make it more unique.
```json
{
  "challenges": [
    {
      "id": "oneStone",
      "name": "The Mightiest Stone",
      "author": "Ruiner",
      "startingOrbs": [
        "Stoneorb-Lvl1"
      ],
      "preventNewOrbs": true,
      "preventOrbUpgrades": true,
    }
  ]
}
```

The player starts with only a single stone, and can't upgrade it. Now that's a challenge! But it's a bit hard. Let's give them some relics too.

```json
{
  "challenges": [
    {
      "id": "oneStone",
      "name": "The Mightiest Stone",
      "author": "Ruiner",
      "startingOrbs": [
        "Stoneorb-Lvl1"
      ],
      "startingRelics": [
        "BASIC_STONE_BONUS_DAMAGE",
        "BAL_ON_RELOAD",
        "INCREASE_STRENGTH_SMALL",
        "NORMAL_ATTACKS_OVERFLOW",
        "NO_DISCARD"
      ],
      "preventNewOrbs": true,
      "preventOrbUpgrades": true,
    }
  ]
}
```

There's one final thing. While the player can't get new orbs from battles, they can get orbs from scenarios and other sources. So let's remove them
```json
{
  "challenges": [
    {
      "id": "oneStone",
      "name": "The Mightiest Stone",
      "author": "Ruiner",
      "startingOrbs": [
        "Stoneorb-Lvl1"
      ],
      "startingRelics": [
        "BASIC_STONE_BONUS_DAMAGE",
        "BAL_ON_RELOAD",
        "INCREASE_STRENGTH_SMALL",
        "NORMAL_ATTACKS_OVERFLOW",
        "NO_DISCARD"
      ],
      "blacklistScenarios": [
        "BrambleTree",
        "OrbeliskMapData",
        "Thunderstorm",
        "Inferno",
        "CrowClearing",
        "OldBrickSlime",
        "MirrorRemove",
        "MysteriousAltarOffer",
        "MinecartMapData",
        "PeglinEchoScenarioMapData"
      ],
      "blacklistRelics": [
        "ADD_ORBS_AND_UPGRADE"
      ],
      "preventNewOrbs": true,
      "preventOrbUpgrades": true,
      "preventPegMinigame": true
    }
  ]
}
```

And that's it! Feel free to go to https://github.com/ruiner189/CustomChallenges/tree/main/Resources/Challenges and look at how other challenges are added in.