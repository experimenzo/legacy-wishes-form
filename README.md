# Legacy wishes form

A white-label template that lets someone who leaves a gift to a national effective giving organisation, through a will, life insurance, a pension, or a donor-advised fund, record how they would like the gift used.

**Beta.** This is a demo for testing. The wishes form saves and sends nothing. Only the private feedback box at the bottom of the page sends what you write.

Live page: https://experimenzo.github.io/legacy-wishes-form/

## Languages

English is the original. All other languages are rough, machine-assisted translations that native speakers are checking. Spot a wrong word, an unnatural phrase, a tone that feels off, or a legal mistake? Use the private feedback box on the page, comment on the LinkedIn post, or send a pull request.

### How to suggest a translation fix

1. Fork this repo and open `index.html`.
2. Search for your language's block, for example `T["it"] = {` for Italian. Each block is one long line of `"key": "text"` pairs.
3. Change only the text after each colon. Keep the keys, the quote marks, and any `{org}`, `{contact}`, `{customise}`, `{n}` tokens and `<strong>`/`<p>` tags as they are.
4. Open the page in your browser, switch to your language, and check that it still loads.
5. Open a pull request saying which language you changed and whether it is your first language.

## For organisations adapting it

- Everything is in `index.html`: no build step, no libraries, no tracking, no cookies.
- Text lives in one dictionary per language (`T.en`, `T.fr`, ...). Words in [brackets] are placeholders each organisation fills in. `{org}` and `{contact}` are filled in from the `org` and `contact` entries.
- Lines marked "to be checked per country" depend on local law. A local lawyer or the organisation must check them.

## Credits

Built by Effective Legacy. The structure is inspired by Mieux Donner's legacy preferences form (https://mieuxdonner.org/legacy/preferences/). The wording is our own.

This is general information, not legal or tax advice.
