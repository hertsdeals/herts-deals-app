# Herts Deals app – notes for Claude

The iPhone and Android app for Herts Deals (hertsdeals.co.uk), a local guide to deals, independent businesses and town information across Hertfordshire. The owner is Dan, who runs the business alone and isn't a developer: explain things in plain English and keep changes simple to review.

## How it fits together
- `www/` is the app itself: one page (`index.html`), plus `native.js`, fonts and images. It is wrapped for the stores with Capacitor (`android/`, `ios/`).
- Data comes live from the website: `https://hertsdeals.co.uk/wp-json/hd/v1/app` (deals, businesses, towns, categories, events, guides). `www/feed.json` is a bundled copy for first launch offline; Codemagic refreshes it at build time.
- The feed is built in WordPress (Code Snippets, "Herts Deals app: data feed", snippet 177), not in this repo. If a change needs new data, say so: it has to be made on the website.
- Builds run in Codemagic (`codemagic.yaml`): Android test APK, Android release (Google Play internal track), iPhone release (TestFlight).

## Rules
- Accuracy first. Never invent deals, prices, opening times or facts; show only what the feed provides.
- Nothing may slow down the website. Don't add heavy requests to the feed; cache on the phone.
- Brand: navy `#0D3B66`, red `#BC1B22`. Headings in Caudex, everything else in Inter (both bundled in `www/fonts`).
- A "star" on a deal means it is exclusive to Herts Deals. Don't use the word "Verified".
- Never commit keys, passwords or signing files. Store keys live in Codemagic.
- After changing `www/`, run `npx cap sync` so the native projects pick it up.

## Notifications, towns and favourites
- No accounts. Choices are stored on the phone: `hd_prefs` (towns, interests, notify, onboarded), `hd_favs` (favourite businesses), `hd_saved` (saved deals).
- First open shows the welcome screens (towns, interests, notifications). Settings is at `#settings`; the "My Herts" tab has For you / Favourites / Saved.
- Push uses `@capacitor-firebase/messaging` with Firebase topics: `all`, `town_<location id>`, `biz_<company id>`, `cat_<category id>`. Logic is in `www/native.js` (`hdNative.push`).
- The website sends a notification when a deal goes live: Code Snippet "Herts Deals app: push notifications" (copy in `website/push-notifications-snippet.php`). The Firebase key is uploaded at Tools > App notifications (stored in the option `hd_fcm_service_account`, or `HD_FCM_SERVICE_ACCOUNT` in wp-config.php); it does nothing without a key. Quiet hours 8pm to 9am. Status at Tools > App notifications.
- Never commit the Firebase service account key.
- `native.js` must load before the main app script: when there is a saved feed the app starts immediately, and `hdNative.ready()` (which hides the splash screen, `launchAutoHide: false`) has to exist by then. native.js also hides the splash after 5s as a safety net.
- Deal grids use `repeat(2,minmax(0,1fr))`; plain `1fr` let long business names widen a column and the page scroll sideways.

## iPad and Mac layout
- One stylesheet serves every screen. The side margin is the variable `--gx` (18px on phones); use `var(--gx)` for any new horizontal padding, never a fixed 18px.
- The iPad block (`@media (min-width:744px) and (min-height:600px)`, near the end of the styles) turns the tab bar into a side rail (`--rail` 92px, 236px with logo and labels at 1100px+), centres content (`--maxw` 1080px for tabs, 820px for detail pages, via `--side`), makes grids and lists multi-column, shows car park cards side by side and opens pop-up panels in the middle. The height condition keeps phones turned sideways on the phone layout; Split View strips under 744px also use the phone layout.
- Macs with Apple chips run the iPad app (enabled in App Store Connect > Pricing and Availability), so they get the same layout plus hover effects (`hover:hover` block).
- Test at 744×1133 (iPad mini), 820×1180 (Air portrait), 1180×820 (landscape) and 402×874 (iPhone) before shipping a layout change.

## Town guides
- Town pages show the full local guide from the website: at a glance, markets, shops, parking (car park cards with tap-to-copy pay-by-app codes and Directions, price tables, bus routes folded), landmarks, FAQs and nearby towns.
- Source of truth is the website: term meta `hd_town_guide_new` (else `hd_town_guide`) and `hd_town_glance` on each Location (snippet 166 shows it on the site). The old feed field `towns[].guide` only reads `hd_town_guide`, which is out of date; don't use it for new work.
- Endpoint `GET /wp-json/hd/v1/towns` (snippet copy: `website/town-guides-snippet.php`) returns `{version, towns:{id:{glance, guide, nearby}}}`, cached and rebuilt when a town or deal is saved. It also adds `towns_version` to the main feed. The app downloads it only when that version changes and keeps it in localStorage `hd_tg`. `www/towns.json` is the bundled copy (Codemagic refreshes it).
- The app turns the guide HTML into native pieces in `townGuide()` in `index.html`. It relies on the guide's classes: `hp-card`, `hp-meta`, `hp-dir`, `hp-note` ("Pay-by-app location code"), `hp-table`, `<details>` FAQs, `<h4>By bus`.
- Each car park code note is followed by its own paragraph naming the app(s), `<p class="hp-note hp-apps">` (added 29 Dec 2026; a separate paragraph so app versions before 1.2 still show it as text; newer versions fold it into the code box and also accept an inline `<span class="hp-apps">`): "Use it in the PayByPhone app." (Dacorum, North Herts, St Albans), "Use it in the RingGo app." (Broxbourne), "Use it in RingGo, PayByPhone, JustPark, APCOA Connect, AppyParking or Caura." (East Herts and Welwyn Hatfield, National Parking Platform since 14 Jan 2026), "Use it in RingGo, JustPark or another National Parking Platform app." (Watford, NPP since Sept 2026). One app goes in the label ("PayByPhone code · tap to copy"); several show as a "Works in …" line. Hertsmere (PayByPhone) doesn't publish codes; Three Rivers has no app (pay by plate); Stevenage car parks are card only. Edit guides with the admin-only `POST /wp-json/hd/v1/townguide` (`term_id`, `html`, `draft:1` writes `hd_town_guide_new`); read with `GET /hd/v1/townguide-get?term_id=`.

