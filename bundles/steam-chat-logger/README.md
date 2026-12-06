# steam-chat-logger

Stores Steam friend chats in PostgreSQL; Steam itself keeps about 14 days.
[steam_chat_logger](https://git.sublimity.de/cronekorkn/steam_chat_logger) is the application.

## No Steam login on the node

- The node holds no Steam session. A login of its own, by QR code with hourly token renewal, ran from
  2026-10-25 until Steam locked the account as possibly hijacked.
- The chats come from `steam-chat-export.user.js` in the Steam web chat (`https://steamcommunity.com/chat/`)
  of a browser that is logged in to Steam anyway: once a day it reads them over the web chat's own connection
  and posts them to `https://<steam-chat-viewer hostname>/import`.
- Steam hands the browser no web API token any more (since 2026-12), so the script depends on the web chat's
  internal code; a Steam update can break it.
- `steam-chat-logger.service` runs `receiver.py`, which stores an export and fetches names, avatars and
  images from Steam's public urls.
- Do not bring back a timer or a login on the node without the maintainer asking for it.

## Setting up a browser

- Install the userscript from the application repo in Tampermonkey or Violentmonkey.
- Set the import token through the userscript menu. It is `steam-chat-logger/import_token` in the node's
  metadata; read it yourself, an agent must not print it.

## Monitoring

- `steam chat import` turns critical when `/var/lib/steam_chat_logger/last_import` is older than 4 days:
  no web chat tab was open, the browser was logged out of Steam, lost its token, or Steam changed the web chat.

## Cross-bundle

- The `/import` location lives in the vhost of `steam-chat-viewer`, which reads
  `steam-chat-logger/import_port`.
- `steam-chat-viewer` declares the database too, so it works on a node without this bundle.
