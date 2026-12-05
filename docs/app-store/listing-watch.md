# App Store listing: Apple Watch

The watch app ships inside the iPhone app. App Store Connect has one record, `ca.brianbancroft.impressipies`. The watch target `ca.brianbancroft.impressipies.watchkitapp` is embedded, with `SKIP_INSTALL` set, and its companion bundle ID points at the iPhone app. Do not create a second app for the watch.

There is no separate watch name, subtitle, description, keyword field, or promotional text. The product page shows the iPhone listing, plus an Apple Watch screenshot slot, and a badge that the app offers an Apple Watch app once a build containing the watch target is uploaded.

Minimum system: watchOS 11, paired with an iPhone on iOS 18. The watch UI is always dark.

## Paragraph in the iPhone description

This is the watch section of [listing-ios.md](listing-ios.md), copied here so it can be read on its own. If you edit one, edit the other. It sits inside the iPhone description, which has a 4000 character limit for the whole text.

**388 characters.** This is not its own field, so it has no separate limit. It counts toward the iPhone description.

```
The Apple Watch app crosses items off a list. Pick the list, tap a row, and it moves to Got it. Tap it in Got it to put it back. It is meant for when your hands are full, and it keeps working when the phone is in the car or there is no signal. Those ticks wait on the watch and sync later. Sign in on the iPhone first. The watch cannot add or edit items, and it has no sign-in of its own.
```

## Key features, as the iPhone page should be read

Same facts as the paragraph, in the order a reader hits them:

1. Cross items off a shopping list from the wrist.
2. Pick a list. Each row shows the list and how many items are left, or that it is all done.
3. Tap a row to check it off. It moves under Got it. Open Got it and tap the row again to put it back.
4. Meant for full hands: large rows, a haptic when you check an item off.
5. Keeps working when the iPhone is in the car, or when there is no signal. The watch talks to the server itself, with the session the phone handed over. Ticks wait on the watch and sync later. A clock on the row means that tick has not reached the server yet. After a while without a sync, the list says Offline, and the last list you opened is still there.
6. Sign in on the iPhone. Until the phone has handed over a session, the watch says "Sign in on your iPhone". There is no account screen on the watch.
7. You cannot add items, edit them, rename a list, or open a recipe on the watch.

## Copy that stays off the product page

The watch app shows these strings. They are the right empty states in the product, and the wrong screenshots for the store.

| On the watch | Use it in the listing? |
| --- | --- |
| "Sign in on your iPhone" / "Open Impressipes on your phone and your lists show up here." | No. It looks like the app is broken. A reviewer does need to know it. That belongs in [review-notes.md](review-notes.md). |
| "No lists yet. Make one on your iPhone." | No. Shoot a watch that already has lists. |
| "Nothing to get" / "Add items on your iPhone." | No, unless you are showing an empty aisle on purpose. Prefer a list with items. |
| "All done" / "Everything's in the basket." | Optional, as a last frame. Do not lead with it. |
| "Offline" and the clock on a pending row | Optional. Only if the screenshot still looks like a list someone is using. |

## One line, if a watch-only blurb is ever asked for

Not a field in App Store Connect today. **88 / 170 characters**, in case a future form asks for a short watch line.

```
Cross items off the shared list from your wrist, even when the phone is back in the car.
```

## What the watch listing must not claim

- Adding or editing items, recipes, the week plan, or sign-in on the watch.
- A live stream of other people's edits. The watch reloads the open list on a timer.
- That the watch works before anyone has signed in on the iPhone.
- A separate download. Installing the iPhone app installs the watch app on a paired watch.
