The `api` module provides provides an easy-to-use API to control the player in its basic functionalities and interact directly with the Spotify protocol through Hermes (`hm://`). ATM, three different "namespaces" are available, they are also meant to be used as prefixes:
- `metadata`, to request the metadata associated with songs, albums, episodes and more
- `player`, to control the player (play, pause, next, ...)
- `mercury`, to send requests to Hermes directly

## Metadata

All metadata endpoints start with `metadata.`, the suffixes available are:
- ``
- ``
