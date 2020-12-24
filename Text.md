With RUIText you can easily create an Entity with the specified text placed with its bounding box centre at the middle of your entity.

[See RUIText documentation here.](https://maxxfrazer.github.io/RealityUI/Classes/RUIText.html)

With the very simplest example, you could just write `RUIText(with: "hello")`, and the result will be an Entity containing a mesh of the word "hello", with the origin being the centre of the mesh bounding box. Other properties include colour, font, and width and height dimensions for purposes of text wrapping.

![Hello Text](https://github.com/maxxfrazer/RealityUI/blob/e3cb908fa9051512671e01dd3fe01f59c45f0936/media/RUIText_hello_example.gif?raw=true)

## Text Symbols
When I want to add an icon like ❤︎, ✓ or ♻︎ to my application, my least favourite thing to do is create or download a 3D asset to include in my app. Instead, with many symbols included in the default font (such as ascii symbols), we can create our 3D model with RUIText, like this:

```swift
RUIText(with: "❤︎ ✓ ♻︎ ●", color: .systemOrange)
```

![Text Icons](https://github.com/maxxfrazer/RealityUI/blob/main/media/RUIText_symbols_example.gif?raw=true)



