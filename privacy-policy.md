# Privacy Policy — Drop & Merge

**Effective date:** 2026-09-06
**Last updated:** 2026-12-21

Drop & Merge, formerly Drop & Evolve ("the app", "the game"), is developed by **GC Apps** ("we", "us").

Contact for any privacy question or request: **gcapplicationdev@gmail.com**

This policy covers the game and our [Instagram bio link](#instagram-bio-link).
The link section applies even if you never install the game.

---

## The short version

- The app has **no accounts of its own and no real-money purchases.** We never
  ask for your name, phone number, contacts, photos or precise location.
  You may voluntarily leave an email address when contacting us for a reply.
- **Your progress is backed up to your own Google account, never to us.** If
  you use Google Play Games, your collection, coins and levels are saved there,
  so a new phone or a reinstall picks them up. Android's own backup may keep a
  copy of the save file in your Google account too. We never receive either.
- **Gameplay stats are anonymous totals, and you can switch them off.** The
  game counts things like "level 37 was lost 90 times today", with no
  identifier of any kind, so no number can be traced back to you or your
  phone. In the EEA, the UK and Switzerland they are off until you say yes; on
  a new install elsewhere they start on. Either way, one switch in Settings
  turns them off.
- **Messages you choose to send us.** Contact us from Settings, or answer the
  optional feedback question. Your message reaches our private inbox with the
  game's language, app version and progress. An email address is optional and
  used only to answer you. Messages in this inbox are deleted after 180 days.
- **The weekly league and world records are off until you join.** If you tap
  Join, our server keeps a nickname picked from the game's list, an animal, and
  your level and Endless results, under a random code made on your phone. Other
  players see your nickname, animal and results. You can leave at any time, and
  leaving deletes everything the server holds about you.
- **No ad ever interrupts play.** Video ads are rewarded videos you tap to
  start; the only other ad is a small banner in a strip at the bottom of the
  screen.

---

## Instagram bio link

GC Apps controls the redirect at `dropandmerge.pages.dev`. Cloudflare hosts
it for us and processes your IP address and web request to deliver and
secure the redirect. See [Cloudflare's privacy policy](https://www.cloudflare.com/privacypolicy/)
for its own network and security processing. Instagram and Google Play
handle your activity on their services under their own privacy policies.

We rely on our legitimate interests in directing you to the game, securing
the link and checking how often it is requested (GDPR Article 6(1)(f)).
We compare daily requests with Instagram's link statistics. To keep
automated activity from inflating the count, our redirect checks the
User-Agent and request-purpose headers already sent with each GET request.
These can describe your browser or device or indicate a preview. We use
them only during the request to skip recognized bots, previews and
automated checks. Everyone receives the same redirect.

We store only the UTC date and total. Repeat visits count again, and the
filter can miss bots or exclude real visits. We do not use location,
fingerprint devices, forward incoming query parameters or match a request
to an install. The redirect sends one fixed Instagram campaign label to
Google Play, the same for everyone, so we can see how many installs came
from the link as a whole. If gameplay stats are on, the game reports that
label once as its install source (see below).

On 19 December 2026 we switched from country and device totals to one
total per day. We combined the earlier counts, including previews, and
removed their breakdowns from the active database. Earlier Instagram
campaign labels may still appear in install reports.

Our counter sets no cookies and saves no IP addresses, full browser
headers, individual timestamps or visitor IDs. We cannot pick out one
person's requests from the totals. A daily cleanup keeps the current UTC
date and the preceding 29 dates. Cloudflare's database recovery copies
can retain deleted totals for up to seven more days on our current plan.
This schedule applies to the redirect database. The separate in-game
install reports follow the gameplay stats rules below.

**You can object** to processing based on legitimate interests by writing to
**gcapplicationdev@gmail.com**. To bypass our redirect entirely, open
[the game directly on Google Play](https://play.google.com/store/apps/details?id=com.gcapps.dropevolve).
The game's Settings control in-game stats only.

## What the app collects

### 1. Anonymous gameplay stats

The game keeps **daily totals** of what happens in play, such as how many
times a level was won or lost and how many drops it took on average. Before
anything leaves your phone, the events of the day are added together into
these totals. What is sent contains **no identifier of any kind**: no
advertising ID, no device or installation ID, no account, nothing you typed.
Each total carries only the date, the app version and the game's language
(for example `de`, never your country).

**When they are sent.**

- **In the EEA, the UK and Switzerland** (or whenever the app cannot tell where
  you are), stats are **off** until you agree. The app asks you once you have
  won level 4, with two equal choices. If you decline, it asks again at most
  twice, six months apart.
- **Elsewhere, on an install that began with this version,** stats start
  **on**, without a question.
- **Elsewhere, on an older install,** nothing changes: stats stay off unless
  you said yes before or switch them on in Settings. The app does not ask.
- **Everywhere,** the **Analytics** switch in Settings turns them off at
  once, and what was waiting to be sent is deleted. A "no" you gave earlier is
  kept everywhere.

To decide which rule applies, the app uses Google's consent check (the same
one that governs ads, which looks at your IP address to see whether EU-style
rules apply) and your phone's region setting. If either points to Europe,
Europe's rules apply. Nothing about this decision is sent to us.

The totals cover these forty-nine events, and nothing else:

| Event | What it records |
|---|---|
| `level_start` | Which level was started, and which try at it this is. In this and the three level events below, level 0 means the Daily Jar |
| `level_complete` | Which level was completed, the star rating, which try at it this was, how many of its drops were used, how many seconds were played, and how often play stuttered during the try (in broad groups of short pauses per minute) |
| `level_fail` | Which level was failed, the star rating, which try at it this was, how many of its drops were used, whether it ended on the drop limit, a full jar or the clock, how many seconds were played, and how often play stuttered during the try (in broad groups of short pauses per minute) |
| `level_quit` | Which level was left or restarted before it ended, which try at it this was, how many of its drops were used, how many seconds were played, and how often play stuttered during the try (in broad groups of short pauses per minute) |
| `level_reached` | Which Adventure level was started for the first time. The game remembers starts in the local save to avoid counting repeat visits. It skips uncertain starts when updating an older save. |
| `after_win` | The Adventure level, stars, whether this was a first win or a replay, and counts of results shown, Next, Retry, Map, the next level card opening, Play and Back. After Map or Back we also count the first visit to the Farm, Endless, Daily Jar, a higher level or the same or an earlier level while the game stays open. |
| `creature_discovered` | Which creature tier and variant was discovered |
| `endless_start` | That an Endless run was started or continued, and which of the two |
| `endless_game_over` | The run's score, your best score, the highest creature tier the run reached, and how many seconds were played |
| `endless_quit` | That an Endless run was put away to continue later, and how many seconds were played |
| `rewarded_shown` | That a rewarded ad was displayed, and which reward |
| `rewarded_completed` | That a rewarded ad was watched to the end, and for a free booster which one was picked |
| `rewarded_failed` | That a rewarded ad could not be shown |
| `rescue_used` | That a lost level or Endless run was rescued, and whether with in-game coins or a rewarded ad |
| `shop_purchase` | Which item was bought in the in-game shop, and its price in in-game coins (never real money) |
| `booster_used` | Which booster was used, and whether in a level or Endless |
| `notification_opened` | That a game notification was tapped, and which kind (farm, streak or comeback) |
| `day_active` | That the game was opened on a given day, at most once a day, how many days have passed since it was first opened on this device, and how many days in a row farm orders have been delivered, whether the music and sound settings are on or off, whether you are in the Weekly League, how far you have got (the highest level won, in groups of five, and the highest creature tier found), which jar and background are equipped, whether game notifications can reach you, and the phone's memory size in broad groups (such as 4 GB or 8 GB) |
| `farm_visit` | That the farm was opened on a given day, at most once a day, and how many days have passed since the game was first opened on this device |
| `quest_claimed` | That farm quest rewards were collected, which kind (quest, streak gift or Daily Jar) and how many |
| `farm_build` | Which farm building was restored or upgraded, and to which stage |
| `farm_pet` | That a farm animal was petted, which kind of animal, and how many in-game coins it gave |
| `visitor_greeted` | Which farm visitor was greeted, whether for the first time, and whether it is a rare one |
| `album_set_claimed` | Which set of the farm's visitor album was completed and its reward collected |
| `decor_bought` | Which farm decoration was bought with in-game materials (never real money) |
| `decor_placed` | Which farm decoration was placed, and on which spot of the farm |
| `coins_earned` | How many in-game coins were earned (never real money), and from what: a level, Endless, a discovery, a rewarded ad, a reward claimed, the farm, petting, the farm tour or a league prize |
| `coins_spent` | How many in-game coins were spent (never real money), and on what: the shop, a rescue, a farm building or restoring a streak |
| `screen_opened` | Which screen was opened: the farm, the shop, settings, quests, the album, the league, the creature chain, the farm's decorations or stock, the language choice or the what's-new card, and for quests whether you opened it or it opened by itself |
| `session_end` | That the game went to the background, how many seconds it had been open since it was last opened or brought back, which part of the game it was in, whether a level or Endless run was still going, the average frame rate during play in broad groups, how often play stuttered (in broad groups of short pauses per minute), and the phone's memory size in broad groups |
| `screen_time` | Sent with `session_end`: how many of those seconds were spent in each part of the game (levels, the Daily Jar, Endless, the farm, the map, or elsewhere) |
| `review_asked` | That Google Play was asked to show its rating window (Google does not tell us whether it was shown or what you answered) |
| `feedback_shown` | That the contact form or the in-game feedback question was opened, and from where: Settings, the what's-new card, or (in older versions) after a level, the Daily Jar or Endless (never what you wrote) |
| `league_invited` | That an invitation to the weekly league was shown, and whether after a level or after Endless runs |
| `league_joined` | That the weekly league was joined, and whether from the invitation or the League button |
| `league_left` | That the weekly league was left, and whether from Settings or the league page |
| `league_action` | Which part of the weekly league was used: a tab opened, the Endless ranking opened, a name changed, a lost record retried, a week's prize or tree harvest claimed, the invitation closed without joining, the hint about missed league points shown or tapped, or a level started from the league |
| `league_week` | That a league week ended for the player, the league tier now held, and whether it went up, stayed or went down |
| `world_record` | That a new world record was set, and whether in a level or in Endless |
| `onboarding` | On a new install only, each first step reached once: the launch screen finished, the map shown, a level card opened, the first drop, the first merge, the first level won and the farm opened |
| `offer_seen` | That an offer was shown on screen (a free booster, double coins, a rescue or a streak restore), and whether it was for a rewarded ad or in-game coins |
| `shortfall` | That something could not be afforded with in-game coins or materials: whether in the shop, a farm building or a decoration, and which item or what was missing |
| `notify_permission` | Whether Android's permission for game notifications was granted or refused |
| `notify_ask` | That the game offered to send reminders, whether about the farm or the streak, whether for the first or second time, and whether you chose "Remind me" or "Not now" |
| `notification_due` | That a game notification planned on your phone reached its time, and which kind |
| `quest_earned` | That a farm quest reward was earned when a run ended, and which kind |
| `farm_tour` | Whether the farm's first-visit tour was finished or skipped |
| `level_card` | Whether a level's start card was closed by playing the level or by going back |
| `install_source` | Once, for a new install only: which of our own links you came from to Google Play (for example a post on a forum, read from the link's label such as `reddit` / `cozygames`, or `google-play` / `organic` for a search in the store), and the day the install began. It is not sent when you update the game or get your progress back from your Google Play Games cloud save. Android's install-referrer service gives the app only that label; it is never linked to you or your device |

These totals contain only numbers and short internal labels. They contain no
personal information and nothing you have typed.

They are sent to our own small server, run on **Cloudflare**. Cloudflare
necessarily sees your IP address to deliver the request, as with any internet
connection; our server does not read or keep it, keeps no request logs, and
stores only the totals. Before each send, the app asks the server whether
collection is on; we can switch it off for every player at once.

We use the totals to see which levels are too hard or too easy, and whether
players come back. They cannot identify you and are never sold or shared. We
keep them only in this anonymous form and will never try to link them to a
person or a device.

### 2. The weekly league and world records — only if you join

Anyone can see the world records: the best result on each level and in
Endless, with the holder's nickname. Looking at them sends nothing about you.

The league itself is **off until you tap Join**. The game invites you at
most twice (after you win level 5 or finish your third Endless run, and once
more later), and may show a short hint about it at most once a week. It stops
when you join or leave. You can always join from the League button on the map.

**What joining stores.** Your phone makes a random code and keeps it in the
save file. Our server never keeps the code itself, only a one-way scrambled
form of it (a SHA-256 hash), which it uses as your player ID. Under that ID it
keeps:

- your nickname (chosen from a fixed list in the game, plus a 4-digit number)
  and the animal you picked
- your league tier, the week you joined and the last week you played
- your fewest drops on each level you have cleared, and when you set it
- your best Endless score, and when you set it
- your league points for each week, from levels, Endless, the Daily Jar and
  farm quests, and your result and prize for each week

The game sends your best results once when you join, then each new result as
you play. Nothing you type is sent: there is no free text, so there is no chat
and no name you write yourself.

**What other players see.** Your nickname, number, animal, tier, weekly points
and rank in your league group, and the records you hold. Nothing else.

**What the server does not keep.** Your IP address, your device, your Google
account, your advertising ID or your Play Games ID. Cloudflare sees your IP
address to deliver each request, as with any internet connection; our server
does not read or keep it and keeps no request logs.

**Leaving.** Open the League sheet, tap your nickname, then **Leave the
league**. The game asks the server to delete your player and every result
under it, and forgets the code on your phone. If you stop playing, the server
deletes everything about you after a year with no results.

If you use Google Play Games, the code travels with your saved progress (see
section 4), so a new phone stays in the same league.

### 3. Advertising — Google AdMob

The app shows two kinds of ad. **Rewarded videos**, which you always start
yourself by tapping an offer, and a **banner** in a fixed strip at the bottom
of the screen. No ad ever interrupts a run: there are no pop-up or full-screen
ads you did not choose.

To serve these, **Google AdMob** processes your device's **advertising ID**,
your **IP address**, and your interactions with the ad. Whether you see
**personalised** or **non-personalised** ads depends on the choice you make in
the consent form the app shows you.

Non-personalised ads still require the advertising ID for frequency capping and
fraud prevention, but are not selected based on a profile of your interests.

You can reset or delete your advertising ID at any time in your device's
**Settings → Privacy → Ads**.

### 4. Your game progress — on your phone and in your Google account

The following is written to a save file inside the app's private storage on your
phone:

- Which creatures you have discovered, and their variants
- Your level progress, star ratings and best scores
- Coins, purchased cosmetics and boosters
- Your settings: language, haptics, sound, music, and your analytics choice
- If you joined the league: its random code, your nickname and animal, and
  results not yet sent

**It is never sent to us.** Two Google services can keep a copy **in your own
Google account**, so your progress survives a new phone or a reinstall:

- **Google Play Games.** If you are signed in to Play Games — most Android
  phones sign you in automatically, and you can also sign in from the game's
  Settings — the game saves your discoveries, levels, best score, coins,
  cosmetics, boosters and league code there (never your settings). To sign you in, Play Games
  shares your Play Games profile with the game: your player ID, gamer name and
  avatar. Google also collects its own diagnostics to keep the service working.
  If you do not sign in, nothing is saved to Play Games and the game works
  exactly the same.
- **Android backup.** If backup is turned on for your phone, Android copies the
  save file (and only the save file) to your Google account and restores it when
  you reinstall. This follows your phone's backup setting, not ours.

### 5. Messages and ideas you choose to send us

You can write to us through **Settings → Contact us** at any time. After you
have played a while, the game may also ask once what you would like added or
improved, with two boosters as a thank-you. Both are optional; Cancel, "Not
now" or the back button lets you leave without sending anything.

Only when you tap **Send**, the app sends:

- your message, at most 500 characters
- an email address, at most 254 characters, **only if you choose to provide one**
- the game's language, app version, furthest cleared level, and whether the
  message came from Settings or the feedback question after a run
- a random code made for this message only, so a connection retry does not
  deliver it twice; it is not a player, account or device identifier

The server records when the message arrived. Messages and optional email
addresses are stored in our private Cloudflare inbox, separately from anonymous
stats and league data. No advertising ID, Play Games ID or device identifier is
attached. An email is used only to reply to your message, never for marketing.
Leave it blank if you do not want a reply, and avoid other personal details.

If you are offline, the message waits in a local outbox and is retried on your
next visit or submission. Successful delivery removes it from that outbox.
The server automatically deletes inbox messages and their email addresses after
180 days. To request earlier deletion, email **gcapplicationdev@gmail.com** with
the address you supplied or enough of the message to identify it.

Older app versions still send the one-time feedback answer through Google
Forms to our private Google Sheet, without a reply-email field. If someone
writes personal details in those older answers, we delete them when reading.

### 6. What we never collect

Apart from an email you voluntarily supply in the contact/feedback form, no
name, email address, phone number, postal address, contacts, calendar,
photos, camera, microphone, files, precise or GPS location, health data,
payment information, or anything else you type. The app has no chat, no
messages between players and no in-app purchases; the league's only social
feature is the nicknames and results described in section 2.

---

## Permissions the app requests

| Permission | Why |
|---|---|
| `INTERNET`, `ACCESS_NETWORK_STATE` | To load ads, send anonymous gameplay stats, show world records and, if you joined, take part in the league |
| `VIBRATE` | Haptic feedback on merges and button presses |
| `POST_NOTIFICATIONS`, `RECEIVE_BOOT_COMPLETED` | Reminders that your farm is full or your streak is about to end. They are scheduled on your phone, restored if it restarts, and can be turned off in Settings. If gameplay stats are on, the daily totals count reminders that came due or were tapped |
| `AD_ID` | Required by Google AdMob to serve ads |
| `ACCESS_ADSERVICES_TOPICS`, `ACCESS_ADSERVICES_AD_ID`, `ACCESS_ADSERVICES_ATTRIBUTION` | Added by the Google Mobile Ads SDK for Android's Privacy Sandbox |
| `BIND_GET_INSTALL_REFERRER_SERVICE` | To read, once, which of our links led to the install (the `install_source` total above). Sent only when gameplay stats are on |
| `READ_BASIC_PHONE_STATE`, `WAKE_LOCK`, `FOREGROUND_SERVICE` | Added automatically by Google Play services and the ads SDK |

The last two rows are declared by Google's own libraries rather than by us. We
list them because they appear in the app's manifest and you are entitled to know
why they are there.

---

## Legal basis, and your rights under GDPR

GC Apps is established in Belgium, so the EU General Data Protection
Regulation applies to this app everywhere it is distributed.

**Legal basis.** Personalised advertising is processed on the basis of your
**consent** (GDPR Art. 6(1)(a)), which you give through the in-app consent
form, and which you may withdraw at any time without affecting the lawfulness
of processing before withdrawal. The gameplay stats are anonymous totals and
not personal data; in the EEA, the UK and Switzerland they are still sent only
with your consent, given through the in-app question or the Settings switch,
because reading information from your device needs it there. Saving
your progress to Google Play Games is processed to provide the cloud save you
use by signing in (Art. 6(1)(b)); you can stop it by signing out of Play Games.
A message and any reply email you send us are processed on the basis of your
consent (Art. 6(1)(a)), given by filling the optional form and tapping Send.
The league is processed on the basis of your consent (Art. 6(1)(a)), given
by tapping Join after reading what other
players will see; leaving withdraws it and deletes the data.

**Your rights.** You have the right to request access to, correction of,
erasure of, or restriction of processing of your personal data; to object to
processing; and to data portability. For a request about ads data, we will
usually need the advertising ID from your device. For a contact message,
provide the reply email you supplied or enough of the message to identify it.
The gameplay stats
hold nothing that can be linked to you, so there is nothing in them to access
or erase for one person. League data is erased by leaving the league in the
game; for any other request about it, tell us your nickname and its 4-digit
number. Write to
**gcapplicationdev@gmail.com** and we will respond within one month.

**Withdrawing consent.** Open **Settings** in the app. The Analytics
switch turns them off immediately. The privacy options row reopens the ads
consent form.

**Complaints.** You may lodge a complaint with the Belgian Data Protection
Authority — *Gegevensbeschermingsautoriteit / Autorité de protection des
données*, Rue de la Presse 35, 1000 Brussels — or with the supervisory
authority of the EU country where you live.

---

## Deleting your data

Drop & Merge has no account of its own, so there is nothing to close. To have
your data deleted:

1. **Delete what is on your phone.** Uninstall the app, or open Android
   **Settings → Apps → Drop & Merge → Storage → Clear storage**. This erases
   your progress, collection, coins and settings on the phone; we never had a
   copy.
2. **Delete the copies in your Google account.** Your Play Games save is
   deleted from **Google Play Games → Settings → Delete Play Games account &
   data**, where each game's data can be deleted on its own. Android backups
   are managed, and can be deleted, in your Google account's backup settings.
   Delete both before reinstalling, or the game will restore your progress.
3. **Stop anything new being collected.** In the app, open **Settings**, turn
   the Analytics switch off, and use the privacy options row to withdraw
   ads consent. If you joined the league, leave it first (League sheet → your
   nickname → **Leave the league**): this deletes your league data on our
   server, which uninstalling alone does not.
4. **Delete your advertising ID.** On Android, open **Settings → Google → Ads**
   (on some phones **Settings → Privacy → Ads**) and choose **Delete
   advertising ID**. Advertising data Google already holds is then no longer
   linked to your phone.
5. **Ask us anything about your data.** Email **gcapplicationdev@gmail.com**
   with the subject "Delete my data — Drop & Merge". The gameplay stats are
   anonymous totals with nothing that points to you, so there is no record of
   yours in them to delete. We reply within one month.

**What is deleted, and what is kept.** Your save file is deleted in step 1,
and its copies in your Google account in step 2.
Gameplay stats are anonymous totals, deleted automatically after 24 months.
League data is deleted when you leave the league, or after a year with no
results. Messages and optional reply addresses in the Worker inbox are deleted
after 180 days, or earlier on an identifiable deletion request.
Older versions of the app sent analytics to Google Firebase if you had opted
in; that data is held by Google and deleted at the end of its retention window.
Advertising data is held by Google, not by us, and is kept under Google's own
retention policy (https://policies.google.com/technologies/retention). If we reply
by email, that correspondence is handled by the email providers involved.

---

## Who else processes this data

| Processor | Purpose | Their policy |
|---|---|---|
| Cloudflare | Hosting our Instagram redirect and its counter, anonymous stats, league/world records, and private feedback inbox | https://www.cloudflare.com/privacypolicy/ |
| Google AdMob | Serving rewarded video and banner ads | https://policies.google.com/technologies/ads |
| Google Play | App distribution | https://policies.google.com/privacy |
| Google Play Games services | Sign-in and saving your progress, only if you use Play Games | https://policies.google.com/privacy |
| Android backup (Google) | Backing up the save file, only if backup is on for your phone | https://policies.google.com/privacy |
| Google Forms and Sheets | Receiving and storing voluntary ideas from older app versions | https://policies.google.com/privacy |

Data processed by these services may be transferred outside the European
Economic Area. Google and Cloudflare rely on the EU Standard Contractual
Clauses and, for the United States, the EU–US Data Privacy Framework for such
transfers.

## How long it is kept

Anonymous gameplay stats are kept for at most 24 months and then deleted
automatically. League data is kept while you are in the league and deleted
when you leave it, or a year after your last result. Advertising data is retained
by Google under its own advertising policies. Data stored on your device is kept
until you delete it in-app or uninstall the app. Copies of your progress in
your Google account are kept until you delete them (see *Deleting your data*).
Ideas you send us are kept while we use them to plan updates, and deleted at
the latest 24 months after they arrive.

---

## Children

Drop & Merge is intended for players aged **13 and over**. It is not directed
to children, it is not enrolled in Google Play's Families programme, and we do
not knowingly collect data from children under 13. If you believe a child has
provided us with data, contact **gcapplicationdev@gmail.com** and we will delete
it.

## Changes to this policy

If this policy changes materially we will update the "Last updated" date above
and, where the change affects what is collected, ask for your consent again
inside the app. The current version always lives at this URL.

## Contact

**gcapplicationdev@gmail.com**
