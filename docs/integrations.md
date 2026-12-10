# Integrations

potshot-web has two integrations. They do not share credentials.

1. SoundCloud, for login, playlists, and playback.
2. potshot-engine, for the next-track decision.

The SoundCloud access token stays in this repository. [potshot-engine](https://github.com/agentzill/potshot-engine) never sees it.

## 1. SoundCloud app

Nothing else in this document works until an app is registered.

| | |
| --- | --- |
| Where | [soundcloud.com/you/apps](https://soundcloud.com/you/apps), or the SoundCloud API CLI |
| Gate | Artist Pro on the account that registers the app |
| Result | `client_id` and `client_secret` |
| Docs | [Get an API key](https://developers.soundcloud.com/docs/api/register-app) |

The client secret stays on the server side of potshot.music. SoundCloud treats API clients as confidential, so the secret is required for the token exchange. It is never sent to the browser and never sent to potshot.ai.

The redirect URI is registered on that app. The authorization request must use the same URI, character for character. The path on potshot.music is not frozen yet.

## 2. Account login

This is the listener connecting their own SoundCloud account. An app-only token cannot do this.

| | |
| --- | --- |
| Protocol | OAuth 2.1 authorization code, with PKCE |
| Authorize | `https://secure.soundcloud.com/authorize` |
| Token | `https://secure.soundcloud.com/oauth/token` |
| API base | `https://api.soundcloud.com` |
| Header | `Authorization: OAuth ACCESS_TOKEN` |
| Docs | [API guide](https://developers.soundcloud.com/docs/api/guide) |

The browser goes to the authorize URL with `client_id`, the registered `redirect_uri`, `response_type=code`, a PKCE `code_challenge` using `S256`, and a `state` nonce. SoundCloud sends the listener back with a `code`. The server exchanges that code, with the `code_verifier` and the client secret, for `access_token` and `refresh_token`.

Access tokens last about an hour. Refresh tokens are single-use. Refresh with `grant_type=refresh_token` at the same token URL, and store the new refresh token.

Client credentials are the wrong grant. That flow has no user, so it cannot read `/me` or the listener's playlists. It is not part of this design.

### Disconnect

Potshot must let the listener disconnect. That call is `POST https://api.soundcloud.com/disconnect` with the listener's token. It revokes this app's tokens and returns 204.

Do not call `POST /sign-out` for disconnect. That ends the listener's SoundCloud session and can sign them out of soundcloud.com.

## 3. Playlists

After login, this repository reads the account and turns playlists into the allowed set.

| Call | Purpose |
| --- | --- |
| `GET /me` | Confirm whose account connected. |
| `GET /me/playlists?linked_partitioning=true` | List that account's playlists. Follow `next_href` until it is absent. Pages default to 50 items and cap at 200. |
| `GET /playlists/{id}` | Read the tracks inside one playlist. |

Each track kept for the engine needs a SoundCloud permalink URL. A track with no URL cannot be sent. Title and artist are sent when SoundCloud provides them.

Which playlists count, and whether likes count, is still open. Until that is decided, the design reads playlists only, not likes.

## 4. Playback

Playback is a second SoundCloud surface. It does not use the OAuth token.

The player embeds the [SoundCloud HTML5 widget](https://developers.soundcloud.com/docs/api/html5-widget) and gives it the `soundcloudUrl` from the engine's pick. The widget plays SoundCloud's stream. This app does not download the file and does not use `stream_url`.

Login does not start the widget. The widget does not pull playlists. When the widget reports that the track finished, the session asks the engine for the next pick and includes signal `played`.

## 5. potshot-engine

| | |
| --- | --- |
| Who | this repository only |
| To | potshot.ai |
| Call | `POST /v1/next` |

```json
{
  "sessionId": "string",
  "tracks": [
    {
      "soundcloudUrl": "https://soundcloud.com/artist/track",
      "title": "optional",
      "artist": "optional"
    }
  ],
  "lastTrackUrl": "https://soundcloud.com/artist/previous",
  "signal": "played"
}
```

| Field | Required | Rule |
| --- | --- | --- |
| `sessionId` | yes | One listening stretch. |
| `tracks` | yes | Permalinks from the playlist pull. This is the only set the engine may pick from. |
| `lastTrackUrl` | no | Omit on the first pick. |
| `signal` | no | `played`, `skipped`, or `liked`. Omit on the first pick. |

The response is one pick:

```json
{
  "decisionId": "string",
  "track": {
    "soundcloudUrl": "https://soundcloud.com/artist/track",
    "title": "string",
    "artist": "string"
  }
}
```

The player loads `track.soundcloudUrl` in the widget and does not choose a different one. If that URL was not in `tracks`, the response is invalid and the widget does not start.

The same shape is specified in potshot-engine's [docs/integrations.md](https://github.com/agentzill/potshot-engine/blob/main/docs/integrations.md).
