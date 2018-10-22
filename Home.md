# Questions to answer

* Can the player walk across bombs sitting on dry land?

* Should timed bombs display their countdown on their side somehow?  Maybe like an old-time film reel: https://www.youtube.com/watch?v=KCISG0phmbw

* Should we allow the player to "leap" over one-tile-wide channels of water?

## Walking Isn't Instantaneous
I've been assuming that walking would be a timed process.  If you're at (X,Y), and you're facing Right and you tap Right, you walk to (X+1,Y).  This should not be instantaneous.  But this raises some questions.

* What if, while you're walking right, you press Up while you're at (X+0.5, Y)?
* What if you hold Right to walk right, but you step onto a bomb that's moving down?

I can see two possibilities.  Either way we choose will have wide-reaching impacts for how the game is implemented and how it plays, so we need to think about it and choose now.

*Choice 1: Position Is Strictly Tile-Based*

All positions are strictly discrete and on tiles.
* The player is only ever on (X,Y) or (X+1,Y)--the player can never be at (X+0.5,Y).
* You wouldn't be able to move instantly; when you press Right, there'd be a delay before you move, or after you move before you could move again, or both, or something.
* Since you can only occupy discrete tile positions, you can only place bombs at discrete tile positions too.
* Bombs in moving water would teleport from tile to tile.

This answers the above questions as follows:
* *What if, while you're walking right, you press Up while you're at (X+0.5, Y)?*  You would queue the key and apply it when you arrive at (X+1, Y).  You can't queue more than one.
* *What if you hold Right to walk right, but you step onto a bomb that's moving down?*  You ride the bomb as it teleports from tile to tile.  When you walk off the bomb you walk to the predictable adjoining tile, even if the bomb teleports out from underneath you while you're walking.

*Choice 2: We Permit Arbitrary Positions For Players And Bombs*

The other solution for all this: we permit the player to occupy arbitrary sub-tile positions.  Like, if you press Right, you start walking right.  When you're halfway you release Right--okay, you will continue walking Right until you hit the next tile position.  But if you then press Left while you're half-way between tiles, you immediately stop (halfway!) and face left.

(I think of this as being like how automatic car window buttons work.  If it's up, press Down to start winding the window all the way down.  If you then press Up when it's halfway down it stops moving and remains halfway down.)

This would mean that you could place bombs at discrete sub-tile positions too.  If you were at (X, Y+0.3), and you faced Right and placed a bomb, the bomb would be at (X+1, Y+0.3).

This answers the above questions as follows:
* *What if, while you're walking right, you press Up while you're at (X+0.5, Y)?*  You would stop walking right, remaining at your current X position, and start walking up.  If you didn't press any more keys you'd arrive at (X+0.5, Y-1).
* *What if you hold Right to walk right, but you step onto a bomb that's moving down?*  You ride the bomb as it moves from tile to tile.  As you walk Right off the bomb, you continue moving with the bomb until you are half-way off, at which point you remain at your current Y position and continue moving right. For example, if you're walking Right off the bomb, and it's at (X, Y+0.3), you'll arrive at (X+1, Y+0.3).

My inclination is to go with Choice 2.  If we make everything strictly tile-based the game will look cheap and 8-bit.  If we do the more sophisticated analogue-feeling thing I think the game will feel cooler.

If we do go with Choice 1, then I would also drop my "128 impulse points" modeling of wave propogation and do something strictly cheap and blocky.

***

# Todo

* Bomb types
  * Timed
  * Contact
  * Freeze
  * Remote-detonated?

* Draw bombs floating in water as half-submerged?

***

[[Game Theme Spitballing]]
* [[Impulse Platformer]]
