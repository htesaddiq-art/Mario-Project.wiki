# Level Design, Scrolling camera and Sounds

**Developed by:** Tesaddiq Hussain

## Level Design

The game environment consists of grass, dirt, bricks, pipes and platforms. Environmental sprites use a consistent 32x32 tile scale, with wider images used for pipes.

## Level Generation

The level is generated using a string array, where different characters represent different environmental objects.

Nested for loops are used to read the rows and columns of the level map and create the appropriate tiles.

The Tile class is responsible for loading and displaying the environmental images.

## Scrolling Camera

A scrolling camera allows the game level to extend beyond the visible game window.

The camera follows Mario by adjusting the horizontal positions of the environmental tiles and characters. Boundaries prevent the camera from scrolling beyond the level. This means that there is not a literal camera moving but it looks like there is to the player.

When Mario reaches the final boss arena, the camera locks to allow the fight against Bowser to take place.

## Sounds
To add sounds to the game I had to download a wav file of the music I wanted. Then I had to tie the music to a variable in the code using the GreenfootSound class.

I stored the audio in the sounds folder of the main project folder.

I then had to add a method that plays the music when the run button is pressed. I did the same for the victory music as well. Using GreenfootSound I stored the file name victoryMusic variable. The game then checks to see if bowser is still in the game or not, once he leaves the game the victory music plays and the win message is shown.

## Programming Concepts

- Arrays.
- Nested for loops.
- Classes and objects.
- Conditional statements.
- Variables and methods.
- Object positioning.

## Testing

To test the system actually worked. I started the game and moved Mario. Once he reached the middle of the screen the view started to move, allowing Mario to traverse through the game. I then walked to the end of the level to make sure every part of the level appears correctly.

To test the music all I had to do was play the game from start to finish to see if the audio plays.

## Development Challenges

I encountered an issue when uploading the game to Github. When I redownloaded it and opened it the terminal would open and the game would not start. This was because some image files did not match the name I used in the code. Once I changed this the game worked. The same issue happened because of the audio files too. The same solution worked.

Originally i planned on using a