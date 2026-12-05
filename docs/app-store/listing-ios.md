# App Store listing: iPhone

Prep only. Do not paste this into App Store Connect until the open questions in [README.md](README.md) are settled, and do not submit a build from this document.

The product page is one listing, for the iPhone app. The Apple Watch app is embedded in that binary. It does not get its own App Store record. The watch paragraphs below are repeated in [listing-watch.md](listing-watch.md); keep the two copies the same.

Counts are Unicode characters, the same way App Store Connect counts them. A newline counts as one. Spaces count. The fenced blocks are the exact strings to paste.

## Record

| Field | Value |
| --- | --- |
| Name | Impressipes |
| Bundle ID | `ca.brianbancroft.impressipies` |
| Watch bundle ID | `ca.brianbancroft.impressipies.watchkitapp` (embedded, not a separate app) |
| SKU | `impressipes-ios` |
| Version | 0.1.0 (build 1, from `apps/ios/project.yml`) |
| Price | Free. No in-app purchases. |
| Primary language | English (Canada). The app says "Colour" and "Favourite". |
| Category | Food & Drink, secondary Lifestyle. See below. |
| Copyright | 2026 Brian Bancroft |
| Marketing URL | https://impressipes.pages.dev |
| Support URL | Placeholder. Required, and it has to load. See below. |
| Privacy policy URL | Placeholder. Required before submission. Draft in [privacy.md](privacy.md). |

The bundle ID spells the project `impressipies`. The public name is Impressipes. The API already checks Sign in with Apple tokens against `ca.brianbancroft.impressipies`. Keep that ID unless no build has ever been uploaded and you are willing to change the server constant at the same time.

## Name

**11 / 30 characters**

```
Impressipes
```

## Subtitle

**27 / 30 characters**

Indexed for search. It does not repeat the app name. "Recipes" and "list" are left out of the keyword field on purpose.

```
Recipes and one shared list
```

## Promotional text

**153 / 170 characters**

Shows above the description. Not indexed for search. Can be changed later without a new build.

```
Open source, and you run the server. A recipe box and one shared shopping list for your household: web, iPhone, and Apple Watch. No ads, no subscription.
```

## Description

**3185 / 4000 characters**

```
Recipes to impress. One shopping list.

Impressipes is a small recipe book and a shared shopping list for a household. The same recipes and the same lists, on the web, on iPhone, and on Apple Watch.

It is an open-source project, not a paid service. There are no ads, no subscription, and no company collecting your recipes or your lists. Someone in the household runs the server. On first launch the iPhone app asks for that server. Scan the QR code from App setup on the web, or type the address. Then sign in, or paste an invite from the person who runs it. Nobody joins without an invite.

Home shows the next seven days, including what is for dinner tonight. Open the week and pencil in a recipe, or a meal you make from memory, and mark it done when you have cooked it. Suggestions come from recipes your household already has, including favourites and meals you have planned before.

The recipe box on iPhone is for reading, not for writing. Search by name or ingredient. Filter by favourites, want to make, under 30 minutes, or a tag. Open a recipe to see the photo, the ingredients, and the steps. Scale the servings, mark a favourite, save one for later, and keep count of how often you have cooked it. Add the ingredients to a list in one go, scaled to the servings you chose. Writing a recipe, and adding its photo, stays on the web.

The shopping list is what you take to the store. Make a list and give it a name, an emoji, and a colour. Type "2 cans chickpeas" and the quantity is split out for you. Items sit under aisles, and something you have bought before can land in the aisle it used last time. Tick a line off, put it back, clear the basket, or remove one and undo it. While the app is open, changes from other people in the household show up on their own. A tick or a new item made with no signal stays on the phone and is sent when the server is reachable again. Editing an item, deleting one, and clearing the basket need the server.

Sign in with a password, or with an emailed link and a six-digit code. Sign in with Apple is there when the server you use accepts it.

The Apple Watch app crosses items off a list. Pick the list, tap a row, and it moves to Got it. Tap it in Got it to put it back. It is meant for when your hands are full, and it keeps working when the phone is in the car or there is no signal. Those ticks wait on the watch and sync later. Sign in on the iPhone first. The watch cannot add or edit items, and it has no sign-in of its own.

Cook mode, invites, and the household admin live on the web, in any modern browser.

A plain word about privacy. The apps send your household's information only to the server address you entered. The developer of this App Store app receives none of it. That is not a guarantee of privacy. Whoever runs the server, and anyone with access to that server or its storage, can see and change the recipes, the lists, and the accounts. You are trusting your household's server.

You need a server someone already runs, and an account or an invite on it. iPhone on iOS 18 or later. Apple Watch on watchOS 11 or later, paired with that iPhone, for the watch app. Free and open source, under the MIT license.
```

