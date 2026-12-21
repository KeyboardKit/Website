---
title:  KeyboardKit 11.4 beta
date:   2026-12-21 08:00:00 +0100
tags:   accessibility autocomplete callouts feedback performance themes

assets: /assets/blog/26/1221/
image: /assets/versions/11_4-beta.jpg
image-show: 0

themes: /assets/themes/
release: https://github.com/KeyboardKit/KeyboardKit/releases/tag/11.4.0-beta.1
langlot: https://langlotresearch.com
post-themes: /blog/2026/12/21/keyboardkit-11-4-adds-9-new-physical-keyboard-themes
post-accessibility: /blog/2026/12/21/keyboardkit-11-4-adds-new-accessibility-settings
post-android: /blog/2026/12/03/keyboardkit-android-beta
---

KeyboardKit 11.4 beta is out! This version makes typing faster and more accurate, adds new accessibility and callout settings, adds 20+ languages to Langlot, adds 9 physical skeumorphic themes, and much more.

![KeyboardKit header image]({{page.image}})

We have already written about the new [physical keyboard themes]({{page.post-themes}}) and [accessibility settings]({{page.post-accessibility}}) in two separate posts. This post wraps things up, with a summary of everything that is new in the beta.


## ⚡️ Typing Performance

KeyboardKit 11.4 no longer redraws the entire keyboard as often when you type, which makes typing more responsive. The various contexts also no longer publish unnecessary changes when nothing has changed.

This version also makes typing more accurate. The additional tap area of predicted keys now extends in every direction and uses regular key gestures, which means they show presses and callouts just like their key view.

Fast typers will also be happy to hear that the keyboard no longer inserts text in the wrong order when you press two keys at once, which will minimize the risk of incorrect type order.


## ♿️ Accessibility

KeyboardKit 11.4 makes all themes adapt to the system's "Increase Contrast" setting, and adds its own setting, so users can enable it for the keyboard without affecting the rest of iOS.

![Previews of KeyboardKit themes in high contrast mode]({{page.assets}}accessibility-grid.jpg){:class="plain"}

The accessibility settings screen also has a new long press section, where users can customize the delays that are described below. See [this post]({{page.post-accessibility}}) for more information.


## 🤖 Android

Most of these additions are also coming to [KeyboardKit for Android]({{page.post-android}}), including the themes, the new settings, and Langlot autocomplete in 20+ languages. The Android version number now aligns with iOS.


## 📱 App

The `KeyboardAppHomeScreenVisibility` has new, nested types for each [home screen](/features/app) section. This makes it possible to show and hide individual items, and not just entire sections.


## 💡 Autocomplete

The [Langlot]({{page.langlot}}) engine in the autocomplete plugin now supports 20+ languages, with on-device word suggestions, autocorrections, and next word predictions.

The `.isNextWordPredictionEnabled` setting now also disables local, on-device next word prediction, and this version fixes a `FoundationModels` crash that could happen when such predictions overlap.


## 💬 Callouts

The [callout](/features/callouts) settings have a new `.actionCalloutDelay`, which sets how long a key must be pressed to show the action callout, and a new `.isActionCalloutEnabled` that can be used to disable the callout altogether.

There is also a new `KeyboardCalloutSettingsScreen` that can be used to manage all input and action callout settings. The `KeyboardAppHomeScreen` links to it by default.


## 👈 Feedback

The haptic [feedback](/features/feedback) engine now prepares a new feedback as soon as one is triggered, which reduces the latency of the next one. This makes haptic feedback feel tighter when you type fast.


## ⚙️ Settings

The keyboard settings have a new `.spacebarLongPressDelay`, which sets how long the spacebar must be pressed to trigger its long press action. The `KeyboardSettingsScreen` has a new stepper for this setting.

Both new delays override the `.longPressDelay` gesture configuration. The spacebar delay applies to the spacebar, while the action callout delay applies to most other keys.


## 🎨 Themes

KeyboardKit 11.4 adds a `.physical` theme, with 9 styles that mimic classic computers and typewriters, and a new `.playful` theme that merges `.candyShop` and `.neon`.

<div class="grid col3">
    <img src="{{page.themes}}theme-physical-modelm.jpg" alt="The Model M style, with off-white and gray keys" />
    <img src="{{page.themes}}theme-physical-c64.jpg" alt="The C64 style, with brown keys in a beige case" />
    <img src="{{page.themes}}theme-physical-valentine.jpg" alt="The Valentine style, with black keys in a red case" />
</div>

To make this possible, themes can now define a background image for each button type, and use a new texture background that repeats a small image. See [this post]({{page.post-themes}}) for more information.


## 📕 Conclusion

KeyboardKit 11.4 is a big update that makes typing better for everyone, and adds a lot of new ways to customize the keyboard. Since this is a beta, make sure to test it well before you use it in production.

Don't hesitate to [reach out]({{site.urls.email}}) with your feedback, and see the [release notes]({{page.release}}) for a full list of changes.
