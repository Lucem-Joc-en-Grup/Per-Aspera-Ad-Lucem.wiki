I created a web video game with phaser3 about an astronomer called Dr Bjornson that has to collect the lost gear while fighting off the wild bears in three different locations. The game consists of 5 parts:
* The beginning: where player gets introduced to the objective of the game and learns controls.
* First level: through the snowy forest with bushes as obstacles.
* Second level: through mountain plains with rocks and snow piles as obstacles.
* Third level: through iceberd with holes as obstacles.
* The end: where the doctor joins the team.

I wanted the game to have a specific look to it so I drew all the backgrounds, items and character animations by myself. First I drew the backgrounds for every level and then the obstacles that would fit them making sure that they have the same dimentions. 

![bgs](https://github.com/Lucem-Joc-en-Grup/Per-Aspera-Ad-Lucem/blob/e4245deb816b1fde8276a6f650f6bb758225f83f/resources/backgrounds/all_bgs.jpg)
![obstacles](https://github.com/Lucem-Joc-en-Grup/Per-Aspera-Ad-Lucem/blob/e4245deb816b1fde8276a6f650f6bb758225f83f/resources/props/obstacles.png)

Then I drew the icons like heart, bear and gear for the UI. The charcter creation was the most challenging part as I already drew detailed pixel art of the Dr Bjornson, so I had to find a way to make his design recognisable even when he's 50px tall. When I had the character design finalized I drew the dialog icons for him and for a faceless team member. 

![doc](https://github.com/Lucem-Joc-en-Grup/Per-Aspera-Ad-Lucem/blob/e4245deb816b1fde8276a6f650f6bb758225f83f/resources/dialog/DRdialog.png)

For every level I also drew the firepit that the player can interact with and go to the next level. The only part of the game that wasn't made by me is the bear animation, as I don't have a good grasp on animal anatomy. 

![fire](https://github.com/Lucem-Joc-en-Grup/Per-Aspera-Ad-Lucem/blob/e4245deb816b1fde8276a6f650f6bb758225f83f/resources/props/firepit.png)

After that I created an SVG logo that appears during the starting menu of the game. It represents Dr Bjornson wearing his puffy coat, hat with a pompon and glasses that protect him form wind, sun and snow. The logo is a black silhouette with white glass of the goggles. When the cursor passes over the logo it activates an infitite loop of animation where two black lines (the light) glide over the goggles revealing two white sparkling stars. The background of the main menu is a pixelized picture of the real Northern Lights, slightly modified colorly to better match my vision. In the main menu I also implemented buttons that allow player to play, load or exit the game.

I think that the most important part of the art process wwas animating the character because he needs an animation for every action that the player performs. Dr Bjornson has a walking animation, attacking, jumping, falling, landing, sneaking, walking while sneaking, attacking while sneaking, taking damage, dying and just standing idly. The bear only has a running animation with 4 frames. 

![docup](https://github.com/Lucem-Joc-en-Grup/Per-Aspera-Ad-Lucem/blob/e4245deb816b1fde8276a6f650f6bb758225f83f/resources/doc_sprites/doc_up.png)
![docdown](https://github.com/Lucem-Joc-en-Grup/Per-Aspera-Ad-Lucem/blob/e4245deb816b1fde8276a6f650f6bb758225f83f/resources/doc_sprites/doc_down.png)

Every character animation is tied to its' state inside of the character class that is controlled by player with [W][A][S][D] keys. Or the state can be triggered by interacting with the game enviroment or the enemies (falling and landing from the bushes, getting damaged or killed by a bear).

To put all the pieces together I used IbisPaint (to draw and edit the backrounds/items/characters) and Tiled (to build the levels, add the obstacles and gear, and define collisions in appropiate areas).

Finally, I added the pause screen to the game, accesed by [ESC], so that the player can save current game and return to it later. The system only saves the last game with all the neccesary information: level (1 to 3), lives (1 to 10), dead bears (0 to 21) and gear collected (0 to 22).

Natalya Golembyovska