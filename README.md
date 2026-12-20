# Stackville — legal pages

Public policy pages for the [Stackville](https://play.google.com/) mobile game,
served by GitHub Pages at:

- https://munroo.github.io/stackville-legal/privacy.html
- https://munroo.github.io/stackville-legal/terms.html
- https://munroo.github.io/stackville-legal/copyright.html
- https://munroo.github.io/stackville-legal/delete-account.html (the account deletion URL in Play Console)

Kept in its own repository so the game repo can stay private while these
stay publicly reachable — Google Play requires the privacy policy to be
available without a login and without geo-restriction.

## Rules for editing

- The privacy policy must always describe what the shipped app actually does.
  Its master copy is `PRIVACY.md` in the game repository; update both, and the
  Play Console Data safety form, in the same change.
- Update the "Last updated" date whenever the wording changes.
- The URL entered in Play Console must match `PRIVACY_POLICY_URL` in the game's
  `src/ui/hud.ts`.

Plain HTML and one stylesheet — no build step, no fonts, no scripts, so the
pages load anywhere.
