# Grok Boss

A private activity panel for the owner of Grok Games. It is a separate site, not part of the public hub, and it is not linked from the launcher.

- Firebase Hosting: https://grok-boss.web.app/
- GitHub Pages: https://jamesgregory5-svg.github.io/grok-boss/

It uses the same Firebase project and data as the hub (`grok-games-hub`). Only an admin account can read other users’ activity. Firestore rules live in the `grok-games` repo and are admin-only for this data.

Sign in with the Grok Games username `james` (create that account on the hub first, using the site password to register). Account passwords are handled by Firebase Authentication and are never shown or stored in this panel, in Firestore, or in this repo.

The panel lists each user, their last time on the site (`lastSeen`, updated on every hub page load), games they opened, and pasted YouTube links. The owner can Block or Unblock a user. The **All chats** tab lists every Messages conversation (newest first, 50 at a time) and opens any chat read-only; the owner cannot post, edit, or delete messages from here. Admin access is granted only to the owner account UID in Firestore rules; the username james is reserved so nobody else can claim it.

To change the owner password, open https://grok-boss.web.app/set-password/ (or https://jamesgregory5-svg.github.io/grok-boss/set-password/).
