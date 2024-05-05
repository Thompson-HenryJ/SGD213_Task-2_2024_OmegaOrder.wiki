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
| activeWeaponSlot | Current weapon being used | Integer |
| walkSpeed | Speed of character when walking | Float |
| characterHeight | Characters normal height | Float |
| reloadDuration | How long reload takes | Float | 
| weapon1 | Primary weapon slot | GameObject |
| walkSFX | Sound played when walking | AudioSource |
| jumpSFX | Sound played when jumping | AudioSource |
| IHealth | Interface controlling health features | Interface |

---

## IHealth interface
<!--- List of variables used by IHealth --->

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

## Pickups
<!--- List of variables used by pickups --->

| Variable Name | What it is used for | Type |
| --- | --- | --- |
| respawnSFX | Sound for the pickup respawning | AudioSource |
| respawn | Value to determine respawn has been used | Boolean |
| respawnDelay | Time delay before respawning pickup | Float |
| pickupSFX | Sound effect to be played when item is picked up | AudioSource |
| healAmount | Value to determine how much an object is healed by | Float |
| ammoAmount | Value to determine how much ammo an object is given | Float |
| weapon | Item utilised for picking up a new gun | GameObject |
| collectionEnabled | Used to determine if weapon has been picked up | Boolean |
| pickupType | Used to determine what pickup is spawned | GameObject |
| spawnOnStart | Used if an object is set to spawn when play begins | Boolean |
| respawn | Used to determine if a pickup has respawned | Boolean |
| respawnCD | Count down to when the object can respawn after collection | Float |
| lastSpawnTime | When the object was last spawned into the world | Float |

---

## Projectile 
<!--- List of variables used by projectiles --->

| Variable Name | What it is used for | Type |
| --- | --- | --- |
| speed | Speed of the projectile | Float |
| damageRadius | Radius that damage is dealt | Float |
| damageAmount | Amount of damage dealt | Float | 
| hitSFX | Sound played when an object is hit | AudioSource |
| explosionTimer | Length of time before detonation for grenade | Float |

---

## Weapon
<!--- List of variables used by the weapon classes --->

| Variable Name | What it is used for | Type | 
| --- | --- | --- |
| weaponName | Name of the weapon | String |
| shotTime | Time since last bullet was shot | Float |
| fireDelay | Time for delay between shooting | Float 
| noAmmoSFX | Sound played when trigger is pulled when player has no ammo | AudioSource |
| shootSFX | Sound played when weapon is fired | AudioSource |
| reloadSFX | Sound played when weapon is reloaded | AudioSource |
| currentAmmo | Current ammo count on character | Integer |
| maxAmmo | Max ammo count for character | Integer |
| currentClip | Current ammo count in weapon | Integer |
| maxClip | Max ammo count for weapon | Integer |
| projectile | Bullet being fired | GameObject |

---

## Enemy Character
<!--- List of variables used by the Enemy Character --->

| Variable Name | What it is used for | Type |
| --- | --- | --- |
| walkSpeed | Speed of character when walking | Float |
| characterHeight | Characters normal height | Float |
| reloadDuration | How long reload takes | Float | 
| weapon1 | Primary weapon slot | GameObject |
| walkSFX | Sound played when walking | AudioSource |
| jumpSFX | Sound played when jumping | AudioSource |
| IHealth | Interface controlling health features | Interface |
| playerRef| Reference to player character | GameObject |
| activeWeaponSlot | Current active weapon on character | Integer |

---

<!--- Links to previous page and home page of document --->

[Back](Architecture)

[Home](Home)