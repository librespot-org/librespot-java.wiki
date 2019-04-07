The `api` module provides provides an easy-to-use API to control the player in its basic functionalities and interact directly with the Spotify protocol through Hermes (`hm://`). ATM, three different "namespaces" are available, they are also meant to be used as prefixes:
- `metadata`, to request the metadata associated with songs, albums, episodes and more
- `player`, to control the player (play, pause, next, ...)
- `mercury`, to send requests to Hermes directly

## The protocol
The WebSocket server listens to requests on port `24879` by default. It uses the [JSON-RPC 2.0 standard](https://www.jsonrpc.org/specification). The `method` field is composed by the prefix + `.` + the suffix. `params` is an object containing the request arguments.

#### Example requests:
- Resume playback: `{"jsonrpc": "2.0", "id": 1234, "method": "player.play"}`
- Request track metadata: `{"jsonrpc": "2.0", "id": 1234, "method": "metadata.track", "params": {"uri": "spotify:track:4XBOUjNwPXBn4cNprjJUNz"}}`
- Send Mercury requests (get station from track): `{"jsonrpc": "2.0", "id": 1234, "method": "mercury.request", "params": {"method": "GET", "uri": "hm://radio-apollo/v3/stations/spotify:track:4XBOUjNwPXBn4cNprjJUNz"}}`


## Metadata

All metadata endpoints start with `metadata.`, the suffixes available are:
- `rootlists`, to request all the user's playlists
- `playlist`, to request metadata about a playlist
- `track`, to request metadata about a track
- `artist`, to request metadata about an artist
- `album`, to request metadata about an album
- `episode`, to request metadata about an episode

The content id can be provided in three different ways:
- Spotify Uri (`spotify:track:4XBOUjNwPXBn4cNprjJUNz`)
- GID (`a3048891d6e5410891802b89f24fb209`)
- Base62 (`4XBOUjNwPXBn4cNprjJUNz`)

For the endpoint to parse it correctly, it should be send with a different key accordingly to its type, respectively:
- `uri`, (`{"jsonrpc": "2.0", "id": 1234, "method": "metadata.track", "params": {"uri": "spotify:track:4XBOUjNwPXBn4cNprjJUNz"}}`)
- `gid`, (`{"jsonrpc": "2.0", "id": 1234, "method": "metadata.track", "params": {"gid": "a3048891d6e5410891802b89f24fb209"}}`)
- `base62`, (`{"jsonrpc": "2.0", "id": 1234, "method": "metadata.track", "params": {"base62": "4XBOUjNwPXBn4cNprjJUNz"}}`)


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

### API client
To make the debugging process easier, a very simple client has been created. You can find it in the `api-client` module. It requires the `api` module to be running. To connect use `ws://localhost:24879`.
              
