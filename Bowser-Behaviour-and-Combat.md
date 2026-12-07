# Bowser Behaviour and Combat

**Developed by:** Rishad Hussain

## Boss Design

Bowser acts as the final enemy in the game. His character uses a 64x64 pixel image created in Piskel, making him larger than Mario.

## Movement

Bowser uses a patrol system that allows him to move left and right. Variables control his movement speed, direction and movement counter.

## Health System

Bowser begins with ten health points. His health decreases when Mario successfully attacks his head.

An invulnerability timer prevents Bowser from taking damage continuously from a single attack. Visual feedback is provided by changing Bowser's image when he takes damage.

## Combat Integration

Bowser's class communicates with Mario's class to determine whether Mario is falling onto his head.

A successful stomp reduces Bowser's health when he is vulnerable and applies upward knockback to Mario through Mario's existing movement system.

## Victory Condition

When Bowser's health reaches zero, he is removed from the world. The MyWorld class detects his defeat within the locked boss arena and displays a YOU WIN message.

## Testing

When testing Version One of Bowser's code, the simple patrol worked fine and HP reduced only when Mario stomped Bowser's head as intended, the only problem was forgetting to add gravity to Bowser so he just floated in the air where he spawned.

## Future Improvements

Potential improvements include additional attack patterns, more detailed character animations and different difficulty levels.