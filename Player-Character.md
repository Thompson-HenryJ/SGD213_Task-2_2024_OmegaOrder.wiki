## Player Character Important Game Events
<!--- List of all important game events relating to the player --->

| Event Cause | Consequence |
|--- | --- |
| Overlapping with ammo pickup | Players ammo count increases. Pickup object is destroyed from scene |
| Overlapping with health pickup | Players' health count increases. Pickup object is destroyed from scene |
| Overlapping with weapon pickup | Player gains a specified weapon. Pickup and spawner are destroyed from scene |
| Enemy bullet overlaps with player | Subtract damage from player health |
| Player runs out of health | Destroy player avatar and reload level |
| Player runs out of bullets | Disable shoot functionality |
| Player defeats all enemies | Finish game (For prototype only, close game) |

---

<!--- Links to previous page and home page of document --->
[Back](Architecture)

[Home](Home)