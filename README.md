<p align="center"><img src="docs/logo.png" alt="Cooper's Math Tickets" width="560"></p>

# Cooper's Math Tickets

A single-page web app for a first grader. Math practice unlocks video time and earns tickets for stickers. Built for an iPad, runs anywhere with a browser, no server and no build step.

## How a session works

Math probes exist only to unlock video time. Tic-tac-toe, chess practice and the Fun Zone are open any time from the home screen with no limits.

1. **Math probes** — three one-minute probes of first-grade addition (sums within 20) and subtraction (within 10). Answer at least 8 and get 80% right to earn **1 ticket**. A failed probe is redone until it's earned. Every answer flashes a big green ✓ or red ✗.
1. **Super Bonus (Correct Your Errors)** — after probe 3, an untimed round made of the problems he got wrong this session, padded from his most-missed problems (then random ones) to at least 8. Getting 8 right pays **3 tickets**. He can skip it.
2. **Tic-tac-toe** — unlimited, from the home screen any time. Cooper is X. The computer starts at level 1 (easy to beat) and climbs one level per win, drops one per loss, across 10 levels. Levels 1–5 stay easy; it only plays like a grown-up at 9–10.
3. **Chess before each probe** — every math probe starts with a short chess block: one progressing lesson (ten in order: the board, king, rook, bishop, queen, knight, pawn, find the king, find the queen, capture; then they repeat; pays **2 tickets**) followed by two quick movement drills. A drill shows one white piece with its legal squares highlighted, about half the time with a black piece to capture, and the voice says the move ("Queen takes pawn on e5") for Cooper to repeat out loud before tapping. A **Hints** button toggles the highlights so he can wean off them. The board uses chess.com's colours with coordinates outside the board.
4. **Spend** — videos don't cost tickets: a passed round of 3 probes unlocks one 30-minute block (plus any bonus). Tickets are sticker money only. Every video block requires a fresh round of 3 passed probes.

**Bonus minutes.** In probe 1, every correct answer past 8 earns 30 seconds. In probes 2 and 3, matching or beating the previous probe's count doubles the session's bonus (a worse probe keeps it). Capped at 15 minutes, so videos top out at 45; any bonus that doesn't fit stays banked rather than being lost. Bonus is banked until the next video purchase, or traded 3 minutes at a time for an extra tic-tac-toe game.

The home screen shows the ticket bank and a scoreboard: tic-tac-toe wins/ties/losses, chess lessons passed, and tickets earned ever.

## Sticker store

Fifty stickers across DC, Marvel, Oddballs, Milo and Minecraft, costing 3, 5 or 8 tickets. Buying one deducts the tickets and tells Cooper to ask a parent for the real sticker; the parent panel lists what he's owed with a **Given** button. The app shows a letter badge per sticker until a parent adds a photo of the real sticker (the app does not draw any characters).

## Level ups

A **Level ups** tab in the store sells things that aren't physical stickers, so there's always something to save for: Fun Zone scenes (space, ocean, night sky, lava), bigger stickers and extra visitors in the Fun Zone, a golden or fire X in tic-tac-toe, blue or wood chess boards, and mega confetti. Buy once, then tap to use (tap a look again to turn it off).

## Public-domain packs

The **Storybook** and **Holiday** packs use characters in the public domain (Winnie-the-Pooh's 1926 book version, Peter Rabbit, Alice, Pinocchio, Peter Pan, Robin Hood, the Oz four, Santa, the Nutcracker, a plain snowman, and so on). Trademarked holiday characters like Frosty and Rudolph are deliberately not included.

## Sticker Quest (turn-based RPG)

Free play from the home screen. Every sticker is a hero of one of five balanced classes: Hero (Power Strike), Speedster (Double Hit, fast), Tank (Shield Wall, lots of HP), Zapper (Zap All), Healer (Big Heal). Each turn a hero can Attack, use its special (with a cooldown) or Defend; enemies tap to aim. Level 1 stats are balanced across classes (roughly HP × attack × speed), and 10% crits keep it lively.

- **Story:** six chapters ("The Missing Stickers" through "The Sticker Thief"), party of exactly four, each with a short read-aloud intro, a battle against 2–4 foes plus a boss, and an outro. Progress is saved; first clear of a chapter pays 1 ticket. Enemies scale with the party's average level and the chapter.
- **1 v 1:** his champion against any sticker in the store, computer-controlled at the same level.
- **Level up:** tickets raise an owned hero's level (level 2 costs 2, level 3 costs 4 … cap 10), each level +4 HP and +1 attack. Guest heroes (stickers he doesn't own) can fight but stay level 1.

## Generated chapters (bud + Wes)

After the six built-in chapters, new ones come from the local model on bud. A nightly "quest forge" script asks the model for the next chapter as strict JSON (title, two intro lines, outro, foe kinds, a boss with a taunt and a defeat line), validates it (schema, banned words, first-grade word length), has the model review it a second time, and posts it to the bridge as **pending**. A parent approves or rejects it on the bridge's `/parent` page; the app downloads only approved chapters and plays them in the same battle engine. See `cooper-unlock-bridge/forge/`.

## Fun Zone

A free-play area with no time limit: the stickers Cooper owns float around, bump into each other with little effects, and he can drag, fling and tap them. Each sticker has short in-character lines shown in a speech bubble Cooper can read: a tap spins it and says its line out loud, stickers chatter on their own every few seconds, and a hard bump makes one of them speak. A Batman: The Brave and the Bold pack (Batman, Blue Beetle, Green Arrow, Plastic Man, Booster Gold, Red Tornado, Black Canary, Bat-Mite, The Atom, Aquaman) is in the store. If he owns fewer than four, a few store stickers visit, faded, as a nudge to earn more. A Chess sticker pack (king, queen, rook, bishop, knight, pawn, whole set) is in the store too.

## Parent panel (PIN-locked)

Tap the small **Parent** link under the booth and enter the PIN (default `2468`; change it in the panel). From there you can jump to any screen, add or remove bank tickets, change any sticker's price, add or remove stickers, add sticker pictures, mute the voice, fast-forward timers for testing, and reset everything.

## Rules you can change

All the numbers live at the top of the script in `index.html`:

```js
const RULES = { probesNeeded: 3, passPct: 80, minAnswered: 8, probeSecs: 60, rewardMins: 30, videoCost: 3, chessTickets: 2 };
```

The default sticker list is `DEFAULT_STORE` right below it.

## Storage

With the unlock bridge configured, every change is also backed up to the home server a few seconds later (`POST /save`), and **Restore from Wes** in the parent panel pulls it back onto a new or reset iPad. The bridge serves a parent view at `/parent?key=…` showing the bank, records and stickers owed.


Everything (bank, scores, store prices, owned stickers, lesson progress) is saved in the browser's `localStorage` on the device where the page is opened. Sticker pictures are saved separately on the same device, shrunk to 200×200. Nothing is sent anywhere.

## Running it

Open `index.html` in a browser, or host the file anywhere static (GitHub Pages works: Settings → Pages → deploy from the `main` branch root). Text-to-speech uses the browser's built-in voices and only starts after a tap, so the first lesson may be silent until the "Say it again" button is pressed.

## Files

- `index.html` — the whole app
- `docs/logo.svg`, `docs/logo.png`, `docs/logo-small.png` — logo
