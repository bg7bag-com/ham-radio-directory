# Ham Radio Directory

This is an open project on GitHub, run by BG7BAG. An open directory of amateur radio clubs, associations, rescue and emergency communications organisations, personal sites, ham media, manufacturers, and digital mode communities, maintained openly so it does not go stale the way earlier lists did.

## Why this directory exists

Two earlier lists on GitHub did this job well, and neither is maintained as a club directory any more: [kyleterry/awesome-radio](https://github.com/kyleterry/awesome-radio) (2014, ham section only national association links) and [mcaserta/awesome-amateur-radio](https://github.com/mcaserta/awesome-amateur-radio) (organisations only, no club-level contacts). This directory carries that job on. The full story is on bg7bag.com: [Carrying On Two Good Lists That Stopped](https://bg7bag.com/carrying-on-two-good-lists/).

The same data is published as a searchable directory on bg7bag.com: https://bg7bag.com/ham-links/

## What is listed

Official homepages only. This directory does **not** publish email addresses.

Each entry has: a permanent entry number (`id`, displayed as #0001), name, category (club, personal, media, manufacturer, association, rescue and emergency communications, or digital mode community), country, official website, language, and the month it was last verified.

## How to add, correct, or remove an entry

Email is the fastest way, and no GitHub account is needed. Just send the club or site name and its official website to contact@bg7bag.com, and we will do the rest: check that the site is live and that it is the club or site's own official website, then add it.

You can also suggest a club with [this short form](https://docs.google.com/forms/d/e/1FAIpQLSfL4oMVycg5MSAW-CTKWEuv91BNxy99uddMYjEhoDFpYFMSuA/viewform) — it asks for the name, the official website, and a contact email so we can verify the suggestion with you. That email is never published.

You can also open an issue on GitHub with the same information. Pull requests are not accepted; please open an issue instead.

A suggestion does not list the entry automatically: every suggestion is checked by hand first.

Any club, site, or outlet can ask to be corrected or removed at any time, by email or on GitHub, and we will do so promptly.

## Rules

- Official websites only. No email addresses, no personal contact details.
- Every entry is added only with the club or site's permission, and only after we have checked it by hand. We do not copy entries from other lists, and we do not add entries by scraping.
- Permission usually comes as a reply to our email, but email is not the only way: it can also come through a submission, the site's own contact form, or a GitHub issue. In every case, no permission means no listing.
- Every entry is verified before it is listed, and the verified month is shown. A site that does not reply to a verification request is not listed.
- This directory is a listing, not an endorsement.


## Data

- `clubs.json` — the directory data, one object per entry.
- Fields: `id`, `name`, `category`, `country`, `region`, `website`, `contact_page`, `language`, `verified` (YYYY-MM), `source`, `listed` (YYYY-MM-DD or null), and, where a story about the entry has been published, `story` (the story's URL on bg7bag.com).
- `id` is a permanent integer assigned in true listing order and displayed as #0001. A new listing takes max(`id`)+1 over all rows. Ids never change and are never reused: a removed entry stays in the file with `"status": "removed"`, keeping its number, and is not shown in the directory.

## License

MIT. See LICENSE.
