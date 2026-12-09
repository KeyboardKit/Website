---
title:  KeyboardKit 11.4 adds 9 new physical keyboard themes
date:   2026-12-21 06:00:00 +0100
tags:   themes

assets: /assets/blog/26/1221/
image: /assets/blog/26/1221/image.jpg
image-show: 0

themes: /assets/themes/
post-android: /blog/2026/11/30/keyboardkit-is-now-available-for-android
---

The upcoming KeyboardKit 11.4 adds a brand new `Physical` theme, with 9 styles that mimic some classic computers and typewriters. It also adds a new `Playful` theme, and makes themes support image textures.


## ⌨️ Physical Themes

Many of us still remember the feel of our first keyboard. The new `.physical` theme brings some of that back, with plastic cases, thick keys, and colors that are inspired by the real thing.

<div class="grid col3 mobile carousel">
    <img src="{{page.themes}}theme-physical-modelm.jpg" alt="The Model M style, with off-white and gray keys" />
    <img src="{{page.themes}}theme-physical-zx48.jpg" alt="The ZX48 style, with gray keys in a black case" />
    <img src="{{page.themes}}theme-physical-cpc464.jpg" alt="The CPC464 style, with gray, green and blue keys" />
    <img src="{{page.themes}}theme-physical-modelb.jpg" alt="The Model B style, with black keys in a beige case" />
    <img src="{{page.themes}}theme-physical-c64.jpg" alt="The C64 style, with brown keys in a beige case" />
    <img src="{{page.themes}}theme-physical-a500.jpg" alt="The A500 style, with cream and taupe keys" />
    <img src="{{page.themes}}theme-physical-valentine.jpg" alt="The Valentine style, with black keys in a red case" />
    <img src="{{page.themes}}theme-physical-lettera32.jpg" alt="The Lettera 32 style, with black keys in a blue case" />
    <img src="{{page.themes}}theme-physical-hermes3000.jpg" alt="The Hermes 3000 style, with green keys in a pale green case" />
</div>

Six styles are inspired by classic computer keyboards, while the other ones go even further back, with round keys that are inspired by classic typewriters.

You can apply a physical theme just like any other theme:

```swift
KeyboardView(services: services)
    .keyboardTheme(try? .physical(.c64))
```

The styles are our own interpretations, and are not affiliated with or endorsed by the brands that inspired them.


## 🎨 Create Your Own Style

A custom physical style can define the color and texture of the case, the texture and shape of the keys, and the colors of each button type. You can create a style from scratch, or start with an existing one:

```swift
extension KeyboardTheme.PhysicalStyle {

    static var midnight: Self {
        var style = Self.c64
        style.id = UUID(uuidString: "5D0F6C1E-6A53-4B0B-9C55-0E6B7A1F2D34")!
        style.name = "Midnight"
        style.backgroundColor = .black
        style.foregroundColor = .white
        return style
    }
}
```

Just make sure to give your style a unique and persistent ID, since it's used to identify the theme across apps.


## 🖼️ Images & Textures

To make the physical themes possible, we have extended what a theme can do. It can now define a background image texture for its background and each button type:

```swift
let style = Keyboard.BackgroundStyle(
    backgroundColor: .brown,
    texture: .coarseGrain
)
```

The texture will fill its background, which allows the SDK to provide textures with a very small footprint. Future versions will add the capability of full-sized background images as well.

You can use the built-in `.coarseGrain` and `.fineGrain` textures, or your own `.image`. The built-in ones are transparent, and get their color from the color below them. This means that all physical styles can share the same two textures, which only add around 50 KB of images to the SDK.


## 🍭 Playful Themes

KeyboardKit 11.4 also merges the `Candy Shop` and `Neon` themes into a new `.playful` theme, which is a home for our more colorful and experimental styles.

<div class="grid col3">
    <img src="{{page.themes}}theme-playful-candyshop.jpg" alt="The Cotton Candy style, with pink and blue keys" />
    <img src="{{page.themes}}theme-playful-cuppycake.jpg" alt="The Cuppy Cake style, with brown, pink and blue keys" />
    <img src="{{page.themes}}theme-playful-neonnights.jpg" alt="The Neon Nights style, with neon borders on a black background" />
</div>

The `.cottonCandy`, `.cuppyCake`, and `.neonNights` styles look the same as before. The old themes still work, but are deprecated and will be removed in a future major version.


## 🤖 Android

Both themes are also coming to [KeyboardKit for Android]({{page.post-android}}), with the same styles and colors as on iOS. This will include full support for button images and textures.


## Conclusion

KeyboardKit 11.4 makes the [theme engine](/features/themes) more capable, and a lot more nostalgic. The new themes will be available to everyone with a KeyboardKit Pro license that includes themes.

Did we miss your favorite keyboard? [Reach out]({{site.urls.email}}) and let us know, and we may add it in a future version.
