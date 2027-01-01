# RadioOS v6.108.9e1419 — What's new in your version

## Installing

- **Linux:** `cd ~/Downloads && unzip RadioOS-6.108.9e1419-linux.zip -d radiostation && bash radiostation/INSTALL.sh`
- **Windows 11:** run `RadioOS-6.108.9e1419-windows.msi`.
- **macOS:** `sudo installer -pkg RadioOS-6.108.9e1419-macos.pkg -target /` (unsigned: allow in Privacy & Security if installing from Finder).

**Is there anything to do?** No. Deploy and carry on.

## New in this release

- **Visual Radio overlay.** Settings → On Air → Visual Radio gives you an authenticated browser-source URL for OBS or vMix. Add it as a browser source / web input to show a transparent overlay with your station branding, artwork, now playing, next up, presenter/show, ON AIR, LIVE, MIC and the studio clock. Add `?layout=full` for a full-frame panel, `?layout=bug` for a minimal station bug, and `?bg=dark` for a dark background.
- **Trigger events and webhooks.** Visual Radio emits named events as the station changes state — `on_air` / `off_air`, `mic_open` / `mic_closed`, `show_start` / `show_end` / `show_change`, `item_change`, `music_start`, `jingle_start`, `voice_start`, `advert_start` / `advert_end`, `news_start` / `news_end` and `hard_time`. Use the JSON state URL, the Server-Sent Events stream, or configure an optional webhook URL in the panel with the events you need. A test button verifies the webhook and secret.
- **Token rotation.** Copy the overlay/state/events URLs from the Visual Radio panel; regenerate the token there if it is shared too widely. RadioOS remains the automation data source — cameras, switching and streaming stay in OBS, vMix or your visual-radio software.

## Earlier in this series

- **e1418** — third-party providers opt-in with your own keys; complete shop checkout with Stripe/PayPal, delivery, VAT, stock, discounts and refunds.
- **e1417** — trials run their full signed term; licence terms updated to v1.1.
- **e1416** — top-of-hour preload/pre-arm fix.
- **e1415** — station advertising VAT configurable per station.
