# Bella's Touch Hair Salon: concept redesign

**This is a concept, not the official Bella's Touch Salon website.** It was made by Studio44 Cape Town to show the salon how its site could look and work. The official site is https://bellastouchsalon.co.za/.

## What it is
A single phone-first static page (`index.html`), with no build step.

## Where the content comes from
Everything is taken from the salon's own public sources, checked on 15 December 2026:
- **Copy, contact details, socials, refer-a-friend offer and client reviews:** the salon's current website.
- **Services and team:** the salon's Setmore booking page.
- **Opening hours:** the salon's Google listing (Mon to Fri 9 to 5, Sat 8:30 to 5:30). Setmore shows Sat 9 to 5, so the salon should confirm. Every Book button deep-links to that service or stylist on Setmore.
- **Google rating (4.6 from 126 reviews):** the salon's Google listing, shown with the date it was checked. It is not put in the page's structured data, because Google does not allow self-published review markup.
- **Photos:** the salon's own photos, loaded from its current website (lazy-loaded). A real build would host compressed copies.
- **Logo:** redrawn as an inline SVG from the salon's own logo (sage profile, green hair curves, script wordmark). Colours come from the logo and the salon's sage green walls.

No testimonials, figures, awards or clients were invented.

## Placeholders and open points
- **Prices and durations are estimates**, shown in yellow as "Est. from R…" and "About …". The salon does not publish its prices, so these are based on top natural hair salons in Cape Town and Sandton (Fresha and Booksy listings, checked 15 December 2026). The salon would replace them with its own list.
- **Saturday hours:** Google says 8:30 AM to 5:30 PM, Setmore says 9 AM to 5 PM. The page uses Google's.
- **WhatsApp** uses https://wa.me/27842567397, the number on the salon's Contact page and booking page.
- The old Twitter link was left out.

## Fixes over the current site
1. The email link on the current Contact page goes to a leftover template address; here every mailto goes to info@bellastouchsalon.co.za.
2. A Book / WhatsApp / Call bar sits at the bottom of every phone screen.
3. Services match the booking page, each with its own Book link.
4. Google rating, address, hours and a map are on the home page.
5. Gallery albums link straight to booking that style.
6. Title and description mention natural hair in Observatory, Cape Town, with LocalBusiness (HairSalon) structured data.

## Not for search engines
The page carries `<meta name="robots" content="noindex, nofollow">` and `robots.txt` disallows all crawling, so the concept never competes with the salon's real site.
