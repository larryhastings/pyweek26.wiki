

# "Gravity Box" prototype
    https://luca1152.itch.io/gravity-box

What's unsatisfying about Gravity Box is that it's hard to rapidly change directions.  If you want to jump Up then Right, you have to click below the player, then move the mouse super-rapidly and super-precisely to the right of *where the player will be* at the moment you want to jump Right, then click.  This is hard to do for fallible meat-based humans.

# Larry's Idea

Your player only moves via impulses.  You have a "jump budget": you can only execute so many impulses at a time.  The impulses recharge instantly as soon as you touch the ground.  Touching the ground also brakes you to a halt instantly (nigh-instantly?).

Most impulses are directional, as in, they will kick you in a specific direction.  For example, you have a budget of "up" impulses, and a separate budget of "right" impulses.

Your budget is represented onscreen with a compass rose with lit arrows representing your available impulses:

      ^
      ^
    < o >>>
      v

This shows a budget of three impulses right, two up, one left, and one down.  There's a dead circle in the center.

Spending an impulse is indicated visually by darkening the arrow furthest from the dead circle in the center.

There are also "directional impulses" too:

* These are represented as lit concentric circles around the dead circle in the center, always inside the compass-rose arrows for the directional impulse budget.
* Clicking with the mouse spends an "any direction" impulse, and kicks the player away from the mouse cursor.
* If you're out of dedicated-direction impulses, but you have any "any direction" impulses left, and you press the corresponding button, you use an "any direction" impulse to go in that direction.  Example: you're out of right impulses, you have one any-impulse left, you press Right.  You spend the any-impulse and kick right.  Thus, visually, if anything is lit to the right of the "dead circle" in the center of your compass rose, you can press Right and kick right and spend the outermost lit thing.

Further ideas:

* A space in the level that you can pass through (doesn't affect you physically) which recharges your impulses instantly.
* Right and left impulses kick you up into the air just a hair, so that you can scoot along platforms without having to jump way up in the air.
