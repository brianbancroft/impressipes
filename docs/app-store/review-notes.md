# Notes for App Review

Two parts. Paste only the block under [What to paste](#what-to-paste) into App Review Information. The risks under [Do not paste this](#do-not-paste-this) are for you, before you submit.

Replace every `REPLACE-…` token. Do not put a real password in git. Fill it in App Store Connect when you submit.

The notes field allows **4000 characters**. The paste block's count is under that heading.

## What to paste

**2246 / 4000 characters**

```
Impressipes is a companion to a server the reviewer can reach. It is not an account service. The app does nothing useful until it is pointed at a server.

Demo server: https://REPLACE-WITH-DEMO-SERVER
Email: reviewer@REPLACE-WITH-DEMO-SERVER
Password: REPLACE-WITH-DEMO-PASSWORD

The demo household already has recipes, a grocery list with items still to buy, and a meal on today's plan. Please use the email and password above. You do not need an invite, and you do not need to create an account.

How to test:
1. Open the app. On "Find your kitchen", type the demo server address and tap Continue. The camera is only for a QR code from the server's App setup page. Typing the address is enough, including if you deny camera access.
2. Sign in with the demo email and password.
3. Home shows the next seven days. Open a day and you can add or complete a meal.
4. Lists: open the grocery list, add an item such as "2 cans chickpeas", tick one off, and pull to refresh. Other devices on this household would see that change while the app is open.
5. Recipes: open a recipe, change the servings, and tap Add to list.
6. Settings shows the server host. Sign-in & security is where a member can add a passkey or connect an Apple ID. Please stay on the password account for this review.
7. Apple Watch, if one is paired: sign in on the iPhone first, then open Impressipes on the watch. It lists the household's lists. Tap a row to cross it off, then open Got it and tap it again to put it back. Until the iPhone is signed in, the watch only says "Sign in on your iPhone". The watch has no sign-in of its own.

Please use the password. On this build, passkeys and tapping an emailed link to open the app are associated with impressipes.bancroft.io only. The six-digit code from an email still works on any server, but the password account is the path to test. The Sign in with Apple button is on the sign-in screen. It succeeds only when the server is configured for it. The demo account does not need it.

Writing recipes, cook mode, invites, and admin are on the web app at the same server address. The iPhone app reads recipes and runs lists.

The app uses HTTPS only and does not use non-exempt encryption. There are no in-app purchases and no ads.
```

## Do not paste this

These are the review risks in the current app. The listing docs do not remove them.

### 1. The reviewer cannot get in without a demo server

Guideline 2.1 (completeness). A fresh install stops on "Find your kitchen", then on a sign-in screen. There is no sample household inside the binary. If the demo URL, email, or password is wrong, Review will reject for an incomplete app and you will wait out the queue.

Stand up a server you control, seed it, and use a member that already exists. Do not make the reviewer accept an invite or run Docker. Put that URL and password in App Store Connect only.

This is also the practical answer to guideline 4.2 (minimum functionality). The app is a native client: lists, recipes, a week plan, an offline queue, and a watch app. It is not a wrapped website. Reviewers who only see an empty server field sometimes still call that a thin client. A signed-in demo, with data already on screen, is what makes the native features visible.

### 2. Account deletion is missing

Guideline 5.1.1(v). If the app supports account creation, it must let the person start account deletion inside the app.

The iPhone app can create a member. Join with an invite asks for a name, a colour, an email, and a password. There is no delete-account control in the app. The API can disable a member, which is an admin action aimed at the web app, and disabling is not the same as the person deleting their account. Sign in with Apple is offered, and Apple also expects token revocation when an Apple-linked account is deleted. That path does not exist.

This is the most likely functional rejection, and it is independent of how good the demo is. The listing does not claim a delete button. Expect to add one before submission, on the iPhone, against the server the person is signed into. Deleting the app only removes the local session.

### 3. Passkeys, universal links, and the Apple button

The sign-in screen always shows Sign in with Apple, next to email, which is what guideline 4.8 wants to see. The button errors when the server has no Apple configuration. The review notes tell the reviewer to use the password so that error is not the path they grade.

Associated domains in `apps/ios/project.yml` are only `applinks:impressipes.bancroft.io` and `webcredentials:impressipes.bancroft.io`. Consequences for any other host, including a demo host:

- Password sign-in works.
- The emailed six-digit code works if they type it. Tapping the link does not open the app.
- Passkeys do not work, even if that server has passkeys turned on.
- Sign in with Apple can work, because the token audience is the bundle ID `ca.brianbancroft.impressipies`, which the server already verifies. The server still needs `APPLE_TEAM_ID`, and the App ID needs the capability. You do not have to demo that.

Do not list every household's domain as an associated domain. Apple will not accept a wildcard. The public description therefore does not promise passkeys. It says Sign in with Apple works when the server accepts it.

### 4. iPad is in the target

`TARGETED_DEVICE_FAMILY` is iPhone and iPad. A build uploaded that way needs 13-inch iPad screenshots, and Review will open the app on an iPad. The UI is the iPhone layout, and the iPad allows landscape. Either shoot the iPad set in [screenshots.md](screenshots.md), or set the target to iPhone only before you archive. Decide before the first upload you intend to review.

### 5. User-generated content, narrowly

Guideline 1.2 asks social apps for filtering, reporting, blocking, and a published contact. Impressipes has none of those. Content is visible only to people an admin invited onto one server. There is no public feed, no search across households, and no chat. Private household apps are often not held to the social-network bar. A strict reviewer can still ask. The age-rating form's user-generated-content question is the same fact, and it is called out in [listing-ios.md](listing-ios.md).

### 6. URLs that have to exist first

Support URL and privacy policy URL are required, and both must load over HTTPS. The marketing URL `https://impressipes.pages.dev` is fine as the marketing URL. It is not yet a support page or a privacy policy. Publishing [privacy.md](privacy.md) is a step of its own. This pull request does not deploy it.

### 7. Encryption export

`INFOPLIST_KEY_ITSAppUsesNonExemptEncryption` is already `NO`. The app uses ordinary HTTPS. If Connect still asks, answer that you use encryption that is exempt (HTTPS). Do not claim you use no encryption at all.

### 8. Bundle ID spelling

The App Store record must be created with `ca.brianbancroft.impressipies`, matching `project.yml` and `IOSBundleID` in the API. The public name is Impressipes. Renaming the bundle ID after the first upload is not possible. Renaming it before any upload means changing the server's Apple audience at the same time. Listing copy does not do that.

### 9. Smaller items that should not surprise you

- Camera: the purpose string is set. Denying it is fine. Typing the server address works.
- No in-app purchases, so there is no purchase to review. The Paid Applications agreement still has to be accepted in Connect before a free app can be submitted.
- The watch is not a second submission. Notes for the watch are in the paste block.
- Do not promise Android, a hosted sign-up, ads, or a subscription. The app has none.
