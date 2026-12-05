# Screenshot shot list

Sizes below are from Apple's [screenshot specifications](https://developer.apple.com/help/app-store-connect/reference/app-information/screenshot-specifications/), checked 5 December 2026. Re-check that page before export. Apple changes the required device when a new iPhone ships.

Upload JPEG or PNG, up to 10 per device size, no alpha channel. The file's pixel size must be one of the accepted sizes exactly. Do not upscale a smaller capture. Simulator screenshots from the matching device are already the right pixels (`xcrun simctl io booted screenshot`).

The iPhone app is portrait only. Shoot portrait. The first three images are the ones the App Store shows before someone taps through, so they have to carry the product.

Use the demo household, with recipe text you are allowed to publish. The marketing site's examples fit the voice: a recipe called Sunday lasagne (about 1 h 10, serves 6) and a Groceries list with lasagne sheets, crushed tomatoes, ricotta, and basil. Do not screenshot a real family's data, and do not fill the frame with a recipe copied from a publisher.

Status bar: 9:41, full signal, full battery, no personal notifications, no personal account name. If a Settings frame needs a member, use a made-up name such as Sam.

Captions below are words to composite into the image if you design a frame. App Store Connect has no caption field. The whole file, caption band included, still has to be the exact pixel size, and the app UI has to stay large enough to read. A full-bleed screenshot with no caption is also fine, and it is the safer upload.

App previews (optional video, up to three, same pixel sizes, 15 to 30 seconds) are not part of this prep.

## What you must upload

| Slot | Shoot on | Accepted portrait sizes | Required? |
| --- | --- | --- | --- |
| iPhone, Dynamic Island, medium | iPhone 17 Pro, 16 Pro, or another phone Apple lists in that row | 1206 × 2622 or 1179 × 2556 | Yes. This is the size Apple names as required for an iPhone app. |
| iPhone, Dynamic Island, large | iPhone 17 Pro Max, 16 Pro Max, 16 Plus, or another phone in that row | 1320 × 2868, 1290 × 2796, or 1260 × 2736 | Upload this too. Apple's table says the older 6.5-inch size is required if this large Dynamic Island set is missing. Providing both medium and large avoids that. |
| iPad 13-inch | 13-inch iPad Pro (M4 or M5) or 13-inch iPad Air | 2064 × 2752 or 2048 × 2732 | Only if the binary still supports iPad. `apps/ios/project.yml` sets `TARGETED_DEVICE_FAMILY` to iPhone and iPad, so a build uploaded as-is needs this set. Drop iPad from the target before you archive if you do not want iPad review or iPad screenshots. |
| Apple Watch | One model, used for every language | See the watch section | Yes, because the binary contains a watch app. One size covers the watch slot. Use the same size in every localization. |

Landscape sizes exist (the same numbers swapped). Do not upload landscape for the iPhone. The app will not rotate.

You do not need a separate file for every older iPhone. App Store Connect scales the required set down. iPhone Duo sizes are not required for this release. Apple's note says those start in April 2027 for apps built with the iOS 27 SDK.

## iPhone frames

Shoot the same six, in this order, at both the medium and the large iPhone sizes. Same order on both, or the scaled pages will not match.

| # | Screen | What is on it | Caption, if you add one |
| --- | --- | --- | --- |
| 1 | Home | Next seven days. Today has a planned dinner that links a recipe. At least one empty day shows a suggestion from the household's own recipes. | Tonight, and the week ahead |
| 2 | A list, in the shop | Quick-add visible, with a line like "2 cans chickpeas" either typed or just added. Two or three aisle headers. A mix of open items and one already ticked. The list has an emoji and a name. | One list the whole house shares |
| 3 | Recipe | Hero photo or the colour placeholder, title, servings stepper, ingredients with quantities. The Add to list bar is visible. | Scale it, then add it to the list |
| 4 | Recipe box | Search field and the filter chips: Faves, Want to make, Under 30 min, and one tag. A few cards, one marked favourite. | The recipes you actually cook |
| 5 | This week | Sunday through Saturday, one day selected, one meal filled in with a recipe and one slot still empty. | Pencil in the week |
| 6 | Find your kitchen | First-launch server screen: the mark, "Find your kitchen", Scan QR code, and the address field. No error banner. | Your server. Not ours. |

Do not lead with sign-in. Frame 6 is last because it explains the product, and a login wall as frame 1 looks like the app is empty.

Optional, only if you still have room under 10:

- Sign-in, showing the password field and the Sign in with Apple button, so the page matches what Review will see. Do not put it in the first three.
- Settings, with the demo server's host in the Server row. Skip it if the set already feels long.

Do not shoot:

- Cook mode. It is not on iPhone.
- A recipe editor. Writing a recipe is on the web.
- The camera permission alert as the hero. If you show the QR scanner, show it aimed at a code, with the purpose already allowed.
- A passkey sheet. Passkeys in this binary are tied to `impressipes.bancroft.io`.
- An error, an empty recipe box, or "Couldn't load".

## iPad frames, if you keep iPad support

Same six screens, same order, portrait, at 2064 × 2752 (or 2048 × 2732). The layout is the iPhone layout on a large canvas: two-column recipe cards, generous margins. Do not pretend it is an iPad-specific design. Check that nothing collides in landscape anyway, because the iPad target allows rotation even though the screenshots should stay portrait.

If you remove iPad from `TARGETED_DEVICE_FAMILY` before the archive, skip this set.

## Apple Watch frames

Pick one size and export every watch image at that size. Recommended: **416 × 496**, which Apple lists for Series 12, Series 11, and Series 10. Other accepted sizes, if you would rather match a watch you own:

| Pixels | Watches Apple lists |
| --- | --- |
| 422 × 514 | Ultra 4, Ultra 3 |
| 410 × 502 | Ultra 2, Ultra |
| 416 × 496 | Series 12, Series 11, Series 10 |
| 396 × 484 | Series 9, Series 8, Series 7 |
| 368 × 448 | Series 6, Series 5, Series 4, SE 3, SE 2, SE |
| 312 × 390 | Series 3, Series 2, Series 1 |

The watch face is a tall rounded rectangle. Leave the system clock. Do not letterbox a phone screenshot.

| # | Screen | What is on it | Caption, if you add one |
| --- | --- | --- | --- |
| 1 | Lists | Two or three lists. One shows a remaining count, one shows a check because it is done. Emoji and the colour bar are visible. | Pick a list |
| 2 | One list | Unchecked items under aisle headers. Quantities visible. A finger is not required; the tap target is the row. | Hands full. Cross it off. |
| 3 | Got it | Got it expanded, one item struck through, the others still to get above it. | Put back what you didn't mean |
| 4 | Still working offline | The same list, with Offline or a clock on a row that has not synced. Only use this if it still looks like a list in use. Drop it if it looks like an error. | Works when the phone is in the car |

Do not upload the "Sign in on your iPhone" screen.

Stage frame 4 by signing in, opening a list, then turning the network off and ticking one row. The clock is the pending mark. The Offline line appears after the last successful sync is old (the app uses about 10 minutes), so a fresh capture may show the clock without the Offline line. The clock alone is enough.
