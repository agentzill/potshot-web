# potshot-web

The Potshot player. It plays the track the recommendation engine picked, by streaming it from SoundCloud. It does not choose the music.

Public name: [potshot.music](https://potshot.music). This is where the listener plays music.

Sibling repository: [potshot-engine](https://github.com/agentzill/potshot-engine), the engine at [potshot.ai](https://potshot.ai).

Status: design. This repository has no application code yet.

## Job

- Connect the listener's SoundCloud account and pull that account's playlists.
- Send those track URLs to potshot.ai. Do not send the SoundCloud access token.
- Load the returned URL in a SoundCloud widget.
- When the track ends, or the listener skips, ask for the next pick.

## It does not

- Rank, filter, or replace the pick.
- Call a recommendation model.
- Decide which playlist track plays.
- Host or download the audio.
- Sign the listener out of SoundCloud itself. Disconnecting Potshot revokes this app's tokens only.

## Planned parts

Nothing here is built yet. These are the parts the repository is reserved for.

- **soundcloud.** Account login and playlist pull. This is the first hurdle, and it is separate from the player.
- **client.** The only code that talks to potshot.ai. It sends track URLs, never the SoundCloud token.
- **session.** Holds the current pick. Asks for the next one when playback finishes or the listener skips.
- **player.** A SoundCloud widget. It loads the URL it is given. It does not use the login token, and it does not search SoundCloud.

## First hurdle

Playback and the recommendation model both wait on this.

1. Register a SoundCloud app. As of 2026 that requires an Artist Pro subscription on the account that creates the app. Without a client id, there is no login flow.
2. Send the listener through SoundCloud's authorization-code login and bring them back to potshot.music.
3. With that listener's grant, pull their playlists, then the tracks inside those playlists.
4. Pass those track URLs to potshot.ai.
5. The engine returns one URL. The widget plays it.

A successful login does not start playback. The widget does not pull playlists.

The SoundCloud and engine calls are specified in [docs/integrations.md](docs/integrations.md).

## Still open

- Which of the connected account's playlists are in the pool, and whether likes are included.
- The exact redirect path on potshot.music. It must be registered on the SoundCloud app and must match the authorization request.
- Whether the listener can skip or like, or only hear the next pick. The contract reserves the signal either way.
- Language, framework, and hosting.
- Buying potshot.music, including .music identity verification.
