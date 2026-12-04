# Mario Health and Damage Detection

**Developed by:** Prahalath Annapareddy

## Health System

After my teammate completed Bowser's behaviour, I implemented Mario's health and damage detection system.

Mario begins the game with three health points. When Mario comes into contact with Bowser's body, his health decreases by one point.

A damage cooldown of 60 game cycles prevents Mario from losing all his health immediately when touching Bowser.

## Head and Body Hit Detection

The collision detection system distinguishes between Bowser's head and body.

When Mario successfully lands on Bowser's head whilst falling, Bowser takes damage and Mario remains unharmed. Contact with Bowser's body causes Mario to take damage instead.

The head detection method compares the position of Mario's feet with the upper section of Bowser's image.

## Upward Knockback

I implemented a method called bounceFromBowser() to apply upward knockback when Mario lands on Bowser's head.

The bounce strength was set to -12. This applies a negative vertical velocity to Mario, allowing the existing gravity system to produce a natural bouncing movement.

## Integration

Mario's class communicates with Bowser's class through public methods. This allows the two characters to interact without duplicating the movement and gravity systems.

## Game Over

Mario's remaining health is displayed on the screen. When his health reaches zero, a GAME OVER message is displayed and the game stops.

## Testing

I tested body damage, head hit detection, upward knockback and the damage cooldown. The features worked as intended during gameplay testing.

## Limitations

The head detection system uses an approximate region of Bowser's image. More detailed hitboxes could be introduced in future development.