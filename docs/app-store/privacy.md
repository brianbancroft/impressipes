# Privacy: nutrition label and policy

Two different jobs live in this file.

1. How to answer App Privacy in App Store Connect (the nutrition label). That part stays in the repo.
2. A privacy policy draft you can publish as a public page. App Store Connect requires that URL before you submit, including when the label says you collect nothing. The draft starts at [Privacy policy](#privacy-policy). Publish that section on its own. Do not publish the nutrition-label notes above it as if they were the policy.

Nothing here has been entered in App Store Connect.

The iPhone and watch binaries already agree with the label below. `apps/ios/Shared/PrivacyInfo.xcprivacy` sets `NSPrivacyTracking` to false, leaves `NSPrivacyTrackingDomains` empty, and leaves `NSPrivacyCollectedDataTypes` empty. If you ever declare collected data in App Store Connect, update that manifest in the same change. Apple compares the two.

## Nutrition label

**Recommended answer: Data Not Collected.**

Also answer **No** to tracking. Do not request App Tracking Transparency. The app does not use the advertising identifier.

Apple's definition of "collect", from [App privacy details](https://developer.apple.com/app-store/app-privacy-details/): transmitting data off the device in a way that lets you, or a third-party partner, access it for longer than it takes to service the request. A third-party partner there means an analytics tool, an ad network, a third-party SDK, or another vendor whose code you put in the app.

This app does not meet that definition.

- The only server it talks to is the one the person entered, or the one an invite link pointed at. You do not operate that server for them, and you do not receive a copy.
- The iOS and watch targets link the generated API client in this repo. They do not link an analytics SDK, a crash reporter, or an ad SDK.
- Sign in with Apple uses Apple's framework. Data Apple collects on its own is Apple's to disclose. You are not responsible for it. The identity token is sent to the household's server, not to you.
- The camera reads a QR code on the device. The picture is not stored and not uploaded.

### What leaves the device, and where it goes

This table is why the label can say "not collected" and the policy still has to be honest. The household server receives all of it. You do not.

| Data | When | Where it goes |
| --- | --- | --- |
| Server address | First launch, a pasted invite, or a later QR scan | Saved on the device. Used as the only API host. |
| Name, colour, email, password | Accepting an invite, or editing sign-in on the device | The household server |
| A random id (`ios-` plus a UUID) | Accepting an invite | The household server, stored with the member. It is not the advertising identifier. |
| Password, emailed code, passkey, or Apple identity token | Sign-in | The household server, so it can check them |
| Recipes, list items, meal plan | Ordinary use | Read from and written to the household server |
| Recipe photos | Opening a recipe | Downloaded from the household server for display. The iPhone app does not upload photos. |
| `X-Impressipies-Client: ios` or `watch` | Every API request | The household server, for its activity feed. Not a device id. |
| IP address | Any request | Visible to whoever runs that server, in the ordinary way a web server sees a client. Not sent to you. |

### What stays on the device

- The session token, in the keychain.
- The server address, in UserDefaults (`CA92.1` in the privacy manifest: the app stores which server this install uses).
- A cache of lists, so a tick or a new item still works with no signal, and is sent later.
- Appearance (system, light, or dark), on the iPhone.

Signing out, or deleting the app, drops that local copy. It does not delete anything on the server.

### Do not tick these types

Leave Name, Email, User ID, Device ID, Photos, Other User Content, Product Interaction, and Diagnostics off the label. They are either on-device only, or they go to a server you cannot access. Ticking them would say you collect household data. You do not.

Do not tick Precise Location, Contacts, Health, Financial Info, or Browsing History. The app does not use those APIs.

### When the answer would change

Change the label, the manifest, and the policy together if any of these become true:

- You add analytics, crash reporting, or any SDK that receives usage data.
- You run a hosted Impressipes that App Store users are signed into by default, and you can read their recipes or lists.
- The fallback host below starts receiving household data on a normal install.

The binary contains `https://impressipes.bancroft.io` as a default API host (`APIConfig.defaultServer`). On a normal first launch the iPhone does not call it: no server is selected until the person scans a code, types an address, or pastes an invite. The watch builds a client against that default only until the phone hands over a server, and it does not sign in until a session exists. An old install that has a keychain session and no saved server address can fall back to that host. That host is one household's server, not a collection service for App Store users. Keep it that way, or the "Data Not Collected" answer stops being true.

The optional-disclosure exceptions on Apple's page (feedback forms, product-improvement opt-in, financial apps, health research) do not apply. Nothing here is "optional to disclose" because nothing is collected by you.

## Privacy policy

Publish the text below as its own page. Replace the bracketed contact line first. Set the privacy policy URL in App Store Connect to that page. A 404 fails submission.

Suggested home, once it exists: `https://impressipes.pages.dev/privacy`. That URL is not live today.

---

# Privacy policy for Impressipes on iPhone and Apple Watch

Last updated: 5 December 2026

Impressipes is an open-source recipe book and shared shopping list. The iPhone app and the Apple Watch app are companions to a server you run, or that someone in your household runs. This policy covers those two apps.

## Where your information goes

The apps send information only to the server address you enter, or to the server an invite link points them at. That is a server your household already runs.

The developer who publishes the App Store apps does not receive your recipes, your lists, your meal plan, your name, or your email. There is no Impressipes account service in the middle, no advertising network, and no analytics account.

There is no guarantee of privacy. These apps do not hide the household's data from the household. Whoever runs the server, and anyone who can edit that server or its storage, can see and change the recipes, the lists, the meal plan, and the accounts. If you did not set the server up, you are trusting the person who did.

## What the apps send to that server

Signing in, or accepting an invite, sends what you type: your name, a colour, your email, and a password if you set one. Accepting an invite also sends a random id for that phone, which the server stores with your member account. It is not used to track you across other apps.

Sign in with Apple sends Apple's sign-in token to that same server, so the server can check it is you. A passkey is checked by that server too. Apple runs Sign in with Apple and iCloud Keychain under Apple's own privacy policy. The developer of Impressipes does not receive those tokens.

After you are signed in, the apps read and write that household's recipes, shopping lists, and meal plan. The iPhone can add and edit list items. The watch can tick items off and put them back. Photos on a recipe are loaded from the server so you can see them. The iPhone app does not upload photos.

Each request tells the server whether it came from the iPhone or the watch, so the household's own activity feed can say which one changed a list. That note stays on your server. The server also sees your IP address, the way any web server sees the device that connected to it.

The camera is used only to scan the QR code that sets the server address. The picture is not saved and is not uploaded. You can type the address instead.

## What stays on your devices

The sign-in token is kept in the keychain. The server address is kept on the device. A copy of your lists is kept so a tick, or a new item on the iPhone, still works with no signal, and is sent when the server can be reached again.

Signing out, or deleting the app, removes that copy from the device. It does not remove anything from the server.

## What these apps do not do

No ads. No subscription. No sale of information. No tracking across other companies' apps or sites. The iPhone and watch apps do not include an analytics or crash-reporting SDK. The developer does not get a feed of what your household cooks.

## Email

If your server sends a sign-in message or an invite, that mail is sent by the server, through whatever mail provider the person who runs the server has configured. The App Store apps do not send mail. The developer does not receive those messages.

## Children

Impressipes is a household tool. It is not a service directed at children, and the developer does not collect children's information. A household can still put a child's name on a member account. That account lives on the household server. The person who runs the server is the one who can see it.

## Removing information

Deleting the app removes the session from your iPhone and, when the phone signs out, from the watch. Your recipes and lists stay on the server until someone with access to that server removes them.

An admin can disable a member from the web app. The iPhone app does not yet have a button that deletes an account. To remove a member account, ask the person who runs your server.

## Changes

If this policy changes, the date at the top changes with it. The App Store privacy label is updated when the apps' behaviour changes.

## Contact

[Replace with an email address before publishing this page.]

---
