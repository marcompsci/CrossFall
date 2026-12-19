# Crossfall — Apple App Review compliance report

_Audit date: 16 October 2026 · Version 1.1, build 17 · Commit after bf4d28d_  
_Re-audited 12 November 2026 after phases 18–47 and the Quick Daily widget (section 7), and again 19 December 2026 after phases 48–267 and the 1.1 submission: see section 8, which supersedes sections 6 and 7._

This report checks Crossfall against the App Review Guidelines and Apple's developer requirements as I understand them on the audit date. Apple's reviewers make the final decision, and nothing here guarantees approval of either TestFlight or the App Store.

## 1. What the app is

| Layer | What's actually in the repo |
| --- | --- |
| Native shell | SwiftUI app (`Crossfall/CrossfallApp.swift`) hosting one `WKWebView`. iOS 16.0+, iPhone and iPad (`TARGETED_DEVICE_FAMILY = 1,2`). |
| Game | One bundled HTML/JS file (`web/crossfall.html` → `Crossfall/index.html` via `scripts/build_index.py`), served from the app bundle by `BundleSchemeHandler` at `crossfall://app/`. |
| Native bridges | `theme`, `gc` (Game Center), `share`, `haptic`, `iap` (StoreKit 2), `notify` (local notifications), `status`, `say` (AVSpeechSynthesizer), `locate` (CoreLocation, one shot). |
| Widget | `CrossfallWidget` (WidgetKit), reads a small snapshot from app group `group.com.phoronomicstudios.crossfall`. |
| Purchases | One non-consumable, `com.phoronomicstudios.crossfall.pro` ($4.99). |
| Backend | **None.** No accounts, no server, no database, no analytics, no third-party SDKs, no Swift packages or CocoaPods. |
| Storage | `localStorage` inside the web view, plus `UserDefaults` (app group) for the widget. |
| CI | `.github/workflows/release-gate.yml` (new): Linux static gate + smoke test; macOS unsigned Release simulator build. |

Because there is no backend, no login and no messaging, guidelines 4.7, 4.8 and 5.4 don't apply, and Supabase/Firebase rules, token storage and server-side authorization have nothing to check.

## 2. Findings

Severity: **BLOCKER** stops TestFlight external review or the App Store, **HIGH** is a likely rejection, **MEDIUM** is a possible rejection or user harm, **LOW** is hygiene.

