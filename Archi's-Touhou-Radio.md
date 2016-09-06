# Archi's Touhou Radio

## Commands

### Touhou Giveaways Staff

Those commands can be executed only by Touhou Giveaways Staff

| Command | Description |
| ------- | ----------: |
| !del    | Deletes currently playing song from database as well as all song-related

---

### Touhou Fair Use

Those commands can be executed by all users, but only on Touhou Giveaways chat.

**Abuse of any Touhou Fair Use command will lead to losing that priviledge permanently, as well as further consequences - it's named fair use for a reason. You're not alone on the radio, so think about others when executing those.**

| Command | Description |
| ------- | ----------: |
| !next   | Skips currently played song and plays next one in currently loaded playlist.
| !playtheme <theme> | Clears current playlist and loads it only with Touhou songs that match given theme. <theme> argument is mandatory and must specify valid english Touhou theme, as matched on Touhou Wiki. **[Substrings](https://en.wikipedia.org/wiki/Substring)** are accepted, in this case ArchiBoT will choose best match. If no valid theme is found that matches <theme> argument, current playlist is preserved.
| !prev   | Skips currently played song and plays previous one in currently loaded playlist.
| !rate <rate> | Rates currently played with <rate> score. <rate> argument accepts only integer values from -5 to 5 (inclusive). Rate of 0 is default one and causes rate removal. This command should be used only if you're currently listening to the radio, in order to rate songs according to your taste. Voting allows ArchiBoT to do various actions, local ones - such as allowing you to play your favourite songs or download them, as well as global ones - such as allowing ArchiBoT to sort playlist based on general taste of listeners, improving overall quality of the radio.
| !reset  | Resets current playlist - clears it, loads it with all currently available songs, and starts playing.
| !single | Switches single mode in the radio - when active, currently played song will be put on repeat and played until single mode is turned off again.

---

### Everyone

Those commands can be executed by all users, anywhere.

| Command | Description |
| ------- | ----------: |
| !dl     | Prints direct download link for currently played song.
| !radio  | Prints radio stats, such as stream links as well as current number of listeners.
| !rate   | Prints rate of currently played song - both global one as well as your own.
| !song   | Prints information about currently played song. Information includes things such as 
| !stats  | Prints database stats, such as number of artists, albums and songs in the database.