# Questions to answer

* Can the player walk across bombs sitting on dry land?
  * No. Maybe they can kick them?

* Should timed bombs display their countdown on their side somehow?  Maybe like an old-time film reel: https://www.youtube.com/watch?v=KCISG0phmbw
  * No, I made them flash red. This means that players have to develop their own sense of the timing.

* Should we allow the player to "leap" over one-tile-wide channels of water?

**Bomb Explosions**

I propose bombs have two independently settable aspects: their *blast pattern* and their *reaction to being blasted*.

A bomb's *blast pattern* is the set of adjacent tiles that are notified "you have been blasted" when the bomb detonates.  These tend to be simple, like "Manhattan distance of 1" or "Manhattan distance of 2".  We could conceivably have weird things like vertical-only bombs but I bet we won't.  The blast pattern also provides a number which I'll call "strength", which is generally "Manhattan distance of blast radius + 1".

A bomb's *reaction to being blasted* is what it does when it's notified that it's been blasted by another bomb.  There are two main behaviors here: detonate, and get pushed away.  Bombs get pushed by a vector whose direction is defined by (my_center  - blast_center), and whose magnitude is "blast_strength - my_manhattan_distance_from_blast_center".

Contact bombs would detonate when they were blasted, timed bombs would be made of sterner stuff and would be pushed away when blasted.

***

# Todo

* Bomb types
  * Timed
  * Contact
  * Freeze
  * Remote-detonated?

* ~~Draw bombs floating in water as half-submerged?~~

***

[[Game Theme Spitballing]]
* [[Impulse Platformer]]
