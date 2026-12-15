# Headache: notes for Claude Code

## What this is
Headache is a bone-anatomy card game, made iPhone-first. An arrow points at a bone on an SVG body. The player taps the matching card from a hand of 7. A right card builds the bone and adds time. A wrong card costs time. The game is over at 0 seconds.

The owner is not a programmer. Explain changes in plain words and give step-by-step instructions ("baby steps") for anything they have to do in GitHub or Firebase. After every change, tell them to re-upload `index.html` to GitHub.

## Files
- `index.html`: **the entire game in one self-contained file**, about 2,000 long lines. HTML, CSS and JS are inline, along with the SVG anatomy, rank badges (base64 WebP), sounds (WebAudio, synthesized) and the Privacy Policy and Terms. Keep it as one file. There are no build tools and no npm.
- `database.rules.json`: Firebase Realtime Database security rules. They must stay in sync with any new database paths.
- `README.md`: links and the deploy checklist.

## Where it runs (three modes, one file)
1. **Inside Claude** (claude.ai artifact): `window.claude.use('db' | 'user' | 'room')` provides the shared database, the user id and live rooms. No login screen. The player picks a username on their first visit.
2. **On the web with Firebase** (GitHub Pages, https://kopitiko.github.io/headache/): used when `window.claude` is missing and `FIREBASE_CONFIG` is set. It loads the Firebase compat SDK 10.14.1 from gstatic.
   - `fbProvider` mimics Claude's `db` and `user` API.
   - `fbRoom(path)` mimics Claude's room API (`peers` / `presence` / `onPeers` / `join` / `leave`) on Realtime Database paths `lobby/` and `rooms/<name>/`.
   - Because of that, all match and leaderboard code is shared between modes.
3. **Fallback with no Firebase**: Friends rooms run peer-to-peer over PeerJS 1.5.4 (`p2pLobby` / `p2pRoom`). Ranked is disabled.

Firebase project: `headache-4fd92`. Database: `https://headache-4fd92-default-rtdb.firebaseio.com`. Database paths:
- `usernames/<lowercase>` → uid (unique usernames, claimed with a transaction)
- `users/<uid>` → `{name, since}`
- `scores/<uid>` → `{entries: {<username>: {rp, cw, ach, <high-score keys>}}}`
- `lobby/<pushId>` and `rooms/<room>/<pushId>` → `{p: JSON-string presence}`

## Login (Firebase mode)
- Gate screen `#gate` with steps `gStep0` (loading), `gStep1` (log in) and `gStep2` (pick username).
- Methods: **Continue with Apple** (`OAuthProvider('apple.com')`), Email/Password (Log in / Create account / Forgot password), and Phone (invisible reCAPTCHA plus a 6-digit code).
- The username is asked for only on first sign-up. Persistence is LOCAL, so players stay logged in until they Log out.
- User-facing wording says **"Log in"**, never "Sign in".

## Body systems
- **Bones** (`ORDER`): the 8 bone sections.
- **Organs are locked for now**: `ORGANS_LIVE=false` shows "🔒 Soon" on the switch, hides Organs from the explorer and friends rooms, and hides the Perfect Organs achievement. Set it to `true` to release them.
- **Organs** (`'organs'` level, `ORG` list, panel `OF` / svg `#ofv`): 18 organs drawn in a front torso view. Each card's hint says what the organ does (physiology).
  - Groups: `nerv`, `resp`, `circ`, `dig`, `uri`, `endo`.
  - `XORD = [...ORDER, 'organs']` is used anywhere organs should count (parsing levels, explorer, friends room chips, the Perfect achievements). `ORDER` stays bones-only for ranks, Ranked decks, the shop and "All cards".
  - Home has a Bones / Organs switch (`[data-sys]`). Organs are free.
  - Each part's arrow target and start point are set by hand (`b.tg`, `b.fr`). A new part also needs its view added to the `SVG` map.
- Wording follows the deck (`partWord()`, `wordUI()`): bones, organs or parts.

## Animations
- Right answer: `burst()` makes sparkles and a ring where the part lands.
- Answer streak: `streakUp()` / `streakReset()` drive the `#combo` badge from 3 in a row, with +1 s every 5 in a row.
- Wrong answer: the board jolts.
- Finishing a section: `.cele` runs a glowing wave across everything built.
- Placed organs come alive: the heart beats, the lungs breathe, the diaphragm moves, the brain glows, and the stomach and intestines churn.
- Everything respects reduced-motion settings.

## Key data and constants (search for these names)
- Body: `SVG` (anatomy views), `LEVELS`, `ORDER` (`head, spine, chest, arms, hands, hips, legs, toes`). 119 cards, 206 bones. Bones are `.bone[data-b=id]`, and the `on` class means built.
- `MODES`:

| Mode | Time | Right | Wrong |
|---|---|---|---|
| Easy | 2 min | +5 s | −3 s |
| Classic | 1 min | +5 s | −5 s |
| Hard | 30 s | +3 s | −10 s |
| Headache | 15 s | +3 s | −10 s |

  The clock never goes below 0.
- Answer ratings: Perfect under 5 s (+3 match points), Good 5–8 s (+2), Missed over 8 s (+1), wrong card (−2). These match points decide who wins a match. Match scores never go below 0.
- Ranks (`TIERS`): Cleaner 0, Transporter 25, CNA 60, LVN 100, Surgical Tech 160, Nurse 230, Nurse Practitioner 310, Doctor 400, Chief of Medicine 500 (max, `RMAX`). Badges are in `BADGE`.
- **Rank points: every win +5, every loss −3** (`settle`). Never below 0. Caps:
  - Friends matches only raise you up to Nurse (`FCAP` 230).
  - Computer matches (Classic, Hard and Headache only) only raise you up to CNA (`CCAP` 60).
  - The Easy computer is practice, with no points.
- First time reaching a rank → suitcase-opening celebration (`promote`) with a fanfare per rank (`rankSfx`). Tracked in `bestT`.
- **Ranked**: always Hard mode. Matches only players with the same Ranked deck (`RDECK` by rank). Within 10 points of the next rank (`RCLOSE`), you use the next rank's deck. Ranked decks:

| Rank | Deck |
|---|---|
| Cleaner | Head |
| Transporter, CNA | + Spine |
| LVN | + Chest |
| Surgical Tech | + Arms and Hands |
| Nurse and up | Every card |

- **Friends rooms**: only the room creator (`vs.host`) picks the body parts and the mode, and starts the match.
  - The **All cards** button plays every card, even locked ones.
  - Single parts must be unlocked by everyone in the room (`lackOf`, `sharedParts`).
  - Each right card your opponent gets takes 1 s off your clock (2 s in Hard) (`oppHits`).
- **Computer** opponents: `BOTL` levels easy, classic, hard and headache (`startBot`, `botStep`).
- **Coins**: 1 gold coin per 25 Ranked or friends wins (`addWin`). Shop items:
  - body parts (`PPRICE`): arms, hips and legs 1 coin each, spine and chest 6, feet 8, hands 10. Head is free.
  - deck colours (`COLS`): 1 coin each, with Blue and Red free (`FREEC`).
  - premium decks (`PREM`).
- A secret owner redeem code unlocks everything plus unlimited coins (`inf`). Only its hash is stored (`codeHash`); the code itself is kept private (not in this public repo).
- **Achievements**: `ACH`, 25 of them, including a perfect-score achievement per body part and "Skeleton" for unlocking every part. Saved online and unlocked once per player (`achMerge`).
- **Settings** (`#setM`, opened by the gear `#setBtn2` on Home only, never in-game):
  - Sound
  - Account / Log out
  - Restore purchases (`restorePurchases`)
  - Delete account (`deleteAccount`: type the username, must have logged in within 5 min)
  - Redeem a code
  - Privacy Policy and Terms links (`#legalM`)
- Contact email: `LEGAL_CONTACT` is still empty. Ask the owner for it.
- localStorage keys (`LS` helper, JSON): `skullBuilderName, Rank, Coins, Ach, Scores, BestTier, Learn, Level, Mode, Deck, Sound, ColKeep`. They're kept per player name.

## Testing approach used so far
- Syntax check: extract the last `<script>` block and run `node --check`.
- Playwright (headless Chromium) at iPhone sizes, 375×667 and 390×844.
- Mocks used in tests:
  - a BroadcastChannel mock of the Claude room API
  - a localStorage-backed mock of Claude's db
  - a mock `firebase` compat object (auth: email, phone, Apple; database: ref, on, set, transaction, onDisconnect)
  - a PeerJS mock
- Check that the Play button and the login screen fit on a 375×667 screen.

## Owner preferences
- Phone-first layout, minimal words on screen, icons and badges where possible.
- Confirm destructive actions with a second tap or by typing.
- Never let the clock, match score, rank points or coins go below 0.

## Added December 13, 2026
- **Ranked stand-in opponent** (`GWAIT`, `gArm`, `gMatch`, `GL`, `GNAMES`): after 40 s in the Ranked queue with no match, `startBot('hard',true)` starts a bot that is shown exactly like a Ranked player (name, rank badge, points, sometimes a title). Its pace comes from `GL[tier]`. It counts as a Ranked match (+5/−3, coins, `rankedW`). Disclosed in the Terms of Use under "Matchmaking".
- **Ranked matching**: players within `RRANGE` (1) ranks meet; the match uses the lower player's deck (`smallerDeck`). Lobby presence carries `tr` (tier index). Pairing is a deterministic greedy pass, and the pairer leaves `with/ws/rm` in its lobby presence so the other phone follows it into the same room.
- **125 achievements**: the original 25 plus 100 data-driven ones. Counters live in `achRec().c` (`achAdd`, `achMax`, read with `C(s,k)`); each achievement has `b` = bones reward (5/15/40/100/250 by difficulty).
- **🦴 Bones**: earned = sum of `b` of unlocked achievements, spent = `r.bs`. `BREW` lists bone rewards (titles, 1 gold coin, Galaxy/X-ray decks). Titles (`r.ti`) show on Home and to opponents (`ti` in room presence).
- **Friends** (👥 next to Settings): list saved in `achRec().fr` (synced online with achievements). Online status comes from the lobby presence names. Invites: the inviter makes a friends room and sets `inv:{to,code,from,at}` in its lobby presence; the friend gets a Join / No thanks popup (`frPeers`, `frAccept`).
- **Gold shop**: "Unlock all bones" for $9.99 (`PAY_LINK` empty = shows "Coming soon"; call `grantAllBones()` only after a confirmed payment).
- **Intro**: X-ray walk-in animation with sound effects (`#intro`); first tap enables sound if the phone blocked it.
- **Friend challenges**: tap a friend in Friends to open a Challenge panel (difficulty Easy/Classic/Hard/Headache). The invite carries `md`; both sides set `vs.chalNext` so the room becomes a challenge (`vs.chal`). Challenge deck = the rank deck both can play (`smallerDeck` of everyone's `rd`) + every bone set ALL players own (`lackOf(p)` empty). The bone-set picker is hidden in challenges (`#frPickWrap`, `#chDeck`).
- **Only real players can be added**: website version checks `usernames/<lower>` in Firebase; Claude version checks the lobby and the shared scores (`shared`).
- **Friend online pop-up** (`#frPop`, `frOnlineNote`): when a friend comes online a green banner says "Ben is online" with a Challenge button (held back during your own game).
- **Button sounds** (`UIS`, `uiSound`): one capture-phase pointerdown listener gives every button a short sound by type (main button, tab, toggle on/off, close, link, chip, buy). Game cards and the intro keep their own sounds.
- **Rank card on Home** (`.rkCard`, `#deckB`, `#rkName`, `#rkPts`, `#rkFill`, `#rkNext`): the big rank badge now sits above the part caption with rank name, points, a progress bar and "N more to <next rank>" (filled in `renderRank`).
- **Rank scenes** (`#rks`, `rankScene(from,to,firstTime)`, `RKO` outfits, `rkFig`, `rkProp`, `rkJobSfx`, `rkWah`): every time a player's rank changes (up or down) a little hospital worker walks in, poofs into the new rank's uniform, acts out the job with sound effects (mop, wheelchair, clipboard, pills, surgical tray, heart monitor, prescription, X-ray, trophy), then the badge drops in. Demotions use a grey stage and a sad trombone; dropping to Cleaner shows mopping with a WET FLOOR sign. Triggered from `addRank`. The old suitcase `promote()` overlay is no longer called.
- **Badge reveal** (`badgeSfx(r,at,down)`, `.rksRays`, `countUp`): rank scenes end with the slideshow-style badge drop: light rays in the rank colour, whoosh, landing thud, sparkle, points counting up and a rank chord (one step higher per rank).
- **Watch all the ranks** (`#rsh`, `openRankShow`, `rshBuild`, `rshGo`): button at the top of the ranks window (tap the rank badge). Auto-playing slideshow: intro, 9 rank slides (badge, worker doing the job, points, Ranked cards, "You are here" on the player's rank), finale ladder. Sounds follow the game's sound setting.
- **Cleaner welcome** (`welcomeCleaner`): a brand-new player (0 points, no games, no achievements) gets the Cleaner badge scene once, "Welcome to the hospital!". Flag `achRec().c.welcomed` (synced online). After that the Cleaner badge only shows again when they drop back to Cleaner (mopping scene).
- **Delete account** (`deleteAccount`, `delReauth`, `#delAuth`): type the username, then if the login is older than ~4 min the player confirms it's them right there (email: password; phone: a texted code via `reauthenticateWithPhoneNumber`; Apple: `reauthenticateWithPopup`). Then: `scores/uid`, `usernames/<lower>`, `users/uid` are removed, the Firebase login is deleted, local data cleared, page reloads to the login screen. `window.__acctDeleted` blocks every save function so nothing re-creates the player before the reload. Claude version removes the player's entry from the shared scores doc.
- **Name removed everywhere on delete**: website version also leaves the lobby at once; Claude version empties the whole `scores/uid` doc (every name used on that account). `frPrune()` drops friends whose username no longer exists (Firebase `usernames/<lower>` missing, or not in `shared`/lobby in Claude) — runs ~9 s after start and whenever Friends opens, with a note "X deleted their account".
- **Terms of Service** (`#lgTerms`, Settings → Legal → 📄 Terms of Service): 23 sections + short version, contents chips (`#tosToc`, built from h4[id]), reading progress bar (`#lgProg`), back-to-top. Written Dec 13, 2026 after reviewing the key points of Instagram's Terms of Use and TikTok's U.S. Terms of Service (July 15, 2026), adapted to the game. Fill in `LEGAL_CONTACT` (email) and `LEGAL_STATE` (e.g. 'the State of Texas'); until then neutral wording is shown.
- **Data Consent Policy** (`#lgConsent`, tab 3 in the legal window, Settings → Legal → ✅). Sign-up (website) asks birth year (only the age group 13-17/18+ is stored, never the year) + an un-ticked agree box (+ parent box for 13-17); under 13 → the new login is deleted. Saved to `users/uid/consent` = {v,at,group}. `CONSENT_V`: bump it to ask everyone again (existing accounts see `#gStepC` once). **Your data choices** in Settings (`dcGet/dcSet`, `achRec().dc`): hide online (`hid` in lobby presence) and block challenges (`nc`).
- **Help & feedback** (`#supM`, `openSupport`, `supSend`): Settings row; FAQ + feedback form (Bug / Wrong answer / Idea / Account / Purchase / Other, up to 1500 chars, optional device+game info). Website → `feedback/<pushId>` (rules: write-own, no reads from the app; read it in the Firebase console). Claude version → `feedback` array in the player's scores doc. `support.html` is the public support page for GitHub (set `SUPPORT_EMAIL` inside it).
- **iPhone app (Capacitor)**: `Headache-iOS.zip` = package.json (Capacitor 7 core/ios/haptics), capacitor.config.json (appId com.kopitiko.headache, webDir www), www/index.html (the game), resources/AppIcon-1024.png, 1-SETUP.command (npm install → cap add ios → cap sync → copies icon → opens Xcode), 2-UPDATE-GAME.command (cap sync), START-HERE.md. In the game: `NATIVE` flag + `hap(kind)` uses Capacitor Haptics (tap/right/wrong/win/rank), falls back to navigator.vibrate. Next steps: native Sign in with Apple, StoreKit purchase for 'Unlock all bones', Game Center.

## Scaling + Apple purchase (2026-12-13)
- Firebase reads are now small and capped (cost stays flat as players grow):
  - `scores/<uid>` is owner-only. Leaderboards read index nodes: `lb/<uid>` {n,rp,uid} (top 10 via orderByChild('rp').limitToLast(10)) and `hs/<board>/<uid>` {n,b,t,v,uid} with v=b*100000+round(t*10) (top 10, attached lazily by `__hsWatch(key)` from `hofRows`). Written by `fbIdx` from `saveRankShared` / `saveShared`.
  - Lobby = `fbLobby()` (fbRoom('lobby')). Each entry {p:JSON presence, sk:tr while seeking, w:with, nm:lowercase name unless hidden, iv:invite target}. Listens only to: `q` searchers within RRANGE of my rank (only while seeking), `w` people who picked me, `iv` invites to my name, `f:<name>` one tiny query per friend (`watchNames`, called by `frWatch` from `frDotUpd`). `partial:true` → UI shows "N searching near your rank" instead of online counts.
  - `watch()` ignores callbacks from a listener after it was switched off (stale-event bug fixed: Ranked round 3 used to pair with an old search).
  - deleteAccount also removes `lb/<uid>` and `hs/*/<uid>`. Rules: database.rules.json (indexes on lb.rp, hs.v, lobby sk/w/nm/iv).
- Apple in-app purchase (iPhone app only) via RevenueCat `@revenuecat/purchases-capacitor` ^11 (Capacitor 7): `RC_IOS_KEY` (empty → "Coming soon"), `IAP_ID='headache_all_bones'` (Non-Consumable), `IAP_ENT='all_bones'`. `iapInit` (configure with Firebase uid / logIn, store price → button, silent restore), `iapBuy`, `iapRestore` (Restore purchases button, native only), `grantAllBones(quiet)`. Website keeps `PAY_LINK` (e.g. Stripe) — never shown inside the app.

## Coin shop expansion (2026-12-14)
- Prices: Arms/Hips/Legs 2 coins (`PPRICE`).
- `COLS` 16 colours (1 coin each). `PREM` 14 card backs (CSS vars `--pbg-<key>` at top of file; new: scrubs, candy, neon, heart, cells, fire, ice, holo, bones, diamond). The deck pop-up swatches are built from COLS/PREM by `buildDpop()`.
- `CTITLES` 8 titles bought with coins (pushed into `BREW` with `pay:'coin'`; owned in `achRec().bu`, active `achRec().ti`). Bone shop shows only `!x.pay`.
- `GLOWS` badge glows (`coinRec().gl` owned, `.glu` in use; CSS `.gl-<key>`; `applyGlow()` on Home `#deckB`; sent as `gl` in room presence → `oppId` adds the class; ghost bots sometimes have one).
- Coin packs `COINPACKS` (Consumable IAP ids `headache_coins_3/10/25`): `buyPack` (iPhone app only; website says Coming soon), transaction ids kept in `coinRec().tx` so a purchase is never counted twice; store prices in `packPrice`.
- `coinRec().v` goes up on every save; online save wins when its `v` is higher (so coins bought on one phone show on another).
- Shop sections: Coin packs · Bone rewards · Bones · Deck colours · Special decks · Titles · Badge glows (`shopCMsg`, `shopXMsg`).
- Achievements col8 / dk4 now read "Own 8 deck colours" / "Own 4 special decks".
- Preview window `#pvM` (`openPv(key)`, keys `col:#hex` / `deck:<k>` / `gl:<k>` / `ti:<id>`, `pvInfo`, `pvAct`): tapping a shop row (`li[data-pv]`, not its button) or a locked swatch in the Home deck pop-up shows real cards with that back/colour (or the glowing badge / the title as opponents see it) with Buy / Use / Close.
- Win effects `WFX` (12; confetti free, others coins): owned `coinRec().we`, chosen `.weu` ('off' = none; default confetti), `myWinFx()`. `playWin(k,who)` = full-screen overlay `#wfx` (canvas particles via `WFX_GO`/`wDraw`, extra HTML via `WFX_HTML`, sounds `WFX_SND`, ~3.4 s, pointer-events none). Plays on match win (`vsResult0` when `told`), and for everyone else in the match with "<name>'s win effect" (room presence `we`); ghost bots carry a random `we`; also after finishing a whole solo build. Shop section `#shopWfx`, preview kind `we:<k>` auto-plays with "Watch it again".
- `.pvM[hidden]{display:none}` needed because `.pvM` sets display:grid.
- Rank rewards `RANK_GIFTS` ([{id,rank,kind:'we',k}] — Balloons at Transporter). `rankGiftCheck()` grants once (ids kept in `coinRec().ru`, synced) using max(current pts, bestT); runs 7 s after start (after the online save loads) and after a first-time promotion. Pop-up `#unlk` (`giftShow`, waits until no game / rank scene / win effect) with Watch / Use it / Later. Rank-reward items show "🔒 <rank>" in the shop and can't be bought (`WFX[k].rk`).
- Economy (Dec 14): `PPRICE` spine 10, chest 10, arms/hips/legs 2, feet 16, hands 22 = 64 coins for every set. Coin packs 3/$0.99, 10/$2.99, 25/$5.99 (Popular), 60/$11.99 (Best value) → all sets with coins ≈ $13.97, so "Unlock all bones" $9.99 shows "Save 28%" (`packCost(n)` = cheapest pack mix in cents; `renderAllB` shows the coin cost and the saving, and says when coins are cheaper for what's left).
- Dec 14 later: 60-coin pack removed (packs 3/10/25, 25 = Best value) → all sets with coins ≈ $16.93, "Save 41%". "Unlock all bones" moved to the top of the Gold shop under "⭐ Best deal" with its own message line `#shopAMsg` (used by buyAllBones / iapRestore).
- Bones rebalance (Dec 14): `BN` map overrides every achievement's `b` (5 first session · 10 first day · 25 a week · 50 a month · 100 months · 150–200 legendary; 125 achievements ≈ 5,010 bones lifetime). Bone shop (`BREW`): titles 25/50/100/200/400/800, 1 gold coin = 200 bones (so bones can never buy more than ~25 coins), Galaxy 150, X-ray 250, and bones-only exclusives Ivory glow 300 (`GLOWS.ivory.bone`) and Skeleton Key card back 600 (`PREM.skkey.bone`) — shown in the coin shop as "🦴 N / Bones only", not buyable with coins. Home shows a bones counter `#boneBar`/`#boneN` (`renderBoneN`, called from `achLabel`; bumps when bones go up; tap → Bone rewards).
- Dec 14 (afternoon):
  - Win counter fix: `vs.game.decided` is set when a match result is final; the "opponent left" branch in `vsResult0` returns early once decided (a loser no longer gets a win when the winner leaves the room). Coin bar text is now "N/25".
  - First-time agreement `#gStepA` (`agreeForm`, `agreed()`, key `skullBuilderAgreed` = {v:CONSENT_V,at,group}): birth year + 3 boxes (Terms / Privacy / Data Consent, each with Read) + "I have read all of this" (ticks all) + parent box for 13–17; button disabled until done. Website: shown before the login screen (`agNext`), sign-up then reuses it (`agPrefill` hides the old `#gCons`). Claude/offline/p2p: shown once before playing.
  - Profile icon removed from `.userRow`.
  - Offline: `offline` flag, `setOffline()` bottom notice `#offBar` ("No internet. You can only play the computer for now." / "Back online!"), Ranked + Friends disabled in `renderVs`; website/iPhone with no internet at start → `offStart()` (agreement, then play on device, "Reconnect" reloads when back online).
  - 📰 News `#nwBtn`/`#nwM`: built-in `NEWS` + stories posted in Firebase `news/<id>` {title, body, tag ('News'|'Update'|'Coming soon'|'Fix'), at 'YYYY-MM-DD'} (read once in `fbEnter` → `loadNewsOnline`; rules: news read-only for everyone). Unread badge `#nwN`; tap = read/expand, ✕ = delete, Mark all read, Delete read news; read/deleted ids per player in localStorage `skullBuilderNews`.
  - Phones (≤600px): every `.ranksM` window fills the whole screen with safe-area padding and a sticky header. `.achPop` fully hidden when not showing.
- Phone-number login removed (Dec 14): the login screen has only Continue with Apple + Email. `#gPhone` is kept hidden (dead) so old listeners don't break; delete-account still re-checks old phone accounts by text code. Policies / FAQ / support.html no longer mention phone numbers. In Firebase → Authentication → Sign-in method, turn Phone off.
- Dec 14 (evening) account-data fix:
  - Bug: `claimName` "carried over" the device's current records (`coinDb/achDb/ranks/local/bestT[pname()]`) to a new username BY REFERENCE. Logged out, `pname()` is the placeholder "Player", so "Player" and the account shared one object; after deleting the account the "Player" copy kept everything and the next new account inherited it (coins, all bone sets, achievements, bones).
  - Fix: no carry-over at all; `freshStart(n)` wipes any device record for a new name. On load, `freshStart('Player')` removes old leftovers. `achRec` never saves "Player" (or anything after deletion).
  - `deleteAccount` now removes every `skullBuilder*` localStorage key on the device (only `skullBuilderSound` stays) and blocks all later writes (`LS.set` no-ops for those keys) until the reload.
- Website purchases (Dec 15): `RC_WEB_KEY` (RevenueCat Web Billing PUBLIC key; empty = "Coming soon"). SDK loaded on demand from jsDelivr (`RC_WEB_SDK`, @revenuecat/purchases-js@1, ESM). `webIap()` configures with `appUserId = fbUser.uid` (same id as the iPhone app → purchases shared). `webPkg` finds the package whose product id matches (any offering). `webBuy` → `purchase({rcPackage})`; cancel/decline messages say no money was taken. Coin packs add coins; "Unlock all bones" → `grantAllBones()`. `webRestore()` (from `fbEnter`) unlocks bones when the `all_bones` entitlement is active. Needs in RevenueCat: Web Billing app connected to Stripe, the 4 products, entitlement `all_bones` ← headache_all_bones, and an Offering (current) with one package per product.
- RC_WEB_KEY set to the SANDBOX Web Billing key on Dec 15 (pretend money). Replace with the production key to go live.
