# Bowser Behaviour and Combat

**Developed by:** Rishad Hussain

## Boss Design

Bowser acts as the final enemy in the game. His character uses 64x64 pixel images created in Piskel, making him larger than Mario.
He uses 4 image sprites:

bowser_stand.png

bowser_rest.png

bowser_walk.left.png

bowser_walk.right.png

## Movement

Bowser uses a patrol system that allows him to move left and right. Variables control his movement speed, direction and movement counter. In version two he was reworked to utilize the whole locked camera stage, jump at random intervals, and rest after jumps. Allowing him to use the whole stage and catch the player on platforms.

## Health System

Bowser begins with ten health points. His health decreases when Mario successfully attacks his head.

An invulnerability timer prevents Bowser from taking damage continuously from a single attack. Visual feedback is provided by changing Bowser's image when he takes damage.

When Mario attacks his head, he is bounced off to make it harder to attack Bowser continuously.

## Combat Integration

Bowser's class communicates with Mario's class to determine whether Mario is falling onto his head.

A successful stomp reduces Bowser's health when he is vulnerable and applies upward knockback to Mario through Mario's existing movement system.

## Victory Condition

When Bowser's health reaches zero, he is removed from the world. The MyWorld class detects his defeat within the locked boss arena and displays a YOU WIN message.

## Testing

When testing Version One of Bowser's code, the simple patrol worked fine and HP reduced only when Mario stomped Bowser's head as intended, the only problem was forgetting to add gravity to Bowser so he just floated in the air where he spawned.

In Version Two the gravity was fixed, however it sometimes conflicted with his jump function, so Bowser had to be lifted off 4 pixels off the ground so his jump works. Another problem was that the new additions to the code broke Mario's knockback code, so it had to be reworked.

## Future Improvements

Potential improvements include additional attack patterns, ranged fireball attacks, more detailed character animations and different difficulty levels with longer boss telegraphing and less HP for easier modes could be selectable in a menu. Sound cues for the boss could be implemented for actions. 

For accessibility, Bowser's red flash could be turned off for epilepsy. Subtitles could be implemented for attacks only telegraphed through sound cues.