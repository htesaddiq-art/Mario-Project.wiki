# Level Design, Scrolling camera and Sounds

**Developed by:** Tesaddiq Hussain

## Level Design

The game level is made up of ground, dirt, bricks, pipes and floating grass platforms. This design is inspired by the original Mario game. At the end of the game the screen locks in the boss fight and a win message appears when the game is over.

## Level creating

The level is made using a string array called map. It has rows and columns that helps the code pinpoint the x and y axis of each character in the list.

I use a loop to go through each row and then a nested loop within that to go through each column in that row. The code then looks at the character in that spot on the map and uses it to grab the correct tile to display. For example B = Brick.png.

The Tile class is used to load up the correct image at the correct size. This allows the tile be displayed on the screen correctly.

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
- If statements.
- Classes and objects.
- Conditional statements.
- Variables and methods.
- Object positioning.

## Testing

To test the system actually worked. I started the game and moved Mario. Once he reached the middle of the screen the view started to move, allowing Mario to traverse through the game. I then walked to the end of the level to make sure every part of the level appears correctly.

To test the music all I had to do was play the game from start to finish to see if the audio plays.

## Development Challenges

I encountered an issue when uploading the game to GitHub. When I redownloaded it and opened it the terminal would open and the game would not start. This was because some image files did not match the name I used in the code. Once I changed this the game worked. The same issue happened because of the audio files too. The same solution worked.

Originally I planned on using a loop to automatically place the ground. Then I would have had to place each platform manually with x and y values in different lines of code. This caused some issues as it made it difficult to pinpoint where the platforms should go. I decided to just redo the whole system entirely as it was causing too many issues. This lead me to creating a map that is read by the buildLevel() method.

I also found another issue with the map. Specifically the tiles that were off the screen. When I tested it for the first time Mario would move to the next part of the map but the tiles did not show. This was because the screen was bound, meaning all the objects would just be on the edge of the map and once they went off screen they would not exist anymore. To fix this I added false to the super. Making it super(800, 400, 1, false). The false makes MyWorld unbound, meaning any objects off screen will still exist.

One more problem I had was when Mario got past the middle of the screen the view would move to the end of the level itself, dragging Mario along. To fix this I added code to move Mario as well so that after every movement the distance value is bought back to 0. This fixed the issue. Bowser would also disappear so I did the same with him and it solved the issue.