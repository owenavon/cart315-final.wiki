## Previous playtest results
The previous playtest alluded a clear need to re-work the player controller. Many testers suggested that the ski character turn left and right when the player press down on the “A” and, or “D” key(s). In addition, play testers noticed that they could ski up hill with the same downhill force. Testers also found that the ski character reached speeds that were uncontrollable by the time they were nearing the bottom of the hill.

Based upon playtest results I have adjusted the player controller, disabled the potential of skiing up the hill, and I have added a maximum velocity to the ski character. The ski character and camera now turn in the direction that the users wants to go. In addition, the user can no longer ski up the hill, and can only slow down by turning. The longer the user holds down the “A” or “D” key, the faster the ski character turns. This behaviour simulates real skiing, as a skier applies variable weight on the inside edge of their downhill ski to determine the sharpness, and speed of their turn. Lastly, a maximum velocity has been applied to the ski character depending on the level, and steepness of the terrain.


## Hypothesis Question
How may users react if the camera moves with the position of the skier? Does this allow the experience to be more realistic, or does it make the gameplay more challenging / frustrating?


## Notes from playtest
* Most of the play testers found the controller to be creative, and provided a good challenge. One play tester mentioned that the camera moves at a rather quick pace.

* Several play testers suggested that the second level could include more grass patches, perhaps a time limit, and to shorten the overall length of the ski terrain. This will allow the player to perfect the controller movement and keep a high level of engagement.

* Some play testers suggest that I should add an automatic respawn point when a player travels in the wrong direction (Level 2 & 3). This will prevent them from falling off of the map.

* One play tester suggested that the control instructions are not necessary on level 2 & 3, given that the player already learned them in Level 1.

* One play tester suggested that the skier in level 3 should not bounce, but require the player to zig zag down the mountain. Additionally, the same tester suggested that the skier could sink in the water if their speed is too slow upon entering the water.


## Reflection
The objective of this prototype was to respond to the hypothesis which questions how players may react when the camera moves with the position of the skier. After several iterations, it appears that I have finally created a controller that is realistic to skiing, engaging to use, and prevents the skier from skiing up the hill, and going too fast. After the play test, I have concluded that it is challenging to explain how to use the controls via instructions. I make the incorrect assumption that people understand skiing physics, and that they will read the on-screen instructions. I have learned that I will have to re-phrase the instructions and look at other methods of implementation. (Tutorial level, Instruction panel that pauses game, etc.…)

As I continue to work on the next rendition of the prototype, I will spend the majority of the focus on level 2. I intend to decrease the length of the level, and increase the amount of grass patches. It is the second level, so it should be slightly more difficult then level 1. I may also incorporate a timer, where the user must get down to the bottom of the hill before the clock expires. Lastly, I plan to ensure that whenever the player gets off of the main track, they will re-spawn to the beginning of the level, as I do not want to rely on restarting the game via the Unity editor.