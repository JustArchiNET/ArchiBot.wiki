# Archi's Touhou Radio

## What is Touhou music?

[![What is Touhou music? | Introduction video](https://img.youtube.com/vi/M0sqbzMWcmg/0.jpg)](https://www.youtube.com/watch?v=M0sqbzMWcmg)

---

## What is Archi's Touhou Radio?

Simply put - a 24/7 online radio station thats play Touhou music (only). Due to a really huge database (over 13000 of songs), it's a great place to find out about your favourite circles, albums and songs. The radio itself is highly curated, which results in a really good songs selection, depending on currently loaded playlist (such as `!playbest 100`).

---

## Commands

### Touhou Giveaways Staff

Those commands can be executed only by Touhou Giveaways Staff.

| Command | Description |
| ------- | ----------- |
| `!del`    | Deletes currently playing song from the database as well as all song-related information such as rates. Used only for non-song tracks, and with extreme caution.

---

### Touhou Fair Use

Those commands can be executed by Touhou Giveaways members (everywhere), and all users (but only on Touhou Giveaways chat).

**Abuse of any Touhou Fair Use command will lead to losing that privilege permanently, as well as further consequences - it's named fair use for a reason. You're not alone on the radio, so think about others when executing those.**

| Command | Description |
| ------- | ----------- |
| `!addtheme <theme>` | Adds specific Touhou theme to already existing themes of currently played song. `<theme>` argument is mandatory and must specify valid english Touhou theme, as matched on Touhou Wiki - **[substring](https://en.wikipedia.org/wiki/Substring)** is accepted, in this case ArchiBoT will choose best match. This command is used only for adding new themes to already existing ones, therefore it's required to `!theme <theme>` song first.
| `!autotheme` | Attempts to automatically tag currently played song based on its artist, album, title, and available theme resources.
| `!next`   | Skips currently played song and plays next one in currently loaded playlist.
| `!playalbum <album>` | Clears current playlist and loads it only with Touhou songs that match given album. `<album>` argument is mandatory and must specify valid album in the database - **[substring](https://en.wikipedia.org/wiki/Substring)** is accepted, in this case ArchiBoT will choose **best match**. If there are no songs that match given criteria, current playlist is preserved.
| `!playalbums <album>` | Clears current playlist and loads it only with Touhou songs that match given album. `<album>` argument is mandatory and must specify valid albums in the database - **[substring](https://en.wikipedia.org/wiki/Substring)** is accepted, in this case ArchiBoT will choose **every possible match**. If there are no songs that match given criteria, current playlist is preserved.
| `!playartist <artist>` | Clears current playlist and loads it only with Touhou songs that match given artist. `<artist>` argument is mandatory and must specify valid artist in the database - **[substring](https://en.wikipedia.org/wiki/Substring)** is accepted, in this case ArchiBoT will choose **best match**. If there are no songs that match given criteria, current playlist is preserved.
| `!playartists <artist>` | Clears current playlist and loads it only with Touhou songs that match given artists. `<artist>` argument is mandatory and must specify valid artists in the database - **[substring](https://en.wikipedia.org/wiki/Substring)** is accepted, in this case ArchiBoT will choose **every possible match**. If there are no songs that match given criteria, current playlist is preserved.
| `!playbest <top>` | Resets current playlist like in `!reset` case, but adds only top `<top>` songs, according to **[lower bound of Wilson score confidence interval for a Bernoulli parameter](https://www.evanmiller.org/how-not-to-sort-by-average-rating.html)**.
| `!playgems <top>` | Resets current playlist like in `!reset` case, but adds only top `<top>` songs that you didn't rate yet, according to **[lower bound of Wilson score confidence interval for a Bernoulli parameter](https://www.evanmiller.org/how-not-to-sort-by-average-rating.html)**.
| `!playnumber <number>` | Skips currently played song and plays song at specified position in currently loaded playlist. `<number>` argument is mandatory and must specify valid song number on currently loaded playlist.
| `!playperformer <performer>` | Clears current playlist and loads it only with Touhou songs that match given performer. `<performer>` argument is mandatory and must specify valid performer in the database - **[substring](https://en.wikipedia.org/wiki/Substring)** is accepted, in this case ArchiBoT will choose **best match**. If there are no songs that match given criteria, current playlist is preserved.
| `!playperformers <performer>` | Clears current playlist and loads it only with Touhou songs that match given performer. `<performer>` argument is mandatory and must specify valid performers in the database - **[substring](https://en.wikipedia.org/wiki/Substring)** is accepted, in this case ArchiBoT will choose **every possible match**. If there are no songs that match given criteria, current playlist is preserved.
| `!playrate <rate>` | Clears current playlist and loads it only with songs that you rated `<rate>` and above. `<rate>` argument is mandatory and accepts only integer values from `1` to `5` (inclusive). This way you can load radio with your personal favlist. If there are no songs that match given criteria, current playlist is preserved.
| `!playrate <rate> <user>` | Clears current playlist and loads it only with songs that given `<user>` rated `<rate>` and above. `<rate>` argument is mandatory and accepts only integer values from `1` to `5` (inclusive). `<user>` argument is mandatory and must specify either a valid `steamID`, or valid nickname of user on current channel - **[substring](https://en.wikipedia.org/wiki/Substring)** is accepted, in this case ArchiBoT will choose **best match**. This way you can load radio with personal favlist of given user. If there are no songs that match given criteria, current playlist is preserved.
| `!playsong <song>` | Performs a search for a song that matches given title, from currently loaded playlist only. `<song>` argument is mandatory and must specify valid song title in the database - **[substring](https://en.wikipedia.org/wiki/Substring)** is accepted, in this case ArchiBoT will choose **best match**. If there is no song that matches given criteria, current playlist is preserved. If given song was found, currently played song will be skipped and the song that was found will be played instead, then radio will progress with the rest of the playlist.
| `!playsongs <song>` | Clears current playlist and loads it only with Touhou songs that match given song titles. `<song>` argument is mandatory and must specify valid song titles in the database - **[substring](https://en.wikipedia.org/wiki/Substring)** is accepted, in this case ArchiBoT will choose **every possible match**. If there are no songs that match given criteria, current playlist is preserved. In comparison with `!playsong`, this command resets the playlist.
| `!playtheme` | Clears current playlist and loads it only with Touhou songs don't have any theme set yet. This is used mostly for tagging work in order to properly tag missing songs.
| `!playtheme <theme>` | Clears current playlist and loads it only with Touhou songs that match given theme. `<theme>` argument is mandatory and must specify valid english Touhou theme, as matched on Touhou Wiki - **[substring](https://en.wikipedia.org/wiki/Substring)** is accepted, in this case ArchiBoT will choose **best match**. If there are no songs that match given criteria, current playlist is preserved.
| `!playthemes <theme>` | Clears current playlist and loads it only with Touhou songs that match given theme. `<theme>` argument is mandatory and must specify valid english Touhou theme, as matched on Touhou Wiki - **[substring](https://en.wikipedia.org/wiki/Substring)** is accepted, in this case ArchiBoT will choose **every possible match**. If there are no songs that match given criteria, current playlist is preserved.
| `!prev`   | Skips currently played song and plays previous one in currently loaded playlist.
| `!random` | Switches random mode in the radio - when active, currently loaded playlist maintains random, but fair order that ensures that every song can be picked only once until entire playlist is played.
| `!rate <rate>` | Rates currently played with `<rate>` score. `<rate>` argument accepts only integer values from `0` to `5` (inclusive). Rate of `0` is default one and causes rate removal. This command should be used only if you're currently listening to the radio, in order to rate songs according to your taste. Voting allows ArchiBoT to do various actions, local ones - such as allowing you to play your favourite songs or download them, as well as global ones - such as allowing ArchiBoT to sort playlist based on general taste of listeners, improving overall quality of the radio.
| `!reset`  | Resets current playlist - clears it, loads it with all currently available songs, and starts playing.
| `!single` | Switches single mode in the radio - when active, currently played song will be put on repeat and played until single mode is turned off again (or `!next`/`!prev` is used).
| `!theme <theme>` | Sets theme of currently played song, with removal of old data (if any). `<theme>` argument is mandatory and must specify valid english Touhou theme, as matched on Touhou Wiki - **[substring](https://en.wikipedia.org/wiki/Substring)** is accepted, in this case ArchiBoT will choose best match. This command is used only for adding first theme (and theme resets) - if song includes more themes than 1, `!addtheme <theme>` should be used for subsequent themes.

---

### Everyone

Those commands can be executed by all users, anywhere.

| Command | Description |
| ------- | ----------- |
| `!dl`     | Prints direct download link for currently played song.
| `!dlalbum <album>` | Packs all songs of given `<album>` to a ZIP file, and prints resulting download link after doing so - **[substring](https://en.wikipedia.org/wiki/Substring)** is accepted, in this case ArchiBoT will choose **best match**. This command can be very heavy depending on selected album, therefore please bear that in mind. Resulting file is considered temporary and will be kept for no more than 24 hours.
| `!dlalbums <album>` | Packs all songs of given `<album>` to a ZIP file, and prints resulting download link after doing so - **[substring](https://en.wikipedia.org/wiki/Substring)** is accepted, in this case ArchiBoT will choose **every possible match**. This command can be very heavy depending on selected albums, therefore please bear that in mind. Resulting file is considered temporary and will be kept for no more than 24 hours.
| `!dlartist <artist>` | Packs all songs of given `<artist>` to a ZIP file, and prints resulting download link after doing so - **[substring](https://en.wikipedia.org/wiki/Substring)** is accepted, in this case ArchiBoT will choose **best match**. This command can be very heavy depending on selected artist, therefore please bear that in mind. Resulting file is considered temporary and will be kept for no more than 24 hours.
| `!dlartists <artist>` | Packs all songs of given `<artist>` to a ZIP file, and prints resulting download link after doing so - **[substring](https://en.wikipedia.org/wiki/Substring)** is accepted, in this case ArchiBoT will choose **every possible match**. This command can be very heavy depending on selected artists, therefore please bear that in mind. Resulting file is considered temporary and will be kept for no more than 24 hours.
| `!dlbest <top>` | Packs top `<top>` songs, according to **[lower bound of Wilson score confidence interval for a Bernoulli parameter](https://www.evanmiller.org/how-not-to-sort-by-average-rating.html)**, to a ZIP file, and prints resulting download link after doing so. This command can be very heavy depending on number of selected songs, therefore please bear that in mind. Resulting file is considered temporary and will be kept for no more than 24 hours.
| `!dlperformer <performer>` | Packs all songs of given `<performer>` to a ZIP file, and prints resulting download link after doing so - **[substring](https://en.wikipedia.org/wiki/Substring)** is accepted, in this case ArchiBoT will choose **best match**. This command can be very heavy depending on selected performer, therefore please bear that in mind. Resulting file is considered temporary and will be kept for no more than 24 hours.
| `!dlperformers <performer>` | Packs all songs of given `<performer>` to a ZIP file, and prints resulting download link after doing so - **[substring](https://en.wikipedia.org/wiki/Substring)** is accepted, in this case ArchiBoT will choose **every possible match**. This command can be very heavy depending on selected performers, therefore please bear that in mind. Resulting file is considered temporary and will be kept for no more than 24 hours.
| `!dlrate <rate>` | Packs all songs of rate `<rate>` and above, rated by you, to a ZIP file, and prints resulting download link after doing so. `<rate>` argument accepts only integer values from `1` to `5` (inclusive). This command can be very heavy depending on your rates, therefore please bear that in mind. Resulting file is considered temporary and will be kept for no more than 24 hours.
| `!dlsong <song>` | Packs a single song of given `<title>` to a ZIP file, and prints resulting download link after doing so - **[substring](https://en.wikipedia.org/wiki/Substring)** is accepted, in this case ArchiBoT will choose **best match**. This command can be very heavy depending on selected song, therefore please bear that in mind. Resulting file is considered temporary and will be kept for no more than 24 hours.
| `!dlsongs <song>` | Packs all songs of given `<title>` to a ZIP file, and prints resulting download link after doing so - **[substring](https://en.wikipedia.org/wiki/Substring)** is accepted, in this case ArchiBoT will choose **every possible match**. This command can be very heavy depending on selected songs, therefore please bear that in mind. Resulting file is considered temporary and will be kept for no more than 24 hours.
| `!dltheme <theme>` | Packs all songs of given `<theme>` to a ZIP file, and prints resulting download link after doing so - **[substring](https://en.wikipedia.org/wiki/Substring)** is accepted, in this case ArchiBoT will choose **best match**. This command can be very heavy depending on selected theme, therefore please bear that in mind. Resulting file is considered temporary and will be kept for no more than 24 hours.
| `!dlthemes <theme>` | Packs all songs of given `<theme>` to a ZIP file, and prints resulting download link after doing so - **[substring](https://en.wikipedia.org/wiki/Substring)** is accepted, in this case ArchiBoT will choose **every possible match**. This command can be very heavy depending on selected themes, therefore please bear that in mind. Resulting file is considered temporary and will be kept for no more than 24 hours.
| `!radio`  | Prints radio stats, such as stream links as well as current number of listeners.
| `!rate`   | Prints rate of currently played song - both global one as well as your own.
| `!song`   | Prints information about currently played song. Information includes things such as song title, album, artist, performer and theme, as well as link to the album and lyrics on Touhou Wiki. Not all information might be available - it depends on particular song being played.
| `!stats`  | Prints database stats, such as number of artists, albums and songs in the database.
| `!status` | Prints radio status, such as current track number, total songs number in currently loaded playlist, as well as active modes.
| `!theme`  | Prints theme (only) of currently played song. This information is also available as part of `!song`.

---

## Missing content

By default, the radio includes only music included in **[Touhou Lossless Music Collection](http://www.tlmc.eu)**, but due to being quite outdated, it's missing many recent (and not only) albums. It's entirely possible to add missing artists, albums and songs, as long as it's done **properly**.

---

### CD/DVD releases

In case of releases available physically on CDs/DVDs, you should search for **entire disc rips**. Disc rip should contain 2 files: **metadata** and **audio stream**.

- Metadata is accepted only in one format: **[CUE](https://en.wikipedia.org/wiki/Cue_sheet_(computing))**.
- Audio stream is accepted in many lossless formats, such as: **[TTA](https://en.wikipedia.org/wiki/TTA_(codec))** (most common), **[FLAC](https://en.wikipedia.org/wiki/FLAC)** (also very popular) and **[WAV](https://en.wikipedia.org/wiki/WAV)** (quite rare).

It'd be also super cool if your RIP contained high-quality scans of original artwork, as that can be used in order to create high-quality cover art later. If not, it's fine, just find the best (in terms of resolution) cover art for your album on google.

In short, you're searching for CUE + TTA/FLAC/WAV album rips, with optional album scans.

Sometimes it's very hard to find actual true CD/DVD rips, in this case already splitted FLAC song rips are acceptable too, as those are far more common (even though CD/DVD rips are better).

---

### Online releases

If your artist/album/song didn't have any physical release, just grab lossless FLACs of all your songs, if possible. This is especially true for some artists (such as Frozen Starfall) that make it possible to download their tracks on e.g. bandcamp.

If your files don't contain cover art inside, also make sure to include it. Files from bandcamp should contain all metadata, together with cover art, so nothing else is needed.

---

If you can't find any (truly) lossless rips, as a **last resort**, after several minutes spent on searching, you can include high-quality (320K absolute minimum) MP3 or any other lossy crap that I'll need to deal with. But please avoid it at all cost.

**[Those are really easy to find, so no excuses...](https://lmgtfy.com/?q=demetori+site%3Agensokyovn.net)**

Once you prepared your RIP, upload it somewhere (MEGA preferred) and send me a link, I'll verify it and get back to you.