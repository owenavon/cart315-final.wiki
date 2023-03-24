## Previous playtest results
The first playtest of the ski game alluded to several bugs that needed dire attention. Many play testers noted that the onscreen interface would disappear, and that the collision detection would not provide sound reaction after the player would die, and respawn back to the start of the level. I have thus fixed these bugs, and I have adjusted the control / game mechanics.

Several play testers found that the player’s velocity increased too rapidly as they “skied” down the hill. I have applied a counter force to mitigate this problem. The user simply needs to press on the “down” arrow key, and they will slow down using a force that is relative to their current velocity. Lastly, there were comments about creating a level objective, and thus I have coded the level to only allow the user to advance to the subsequent level should they collect 8 “Snowballs”. Note, a player will louse a snowball if they hit a tree.


## Hypothesis Question
Do users expect subsequent levels to reflect the objectives of the prior level? Does an entirely new objective per level increase engagement, or create confusion?


## Notes from playtest
* Most play testers like the idea that each level contains a different objective, as it creates variety and increases engagement.
* Several play testers found that the player slows down too aggressively when they collide into a snowball. Some suggest that I make the player slow down, rather than come to a complete stop. This may be possible by changing the collider to a trigger.
* Many found that the skier moves too fast and feels too light weight. The skier bounces quite a lot.
* A few play testers suggest that I add a skybox that represents the level of each environment, and that I make the player move via the mouse.
* Many play testers commented that they are able to ski “up the hill”. This is a bug that will be corrected, as a condition needs to be set that prevents the velocity to go up the hill when the force is 0.
* A few play testers mentioned that the skier character does not dynamically move, and that they think it would be beneficial if it did.

## Reflection
The objective of this prototype was to respond to the hypothesis which question how players may react when subsequent levels have different objectives. Overall, it was apparent that the testers enjoyed that the second level had a different requirement. One play tester mentioned that the first level felt more like a tutorial, and so they were excited to have a subsequent objective that was different than the typical “collect the coin” concept. As the play tests progressed, I received valuable input regarding the user control, and thus I started to ask testers how they would feel about controlling the game via the mouse. Most thought this would improve the game, and make it feel more realistic to skiing dynamics. The player would essentially slow down when they turn left or right, as they edge into the snow.

As I continue to work on the next rendition of the prototype, I will be applying attention to the player controller, the visual environment, and the game mechanics. For instance, I plan to change the player controller from keyboard input to mouse input. I would like to use the mouse to simulate slalom skiing. The player will essentially turn left when the axis is -1 and right when the x axis +1. In addition, the skier’s snow path will be added behind the skier to create a stronger realistic connection. As for the visual environment, I will be applying a custom skybox to help illustrate that each level represents one of the four (4) seasons. Lastly, I plan to adjust the game mechanics to add mass to the skier to prevent bounciness, and balloon like simulation. I will also prevent the player from being bale to ski back up the hill.
