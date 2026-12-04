<html>
<body>
<!--StartFragment--><h1><span>Mario Character Design and Animations</span></h1><p><strong><span>Developed by:</span></strong><span> Prahalath Annapareddy</span></p><h2><span>Character Design</span></h2><p><span>Our group agreed to use a 32x32 pixel scale for the game's assets. I worked with Piskel-compatible pixel-art sprites to maintain consistency with the environment designed by my teammate.</span></p><p><span>The character uses a red hat, red shirt, blue overalls, skin tones and brown shoes to make Mario recognisable.</span></p><p><span>Eight different character sprites were imported into Greenfoot.</span></p>

Sprite | Purpose

idle_right.png | Standing facing right

idle_left.png | Standing facing left

walk_right_1.png | First right walking frame

walk_right_2.png | Second right walking frame

walk_left_1.png | First left walking frame

walk_left_2.png | Second left walking frame

jump_right.png | Jumping towards the right

jump_left.png | Jumping towards the left

<h2><span>Animation Implementation</span></h2><p><span>I created a separate method called updateAnimation() to control Mario's appearance during gameplay.</span></p><p><span>A Boolean variable called facingRight remembers Mario's current direction, whilst an integer variable called animationCounter controls when the walking sprites change.</span></p><p><span>Conditional statements determine whether Mario is standing still, walking, jumping or falling. The appropriate sprite is then displayed using Greenfoot's setImage() method.</span></p><h2><span>Testing</span></h2><p><span>I tested the different animations by moving Mario in both directions, jumping and standing still. The appropriate sprites were displayed correctly during gameplay.</span></p><h2><span>Future Improvements</span></h2><p><span>Additional walking frames and damage animations could be introduced to make Mario's movement appear smoother and provide clearer visual feedback.</span></p><!--EndFragment-->
</body>
</html>