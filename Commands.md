# Commands

ArchiBoT commands are divided into several categories. _Commands will be listed in alphabetical order._

---

### Archi

Commands that can be executed only by **[Archi](https://steamcommunity.com/profiles/76561198006963719)**.

| Command  | Description |
| -------- | ----------- |
| !debug   | Executes action specified at compilation time. Used for tests and one-time fixes. Inactive most of the time. |
| !exit    | Disconnects ArchiBoT. |
| !leave   | Makes ArchiBoT leave the group chat he received the command in. |
| !restart | Completely restarts ArchiBoT. |

---

### Touhou Giveaways Admins

Commands that can be executed only by staff members (moderators+) of **[Touhou Giveaways](https://steamcommunity.com/groups/touhou-ga#members)**.

| Command  | Description |
| -------- | ----------- |
| !2huafk  | Searches for currently AFK-listed Touhou Giveaways members. |
| !2huafknext  | Searches for next AFK-listed Touhou Giveaways members. |
| !2huannounce X | ArchiBoT will relay the message **X** to every Touhou Giveaways members in its friend list. |
| !2huawesome X | Grants the Touhou Giveaways user corresponding to SteamID **X** the "Neko Miko Reimu, we love you!" achievement. |
| !2hubug X | Grants the Touhou Giveaways user corresponding to SteamID **X** the "IRQL_NOT_LESS_OR_EQUAL" achievement. |
| !2huevent X | Grants the Touhou Giveaways user corresponding to SteamID **X** the "La día es el Cirno de Mayo" achievement. |
| !2hukick X Y | Kicks the Touhou Giveaways user corresponding to SteamID **X** from the group, according to reason **Y**. |
| !2huinvite X | Invites the Steam user corresponding to SteamID **X** into the Touhou Giveaways group. |
| !2huleechers | Searches for currently leecher-listed Touhou Giveaways members. |
| !2humusic X | Grants the Touhou Giveaways user corresponding to SteamID **X** the "Gensokyo Dance Party" achievement. |
| !2huoj X | Grants the Touhou Giveaways user corresponding to SteamID **X** the "GET REKT" achievement. |
| !2husuggestion X | Grants the Touhou Giveaways user corresponding to SteamID **X** the "Oh yeah, that's cool!" achievement. |
| !2hutalisman X | Grants the Touhou Giveaways user corresponding to SteamID **X** the "Oh no not this again!" achievement. |
| !git     | Pulls latest changes from private BitBucket repo for **[Touhou Giveaways website](https://touhou.justarchi.net/)**. Used mainly by **[Mole](https://steamcommunity.com/profiles/76561198042302314)** for deploying latest code on the server. |
| !prev    | Makes **[Archi's Touhou Radio](https://radio.justarchi.net/touhou.ogg)** play the track that was previously played. |

---

### Touhou Giveaways Users

Commands that can be executed only by users of **[Touhou Giveaways](https://steamcommunity.com/groups/touhou-ga#members)**.

| Command  | Description |
| -------- | ----------- |
| !theme X | Sets the current track's theme to the theme matching **X** the most. If nothing is added in **X**'s place, prints the current track's theme. |

---

### Group Admins

Commands that can be executed only by staff members (moderators+) of the group that owns given channel.

| Command  | Description |
| -------- | ----------- |
| !ascii X | Prints ASCII art of **X**. |
| !chat    | Checks if any user is currently using a relay. |
| !chatban X | Ban the Steam user corresponding to SteamID **X** from using the !chat command for 24 hours. For this command to work, the corresponding Steam user must be using a relay at the time of use. |
| !lock    | Locks chat, allowing only staff members (moderators+) to send messages on the channel. |
| !unlock  | Unlocks chat, allowing everyone present on group chat to send messages on the channel. |

---

### Users

Commands that can be executed by anyone, also through private chat with the bot.

| Command | Description |
| ------- | ----------- |
| !2hu X  | Prints the Touhou status of user **X**. If nothing is added in **X**'s place, prints the Touhou status of the user who typed the command. If **X** is an incomplete name, the resulting status will be from the member with the closest nickname. |
| !2hugib X | Prints informations about the steamID corresponding to **X**, including name, how many Touhou Giveaways members wishlisted it and how many members own it. If the corresponding steamID is a package, the statistics will instead display how many members wishlisted / own part of the package. |
| !9ball X | Returns random result of a magical 8 ball. |
| !ai X   | Says **X** to ArchiBoT. |
| !coin   | Returns random result of a coin flip. |
| !define X | Returns definition from Urban Dictionary corresponding to **X**. |
| !dlrate X | Returns a .zip file containing the command user's radio tracks they rated X and above. |
| !emoticons | Prints ArchiBoT's list of Steam emoticons. |
| !love X | Prints a random percentage ranging from 0 to 100 of love between the user and **X**. |
| !next   | **[Archi's Touhou Radio](https://radio.justarchi.net/touhou.ogg)** plays the next track. |
| !praise | Prints `༼つ ◕_◕ ༽つ PRAISE THE GOLD HELM ༼つ ◕_◕ ༽つ` |
| !radio  | Prints current status of **[Archi's Radio](https://radio.justarchi.net/)**. |
| !rate X | Rates currently played song on **[Archi's Touhou Radio](https://radio.justarchi.net/touhou.ogg)**. **X** is a number with valid range of <-5, 5>. Rate of **0** is default, and if executed, removes user rating for the song. |
| !reset  | Resets **[Archi's Touhou Radio](https://radio.justarchi.net/touhou.ogg)**. |
| !roll   | Returns random result of a six-sided die roll. |
| !roulette   | Simulates a revolver gun with 6 chambers. Used to simulate a game of Russian Roulette. Upon taking the bullet, the looser will be kicked from the Touhou Giveaways chat. |
| !rps    | Returns random result of **[Rock-paper-scissors](https://en.wikipedia.org/wiki/Rock-paper-scissors)** game. Can be used by two different players to simulate RPS game. |
| !say X  | Prints **X**. |
| !stats  | Prints the radio's statistics, containing total number of different artists, albums, songs, duration of playtime and date of last database update. |
| !status | Prints the radio's currently played track, progression on the current play-list and track, along with the radio settings.|
| !translate X | Translates **X** to English. If nothing is added in **X**'s place, translates the most recent Steam message posted in chat. |

---

### Undocumented

:frog: TO-DO : ask your local baka fairy about these

| Command  | Description |
| -------  | ----------- |
| !2huannounce X | :frog: |
| !2hufuckup X | :frog: |
| !chat 2hu | Opens / closes a relay between ArchiBoT and Touhou Giveaways chat. Once opened, relays messages from Touhou Giveaways chat to ArchiBoT which sends them to you, and relays messages sent to ArchiBoT to the Touhou Giveaways chat. Commands sent to ArchiBoT, be it from private chat or Touhou Giveaways chat, and their results will not be relayed. |
| !nsfw X  | :frog: |
| !sfw X   | :frog: |
| !tags X  | :frog: |
| !train X | :frog: |
| !traind X | :frog: |