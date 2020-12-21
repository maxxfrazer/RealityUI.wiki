# Animations

Add these animations to your RealityKit entities for a smoother looking Augmented Reality environment.

## Spin

With RealityKit, the entities will always rotate along the shortest path to the end orientation, but that means any it will never rotate beyond 180º on its own. For example, if an entity is instructed to turn by 359º clockwise, it will instead turn 1º anti-clockwise (or counter-clockwise if you rather). Entity.ruiSpin allows you to spin an object for as long as you like.

## Shake