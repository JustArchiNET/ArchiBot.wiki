## This is a list of the custom SIML adapters available for use
### ArchiChannelRandomUserNickname
It accepts a channel id and returns a random user from the chat. It's expected to be used with SourceID or with an hardcoded channel ID

Usage example:

    <ArchiChannelRandomUserNickname>steam-110338190878500888</ArchiChannelRandomUserNickname>

Result:
>Archi

### ArchiWeather
It accepts a city as the input and returns information about the weather

Usage example:

    <ArchiWeather>Warsaw</ArchiWeather>

Result:
>Warsaw, Masovian, Poland \| 17°C/62°F \| Mostly Cloudy |

### ArchiSteamRandomEmoticon
It returns a random emoticon from a list. Used with no argument the list used is the entire list of ArchiBoT's available emoticons, otherwise it will pick a random emoticon from the list provided (ArchiBoT will ignore emotes that it doesn't own)

Usage example 1:

    <ArchiSteamRandomEmoticon />

Result:
>:Neko:

Usage example 2:

    <ArchiSteamRandomEmoticon>:dice1: :dice2: :dice3:</ArchiSteamRandomEmoticon>

Result:
>:dice2: