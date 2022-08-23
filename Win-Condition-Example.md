Win conditions (or lose conditions depending on the context) are extra ways for the player to progress. These keys are required to go into a seperate json object with the key `winConditions`

**Example From Mod**
```json
{
  "id": "timeAttackIII",
  "name": "Time Trial III",
  "description": "You Have 2 minutes per battle and a total of 20 minutes for all battles. Only the speediest can complete this challenge",
  "author": "Ruiner",
  "requiredChallenges": [
    "timeAttackI",
    "timeAttackII"
  ],
  "winConditions": {
    "globalTimeLimit": 1200,
    "battleTimeLimit": 120
  }
}
```