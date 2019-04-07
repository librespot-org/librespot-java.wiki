The `api` module provides provides an easy-to-use API to control the player in its basic functionalities and interact directly with the Spotify protocol through Hermes (`hm://`). ATM, three different "namespaces" are available, they are also meant to be used as prefixes:
- `metadata`, to request the metadata associated with songs, albums, episodes and more
- `player`, to control the player (play, pause, next, ...)
- `mercury`, to send requests to Hermes directly

## Metadata

All metadata endpoints start with `metadata.`, the suffixes available are:
- `rootlists`, to request all the user's playlists
- `playlist`, to request metadata about a playlist
- `track`, to request metadata about a track
- `artist`, to request metadata about an artist
- `album`, to request metadata about an album
- `episode`, to request metadata about an episode


## Player

All player endpoints start with `player.`, the suffixes available are:
- `play`, to resume the playback
- `pause`, to pause the playback
- `next`, to skip to the next track
- `prev`, to skip to the previous track
- `playPause`, to toggle paused/resumed state
- `currentlyPlaying`, to retrieve metadata about the currently playing content (episode or track)

## Mercury

The mercury endpoint is a bit different and has a single command `mercury.request`. To this some arguments must be added to make it a valid request:
- `method`, usually `GET` or `POST`
- `uri`, the request uri (starting with `hm://`)

Eventually:
- `headers`, standard HTTP headers
              
