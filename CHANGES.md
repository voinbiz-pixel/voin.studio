# v6

- Intro: the name now grows from dots into letters next to the mark (the old evolving animation), instead of wiping in.
- Edge glow sits under the menu, the menu blur, the card sheets and the page transition. It also stays on over the hero now, softer.
- "What I make" cards hold about one and a half screens each before the next one arrives.
- Hero portrait is larger on desktop and on phones.
- "I make ___": three example slots per word (stuff, websites, brands, logos). To fill one, put an `<img>` inside its `<figure class="ex-s ...">` in index.html; the image covers the slot.
- Icons: favicon.svg follows light and dark mode; favicon-light-32.png / favicon-dark-32.png for browsers that need PNG; Apple home screen icons at 180, 167, 152, 120; separate maskable icons for Android. apple-touch-icon-dark.png is included, but iOS only lets a site set one home screen icon.
- Phone headline is measured again after the bold font loads, with a small safety margin, so the last letter no longer touches the edge.
- Removed the small labels above project titles and inside the card sheets, and the line under "What I make."
- Branding and Logos cards are tighter and larger on phones.
- Phones: the portrait is large enough that the hair runs up behind the headline, so the letters turn white over it as on desktop. The name and title line moved to the bottom of the hero.
- Say hi: a round spinning "Start a project" stamp and the email written large.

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
