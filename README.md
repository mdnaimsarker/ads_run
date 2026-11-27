Ad Raja — News, Stories & Entertainment
A single-file, ad-focused content website built for fast ad-network income.
Pure HTML + CSS + JavaScript in one file — no build step, no server, no database.
File: index.html (~133 KB, everything included)

What's inside
115 full posts in English (international style) across News, Stories,
  Entertainment, Sports and Technology — dated from today back ~4.5 months so
  the site looks established, not brand new.
Social proof on every post: Like / Love / Haha / Wow reaction counts,
  comment & share counts, and large view numbers (older posts show higher views).
Ad slots everywhere:
Popup on page load + a second popup after 30 seconds
Sticky top banner and sticky bottom banner
An ad box after every 3 posts in the feed
4 ad slots inside every article
Popup auto-close timers (so visitors are not trapped):
1st popup closes itself after 8 seconds
2nd popup closes itself after 15 seconds
A live countdown is shown on each popup; banner close (✕) buttons have a
    5-second timer
Mobile-first design, also works on desktop.
Until real ad codes are pasted in, all slots show demo ads.

How to add your real ad codes (PopAds / AdSense / Monetag)
Open index.html in any text editor.
Search for this line:
   AD CODE — PASTE HERE
Paste your network's code between the two marker lines:
   PASTE CODE BELOW THIS LINE  ↓↓↓
   ... your PopAds / AdSense / Monetag code here ...
   PASTE CODE ABOVE THIS LINE  ↑↑↑
Save the file and re-upload it. Done — real ads replace the demo ads.
PopAds is popunder code (goes in the <head>), AdSense and Monetag codes
also go in the same marked head section. In-page banner slots are marked in
the body with ad-slot comments if you want extra banner units.

How to deploy (free, Cloudflare Pages)
Go to dash.cloudflare.com → Workers & Pages
   → Create → Pages → Upload assets.
Name the project (e.g. ad-raja) and upload index.html.
Click Deploy — you get a live link like ad-raja.pages.dev.
(Optional) Attach your own domain/subdomain under Custom domains in the
   same project. In Cloudflare DNS this is just a CNAME to the Pages address.
Use that live link when adding the site in PopAds (Websites → New Website).
   After PopAds approves it, paste their code as described above and re-upload.
Netlify Drop or any static host works the same way — it is one static file.

How to edit content
All posts live inside index.html as a JavaScript data list — search for
  POSTS to find them. Each post has: title, category, date, image, excerpt,
  body text, views, reactions, comments and shares.
Change the numbers (views/reactions) or text of any post and re-upload.

Notes
Ad income depends on real visitors. Do not use bots, auto-refresh or
  self-clicking — ad networks detect it, ban the account and hold the balance.
PopAds payout reference: daily withdrawals from $5 (PayPal / Bitcoin),
  USDT (TRC-20) available at a higher minimum; Payoneer minimum is $20.
Keep one backup copy of index.html before pasting new ad codes.