## Featured deals
- Dan chooses home-screen featured deals at Tools > App featured deals (snippet copy: `website/featured-deals-snippet.php`), in order, with optional end dates. The feed gets `featured: [{id, until}]`. Featured deals show first (first in the chosen town if one is picked), labelled "Featured". Paid placement must stay labelled.

## App icon
- White background, red logo (`#BC1B22`). Vector source: `assets/source/herts-deals-logo-traced.svg` (traced from the website logo).
- Icons are made straight from the SVG by a script (not capacitor-assets), so they stay sharp: Android adaptive foreground at full size per density (108dp: 432px at xxxhdpi), logo 53% wide so it fits the round mask; background white; legacy and round icons at 48dp; iOS 1024px with the logo 74% wide, no transparency.
- `mipmap-anydpi-v26/ic_launcher.xml` and `ic_launcher_round.xml` use the layers directly, with no 16.7% inset (the inset made a 192px layer stretch and look blurry).
- Test builds must be started from the branch the work is on; build 6 came from `main` and still had the old blue icon.

## Accounts and store setup (status 25 Nov 2026)
- Apple: team Herts Deals Ltd, Team ID 2Q455TPTMZ. App ID `uk.co.hertsdeals.app` registered with Push Notifications. App Store Connect app "Herts Deals" (Apple ID 6839207282, SKU HERTSDEALS1, English U.K.). App Privacy published: Device ID only, App Functionality, not linked, no tracking. Privacy policy https://hertsdeals.co.uk/privacy-policy/ (section 8 covers the app).
- APNs key "Herts Deals push", Key ID B54QG8HMXC (Sandbox & Production), uploaded to Firebase for development and production. Dan holds the .p8; it can't be downloaded again.
- Firebase project `herts-deals`. The WordPress push snippet has its service account key installed and checked.
- Google Play: fees paid, waiting on account verification. Data safety form still to do after that (answer to match Apple: device ID for app functionality only).
- Codemagic (Dan's personal account, 500 free macOS minutes a month; builds can queue ~15 min). Android test build works. The iPhone TestFlight workflow still needs an App Store Connect API key added as the Codemagic integration "Herts Deals". The Android release workflow needs the upload keystore and the Google Play service account.

## Where things stand
- 2 Dec: branch `push-notifications-and-favourites` merged into `main` (fast-forward) at Dan's request. Build from `main` from now on.
- Debug APKs from Codemagic aren't signed with the same key each time, so Dan must uninstall the old test app before installing a new one.
- 25 Nov: town guides and featured deals built in the app. The two website snippets above still need installing in Code Snippets (my attempt to install them was blocked; Dan to approve or paste them). Until then the app uses the bundled `www/towns.json` and no featured list.
- To do: Dan tests build #5 (reopen several times, test notification to topic `town_249` = Hertford from the Firebase console); then iPhone TestFlight setup; Play Data safety; store listings (screenshots, descriptions); merge to main and submit.
- 30 Nov: first iPhone build (build 2) uploaded and processed. Signing: Apple Distribution certificate generated in Codemagic, App Store profile "Herts Deals App Store" fetched into Codemagic. TestFlight test info filled in (contact Daniel Wallis, dan@hertsdeals.co.uk). Groups: internal "Herts Deals team", external "Herts Deals testers" with public link https://testflight.apple.com/join/1NbnZXVC (active once Apple approves the build). Export compliance: app uses only standard HTTPS, so Info.plist sets ITSAppUsesNonExemptEncryption to false. Dan has no iPhone; testing is by friends via the public link.
- 2 Dec: version 1.0 released on the UK App Store (iPhone layout; iPads ran it stretched). Version 1.1 = iPad/Mac layout + clearer guide-card titles (dark fade behind text on photos); MARKETING_VERSION 1.1. iPad 13-inch App Store screenshots (2064×2752) made from the app at 1032×1376 @2x.
- 2 Dec: Play Console checked. Organisation account (Herts Deals Ltd, verified), so no 12-tester closed test needed. App uk.co.hertsdeals.app is a draft with an internal testing release (1 Dec). Setup 11 of 12 done (Data safety, content rating, store listing etc. done); only 'app category and contact details' left. Then: production release (AAB from Codemagic android-release, uploaded by hand the first time) and Google review.
- 2 Dec 21:47: iPhone 1.1 (build 3) submitted for App Review, release set to manual (press 'Release this version' once approved). iPad 13-inch screenshots replaced with branded iPad-layout ones (old ones still in Media Manager asset library).
- 3 Dec 09:40: Android 1.1 (versionCode 2) live on internal testing (join https://play.google.com/apps/internaltest/4699418837334137990); same build promoted to production, UK only, sent to Google for review with all store setup changes. Managed publishing off, so it goes live when approved. Apple approved iPhone 1.1 at 02:32; waiting for 'Release this version' (Dan to sign in to App Store Connect).
