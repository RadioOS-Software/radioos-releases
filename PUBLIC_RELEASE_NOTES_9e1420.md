# RadioOS v6.108.9e1420 — What's new in your version

## Installing

- **Linux:** `cd ~/Downloads && unzip RadioOS-6.108.9e1420-linux.zip -d radiostation && bash radiostation/INSTALL.sh`
- **Windows 11:** run `RadioOS-6.108.9e1420-windows.msi`.
- **macOS:** `sudo installer -pkg RadioOS-6.108.9e1420-macos.pkg -target /` (unsigned: allow in Privacy & Security if installing from Finder).

**Is there anything to do?** Yes — after updating, open **Configure (5) tab → Settings → System → Third-party Providers** and complete the new **Rights & Compliance** declaration (music rights basis and broadcast licence basis) before pressing **ON AIR**. Choose **Own / royalty-free / speech-only** if you do not play licensed music, and **Online only** if you do not transmit on FM/DAB. FM/DAB outputs stay muted until a licensed FM/DAB basis and the relevant regulator confirmation are recorded.

## New in this release

- **Find & Buy Music.** The Library button is now **🛒 Find & Buy**. Search the iTunes Store for **tracks or albums**, listen to 30-second previews, and open Apple's page for a track or album purchase (Apple handles payment and delivery). Every result also carries outbound search links to **Amazon**, **Bandcamp**, **Beatport**, **Traxsource** and **Juno Download**, plus a strip of radio promotion and music supply portals — **Promo Only, DMDS, I Like Music, Music House and Play MPE** — for use with your own accounts. RadioOS only links out and never handles payment or downloads.
- **Rights & Compliance declaration.** Stations confirm their music rights basis (Licensed music or Own/royalty-free/speech-only) and broadcast licence basis (FM/DAB licensed or Online only) in Third-party Providers. The declaration records the operator, date and terms version; ON AIR stays locked until it is complete, and FM/DAB outputs stay muted until a licensed broadcast basis is recorded. RadioOS records your declaration and does not verify or grant licences.
- **Country-aware music rights & broadcast licence confirmations.** The Third-party Providers panel now lists the relevant organisations for your country (for the United Kingdom: PRS for Music, PPL and Ofcom) with clear acceptance wording, alongside the existing provider terms and key fields.
- **Provider list focused on what you can use.** Partner-only catalogue and download services are not included in your edition, so Third-party Providers only lists services your station can actually enable and configure.
- **BBC news access clarified.** Customer stations keep **BBC News/Sport RSS feeds** (after accepting the BBC terms and confirming your own permission) and can **manually upload and edit a news bulletin supplied by your local BBC station under the BBC/CMA agreement**. Automated BBC programme importing is not included.
- **Legacy panels restored to Settings.** **Push Notifications** (Settings → On Air), **MIDI Controller** (Settings → System) and **API Keys** (Settings → Access). API keys now support Automation/Studio scope and Go Live; MIDI mappings are loaded when the panel opens; Push Notifications opens the sender dialog.
- **Clearer manuals.** Every manual now has a **How to Find Anything** section with numbered stage navigation and full paths such as **Configure (5) tab → Settings → On Air → Visual Radio**, and the screenshots for Find & Buy, Settings and navigation have been refreshed.

## Earlier in this series

- **e1419** — Visual Radio browser overlay, trigger events and webhooks.
- **e1418** — third-party providers opt-in with your own keys; complete shop checkout with Stripe/PayPal, delivery, VAT, stock, discounts and refunds.
- **e1417** — trials run their full signed term; licence terms updated to v1.1.
- **e1416** — top-of-hour preload/pre-arm fix.
- **e1415** — station advertising VAT configurable per station.
