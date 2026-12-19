# Crossfall — App Review and TestFlight review text

Copy-ready text for **App Store Connect**. Each block fits Apple's field limits (TestFlight "What to Test" ≤ 4,000 characters, "Beta App Description" ≤ 4,000, App Review notes ≤ 4,000).

---

## 1. Beta App Description (TestFlight › Test Information)

```
Crossfall is a word game where crosswords fall. Solve a clue and your word drops into a well as a falling piece. Stack it, spell the target word on the middle line, and win the word rush before time runs out.

700+ puzzles across ten categories, plus four free Today's Puzzles (the Mini, Chunks, Ladder and Cipher), a Daily, a 40-stop Word Trail, a 60-second Rush Gym, weekly events and seasonal packs (Harvest Season in November, Snow Days in December). Game Center leaderboards, a home-screen widget, and a one-time Crossfall Pro purchase. No ads, no tracking, no account.
```

## 2. What to Test (TestFlight, per build)

App Store Connect rejected the "☰" symbol here (HTTP 409 on save), so this block uses plain text only. Refreshed 19 Dec 2026 for build 21.

```
Build 21 - thanks for testing! Please try:

1. Play one puzzle start to finish (Play > any category). Does the drop feel like Tetris: smooth moves, rotate, hard drop, line clears?
2. Today's Puzzles on the home screen: the Daily, the Mini, Chunks, Ladder and Cipher. Missed yesterday's Daily? Play it from Play.
3. Menu > Unscramble (tap the letter tiles) and Find a puzzle (category chips at the top).
4. Finish a puzzle with no mistakes for a Perfect, then check Your day on the home screen.
5. On any result screen, add a note to the puzzle. Then Menu > My notes: edit and delete it.
6. Profile: pick a card colour, add a motto and a favourite word. Does it look right in light and dark mode?
7. Snow Days (December) in the Menu, and Wrapped on the home screen (1 Dec - 15 Jan).
8. Add the Quick Daily widget (large) on iOS 17+ and play it on your Home Screen.
9. Long-press the app icon: Today's Daily, Quick Daily and Groups should open straight there.
10. Settings: Privacy policy and Help & support open in Safari. Try Bigger text and Reduce motion.
11. Rankings, signed in and signed out of Game Center.
12. Go Pro and Restore purchase (TestFlight purchases are free and not charged).

Send feedback with a screenshot: take a screenshot in the app and tap Share Beta Feedback, or open TestFlight > Crossfall > Send Beta Feedback.
```

## 3. App Review notes (App Store version 1.1 and TestFlight external review)

```
Crossfall is a single-player word game. No sign-in or account is needed, so there is no demo account.

TRY A ROUND
Play › Sports › Skate Park. Type the answer to a clue; the word falls into the well. Move it with ◀ ▶, rotate with ⟳, drop with ⤓. When the stack crosses the orange middle line, a "rush" starts: find the hidden word before the timer runs out.

FIRST LAUNCH
A short welcome (nickname, mood, choose 3 free categories), then a one-minute playable tour you can skip.

IN-APP PURCHASE
Crossfall Pro, non-consumable (com.phoronomicstudios.crossfall.pro). Free players get 6 puzzles in each chosen category plus every daily puzzle, event and season. To see the purchase sheet: open a category you didn't pick, puzzle 7 of a picked one, or Menu › Go Pro. Restore Purchase is on the same sheet. There are no other purchases, no subscriptions and no external links to buy.

NEW IN 1.1 (where to find it)
• Ladder: Today's Puzzles on the home screen.
• Word Trail (40 stops): Menu › Word Trail.
• Power-ups and Fever: in any regular game, under the drop buttons. Off in the Daily and in duels so those scores stay fair.
• Achievements, Insights, Word of the day, Avatar & title: Menu.
• Quests, Marathon and Pass & Play (same-device multiplayer): Menu › Quests, Marathon & Pass and Play.
• Free seasonal packs, shown only on their dates: Harvest Season (3–30 Nov) and Snow Days (1–31 Dec), in the Menu and on Play.
• Cipher: a fourth Today's Puzzle on the home screen, a daily cryptogram of a public-domain saying or proverb.
• Rush Gym and My records: Menu.
• Rewind power-up: under the drop buttons, next to Freeze, Bomb and Sweep.
• CPU rivals and the weekly Rival Cup: Menu › CPU rivals & Rival Cup. The rivals (Pip, Rook, Vex) are labelled CPU; their pace is computed on the device from the player's own past scores. There are no other players and nothing goes online.
• Second chance: when the well fills, the player may spend 5 earned sparks once a game to clear the top half. Sparks are earned in play only; they can't be bought. Not offered in the official Daily, duels or Pass & Play.
• Report a clue (result screen) opens a prefilled GitHub issue in Safari; nothing is sent unless the player submits it there.
• Quick Daily widget (iOS 17, large size): three short clues solved by tapping letters, then the words are dropped into a small well. Runs in the widget via App Intents; state stays on the device.
• Quick Daily also plays in the app (Menu › Quick Daily). Daily goal: 1 earned spark a day. Export my data (Menu › My records) opens the share sheet; nothing is uploaded.
• Groups and Twist of the day: Menu. Wrapped (year summary): home, 1 Dec–15 Jan. Long-press the app icon for quick actions.

WELLNESS TOPICS
Biblical, Psychology and Books start with an optional check-in that chooses which words appear, and offer an optional reflection note after a game (Menu › My journal). All of this is stored only on the device; Menu › My journal › Delete all removes it. The app says it is a game, not therapy, and lists 988 (US). No health claims are made.

SHARING
Players can share a challenge code or a home-made puzzle code as text (for example in Messages). There is no chat, feed, profile or server: a code only appears in someone's game after they paste it themselves. Codes contain a puzzle id or word list, a score and a nickname limited to letters and numbers.

PERMISSIONS (all optional, all asked only when the player taps the feature)
• Location: Sports intro › "Use my current location". Reduced accuracy, read once, matched to a built-in city list on the device. Typing a hometown works without it.
• Game Center friends: Rankings › Friends.
• Notifications: Settings › Daily reminder.

PRIVACY
No ads, analytics, tracking or third-party SDKs. The app makes no network requests of its own; it uses only Apple's Game Center, StoreKit and notifications. Privacy policy and support are linked in Settings and the Menu.
```

## 4. What's New in This Version (App Store 1.1)

Use the block in [`app-store/WHATS-NEW-1.1.md`](app-store/WHATS-NEW-1.1.md). It was updated for build 21 (submitted with 1.1 on 3 Dec 2026).

## 5. Reviewer navigation, quick reference

| To check | Path |
| --- | --- |
| A full game | Play › Sports › Skate Park |
| Purchase sheet | Menu › Go Pro |
| Restore purchase | Menu › Go Pro › Restore purchase |
| Privacy policy | Settings (Aa) › Privacy policy, or Menu › Privacy policy |
| Support | Settings (Aa) › Help & support |
| Delete journal data | Menu › My journal › Delete all entries and saved quotes |
| Location prompt | Play › Sports (first time) › Use my current location |
| Leaderboards | Rankings tab |

## 6. Demo account

Not needed: the app has no accounts or sign-in. Game Center is optional and uses the reviewer's own Game Center sign-in.

## 7. Contact information (TestFlight › Test Information, and App Review › contact)

Apple needs a first and last name, a phone number and an email that Apple can reach. Omari enters these himself in App Store Connect. They are **not** stored in this repository, and the personal address shouldn't go on public pages.

Feedback email (TestFlight): use a dedicated support address if one exists. Otherwise testers can use TestFlight's built-in feedback, which needs no email.
