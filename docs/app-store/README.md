# App Store listing, prep only

Copy for the Impressipes iPhone app and its Apple Watch companion. Nothing in this folder has been entered in App Store Connect, and nothing here submits a build.

The page is one listing. The watch app is part of the iPhone binary (`ca.brianbancroft.impressipies` and `ca.brianbancroft.impressipies.watchkitapp`). Do not create a second app record for the watch.

| File | What it is |
| --- | --- |
| [listing-ios.md](listing-ios.md) | Name, subtitle, promotional text, description, keywords, What's new for 0.1.0, URLs, categories, age rating. Each limited field has its character count. |
| [listing-watch.md](listing-watch.md) | The watch paragraph as it appears in the iPhone description, the features that paragraph is making, and the watch strings that should not be screenshots. |
| [privacy.md](privacy.md) | Nutrition-label answers (Data Not Collected, no tracking), and a privacy policy draft to publish before submission. |
| [screenshots.md](screenshots.md) | Shot list and the pixel sizes Apple requires for iPhone, iPad (if the binary still includes it), and Apple Watch. |
| [review-notes.md](review-notes.md) | Notes to paste for App Review, with a placeholder demo server and password, plus the review risks to deal with before you submit. |

Character counts are Unicode characters (`len` of the string). Newlines and spaces count. The fenced block is the exact paste, with no extra blank line inside the fence. Limits used: name and subtitle 30, promotional text 170, description and What's new 4000, keywords 100, App Review notes 4000.

The copy was checked against the iPhone and watch apps in `apps/ios`, `apps/ios/project.yml`, the API, and the web app, and against the public site at https://impressipes.pages.dev. It claims only what those apps do.

## Open questions

1. **Support URL.** Connect requires a live page. https://impressipes.pages.dev has no contact path. Where should someone write for help: a new page on that site, an email, or GitHub issues?
2. **Privacy policy URL.** The draft is in [privacy.md](privacy.md). It needs a public page, a contact email in the last line, and a URL that does not 404. `https://impressipes.pages.dev/privacy` is the obvious place, and it does not exist yet.
3. **Demo server.** Review needs a URL, an existing member, and a password, entered in App Store Connect and not committed here. Who runs that server, and is it seeded with recipes, a list, and today's meal?
4. **Account deletion.** The iPhone app can create a member from an invite, and it cannot delete one. That is the strongest App Review risk in [review-notes.md](review-notes.md). Should deletion land before any submission?
5. **iPad.** The Xcode target includes iPad, so the upload needs 13-inch screenshots and Review will try an iPad. Keep that, or make the archive iPhone-only?
6. **Copyright and the policy contact.** The listing assumes "2026 Brian Bancroft" and a personal contact. Say if the seller name on the Apple Developer account should appear differently.
