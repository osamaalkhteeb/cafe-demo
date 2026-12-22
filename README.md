# Cafe demo (Arabic, right-to-left)

A one-page website for a made-up cafe, built as a sample for small local shops. Plain HTML, CSS and JavaScript, with GSAP (self-hosted) for the scroll animations. No framework, no build step, no third-party requests.

**Live demo:** https://osamaalkhteeb.github.io/cafe-demo/

## What it has
- Right-to-left Arabic layout, light and dark mode
- Animated intro, a scroll-driven espresso section with steam, and scroll reveals
- Menu with category filter
- "Open now" badge worked out from the shop's hours (Jordan time)
- WhatsApp order and table-booking buttons with a prefilled message
- Hours, address and map link
- Works on phones; respects reduced-motion settings

## Making it for a real shop
Everything the owner changes is in the `SHOP` block at the top of the script in `index.html` (WhatsApp number, hours, messages). Menu items are plain HTML. Photos in `assets/` are stand-ins (see `assets/CREDITS.md`); the shop's own photos replace them under the same file names.

The name, prices, address and phone number in this demo are placeholders, not a real business.
