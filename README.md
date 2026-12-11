# Ham Radio Directory

[![Nightly checks](https://github.com/bg7bag-com/ham-radio-directory/actions/workflows/nightly-checks.yml/badge.svg)](https://github.com/bg7bag-com/ham-radio-directory/actions/workflows/nightly-checks.yml)

This is an open project on GitHub, run by BG7BAG. An open directory of amateur radio clubs, associations, rescue and emergency communications organisations, personal sites, ham media, and manufacturers, maintained openly so it does not go stale the way earlier lists did.

## Why this directory exists

An earlier list on GitHub did this job well — [kyleterry/awesome-radio](https://github.com/kyleterry/awesome-radio) (2014, ham section only national association links) — and it stopped being maintained in 2019. This directory carries that job on. The full story is on bg7bag.com: [Carrying On a Good List That Stopped](https://bg7bag.com/carrying-on-a-good-list-that-stopped/).

The same data is published as a searchable directory on bg7bag.com: https://bg7bag.com/ham-links/

## What is listed

Official homepages only. This directory does **not** publish email addresses.

Each entry has: name, category (club, personal, media, manufacturer, association, or rescue and emergency communications), country, official website, language, and the month it was last verified.

## How to add, correct, or remove an entry

Email is the fastest way, and no GitHub account is needed. Just send the club or site name and its official website to contact@bg7bag.com, and we will do the rest: check that the site is live and that it is the club or site's own official website, then add it.

You can also suggest a club with [this short form](https://docs.google.com/forms/d/e/1FAIpQLSfL4oMVycg5MSAW-CTKWEuv91BNxy99uddMYjEhoDFpYFMSuA/viewform) — it asks for the name, the official website, and a contact email so we can verify the suggestion with you. That email is never published.

You can also open an issue on GitHub with the same information.

A suggestion does not list the entry automatically: every suggestion is checked by hand first.

Any club, site, or outlet can ask to be corrected or removed at any time, by email or on GitHub, and we will do so promptly.

## Rules

- Official websites only. No email addresses, no personal contact details.
- Every entry is added only with the club or site's permission, and only after we have checked it by hand. We do not copy entries from other lists, and we do not add entries by scraping.
- Permission usually comes as a reply to our email, but email is not the only way: it can also come through a submission, the site's own contact form, or a GitHub issue. In every case, no permission means no listing.
- Every entry is verified before it is listed, and the verified month is shown. A site that does not reply to a verification request is not listed.
- This directory is a listing, not an endorsement.

## Where this directory is going

This directory is still being collected and organised, and the number of entries is still growing. That is why it lives on bg7bag.com for now, and why an independent domain for it has not been decided yet.

The plan is that, when the directory is large enough, it will move out of bg7bag.com to its own dedicated domain for this ham radio directory. If you have a suggestion for a good domain name for this directory, we would welcome it — please email contact@bg7bag.com or open an issue on GitHub. When the move happens, the current address will redirect, so links to this directory will not break.

## Data dictionary

`clubs.json` — the directory data, one object per entry.

| Field | Meaning |
|---|---|
| `name` | Organisation name as it calls itself |
| `category` | `club`, `association`, `digital`, `media`, `manufacturer`, or `personal` |
| `country` | Country, or `International` for borderless projects |
| `region` | State/province/county where known, else `null` |
| `website` | The organisation's own official homepage |
| `contact_page` | Public contact page URL where known, else `null`. Email addresses are never published |
| `language` | Main language of the website |
| `verified` | Month (`YYYY-MM`) the entry was last verified by hand |
| `source` | How consent arrived, e.g. `email` or form submission |
| `repo` | Code repository URL, only where verified against the project's own repository |
| `licence` | Main licence of that code, as stated by the project. Unstated licences are left out, never guessed |
| `hardware` | Published open hardware design, where plainly present |

Open-source fields (`repo`, `licence`, `hardware`) are filled only from
verified facts, at listing time or while researching the club's interview
invitation. An empty field is a true answer: nothing is guessed to make the
dataset look complete. Licences are per-repository in reality; `licence`
records the main one and the repository link is the authority.

Every listed website is checked on the 15th of each month; only a 404
counts as dead. Results: https://bg7bag.com/ham-links-status/
Changes to the dataset are recorded in `CHANGELOG.md`. When verification
finds an error, it is corrected immediately and an errata post on
bg7bag.com says what was wrong, what changed, and how it was found.

## Interviews and stories

Every listed club receives an interview invitation. Researching each
invitation re-verifies the entry and fills the open-source fields, so the
invitation is the audit. Stories are published at https://bg7bag.com/blog/
under Site News & Directory Stories, each approved by the club first.

## Maintenance and succession

Maintained by BG7BAG, one person, since 2026. If the maintainer can no
longer continue, the dataset remains here under the MIT licence for anyone
to carry on — that is the point of publishing it openly.

## License

MIT. See LICENSE.
