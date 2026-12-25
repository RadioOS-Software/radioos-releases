# RadioOS v6.108.9e1376 — What's new in your version

## Installing

- **Linux:** `cd ~/Downloads && unzip RadioOS-6.108.9e1376-linux.zip -d radiostation && bash radiostation/INSTALL.sh`
- **Windows 11:** run `RadioOS-6.108.9e1376-windows.msi`.
- **macOS:** `sudo installer -pkg RadioOS-6.108.9e1376-macos.pkg -target /` (unsigned: allow in Privacy & Security if installing from Finder).

**Is there anything to do?** No. Deploy and carry on.

## New in this release

- **Top-of-hour timing fix:** when a jingle ends a few seconds before the pinned news bulletin, the silence-filler track now starts straight away instead of waiting for the safety-net timer — removing the short 1–3 second gap that could be heard at the top of the hour. Also fixed an edge case where a stale jingle at the hard-time boundary could make the engine churn and delay the news bulletin by several seconds; the bulletin now fires on time. No settings, schedules or library items need changing.
- **Countdown timers fixed:** the countdowns in the four player cards and the Now Playing bar now track each other and run all the way down to 0:00 at the real end of the audio (including the fade/crossfade and trimmed endings), instead of stopping a few seconds early when the player clears. They stay aligned with the audio you hear through the Monitor.
- **Broadcast Log — Chart year:** Customise → Show on rows now offers **Chart year**, showing a song's chart/original release year when one is set (songs without one show no chip). Your log column choices now also follow your login across browsers and machines.
- **Traffic Manager — Ad Builder & Copy Coach:** the advert editor now guides you to a stronger radio ad — fill in a short brief and draft a script with the station's AI model (or built-in template), with live checks for the hook, single offer, clear call to action, word budget (15s/30s/60s at ~2.5 words/sec), pacing and CAP reminders.
- **Studio improvements:** "Synthesise from script" now adds the generated voice straight to a Voice lane; one-click **Duck under voice** lowers a music bed automatically under the voice; **Trim silence** tidies the start/end of recorded or supplied audio.
- **Avails — Network view:** show spare advertising capacity across all stations with a network total, ready for house or partner network campaigns.
- **New name — RadioOS Displays:** the studio display product is now called **RadioOS Displays** (previously SmartSign). Existing display URLs and licences keep working; the manual is now at Docs → RadioOS Displays, and old `/docs/smartsign/` links redirect there.
- **RadioOS Displays — editor improvements and screen safety:** every tile is now available in the library, including a new **Station & Ops** group (listener count, competition entries, request counter, phone caller, studio temperature, multi-zone clock, traffic and travel, log items remaining, silence detector). Added Undo/Redo, duplicate tile, arrow-key nudging/resizing, touch-screen drag and resize, an unsaved-changes warning when switching displays, automatic grid clamping, and a subtle on-screen status pill if the station feed becomes stale or the display loses connection.
- **RadioOS Displays — playlists, media uploads and fleet controls:** displays can now hold a playlist of pages with individual dwell times and daypart schedules (Pages bar above the canvas, Page settings for name/time/weekdays). Image and Video tiles can upload files straight into the built-in media library and reuse them across displays. The Display manager shows each screen's resolution, version, current page and last-seen time and has a remote **↻ Reload** button. Display screens also cache an offline shell so a brief network drop shows a reconnecting status instead of a browser error.
- **RadioOS Displays — visual templates and full styling:** RadioOS Displays now ships with a proper visual design system — nine curated themes (glass, neon, aurora, editorial, classic gold and more), ten visual templates you can load in one click, and live per-display style controls for background effects, card style, display/body fonts, accent and surface colours, corner radius, opacity, blur, border, shadow, glow, grid, scanlines, vignette and film grain. Styles save with the display/layout and push to screens, and the editor canvas previews the same look.
- **Invoices — your station branding and editable terms:** invoice PDFs now carry your station logo, accent colour, company registration/VAT numbers and contact details, plus your payment terms, optional bank details and footer. Brand Studio includes a section-by-section **Terms & conditions** editor preloaded with a standard radio-advertising set you can adapt to your station (used on invoice PDFs and airtime contracts), and manual invoices let you choose which station's branding to use. Download any AR invoice directly from the invoice list or view with the **📄 PDF** button.
- **Presenter Remote and reporter links fixed:** Next track, On/off air, cart buttons and **Stop all** now hit the real playout controls — Stop all also stops beds and cart channels. Failed actions show a message instead of failing silently, the session survives closing the installed app, and **Voice Tracks → Remote Link → 📱 Devices** now lists every reporter phone and lets you revoke one.
- **Studio and scheduler reliability:** Scheduler's Media Editor is brought into line with Playout (all end types including Stop, unsaved-changes warning, station selection and split jingles) and its edits save correctly. Log Snippets and Live AutoHook beds now insert/play for real. Listener app push notifications are fixed; the Mobile App menu item is hidden when no listener address is configured.
- **Your data is kept across updates:** AI TTS learned pronunciations, cloned voices and Voice Studio recordings are now kept outside the replaced program files and survive updates; pronunciations can be removed from the Voice Studio panel. Website newsletter sending and unsubscribe links work again. The shop checkout and PayPal setup are clearly marked unavailable until implemented. All manuals, including the native macOS install guide, are up to date.
- Otherwise this is a release-pipeline and packaging maintenance build. Existing settings, library, schedules and licence remain unchanged.

## Earlier in this series

- **9e1375** — Remote Support no-display warning, pre-authorised access tick boxes, larger Hardware Monitor gauges, and built-in one-off/permanent Remote Support.
- **9e1371** — Buy, renew and manage licence links in the app; clear VAT pricing; Network station-count pricing 3–10; invoice/payment history.
- **9e1370** — Shorter download names: `RadioOS-<version>-<platform>` with no beta tag on consumer downloads.
- **9e1369** — Licence terms now name RadioOS Group trading as RadioOS with the Cheddar address.

## Nothing to re-enter

Your settings, library, schedules and licence key are untouched by this update.
