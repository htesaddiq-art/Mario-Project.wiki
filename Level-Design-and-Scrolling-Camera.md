# Level Design and Scrolling Camera

**Developed by:** [Team member name]

## Level Design

The game environment consists of grass, dirt, bricks, pipes and platforms. Environmental sprites use a consistent 32x32 tile scale, with wider images used for pipes.

## Level Generation

The level is generated using a string array, where different characters represent different environmental objects.

Nested for loops are used to read the rows and columns of the level map and create the appropriate tiles.

The Tile class is responsible for loading and displaying the environmental images.

## Scrolling Camera

A scrolling camera allows the game level to extend beyond the visible game window.

The camera follows Mario by adjusting the horizontal positions of the environmental tiles and characters. Boundaries prevent the camera from scrolling beyond the level.

When Mario reaches the final boss arena, the camera locks to allow the fight against Bowser to take place.

## Programming Concepts

- Arrays.
- Nested for loops.
- Classes and objects.
- Conditional statements.
- Variables and methods.
- Object positioning.

## Testing

[Add actual level design and scrolling camera testing results here.]

## Development Challenges

[Explain any problems encountered during development and how they were resolved.]