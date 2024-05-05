# Game Variables
<!--- List of utilised game variables --->

## Player Character
<!--- List of variables used by Player Character --->

| Variable Name | What it is used for | Type |
| --- | --- | --- |
| verticalAxis | Moving forwards and backwards | Float |
| horizontalAxis | Moving sideways | Float |
| mouseVertical | Turning along z axis | Float |
| mouseHorizontal | Turning along x axis | Float |
| jumpPosition | Jump starting point | Vector3 |
| jumpHeight | Used for determining max jump height | Float |
| jumpSpeed | Speed at which player jumps | Float |
| crouchHeight | Height of character when crouching | Float |
| crouchSFX | Sound played when crouching | AudioSource |
| weapon2 | Secondary weapon slot | GameObject |
| weaponSwapSFX | Sound played when swapping weapons | AudioSource |
| activeWeaponSlot | Current weapon being used | Int |
| walkSpeed | Speed of character when walking | Float |
| characterHeight | Characters normal height | Float |
| reloadDuration | How long reload takes | Float | 
| weapon1 | Primary weapon slot | GameObject |
| walkSFX | Sound played when walking | AudioSource |
| jumpSFX | Sound played when jumping | AudioSource |
| IHealth | Interface controlling health features | Interface |


| Variable Name | What it is used for | Type |
| --- | --- | --- |
| currentHealth | Objects current health value | Float |
| maxHealth | Objects max health value | Float |
| currentShield | Objects current shield value | Float |
| maxShield | Objects max shield value | Float |
| damageTime | How long it has been since the object has taken damage | Float |
| shieldPulseTime | Time of the last regenerating of shield hit points | Float |
| rechargeDelay | Time after taking damage before shield recharges begins | Float |
| rechargeInterval | Time between shield recharge pulses | Float |
| rechargeAmount| Amount recharged for shield every pulse | Float |
| deathTime | Time of health points reaching zero | Float |
| destroyDelay | Delay to destroy object after health points reach zero | Float |




---

## Enemy Character
<!--- List of variables used by the Enemy Character --->

| Variable Name | What it is used for | Type
| --- | --- | --- |


---

<!--- Links to previous page and home page of document --->

[Back](Architecture)

[Home](Home)