Add these animations to your RealityKit entities for a smoother looking Augmented Reality environment.

## Spin

With RealityKit, the entities will always rotate along the shortest path to the end orientation, but that means any it will never rotate beyond 180º on its own. For example, if an entity is instructed to turn by 359º clockwise, it will instead turn 1º anti-clockwise (or counter-clockwise if you rather). [Entity.ruiSpin](https://maxxfrazer.github.io/RealityUI/Extensions/Entity.html#/s:10RealityKit6EntityC0A2UIE7ruiSpin2by6period5times10completionys5SIMD3VySfG_SdSiyycSgtF) allows you to spin an object for as long as you like.

[See the documentation here.](https://github.com/maxxfrazer/RealityUI/blob/512fe6acedccbcffa37b686d810843bebdc4cb1b/Sources/RealityUI/RUIAnimations.swift#L20)
> External extensions not yet supported by DocC

### Example

```swift
myModel.ruiSpin(by: [0, 1, 0], period: 1, times: 2)
```

<img src="https://github.com/maxxfrazer/RealityUI/blob/main/media/RUISpin_star_example.gif?raw=true" width="100%" />

## Shake

Subtle but important for UX, you can animate a shake or nudge an entity with [Entity.ruiShake](https://maxxfrazer.github.io/RealityUI/Extensions/Entity.html#/s:10RealityKit6EntityC0A2UIE8ruiShake2by6period5times10completionySo10simd_quatfa_SdSiyycSgtF). Useful for signalling something wants attention (like an incoming call or message), or in an Augmented Reality game if something isn't done right this feature could signal that.

[See the documentation here.](https://github.com/maxxfrazer/RealityUI/blob/512fe6acedccbcffa37b686d810843bebdc4cb1b/Sources/RealityUI/RUIAnimations.swift#L33)
> External extensions not yet supported by DocC

### Example

```swift
myModel.ruiShake(by: simd_quatf(angle: .pi / 8, axis: [0, 1, 0]), period: 1, times: 6)
```

<img src="https://github.com/maxxfrazer/RealityUI/blob/main/media/RUIShake_phone_example.gif?raw=true" width="100%" />

