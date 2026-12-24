# 2027 Explorer

Michael's 2027 as a file-explorer-style tree. One big **2027** root card;
tap a card and its children pop out on connector lines, tap again to
collapse. Branches nest as deep as you want.

Top level: **Coming Up** (automatic), School, Writing, Faith, Music,
Work and Money, People.

**Coming Up** gathers every dated, not-done card from every branch and
sorts soonest first, so nobody has to remember which month a deadline
lives in. Past dates hide by default; tick "Show past dates in Coming Up"
to see them.

## Editing

- Tap a card to expand or collapse it.
- **+** adds a card inside that card. **Pencil** edits title, note, date,
  and done state, or deletes the card.
- Search filters the tree. Expand all / Collapse all do what they say.
- **Reset to seed** restores the original cards.

## Where edits save

Edits save in your browser's `localStorage` on that device only.
Phone edits and computer edits do not sync, and clearing site data
resets the cards to the seed. The seeded cards in `index.html` are the
shared starting point for every visitor.

## Hosting

Static single file, no build step, no external assets. Hosted with
GitHub Pages from the `main` branch root. To use a custom domain later:
buy the domain, add it under repo Settings > Pages > Custom domain,
then point DNS at GitHub Pages (CNAME to `mikeylikey07.github.io` for a
subdomain, or the GitHub Pages A records for an apex domain) and enable
Enforce HTTPS once the certificate issues.
