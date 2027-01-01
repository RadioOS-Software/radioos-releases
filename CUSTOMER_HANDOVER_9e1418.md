# RadioOS v6.108.9e1418 — What's new in your version

## Installing

- **Linux:** `cd ~/Downloads && unzip RadioOS-6.108.9e1418-linux.zip -d radiostation && bash radiostation/INSTALL.sh`
- **Windows 11:** run `RadioOS-6.108.9e1418-windows.msi`.
- **macOS:** `sudo installer -pkg RadioOS-6.108.9e1418-macos.pkg -target /` (unsigned: allow in Privacy & Security if installing from Finder).

**Is there anything to do?** No for an existing station with its providers already accepted.
On a customer build, open **Settings → System → Third-party Providers** to accept each provider's
terms and add your own keys/contacts; open the Website CMS **Shop** tab and add your own
Stripe/PayPal keys and delivery/returns details before taking orders.

## New in this release

- **Third-party providers are opt-in and auditable.** A new Third-party Providers screen records
  which operator accepted each provider's terms, when, and stores your station's own keys or
  contact email (never shown back in the browser). Show Prep/news, lyrics, metadata/artwork,
  maps, social, cloud voices, rights-dependent services and partner catalogues all respect it.
  OpenStreetMap is never the default map background in customer builds, and MusicBrainz/Discogs
  requests identify your station rather than the vendor.
- **Complete shop checkout.** Sell merchandise on your website with **Stripe Checkout** (cards,
  Apple Pay and Google Pay via your Stripe account) and/or **PayPal**. Configure flat-rate,
  weight-based or collection delivery, countries you ship to, free P&P for Listener Club members,
  station-inherited VAT, stock rules, discount codes (percent/fixed/free P&P, expiry, use limits,
  public/hidden), order emails/SMTP, returns/legal/contact details and data retention. The CMS
  adds **Discounts** and **Orders** tabs with order statuses and full/partial refunds (via Stripe
  or recorded manually), plus webhook URL, test product and test email helpers.
- **You stay the merchant:** your station supplies and is responsible for its own provider
  accounts, keys, licences and customer terms; RadioOS does not ship vendor payment keys or act
  as the seller.

## Earlier in this series

- **e1417** — trials run their full signed term; licence terms updated to v1.1.
- **e1416** — top-of-hour preload/pre-arm fix.
- **e1415** — station advertising VAT configurable per station; operator Sales VAT in licence
  admin (0% or rate).
