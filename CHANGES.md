# Voin.Studio v5

Drop these files into the repo root, replacing what is there. Every HTML page, site.css and site.js changed.

## What is new
- Menu: one ink pill at the top with the logo and name. It grows into a small panel with the page links while the page behind it blurs. Scrolling down tucks the name away and leaves the mark; scrolling up brings it back.
- Page changes: the pill swells until it covers the screen, the mark waits in the middle and gathers itself once, and on the next page the cover shrinks back into the pill with the logo landing in place.
- First visit: the same cover, with the mark dividing and the name sliding out before both fly up into the pill.
- Home page, rebuilt:
  1. Hero. Full screen, no rounded frame. "Brand & Web Design Studio" as large as the screen allows, beside the dot portrait (still, with the clip playing now and then). Where dots land on a letter they turn cream.
  2. Mission. "Hi, I'm NinjaVoin. I make stuff." The last word rolls through websites, brands and logos as you scroll, and the statement lights up word by word.
  3. What I make. Three stacking cards (Websites, Branding, Logos), each with a live illustration. A card opens into a sheet with the full story.
  4. Stuff I made. The five projects as a list that links to their pages.
  5. Say hi. A closing panel, then the footer.
- Works without motion for visitors who turn it off, and the menu stays usable without scripts.

## Copy to check
The text in the three sheets (what you get, how it goes) and the mission statement are drafts written for you. Edit them in index.html.

## Files
- Still used: hero-still.jpg, hero-loop.mp4, lenis.min.js, the fonts and icons.
- Delete from the repo if present: gsap.min.js, hero-portrait.jpg, hero-portrait-blink.jpg.

## Cache
site.css and site.js are cached forever by vercel.json. This build uses `?v=5`. When you change either file, bump the number in every HTML file. Images are kept for a day, so if you replace hero-still.jpg or hero-loop.mp4, bump the `?v=4` after their names in index.html.
