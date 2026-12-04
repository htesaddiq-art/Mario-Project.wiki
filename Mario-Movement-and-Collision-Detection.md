# Mario Movement and Collision Detection

**Developed by:** Prahalath Annapareddy

## Initial Development

I began by creating a separate Greenfoot project called Mario_Project_Movement. This allowed me to develop and test Mario's movement independently before integrating it into the main group project.

## Horizontal Movement

I implemented left and right movement using the arrow keys. An integer variable called speed controls how far Mario moves during each game cycle. The movement speed was set to four pixels per cycle.

## Jumping and Gravity

I introduced verticalVelocity, gravity and jumpStrength variables to control Mario's vertical movement.

The jump strength was set to -15 because negative Y movement in Greenfoot moves the character upwards. Gravity gradually increases the vertical velocity, causing Mario to fall naturally.

I also used Boolean variables called onGround and jumpKeyHeld to prevent double jumping and continuous jumping when the spacebar is held down.

## Collision Detection

After integrating my code with the level created by my teammate, I replaced the temporary ground level with environmental collision detection.

I used for loops to move Mario one pixel at a time and check for collisions with the Tile class. When a collision is detected, Mario returns to his previous position and the loop stops.

This prevents Mario from passing through the ground, platforms, bricks and pipes.

## Programming Concepts

- Inheritance through the Actor class.
- Private variables and encapsulation.
- Conditional statements.
- Boolean logic.
- Iteration using for loops.
- Methods, parameters and return values.
- Collision detection.

## Testing

I tested horizontal movement, jumping, gravity, ground collision and platform collision. The implemented features worked as intended during gameplay testing.