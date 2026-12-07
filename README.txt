DAVID PUZZLR - SITE (3 pages + favicon)
=======================================
index.html         cover "Choose your realm" (rebuilt - see below)
share_index.html   Share site  (APK links now point to your new release)
emperor.html       Emperor portal
favicon.svg / favicon.ico / favicon-16.png / favicon-32.png / favicon-48.png / apple-touch-icon.png / icon-192.png / icon-512.png

UPLOAD: put ALL these files in the root of the GitHub repo (xolanixila52-ship-it/david-share-index), keep the names exactly.
Then Settings -> Pages -> deploy from the main branch (root).

APK LINK (both places in share_index.html, APK_URL and APP_INSTALL_BASE):
https://github.com/xolanixila52-ship-it/david-share-index/releases/download/v.1.0.0/david_puzzlr_dave-connected.apk
The release must exist with exactly that tag (v.1.0.0) and file name, and the repo must be public, or the download gives a 404.

COVER PAGE LOGIC
- Share links like  yoursite/?tier=starter-1234  are forwarded straight to share_index.html with the code kept.
- EMPEROR IS LOCKED BY A REAL CHECK: the account saved on the device (puzzlr_share_code) is read from Firebase
  (david-connection users/<code>); it unlocks only if stagesComplete AND emperorCode exist = all 50 medals.
  Anyone else sees the locked card (click shakes it, ENTER hidden, HIDE EMPEROR disabled, default cannot be set to it).
  Offline: it unlocks only if THIS same account was verified before. The portal still asks for the Emperor Code.
- HIDE SHARE / HIDE EMPEROR / SET DEFAULT / SHOW ALL work and are remembered on the device. A default opens that page
  automatically after 1.3 s with a STAY HERE button. Add ?home=1 to the address to always see the cover.

EMPEROR PAGE: its share messages now build links from whatever domain it is hosted on (no hard-coded daviduniverse.world).
