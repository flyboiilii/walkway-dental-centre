# Walkway Wellness Dentistry - unofficial website preview

A bilingual preview site for Walkway Wellness Dentistry, Sharjah, Al Mamsha by Alef, Muwaileh Commercial, United Arab Emirates. English at `/`, Arabic at `/ar`. Made for the clinic's review only. Not the clinic's official site, and not indexed.

Every page carries `noindex, nofollow, nocache` and a visible bilingual line saying it is an unofficial preview made for the clinic's review and not the clinic's official site. The footer credits the page to Hady Ashraf.

## Facts and sources (checked 17 December 2026)

| Fact on the site | Value used | Source |
| --- | --- | --- |
| Clinic name | Walkway Wellness Dentistry | The clinic's public Google listing |
| Area | Sharjah, Al Mamsha by Alef, Muwaileh Commercial, United Arab Emirates | Google listing |
| Address | Al Mamsha by Alef, SW3, Muwaileh Commercial, Sharjah. | Google listing address field |
| Phone | +971 6 715 0524 | Google listing |
| WhatsApp | +971 58 517 0524 (wa.me/971585170524) | Opening wa.me on this number shows no WhatsApp Business name, only the bare number (checked 17 December 2026). The number is the mobile the clinic links from its own Instagram, so the button ships, but the number is unconfirmed. |
| Google rating | 5.0 from 451 reviews | Google listing, read 17 December 2026 |
| Opening hours | Saturday to Thursday 10:00 to 21:00, closed Friday | Google listing hours panel, read 17 December 2026 |
| Treatments | The treatment strip on the page is the clinic's own wellness-dentistry wording, carried over from the earlier build. | As recorded |
| Photographs | Listing photographs only | The photographs on the page are the clinic's own photographs from its public Google listing, captioned on the page as exactly that. |
| Review quote | One review, Arabic as written plus our English translation | Hayder Alawsy, 5 stars, 7 months before 17 December 2026. Arabic as written on the listing, with our English translation labelled as ours. |
| Review topics | clear explanations 25, kind staff 24, clean clinic 14, calming atmosphere 11 | The grouped topics on the clinic's Google reviews panel, read in the English listing on 17 December 2026. Only the topics shown on the panel are used; the labels are the listing's own. |
| Owner posts | None on the listing | The listing's place panel carries no owner posts, updates or offers section (checked 17 December 2026). |
| Arabic numerals | Arabic-Indic throughout, unbreakable | Every Arabic-Indic numeral run is wrapped in a span with class nw at render, and a build gate fails if any bare run survives in the body. Phone numbers, plus codes and unit numbers stay in Latin digits. |

## Deliberately left out

- No price, no warranty, no certification, no doctor invented. Nothing on the page claims a result.
- No stock photography, no illustration captioned as the clinic.
- No before/after pairs presented as this clinic's cases. The pairs on the page are generated illustrations and are captioned as illustrations.

## What changed in this upgrade

- The Google listing is named "Walkway Dental Centre"; the page uses "Walkway Wellness Dentistry", the name on the clinic's own signage in its listing photographs. Worth confirming with the clinic which name it wants.
- Typography brought to the current template and the font files re-pointed inside this repository instead of the earlier build's folder.
- One review added in the patient's own Arabic with our English translation marked as ours.
- Arabic route: Arabic disclaimer first, hours ranges no longer broken by bidi, one numeral system for the rating row, letter-spacing removed from Arabic text, and the hours summary under the rating enlarged on phones.

## Build

Single-page static export of the `drahmedelhoshy` dental template (Next.js, `output: "export"`), served from this repository on GitHub Pages with `basePath` set to `/walkway-dental-centre`. Typography follows the current template: Hanken Grotesk for Latin body, IBM Plex Sans Arabic for Arabic body, Amiri for Arabic display, Instrument Serif for Latin display. Fonts are self-hosted in `fonts/`.
