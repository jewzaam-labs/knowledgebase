# Discord Bot REST API Facts

Taken from Discord's official developer documentation and direct tests.

## Sending messages

- `POST /channels/{id}/messages`
- Header `Authorization: Bot <token>`.
- A `User-Agent` of the form `DiscordBot (<url>, <version>)` is required.
- `content` is at most 2000 characters.
- `allowed_mentions` controls which mentions ping.
- 429 responses carry `retry_after`.

## Reactions

`PUT` / `DELETE /channels/{id}/messages/{id}/reactions/{emoji}/@me`, with the
emoji URL-encoded.

## Permission bits

| Permission | Bit |
|---|---|
| ADD_REACTIONS | `1<<6` |
| VIEW_CHANNEL | `1<<10` |
| SEND_MESSAGES | `1<<11` |
| EMBED_LINKS | `1<<14` |
| ATTACH_FILES | `1<<15` |
| READ_MESSAGE_HISTORY | `1<<16` |
| MANAGE_THREADS | `1<<34` |
| CREATE_PUBLIC_THREADS | `1<<35` |
| SEND_MESSAGES_IN_THREADS | `1<<38` |
| SEND_POLLS | `1<<49` |

The set above (bits 6, 10, 11, 14, 15, 16, 34, 35, 38, 49) sums to
`563276371053632` for the invite URL `permissions` value.

Source: developer docs, Topics > Permissions.

## Bot invite URL

```text
https://discord.com/oauth2/authorize?client_id=<id>&scope=bot&permissions=<int>
```

## Intents

Reading message text needs the Message Content privileged intent. Whether it
is enabled shows in the application flags from `GET /applications/@me`:
`GATEWAY_MESSAGE_CONTENT` (`1<<18`) or `GATEWAY_MESSAGE_CONTENT_LIMITED`
(`1<<19`).

## Polls

Up to 10 answers; question up to 300 characters; answer text up to 55
characters; multi-select supported.

## Voice messages

Voice messages arrive as ogg/opus attachments. Converting to 16 kHz mono WAV
with ffmpeg prepares them for whisper.cpp:

```bash
ffmpeg -i voice.ogg -ar 16000 -ac 1 voice.wav
```

Per the Message resource and Uploading Files reference:

- Flag `IS_VOICE_MESSAGE` is `1<<13`. A voice message has exactly one audio
  attachment and no text content, and cannot be edited.
- The attachment needs `duration_secs` and `waveform` (base64, at most 256
  samples) and an `audio/*` Content-Type.
- Clients upload 1-channel, 48 kHz, 32 kbps Opus in OGG (about 4 KB/s).

## Upload size limits

- Per-file default is 20 MiB; higher with Nitro or a server Boost tier.
  Interactions expose `attachment_size_limit`.
- Maximum request size is 25 MiB.
- Discord support FAQ: the free-user upload limit is 20 MB since August 2026
  (was 10 MB), Nitro Basic 50 MB, Nitro up to 1 GB; size is checked before
  compression.
