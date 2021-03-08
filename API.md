## Advanced Usage

It's important to note that the `extractUser` call can be configured to use two different resolution plans in extracting a username from a url or raw string. The key difference here is configured through the `singleOperation` parameter via the function call. The following is a description of the differences between the two:

`extractUser(username, singleOperation=false)` (default)

This algorithm will attempt to extract the username from a url by parsing out url-like properties in _stages_. Meaning, that the algorithm will begin by first doing its regular pre-flight checks (non-empty strings, valid domain etc.), and then proceeds as follows:

1. Replace all instances of `http://` or `https://` with `<`. The purpose of this character is serve as a marker for where a replacement happened. Given that the `<` character is not allowed in any urls, we can assume that no username will contain this character.
2. Replace all instances of `www.` with `<`.
3. Replace all instances of `{socialMediaSite}.com/` with `<`. here, `socialMediaSite` can be `facebook`, `instagram`, `twitter`, etc.
4. Using the `<` replaced string, split this array by this delimiter, filter out the empty slots and return the first member of this array. This is done to avoid potential duplicate inputs. Using this approach, only the first unique instance is returned.

`extractUser(username, singleOperation=true)`

This algorithm will attempt to extract the username from a url by parsing out url-like properties in a _single replace operation_. Meaning, that we generate 1 regular expression using quantifiers such as `protocol`, `www.`, `socialmediasite` and replace all instances of this expression once. We then proceed as follows:

1. Using the `<` replaced string, split this array by this delimiter, filter out the empty slots and return the first member of this array. This is done to avoid potential duplicate inputs. Using this approach, only the first unique instance is returned.

### A note on the aforementioned algorithm

At the time this package was written, the algorithm did a good job of exporting the proper social media username from each URL. And even though all extensive unit tests pass for our written API, the algorithm itself, in my opinion, could be more eloquently written. If you have any ideas on how to approach this, please contribute!

## API

### `extractUser(rawInput<string>, singleOperation<boolean>)`

Extracts a username from a raw input string.

Here, `singleOperation` defaults to `false`.

It is worth noting that this package intentionally uses cross-browser-friendly regexes in extracting a username. As of this writing, `negative look-behinds` are not supported by most legacy browsers. As such, logical equivalence is achieved by writing a longer regular expression.

Note that the `extractUser()` call must make a few policy decisions about what to do in certain cases of user input

#### extractUser Policies

- **User Input is empty**: Will output an empty string "".
- **User Input includes spaces**: Will output string with spaces replaced by "" (empty string). For example, if the user input is `https: www. facebook.com/ my User`. The algorithm will output `myUser`.
- **User Input has special characters in it**: In the event of special characters, only `@` symbols are removed from the user input. Usernames such as `@#myU$er` would result in `#myU$ser`.
- **User Input has a url with the wrong domain in it**: In the event of a url from the wrong origin, an empty string will be returned. For example if the user input is `https://google.com/myUser`, `''` will be returned

### `buildUrl(username<string>, type<string>), linkType<SpotifyLink?>`

Returns the absolute URL based on the `username` and `type` property. To build Spotify the optional `linkType` (`['artist', 'user', 'track', 'playlist']`) parameter is also required. Here, `type` is a enumeration of pre-defined values marked as follows: `['facebook', 'instagram', 'twitter', 'soundcloud', 'youtube', 'spotify']`. If the user input is empty or malformed, an empty string will be returned.

It is important to note that `youtube` & `spotify` links are an exception in parsing strategy given that their websites have several strategies for redirecting a user to a specified profile.

For YouTube, they have the following url patterns:

```
Catch All: youtube.com/myUser -> Can refer to a shortlnk for custom channel names or legacy usernames

Custom Channel Name URL: youtube.com/c/channel_id

Standard Channel ID: youtube.com/channel/channel_id (can start with UC or UH)

Legacy User Channel ID: youtube.com/user/myUser    ->    This is a legacy url and may no longer be supported in the future.
```

Given the separate patterns, `socialite` interpolates the user input based on the characters included in the username. In specific, if the username begins with `UC` or `HC`, the string is interpreted as a channel id. Otherwise, the username is interpreted as custom channel name. As such, the following variant mapping is used:

```
customUsername => https://www.youtube.com/customUsername

UH1234234 => https://www.youtube.com/channel/UH1234234
```

You can read more about this URL scheme here: [Understanding YouTube Channel IDs](https://support.google.com/youtube/answer/6180214?hl=en&ref_topic=9257109)

For Spotify, they have the following url patterns:

User: `https://open.spotify.com/user/SPOTIFY_ID` | `https://open.spotify.com/user/myUser`
-> Usernames can be actual usernames or standard Spotify Ids
Artist: `https://open.spotify.com/artist/SPOTIFY_ID`
Playlist: `https://open.spotify.com/playlist/SPOTIFY_ID`
Track: `https://open.spotify.com/track/SPOTIFY_ID`

Legacy: Same as any of the above simply uses `play.` instead of `open.`
open.spotify.com/user/myUser

SPOTIFY_IDs are typically number & letter combinations between 10

#### buildUrl Policies

- **User Input is empty**: Will output an empty string "".
- **User Input has special characters in it**: In the event of special characters, only `@` symbols are removed from the user input. Usernames such as `@#myU$er` would result in `#myU$ser`.
- **User Input has a url with the wrong domain in it**: In the event of a url from the wrong origin, an empty string will be returned. For example if the user input is `https://google.com/myUser`, `''` will be returned
- For `YouTube` URLs only: If the username is a legacy username or a custom channel username, the output url will be in the format `https://youtube.com/{usernameInput}`. Both types of usernames can be redirected from the root domain of the site if necessary

### `isValidDomain(url<string>)`

Returns `true` if the specified domain is valid supported domain with proper user/id. Otherwise were return `false`.
