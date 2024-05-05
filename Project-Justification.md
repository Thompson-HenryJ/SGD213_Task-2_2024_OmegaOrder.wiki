
## Brief

<!--- Breakdown of the requirements of the project as specified by the client--->

Client is looking for a game inspired by the play styles of games such as: Doom, Halo 1 & 2, Quake. This will be completed by creating a game build that has:
- A first person shooter template. Controlling the player character from a camera positioned in the first person perspective
- The player will be able to collect additional weapons, and weapon pickup points should be able to be added for testing purposes.
- Player needs to have health functionality in the game
- Player needs to be able to heal and pickup ammo
- Allowing the use of a minimum of 2 weapons that the player can switch between
- The game is to be designed for release on the PC platform, but should have controller support included.
- The enemy AI should be able to patrol between at least two points, and can use a basic NavMesh AI to accomplish this.
- Patrolling enemies should be able to take damage and 'die'


---

## Communication
<!--- Communication between our team and the client --->

### Fraser's Email Correspondence

* Which platform/s are you intending on releasing the game on, and which input peripherals are you wishing the game to support?
> We're looking to only release on PC currently. Although controller support would be very helpful should you have the time

* Is the player going to have access to additional weapons in the future, or are they going to be limited to these two?  Do you want us to program in weapon pickup locations?
> We do plan to add more weapons in the future. Any system that can incorporate this would be fantastic. Weapon pickup locations can be manually placed for testing purposes. A on-collision box would suffice. 

### Henry's Email Correspondence

* In regard to the creation of the basic enemy model, we have been in discussion regarding the control specifications of the model. The options that we have discussed are the use of simple patrolling between two or three points or the use of a free roaming mechanic to allow the player opportunity for different approach tactics. Would either of these be a preferable model to be used by the enemy character or is there another option that you would like us to operate with?
> We're just looking for an enemy to patrol between two points. They can use basic NavMesh AI to make this work.

* Within the same topic regarding the enemies is there a preferred mechanic for enemy 'Defeat'? For example, are you wanting a death animation to be played when an enemy is 'defeated' or would you like the enemy sprite to be deleted instead?
> Defeated enemies can be deleted, sink, or anything in-between. There's room here to object pool the enemies if your team has the time.

* Built into the games mechanics would you like a scoring system to function? If you would like this to be included in the game, how would you prefer it to function? For example, would you like the time or enemy 'kills' to be the defining factor for building up a quantifiable value for scoring?
> We're not looking into a scoring system as of now. We're really looking at the base action mechanics of these FPS games. 

* In regard to the use of a scoring system would you like a win screen to be built into the base game? If you do wish to have a win screen included, how would you like this to look?
> No win-screen is needed.

* Inbuilt into the base game would you also like IHealth built into the base game for use in the expanded idea of enemies damaging the player? If you do, would you like the player to slowly regenerate health over time or have a health pickup be built into the functionality?
> I'm not too sure what an IHeath is... If there's time I would like Player health to regenerate slowly with a shield part similar to Halo. Health pick-ups would be great for testing the base health system. 

### Edward's Email Correspondence

* Firstly, there's the player and the problem if they die. Would you like checkpoints, respawn locations which can be selected by the player, or would you prefer the player to just respawn at the beginning of the level?
> _(No response from client at present time)_

* As a team we would like to assign a suitable project name to the project, do you have a proposed name for the game / games that may use this template?
> _(No response from client at present time)_

* As for the win-screen, we are aware it isn't required and same goes for the scoring system. However, do you need us to include an object for the game? For example, the player might need to reach a certain location.
> _(No response from client at present time)_

---

## Justification
<!--- Justification of why the project has been taken on --->
Omega Order accepted the request to develop an FPS game template because our affinity with retro FPS games that have that "Doom, Halo 1-2, Quake and Duke Nukem-style".

We have adhered to the original brief by ensuring that we have designed a template for the game that includes the aspects of the game that the client originally requested (namely the  player character and it's camera, two weapon slots and an added grenade function).  We have added some additional functionality that we feel is core to the retro games that Mr Begouff mentioned, and clarified how the client wished for some of these features to function.

Main discussion points included the platforms that the final games that used the FPS template would run on, whether or not the weapons systems should be restricted to two weapons or if there are plans to expand on these in the future, how the enemies might be controlled, and what happens to them on death, and discussions around objectives and win conditions.

There were a few questions that we submitted to the client that remain unanswered at the time of this submission.  For a project name we decided upon 'Project Begouff', in honor of the client.  We have omitted any player objective, but have included a "restart" key bind to allow any game developers using this template an easy way to reload their game for playtesting purposes.  Finally, we have decided to have the game objects freeze in place, and then the game level to restart in the instance that the player dies.  This gives any game developers using this template a basic mechanic around death but also the opportunity to implement a "fade to black", or to add in a player death animation, or to replace the playerCharacters death function as they see fit.

The AI aspect of the FPS really appealed to us and the opportunity to apply some of the game mechanics that we have previously been applying in a 2D game to this 3D setting. We also recognize the value of developing a template to be used in an educational setting, and the need to both document any features that we implement and to keep these features simple and easy to follow for students to be able to build upon these.

---
<!--- Links to previous page and home page of document --->

[Back](Project-Overview)

[Home](Home)