| # | Guideline / requirement | Where | Sev. | Problem | Fix | Done? | How verified |
|---|---|---|---|---|---|---|---|
| 1 | 5.1.1, privacy manifests (required-reason APIs; ITMS-91053) | `Crossfall/`, `CrossfallWidget/` | HIGH | No `PrivacyInfo.xcprivacy` in the app or widget, but both use `UserDefaults`. | Added both manifests: UserDefaults CA92.1 + 1C8F.1 (app), 1C8F.1 (widget); coarse location declared (not linked, no tracking); `NSPrivacyTracking` false. Added to both Copy Resources phases. | Yes | `release_gate.py` parses both and checks the reasons and the Resources phase; CI `plutil -lint` and checks they are inside the built `.app`/`.appex`. |
| 2 | 5.1.1(i), privacy policy accuracy; 5.1.2 | `docs/app-store/PRIVACY.md` | HIGH | Policy said "no data collected" and didn't mention location, journal, Game Center friends, widget or speech. That contradicts the App Privacy label (Coarse Location) published 15 Oct. | Rewrote the policy to match the code (data stays on device, one-shot approximate location matched to a built-in city list, Game Center, purchases, notifications, widget, journal delete-all, backup-code warning). | Yes | Read against the code paths (`spLocate`, `JR`/`QS`, `gc`, `iap`, `notify`); gate checks the topics are present. |
| 3 | 5.1.1(i), privacy policy reachable inside the app | `web/crossfall.html` Settings + drawer | HIGH | No privacy policy or support link anywhere in the app. | Added **Privacy policy** and **Help & support** to Settings and the ☰ drawer; links open in Safari. | Yes | `smoke_test.py` finds both links; gate checks both URLs are in the bundle. |
| 4 | 2.1 completeness / stability | `CrossfallApp.swift` | HIGH | If iOS killed the web content process (memory pressure in the background), the app showed a blank white screen until force-quit. | `webViewWebContentProcessDidTerminate` reloads `crossfall://app/index.html` (progress is in `localStorage`, so nothing is lost). | Yes | Code review + gate check. **Needs a device test** (kill via memory pressure isn't reproducible in CI). |
| 5 | 2.1 / 2.5.2 (no navigation to remote content in the shell) | `CrossfallApp.swift` | MEDIUM | No navigation delegate: a tapped `https:` link would load a web page *inside* the game with no way back. | `decidePolicyFor` allows only `crossfall:`, `about:`, `data:`, `blob:`; `https`/`http`/`mailto` open in Safari; `createWebViewWith` returns nil. | Yes | Code review; gate check. Needs a device tap test of the Privacy link. |
| 6 | 5.1.1 / privacy label accuracy | `web/crossfall.html`, `build_index.py` | MEDIUM | The app loaded Google Fonts from `fonts.googleapis.com` on every launch, which sends the IP address to Google and isn't in the privacy label. Also failed offline. | Bundled the five font files (SIL OFL 1.1, licence in `Crossfall/Fonts/OFL.txt`); the build script strips the Google links and asserts it did. The app now makes **no network requests of its own**. | Yes | `smoke_test.py` blocks and records every http(s) request: zero. Gate checks no remote `src/href/url()`. |
| 7 | 2.5.2 / security hygiene | `CrossfallApp.swift` | LOW | `isInspectable = true` in Release builds lets anyone attach Safari Web Inspector. | Wrapped in `#if DEBUG`. | Yes | Gate checks it; negative test (guard removed) fails as expected. |
| 8 | 5.1.1(iii) data minimization | `CrossfallApp.swift` location manager | — (pass) | Only a city is needed. | Already compliant: `desiredAccuracy = kCLLocationAccuracyReduced` gives approximate location only. (An extra `NSLocationDefaultAccuracyReduced` build setting I added was ignored by Xcode, as the CI bundle check showed, so it was removed.) | Already compliant | Gate checks the Swift setting. |
| 9 | 1.4.1 / age rating (wellness) | Check-in, reflection, journal | MEDIUM | Mood check-in and journal could read as wellness advice. | Added an in-app note ("a game, not therapy" + 988) to the journal, a **Delete all** button, and the same note in the policy. No health claims anywhere. Age rating must keep "Health or Wellness Topics: Yes". | Code: yes. Rating: **manual** | `t4.py` (journal + backup), smoke test; age rating checked by hand in App Store Connect. |
| 10 | 2.3.1 / 2.3.12 accurate metadata | `WHATS-NEW-1.1.md`, review notes | MEDIUM | What's New and review notes describe build 16 only; build 17 adds Word Trail, Ladder, power-ups, Fever, achievements, insights, Word of the day, journal, Pass & Play, Marathon and a time-limited Spooky Season (15 Oct–2 Nov). | New text in `docs/app-review-notes.md` and `WHATS-NEW-1.1.md`. The Spooky Season wording says it is seasonal, so the reviewer isn't surprised if it's gone. | Yes (docs) | Read-through. Paste into App Store Connect is **manual**. |
| 11 | 5.1 / 1.2 — safe handling of shared content (HTML injection) | `web/crossfall.html`: `renderRush` clue prompt, `parseWordList`, `buildCustom` | **HIGH** | **Found and fixed in this audit.** A crafted puzzle code (`CF1.…`) with HTML in a clue ran script when that clue came up in a rush. Script in the web view could read the journal from `localStorage`, call the native bridges, or `fetch()` it out. Challenge nicknames were already safe (whitelisted characters). | Clue and title text from shared codes is stripped of `<` `>` on import (`parseWordList`, `buildCustom`) and the rush prompt now uses `esc()`. | Yes | New smoke-test check plays a code with `<img onerror>` in the title, clues and nickname. It **fails on the old code** and passes on the fix. |
| 11b | 1.2 user-generated content | Puzzle maker codes, challenge nicknames | LOW | Players can share codes holding custom word lists and a nickname. There's no server, feed, chat or profile: content only appears after the recipient pastes a code themselves, like a message from a friend. | No moderation backend exists and none is claimed; this sharing model doesn't need one. Described in the review notes. | N/A | Code review of `readCustomCode`, `readChalCode`, `readMiniCode`. |
| 11c | 2.1 completeness (no dead ends) | `openDrawer`, `openSpooky` | MEDIUM | **Found in this audit.** After 2 Nov the Spooky Season menu item stayed visible and opened a "0 days left" screen whose puzzles refused to start. A reviewer seeing it in November would hit a dead end. | The menu item is hidden outside 15 Oct–2 Nov (the home tile already was). | Yes | Clock-faked test on 20 Oct, 3 Nov and 5 Jan: shown, hidden, hidden; no errors. |
| 12 | 3.1.1 in-app purchase | `CrossfallApp.swift` (`iap`) | — (pass) | Digital unlock must use IAP, with restore. | StoreKit 2 `Product.purchase()`, `.pending` and `.userCancelled` handled, `Transaction.currentEntitlements` at launch, `revocationDate` re-locks refunded purchases, **Restore purchase** calls `AppStore.sync()`. No external purchase links. | Already compliant | Gate checks; smoke test finds Restore. Sandbox purchase/refund test is **manual**. |
| 13 | 3.1.2 subscriptions | — | — | No subscriptions. | — | N/A | — |
| 14 | 5.1.1(v) account deletion | — | — | No accounts, so no deletion requirement. Players can still delete the journal and all data (delete the app). | — | N/A | — |
| 15 | 4.8 login services | — | — | No login. Game Center is optional. | — | N/A | — |
| 16 | 4.2 minimum functionality | Whole app | LOW | Web-view apps can be rejected as "repackaged websites". | Mitigated: all content is bundled and works offline, plus native Game Center, StoreKit, a widget, local notifications, haptics and speech. 700+ puzzles. | N/A | Smoke test offline (all network blocked) plays a full game. |
| 17 | 2.5.2 no downloaded code | Whole app | — (pass) | — | No `eval` of remote content, no remote scripts (gate checks). | Already compliant | Gate. |
| 18 | 5.2 intellectual property | Fonts, art, music, word lists | LOW | Fonts were remote; now bundled under OFL with the licence. Icons are original letter tiles, music is original. Sports "hometown legends" names real athletes in trivia clues only (factual, no likeness, no endorsement implied). | Licence file added. | Yes | `Crossfall/Fonts/OFL.txt`. |
| 19 | Export compliance | pbxproj | — (pass) | `ITSAppUsesNonExemptEncryption = NO` is correct: only Apple's own HTTPS (StoreKit/Game Center), no custom crypto. | — | Already compliant | Gate; CI prints the built key. |
| 20 | 2.2 beta testing / TestFlight agreements | App Store Connect | **Verify** | External TestFlight review can't start unless the current agreements are accepted in App Store Connect › Business. Earlier in the session this looked outstanding; I can't see App Store Connect from here. | Omari: open **Business** and accept any pending agreement. | **Manual** | Not verifiable from the repo. |
| 21 | 2.1 — support contact | `SUPPORT.md` | LOW | Support is GitHub issues only. Acceptable, but many players don't have GitHub. | Recommend a dedicated support email (not a personal address) on the support page and the TestFlight feedback field. | No (owner decision) | — |
| 22 | Build numbering | `Ship to TestFlight.command` | LOW | The Mac script uses date-based build numbers; the project uses 16 → 17. Mixing them could produce a build lower than one already uploaded. | Gate now checks the build is above `docs/app-store/last-uploaded-build.txt`. Use Xcode (or update the script) consistently. | Partly | Gate. |

## 3. Functionality and crash checks (Phase 3)

| Area | Result | How |
| --- | --- | --- |
| Cold start, empty storage | PASS | `smoke_test.py` |
| First-run onboarding / tour | PASS | `smoke_test.py` |
| Full puzzle start → finish, result screen | PASS | `smoke_test.py` |
| All 27 menu destinations open without JS errors | PASS | `smoke_test.py` |
| Offline (every network request blocked) | PASS | `smoke_test.py` |
| Daily puzzles unchanged after edits | PASS | `t7b.py` signature vs. `old_cf.html` |
| Phase 4–17 feature regressions | PASS | `t4`–`t7`, `t4b`–`t7b` |
| Accessibility (axe-core) on main screens | PASS (one transient mid-animation reading, clean once settled) | `t6b`/`t7b` |
| Web-process crash recovery | Code added; **device test needed** | — |
| Background/foreground, rotation, iPad split view | **Device test needed** | Checklist |
| Sign-in / account creation / deletion | N/A (no accounts) | — |
| Deep / universal links | N/A (none registered) | pbxproj, entitlements |
| Game Center signed out | Handled ("Not signed in" message) | Code review; device test in checklist |

## 4. What couldn't be run here

- **Signed Release archive and upload**: needs Xcode with Omari's signing on the Mac. CI runs an *unsigned* Release simulator build only. See the CI result in `docs/testflight-release-checklist.md`.
- **Real-device tests**: purchase/restore/refund in sandbox, location prompt, notifications, widget, memory pressure.
- **App Store Connect state**: agreements, App Privacy answers, age rating, 1.0 review status.
- **Dependency vulnerability scan**: there are no dependencies (no SPM, CocoaPods or npm in the shipped app), so there's nothing to scan. CI uses Playwright only as a test tool.
- **Unit tests in Xcode**: there's no XCTest target. The game logic lives in JS and is covered by the Playwright suites. Adding an XCTest target would be a project change I haven't made without approval.

## 5. Test and CI results (real runs)

| Run | Result |
| --- | --- |
| `scripts/release_gate.py --smoke` (local) | 34 checks: 34 pass, 0 fail, 0 skipped |
| Phase regression suites `t4`–`t7`, `t4b`–`t7b` | Pass. `t4` logs one blocked Google Fonts request from the **web** build (`web/crossfall.html` still uses Google Fonts on the web; the app bundle doesn't). |
| Injection test, Spooky off-season test | Pass |
| GitHub Actions, commit e624655 ([run 38999835242](https://github.com/marcompsci/CrossFall/actions/runs/38999835242)) | **Static + smoke: pass. Xcode Release simulator build: pass**, with bundle contents verified |
| Earlier CI runs | The first two macOS runs failed in my own bundle-check step: wrong widget bundle name, then a plist key Xcode ignores. Both were fixed, and the second led to finding 8. They're kept in the Actions history. |
| Signed archive / Validate App / upload | **Not run.** Needs the Mac and Omari's go-ahead |
| Real-device play-test | **Not run** |

## 6. Release-readiness result

**CONDITIONAL.** All 34 automated gates pass locally, and both CI jobs (static + smoke, and the unsigned Release Xcode build) passed on GitHub. Two real defects found in this audit were fixed: HTML injection from shared puzzle codes, and the Spooky Season dead end after 2 November. No known code blockers remain.

Still to do by hand before external TestFlight:

1. App Store Connect › Business: accept any pending agreement.
2. Signed Archive → Validate App on the Mac → upload build 17, **only when Omari says so**.
3. Real-device play-test (checklist section D).
4. Age rating questionnaire (current questions), App Privacy recheck, Test Information, What to Test.
5. Recommended: a dedicated support email.

External TestFlight approval is a separate, lighter review than App Store approval; passing one doesn't mean passing the other, and neither is guaranteed.

## 7. Re-audit, 12 November 2026 (phases 18–47 + Quick Daily widget)

Scope: everything added since 16 October: Cipher, Rush Gym, Rewind, Harvest Season, Snow Days, mastery, ratings, records, monthly recap, customizable home, tips, second chance, CPU rivals and Rival Cup, your-best ghost, loved puzzles, report a clue, My games, medal tracks, Daily calendar, smart landing, large controls, speed stats, streak alerts, Restart, and the **Quick Daily** interactive widget (`CrossfallWidget/QuickDaily.swift`). Still version 1.1, build 17; nothing new has been uploaded.

### What changed in the risk picture

| Area | Guideline | What I checked | Result |
| --- | --- | --- | --- |
| Sparks and second chance | 3.1.1 | Sparks are earned by playing only. No product, price or "buy" path exists for them; second chance spends 5 sparks, not money. The only StoreKit product is still `com.phoronomicstudios.crossfall.pro`. | OK. New gate check: the only IAP product id in Swift and JS is the Pro unlock. |
| CPU rivals, ghosts, Rival Cup | 2.3 / 2.3.1 accurate metadata | Pip, Rook and Vex are labelled **CPU** wherever they appear, and the cup share text says "CPU record". Ghosts are your own past runs. Nothing implies real opponents. | OK. Review notes say they're CPU. |
| Report a clue | 1.2 | Opens a prefilled GitHub issue in Safari. Players don't post anything inside the app and nothing is shown to other players, so this isn't in-app UGC. | OK. Disclosed in the review notes and `PRIVACY.md`. |
| Shared codes (puzzles, challenges, Mini) and Game Center names | 1.2 / security | Codes are passed person to person, not hosted. All text from them is stripped or escaped before display. | OK. Smoke test now also feeds a Mini code and a Game Center name containing HTML. |
| Nickname from Game Center | security hygiene | The name was stored unfiltered, but it's only shown via `textContent` and in plain share text, so it could not run script. | **LOW, hygiene.** Now trimmed to 16 characters and stripped of `<>&"` (`cleanNick`). |
| Seasonal packs | 2.1 / 2.3 | Harvest Season (3–30 Nov) and Snow Days (1–31 Dec) appear only on their dates and are hidden otherwise, so no dead ends. | **Fixed:** Snow Days was missing from the review notes. New gate check: every live or upcoming seasonal event must be named in the review notes. |
| Quick Daily widget | 2.5.1, 4.2, 5.1 | iOS 17 `Button(intent:)` widget, gated with `#available(iOSApplicationExtension 17.0, *)` (deployment target stays iOS 16). Its intents are `isDiscoverable = false`, so they don't show up as Shortcuts actions. No network calls; state is a small Codable value in the app-group `UserDefaults`, already covered by the widget's privacy manifest (`1C8F.1`, app-group access). Puzzle logic simulated over 1,500 days: every day builds and perfect play clears all 3 rows. | OK in code and simulation. **Not yet played on a device**; interactive widgets can't run in CI. |
| Accessibility (not a guideline gate, but part of 4.0 design and Apple's own review habits) | — | axe-core WCAG 2 A/AA across 37 screens in light and dark. | **Fixed 4 issues:** calendar and Mini grids used `role="grid"` without rows; backup code box had no label; tour step label was 2.1:1 contrast (now 5.3:1). Now 0 serious or critical. |
| Review notes and What's New length | 2.3 / App Store Connect | Each pasteable block ≤ 4,000 characters. | OK. New gate check. |
| Network, tracking, data collection | 5.1 | No new network calls, SDKs, analytics or identifiers. The only outside links are the GitHub privacy, support and issue pages, opened in Safari. | OK. App Privacy label unchanged. |

No BLOCKER or HIGH findings in this round.

### Permanent gate additions (`scripts/release_gate.py`, section 8b)

Every Swift file is in a Sources build phase · every `AppIntent` is `isDiscoverable = false` · the widget makes no network requests · the Quick Daily widget is gated to iOS 17 · Pro is the only IAP product · review-note and What's New blocks fit App Store Connect's 4,000-character limit · live or upcoming seasonal events are named in the review notes. The gate is now **44 checks**.

The feature regression suites (`tests/t8.py`–`t11n.py`, `tests/qdsim.py`) and the new accessibility scan (`tests/a11y.py`) now live in the repo and run in CI through `tests/run_all.sh`. Before this they only existed in a scratch folder, which was lost once; that's why they were moved.

### Test results (real runs, 12 Nov)

| Run | Result |
| --- | --- |
| `scripts/release_gate.py --smoke` | 44 checks: 44 pass, 0 fail, 0 warn, 0 skipped |
| `tests/run_all.sh` | t8 47/47 · t9 13/13 · t10 29/29 · t11n 25/25 · qdsim 1,500/1,500 days · a11y 37 screens × 2 schemes, 0 serious/critical |
| GitHub Actions | See `docs/testflight-release-checklist.md`, "Last run" |
| Signed archive / Validate / upload | **Not run.** Needs the Mac and Omari's go-ahead |
| Real-device play-test, including the widget | **Not run** |

### Release-readiness result (12 Nov 2026)

**CONDITIONAL.** Every automated check passes, and no known blockers remain in the code. Still to do by hand:

1. App Store Connect › Business: no pending agreements.
2. On the Mac, only when Omari says so: Archive → Validate App → upload a build numbered **above 16** (the project is at 17).
3. Real-device play-test (checklist section D), including adding the **Quick Daily** widget on iOS 17+ and playing it through the crossword and the drop.
4. Age rating questionnaire, App Privacy recheck (should be unchanged), Test Information, and What to Test pasted from `docs/app-review-notes.md`.
5. Recommended: a dedicated support email instead of GitHub issues only.

External TestFlight review is lighter than App Store review. Passing one doesn't guarantee the other, and neither is guaranteed.


## 8. Re-audit, 19 December 2026 (phases 48–267, builds 18–21, 1.1 submission)

Scope: everything since 12 Nov. Profile card redesign (colour, motto, favourite words, stickers, play time), puzzle notes, Unscramble (rush style and Daily Unscramble), Find a puzzle with category chips, Perfect puzzles, Your day checklist, weekend challenge, Wrapped, Snow Days, Home Screen quick actions (the only native change: `QuickActions` in `CrossfallApp.swift`), Tetris-style drop controls, the Night Sky category rewrite and Bay City's removal. Builds 18–21 were uploaded; 1.1 (21) was **submitted to App Review on 3 Dec 2026** with China mainland removed from availability. No build has been uploaded since, and none was uploaded or submitted in this audit.

### Highest-risk areas checked first

| # | Area | Guideline | What I checked | Sev. | Result |
|---|---|---|---|---|---|
| 8.1 | Typed text kept on the device: puzzle notes, profile motto | 1.2 / security | Every render site: result screen, My notes, Find rows, profile card, input `value`. Capped at 60 and 40 characters, `<>` stripped on save, and `esc()` (escapes `& < > " '`) on output. | — | OK. No injection path found. |
| 8.2 | Privacy policy vs the code | 5.1.1(i) | Walked every new `stats.*` key. The motto, favourite words, play time and the slow-words list weren't named in `PRIVACY.md`. They never leave the device, so the App Privacy label is unaffected, but the policy has to be complete. | LOW | **Fixed.** Policy updated (19 Dec). New gate check: typed or profile data in the code must be named in the policy. Fails when "motto" is removed (negative test run). |
| 8.3 | Home Screen quick actions | 2.5 / security | The shortcut type is whitelisted (`daily`, `quick`, `groups`) before `evaluateJavaScript`; a cold launch defers until the page has loaded. No data, no network. | — | OK. |
| 8.4 | Release gate coverage | process ("no skipped check shown as passed") | The 4,000-character check found blocks only when the code fence came straight after the heading. **What to Test** has a sentence in between, so it was silently left out (43 checks today vs 44 on 12 Nov). | MEDIUM (process) | **Fixed.** Every numbered section's block is checked, and a new check fails if any of the three pasteable blocks is missing. Negative test run. |
| 8.5 | GitHub CI | process | **CI has failed on every push since 20 Nov 2026**, including the commits for builds 20 and 21. The only failing check in each run was t15 "98 then hold": it waited a fixed 4.2 s for four chained 1 s timers, and the slower runner drifted past that. The app's behaviour is correct, and the same suite passed locally each time. Still, builds 20 and 21 went out without green CI, which the checklist didn't flag. | MEDIUM (process) | **Fixed:** the test now waits for the cue (max 8 s). CI green again on 3bd9027 (run 50517689872). |
| 8.6 | What to Test text | 2.3 / TestFlight | Still described build 17. | LOW | **Fixed.** Rewritten for build 21 in plain text (App Store Connect rejects "☰"). 1,338 characters. |
| 8.7 | App Review notes | 2.3.1 | Still accurate for build 21 (3,948 characters, within the limit). Snow Days is named; Harvest Season has ended and is shown only on its dates, so there's no dead end. | — | OK, unchanged. |
| 8.8 | Purchases | 3.1.1 | Pro is still the only IAP product (gate). Sparks, stickers, XP and Perfect rewards are earned only. No external purchase links. | — | OK. |
| 8.9 | Network, tracking, SDKs | 5.1.2 | No `fetch`/XHR/WebSocket/beacon in the bundle; the smoke test records zero http(s) requests. No analytics or identifiers. | — | OK. |
| 8.10 | Wellness topics, Night Sky | 1.4.1 / 2.3 | The Night Sky rewrite uses philosophy, astronomy and spiritual vocabulary as word clues only; no health or religious claims. The journal still says "a game, not therapy" with 988. | — | OK. |
| 8.11 | Accessibility | 4.0 (design) | axe-core WCAG 2 A/AA on 48 screens × light/dark. | — | 0 serious or critical. |
| 8.12 | Age rating questionnaire | App Store Connect | App Store Connect shows a request for updated age-rating answers on new questions (e.g. location sharing, dating), **due 15 Jan 2027**. Crossfall has neither; the answers are "No" except existing Health/Wellness topics. | **HIGH if missed** | **Manual.** Omari answers in App Store Connect › App Information › Age Rating before 15 Jan. |
| 8.13 | China mainland | 5 (legal) | Removed from availability on 3 Dec (174 countries). Without that, App Store Connect requires a security assessment and an AIGC declaration. The leftover "Missing info" items no longer block. | — | OK while China stays off. |
| 8.14 | Moderation / UGC | 1.2 | Unchanged: codes are passed person to person, there's no server, and no moderation backend is claimed. Notes and motto are private and shown only on the player's own device. | — | N/A |

No BLOCKER findings in the code.

### Test results (real runs, 19 Dec 2026)

| Run | Result |
| --- | --- |
| `scripts/release_gate.py --smoke` (after fixes) | **46 checks: 46 pass, 0 fail, 0 warn, 0 skipped** (43 before the fixes; +3 new checks) |
| `tests/run_all.sh` | qdsim 1,500/1,500 · t8 47/47 · t9 13/13 · t10 29/29 · t11n 25/25 · t12 31/31 · t13 37/37 · t14 30/30 · t15 38/38 · t16 30/30 · t17 41/41 · t18 35/35 · t19 35/35 · t20 32/32 · t21 27/27 · t22 25/25 · a11y 48 screens × 2, 0 serious/critical. **ALL TESTS PASS** |
| GitHub Actions before this audit | **Failing since 20 Nov** (t15 timing only; Xcode simulator build passing). Last green: run 44691741866, 20 Nov |
| GitHub Actions, commit 3bd9027 ([run 50517689872](https://github.com/marcompsci/CrossFall/actions/runs/50517689872)) | **Static + smoke + run_all: pass. Xcode Release simulator build: pass.** First green run since 20 Nov |
| Signed archive / upload / submission | **Not run.** Not authorized in this audit |
| App Review status of 1.1 (21) | **Unknown.** App Store Connect was signed out, and I didn't sign in. Check App Store Connect › Crossfall › iOS 1.1 |
| Real-device play-test of phases 248–267 | **Not run.** The phone has a debug build with phases through 247 |

### Release-readiness result (19 Dec 2026)

**CONDITIONAL.** All automated gates and the full regression and accessibility suites pass, and the fixes from this audit (policy completeness, gate coverage, the CI test flake, What to Test) are in. It isn't a PASS because these still need a person:

1. **Age rating questionnaire update in App Store Connect before 15 Jan 2027** (most urgent).
2. Check the App Review result for 1.1 (21). If it's approved, it waits for Omari's manual release.
3. Paste the new **What to Test** (section 2 of `app-review-notes.md`) into TestFlight for build 21.
4. Real-device play-test on iPhone and iPad of the build-21 features (notes, Unscramble tap tiles, profile card, quick actions, Quick Daily widget).
5. Keep CI green: it passed again on 3bd9027. Don't upload while it's red.
6. Recommended, still open: a dedicated support email instead of GitHub issues only.

App Review decides; nothing here guarantees approval.
