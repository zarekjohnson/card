# Zarek's card: card.zarekjohnson.com

## What's in this folder
* index.html: the card page
* zarek.jpg, og.jpg, favicon.png, qr.png: images (og.jpg is the preview that shows when the link is texted)
* zarek.vcf: the contact file the "Save my contact" button downloads
* CNAME: tells GitHub Pages to answer on card.zarekjohnson.com

## Put it live (one time, about 15 minutes)
1. On github.com, create a new public repository named `card`.
2. Click "uploading an existing file" and drag in every file from this folder. Commit.
3. In the repo, open Settings, then Pages. Under "Build and deployment" pick "Deploy from a branch", branch `main`, folder `/ (root)`. Save.
4. Still in Pages, put `card.zarekjohnson.com` in Custom domain and save.
5. Where you bought zarekjohnson.com, add a DNS record:
   * Type: CNAME
   * Host / Name: card
   * Value / Points to: YOURGITHUBUSERNAME.github.io
6. When GitHub shows the domain as verified, tick "Enforce HTTPS". The certificate can take a little while to show up.

Using a different address? Change it in three places: the CNAME file, the two og: lines at the top of index.html, and the "My card" line in zarek.vcf.

## The personal link
Add the person's first name, and what they told you they want:

card.zarekjohnson.com/?n=Kahn&w=Waterfront+lots+in+Treasure+Island

* n = first name. The page opens with "Kahn, good talking with you."
* w = what they want, with + between words. The page shows "Keeping an eye out for you: ..."
* Leave both off for a general link (Facebook bio, email signature, cards at events).

## Pretyped texts
The card fills in the text message for the buyer:
* Text button: "Hi Zarek, it's Mike. Here is what I am buying: ..." using n and w from the link.
* Stuck on sign up? Text me: "Hi Zarek, it's Mike. I got stuck setting up my investor access. Can you help?"
Without a name the message starts "Hi Zarek."

## Opened inside Facebook, Messenger or Instagram
Those apps open links in their own browser. When the card detects one, it shows a short note above the access button asking the buyer to open the card in Safari or Chrome first, so the email verification link brings them back to the same form.

## The deal feed (On the board)
The feed reads `deals.json`. Public teaser fields only: area, type, beds and baths, how it sells. Never a price, address, photo, packet, ARV or rehab number:

    {"ref":"B12","type":"Fix and flip","area":"Northeast St. Pete","beds":3,"baths":2,"sells":"First come, first serve","hook":"One or two lines worth asking about.","expires":"2026-12-31"}

* ref: the short code the buyer texts you about.
* type: a type with lot, land or teardown in it shows the lot image. Everything else shows the house.
* beds, baths: leave out for lots.
* sells: "First come, first serve" or "Showing".
* hook: no prices. A hook with a $ in it is hidden.
* expires: optional backup. The deal hides itself after this date.
* The daily Salesforce check keeps this file current. A deal stays only while it is under Available Properties with Approve Release checked.
* Which Salesforce deal each ref belongs to lives in `feed-map.json`, kept on this computer only and never published.
* An empty list `[]` shows "Text me what you buy" instead.
