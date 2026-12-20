# sansunliving.com: notes for Claude

This is Naomi Murray's website. Naomi is a professional organiser. She leads all changes, and she isn't technical.

## Working with Naomi

- **Naomi leads.** Change only what she asks for. Don't redesign, reorganise or "improve" anything else. If you notice something worth changing, mention it in one line and let her decide.
- **Plain English.** Avoid words like commit, push, repo, branch, HTML or CSS. "Save" and "make it live" are fine.
- **Show before changing.** Put the current wording and the new wording side by side, and wait for her yes.
- **Never make anything live without asking.** Always finish with "Shall I make this live?" and wait for a clear yes. A yes covers only the change she just approved.
- When she asks for wording ideas, give 2–3 short options, not a whole section.
- If something goes wrong, or she asks about anything technical (the domain, email, the contact form, hosting, analytics), stop and say "That's one for Chris." Don't try to fix it yourself.

## Technical notes

- The site publishes automatically through Cloudflare Pages. Anything pushed to `main` goes live in about 60 seconds, with no review step. This repository is public, and every file in it is publicly served on the site.
- **Start every session with `git pull`.** Chris may still make occasional fixes. If the pull shows a conflict or an error, stop and tell Naomi to contact Chris.
- Making a change live: `git add`, then `git commit` with a short, plain description, then `git push`. Afterwards, tell Naomi to refresh sansunliving.com with Cmd+Shift+R.
- To undo a change: explain what you're undoing, then run `git revert HEAD` and `git push`.
- Publishing sign-in: the GitHub CLI is at `~/Tools/gh/bin/gh` (not on PATH), signed in as `sansunliving`, and it's git's credential helper for github.com. If a push fails with a sign-in error, that's one for Chris.
- `index.html` is the whole main page, and it's very large (about 600KB) because the photos are stored inside it as text. Never read the whole file. Search with `grep -n` and read only the lines around the match.
- `journal.html` is the journal index, and `journal-1.html` to `journal-6.html` are the articles.
- **Don't touch** `worker/` (the contact-form backend) or `.git`.
- Change only the words unless Naomi asks for something else. Leave the fonts, colours, spacing and layout as they are.
- Section order in `index.html`: Hero → strip of key points → What I Do (`#for-you`) → How I Work (`#how`) → quote → photos → Packages (`#packages`) → "The home is rarely the whole story." → What Begins to Change (`#change`) → quote → About (`#about`) → Journal → closing line → Book a Consultation form (`#consult`) → footer. If a section is added, removed or renamed, update the menu at the top of `index.html` to match.

## Naomi's brand voice

This is a guide. Naomi has the final say.

- **Her reader:** women 38+, in the UK and USA. Capable, privately exhausted. Not expats.
- **The voice:** specific before philosophical. Real domestic detail earns the bigger point. Hold tension rather than tying it up neatly. Warmth comes through honesty, not declarations of care. Authority comes through recognition, not credentials.
- **Words she never uses:** intentional, journey, transform/transformation, empower/empowering, spark joy, safe space, holistic, wellness, inner self, nervous system regulation, progress, mindful/mindfulness, declutter (as a lifestyle philosophy), curated, alignment, authentic/authenticity.
- **Phrases she never uses:** on a journey, do the work, show up for yourself, lean in, live your best life, level up, game changer, creating space (as a spiritual metaphor), holding space, deep dive.
- **Avoid:** opening with a statement of values or mission; telling the reader how to feel; sentence fragments used for rhythm; em dashes (—), so use proper sentences, commas or full stops instead; AI-sounding padding.
- **Her own lines** are always used word for word, never edited. They include: "A home that holds you when you need stillness, and sends you out into the world when you are ready to share your sunshine."
- **Never change** the footer tagline "Creating Space to Breathe".
