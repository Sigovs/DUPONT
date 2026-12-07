# duPont REGISTRY Select: pages in this package

25 November 2026, About replaced 7 December 2026. 16 pages, every one in dark and light, desktop and phone. Open `site/` from any static server (see HANDOFF.md).

**Cloned** means the page was copied from the live duPont REGISTRY page: same text word for word, same sections in the same order, same form fields. Only the header, the footer, the "Visit a showroom" block and the Select visual design are ours.

## Approved design (client's Figma, approved 25 November 2026)

| Page | File |
|---|---|
| Home | `index.html` |
| Inventory | `inventory.html` |
| Vehicle | `car.html?id=…` |

## Cloned from duPont REGISTRY

| Page | File | Cloned from |
|---|---|---|
| Sell Your Car | `sell.html` | dupontregistry.com/sell |
| Sell form | `sell-form.html` | dupontregistry.com/sell-form |
| Insurance (menu: Services › Insure) | `insurance.html` | dupontregistry.com/insurance |
| Insurance quote | `insurance-quote.html` | dupontregistry.com/insurance/get-quote |
| Protect (menu: Services › Protect) | `protect.html` | dupontregistry.com/protect |
| Protect quote | `protect-quote.html` | dupontregistry.com/protect/get-quote |
| Ship (menu: Services › Ship) | `ship.html` | dupontregistry.com/ship |
| Ship quote | `ship-quote.html` | dupontregistry.com/ship/get-quote |
| Finance & Lease | `finance.html` | dupontregistry.com/finance |
| Contact | `contact.html` | dupontregistry.com/contact |

## Added by us

| Page | File | What it is |
|---|---|---|
| Paint Protection (menu: Services › Paint Protection) | `paint-protection.html` | Not on dupontregistry.com. Paint Protection is in the navigation of the client's Figma design, so we built the page. Text taken from West Coast Exotic Cars' paint protection film site (podiumprotectionfilm.com); photos from the McLaren 765LT listing. We added four short headings because that page has almost none. |
| Service (menu: Services › Service) | `service.html` | Not on dupontregistry.com. Service is in the navigation and footer of the client's Figma design, so we built the page. Text, service lists by make and the appointment form taken from West Coast Exotic Cars' service page (westcoastexoticcars.com/services); photos from our own SoCal showroom and the McLaren 765LT listing; the six close-ups in the make cards (wheel, headlight, rear wing, headlight, Spirit of Ecstasy, side vent) are cropped from listing photos on dupontregistry.com. |
| About (footer: About) | `about.html` | Replaced 7 December 2026. Text, team, phone numbers, e-mails, photos and reviews from West Coast Exotic Cars' about page (westcoastexoticcars.com/about), word for word, laid out in the Select design. The Reviews and Instagram blocks are the same components as on Home. The previous About (cloned from dupontregistry.com/about) is kept as `about_v2.html`, linked from nowhere. |

## Menu items that link out

| Menu item | Goes to |
|---|---|
| Events | dupontregistrygroup.com/events |
| News | news.dupontregistry.com |
| Locations › Southern California, Naples, Miami | Inventory filtered by that showroom (`inventory.html?showroom=…`) |

## Not in this package

Privacy Policy and Terms and Conditions (footer only).

## Notes for development

- Each form has its first step only. The later steps run on duPont REGISTRY systems and connect there (HANDOFF.md, "Not part of this handoff").
- "Most Popular Cars" on Finance shows the six cars listed on duPont REGISTRY on 25 November 2026. Make and model lists in the Sell and Ship forms are in `data/models.json` (131 makes). Both come from live feeds in production.
- Screenshots of every page are in `reference/`.
