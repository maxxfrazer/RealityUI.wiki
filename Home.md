# RealityUI

RealityUI is a collection of User Interface classes for RealityKit.
The classes included in RealityUI aim to offer familiar User Interface guidelines, but in a 3D setting for Augmented and Virtual Reality through RealityKit.

The User Interface controls in this repository so far are made to be familiar to what people are used to with 2D interfaces, however the plan is to expand the tools on offer to new and unique controls, which are more appropriate for an Augmented Reality and Virtual Reality context.

<p align="center">
  <img src="https://img.shields.io/github/v/release/maxxfrazer/RealityUI?color=orange&label=SwiftPM&logo=swift"/>
  <img src="https://img.shields.io/badge/platform-iOS%20%7C%20macOS-lightgrey"/>
  <img src="https://img.shields.io/badge/Swift-5.2-orange?logo=swift"/>
  <img src="https://img.shields.io/github/license/maxxfrazer/RealityUI"/>
  <img src="https://github.com/maxxfrazer/RealityUI/workflows/build/badge.svg?branch=main"/>
  <img src="https://github.com/maxxfrazer/RealityUI/workflows/swiftlint/badge.svg?branch=main"/>
</p>

<img src="https://github.com/maxxfrazer/RealityUI/blob/main/media/realityui_banner.gif?raw=true" width="100%"/>

## Requirements

- iOS 13 or macOS 10.15
- Swift 5.2
- Xcode 11

## Content

- [Installation](#installation)
- [Usage](#usage)
- [Control Entities](https://github.com/maxxfrazer/RealityUI/wiki/Control-Entities)
- [Gestures](https://github.com/maxxfrazer/RealityUI/wiki/Gestures)
- [Animations](https://github.com/maxxfrazer/RealityUI/wiki/Animations)


## Installation

### Swift Package Manager

Add the URL of this repository to your Xcode 11+ Project under `Project > Swift Packages`.

`https://github.com/maxxfrazer/RealityUI.git`

## Usage

Add `import RealityUI` to the top of your swift file to start.

#### Registering RealityUI Components

All components used in RealityUI must be registered before they are used, simply call `RealityUI.registerComponents()` anywhere in your app before any classes starting with `RUI` are initialised to avoid issues with that. For more information on what is meant by registering components [see Apple's documentation here](https://developer.apple.com/documentation/realitykit/component/3243766-registercomponent).

#### Activating Gestures

If you plan on using RUISwitch or RUIStepper, then you should at least enable `.tap`
RUISlider uses `.pan`, but I would just recommend using `.all` to avoid issues, as these will inevitably move around ad RealityUI develops, and will not interfere with the rest of your RealityKit scene.

`RealityUI.enableGestures(.all, on: arView)`