## Keywords

**100 / 100 characters**

Comma-separated, no spaces. Indexed for search. Do not repeat the app name, the subtitle ("recipes", "shared", "list"), or the category names ("food", "drink", "lifestyle"). Apple asks you not to use "app" or "free", and not to use other companies' names.

```
grocery,shopping,household,family,meals,plans,kitchen,cookbook,offline,aisle,self-hosted,dinner,week
```

## What's new in 0.1.0

**178 / 4000 characters**

```
First release. Impressipes on iPhone, for a server you run yourself: the week's meals, the recipe box, and a shared shopping list, with an Apple Watch app for crossing items off.
```

## URLs

| Field | What to enter | Notes |
| --- | --- | --- |
| Marketing URL | `https://impressipes.pages.dev` | Optional in Connect, and this is the one to use. It is the public site, and it already says Web, iPhone, Watch. |
| Support URL | `https://REPLACE-WITH-A-WORKING-SUPPORT-PAGE` | Required. Must be live HTTPS. The marketing site has no contact page today, so do not point Support at it until a person can actually get help there. |
| Privacy policy URL | `https://REPLACE-WITH-THE-HOSTED-POLICY` | Required even when the nutrition label says data is not collected. Publish [privacy.md](privacy.md) first. A GitHub link to this file is a poor fit: Connect follows the URL, and a raw source file is not the policy. |
| Copyright | `2026 Brian Bancroft` | The seller name on the product page comes from the Apple Developer account, not from this line. |

## Categories

- **Primary: Food & Drink.** The app is a recipe box and a shopping list for feeding a household.
- **Secondary: Lifestyle.** The week plan and the household sharing fit here.
- Not Productivity, and not Shopping. Shopping is not an App Store category. Productivity undersells the kitchen.
- Do not choose Made for Kids, and do not put it in the Kids category. A household may include children. The app is not directed at them.

## Age rating

Expect **4+** if the content answers below stay at None. Confirm on the form Apple shows. This note is not a rating Apple has assigned.

Answer None or No for:

- Cartoon or fantasy violence, realistic violence, horror, profanity, sexual content, gambling, contests
- Medical or treatment information
- Messaging and chat. A shared list is not a conversation.
- Advertising
- Unrestricted web access. Settings can open your own server in the browser. The app has no browser and no open web view.
- Made for Kids, parental controls, age assurance

Answer carefully for:

- **Alcohol, tobacco, or drug use or references.** The app ships none. A household recipe can still name wine or beer, because people write their own recipes on the web and the iPhone shows that text. If the form counts content a household might enter, Infrequent/Mild is the honest answer. That often still rates 4+. None is honest only if the form is asking about content you ship.
- **User-generated content.** People in one invited household see each other's recipes, lists, and meal plan. There is no public directory and no way to find another household. If the form's definition is "content other users can see", answer Yes. The app has no report or block tools. See the review risks in [review-notes.md](review-notes.md).

## Left out of the public copy on purpose

These are real parts of the project, and claiming them on the iPhone page would be wrong.

- **Writing recipes, photos, and cook mode.** Web only. Cook mode keeps the screen awake and walks one step at a time. The iPhone shows the steps, shows a timer's length as a label, and has an "I cooked this" count. It does not run cook mode.
- **Invites and admin.** An admin invites people from the web. The iPhone can accept an invite link. It cannot manage the household.
- **Passkeys.** The app has them, and the sign-in screen offers them when the server says so. This binary's associated domains are only `impressipes.bancroft.io`, so a passkey for any other server will not work. The description does not promise passkeys.
- **The MCP assistant.** The server can talk to Claude and other assistants. The iPhone app cannot.
- **Live updates on the watch.** The iPhone holds an event stream while it is on screen. The watch refreshes when opened, when it wakes, and about every 30 seconds while a list is open.
- **A guarantee of privacy.** The description says the opposite, in plain words.
