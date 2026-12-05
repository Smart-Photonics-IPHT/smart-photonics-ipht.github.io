# Maintaining the Smart Photonics website

This file tells an AI assistant how to update this website. Read it fully before changing anything.

The site presents the Smart Photonics research group (Leibniz-IPHT and Friedrich Schiller University Jena, head: Prof. Dr. Mario Chemnitz). It is live at https://smart-photonics-ipht.github.io, and morphotonics.de forwards to it. The usual update is small: a news item, a new publication, a change in the team. The person asking is typically the group head, who supplies a text (often a LinkedIn post, sometimes in German) and a picture, and expects the finished change, not a draft to assemble.

## How the site is built

Plain static files, written by hand. There is no build step, no framework and no template engine, and none should be added.

| File | Content |
|---|---|
| `index.html` | Home: headline, four research areas, the three newest news items, contact |
| `news.html` | All news items, newest first |
| `research.html` | Research topics and three "Selected work" pieces |
| `publications.html` | Live metrics, journal articles and preprints, book chapters, patents |
| `team.html` | Group head, doctoral researchers, collaborations |
| `impressum.html`, `privacy.html` | Legal pages |
| `style.css` | The one stylesheet for all pages |
| `images/` | All pictures |

The header, menu and footer are repeated in every HTML file. A change to any of them has to be made in all seven files. The menu order is Home, News, Research, Publications, Team, and the current page's link carries `aria-current="page"`.

Hosting is GitHub Pages from the `main` branch of `Smart-Photonics-IPHT/smart-photonics-ipht.github.io`. Whatever is pushed to `main` is public within a minute or two.

## Voice and content rules

- The site is about the group, not about the group head personally. Write as "we" and "the group". Personal career news belongs here only when it concerns the group, such as a fellowship that funds its work.
- The site is in English. Translate German source texts, including quotes.
- Rewrite social media posts into plain news prose: no emojis, no hashtags, no direct address to a person, no exclamation marks. Keep every fact and every name, and keep acknowledgements of funders and helpers.
- State only what the source says. If a date, a name or a detail is missing, ask for it, or leave it out and say so in your reply. Do not fill gaps with plausible guesses.
- Dates are written `MM/YYYY`, followed by the place: `07/2026 · Jena`.
- Sources often contain shortened links (`lnkd.in/...`). Resolve them and link to the real target, preferably the DOI (`https://doi.org/...`) or the arXiv abstract page. For a paper, take title, authors, journal, volume and date from the publisher's or Crossref's record, not from the post. Where the post and the publisher's record disagree on a name, the publisher's record wins.
- Write names exactly as the source gives them, including diacritics.

## Adding a news item

A news item goes in two places.

1. `news.html`: insert the full article inside `<div class="news-list">` at the position its date demands. The list is strictly newest first.
2. `index.html`: the home page shows exactly the three newest items, each with its picture and first paragraph only. If the new item is among the three newest, insert it in the right position and remove the one that drops out. Otherwise leave the home page alone.

Markup of one item:

```html
<article class="news-item"><p class="date">07/2026 · Jena</p><h3>Headline in sentence case</h3><div class="news-figs full"><img src="images/news-short-name.jpg" alt="What the picture shows" width="1400" height="787" loading="lazy"></div><p class="credit">Caption or credit, if there is one. © Name</p><p>First paragraph: what happened, who, where. It must stand alone, because the home page shows only this one.</p><p>Further paragraphs.</p></article>
```

Picture container classes:

- `news-figs full`: one landscape picture or graphic, shown uncropped. The default.
- `news-figs tall`: one portrait picture, shown uncropped at reduced width. Add `wide` for a nearly square one.
- `news-figs n2`: two pictures side by side, cropped to equal height.

The `<p class="credit">` line is only for a caption or credit and is omitted otherwise. An item without a picture simply has no `news-figs` block.

Headlines say what happened, in at most about ten words. Three paragraphs are usually enough.

## Pictures

- Convert every picture to JPEG (photos, renderings) or PNG (line drawings with flat colour), at most 1400 px on the long side, and keep it under about 350 kB. Name it by content in lower case with hyphens: `news-frozen-fiber.jpg`.
- Set `width` and `height` on the `<img>` to the real pixel size of the saved file.
- Write alternative text that describes what is visible. Do not name people in it unless the source says who is who.
- If the source gives a credit or copyright line, show it in `<p class="credit">`. If a picture has no known credit, say so in your reply.
- Pictures showing identifiable people need their consent before publication. Remind the requester whenever a new picture shows people. Figures taken from published papers are subject to the journal's licence; mention that too.
- When a picture is no longer used on any page, delete the file.

## Adding a publication

In `publications.html`, the first `<ol class="pubs">` holds journal articles and preprints, newest year first. Add the new entry at the top of its year, in this form:

```html
<li>Lastname, F.; Lastname, F. M.; Chemnitz, M. Title in Title Case. Journal Name 2026, 13 (7), 1415. <a href="https://doi.org/10.1364/OPTICA.600056">doi:10.1364/OPTICA.600056</a></li>
```

For a preprint, write `arXiv Preprint 2026,` followed by a link to `https://arxiv.org/abs/<id>` with the text `arXiv:<id>`. When a preprint is published in a journal, replace the preprint entry; do not list the work twice. Older entries use a different citation style inherited from the previous site; leave them as they are.

Then update the line `Output to date: … journal articles, … conference proceedings, … preprints, … patents and … book chapter.` in the Metrics section. Ask for the current numbers if you cannot derive them.

Book chapters and patents have their own lists further down the page. Conference contributions are deliberately not listed.

The four metric tiles (h-index, citations, indexed works, i10-index) are fetched by the script at the bottom of the page from the OpenAlex API for author `A5065421892`, each time the page is opened. The numbers written in the HTML are only the fallback for a failed request. Do not replace this with hand-entered numbers. The figures differ from Google Scholar's; that is expected.

A notable new paper usually also deserves a news item, and sometimes a place in "Selected work" on `research.html`. Suggest it, but do not add either without being asked.

## Team and collaborations

In `team.html`, each doctoral researcher is one card, in alphabetical order by family name:

```html
<div class="person"><h3>Full Name</h3><p class="role">Doctoral researcher</p><p>Background, e.g. Photonics specialist</p><p class="focus"><span>Focus</span> Topic in the group</p></div>
```

Cards show background and focus, not individual projects. Only doctoral researchers are listed; students, guests and staff are not. Collaborations are two plain lists of institutions, national and international, without names of people.

## Selected work

`research.html` shows three pieces under "Selected work", each an `<article>` with a line naming journal and year, a title, a figure, two short paragraphs and links to the papers. Keep the number small. Replace a piece when asked; do not let the list grow.

## Design

Colours, fonts and spacing are defined once in `style.css`, with a light and a dark colour scheme that follows the visitor's system setting. All text is sans-serif. Reuse the existing classes; add new CSS only when no existing class fits, and check both colour schemes and a narrow phone width when you do.

## Checking and publishing

1. Preview locally: run `python3 -m http.server 8123` in this folder and open `http://localhost:8123`. Browsers cache the stylesheet aggressively, so reload without cache after changing `style.css`.
2. Look at every page you changed, at phone width and at desktop width. Confirm new pictures load and are not cropped unintentionally, and that every new link opens the intended target.
3. Commit with a short message that says what changed. The repository is configured to use a GitHub noreply address as commit email; do not change that, because commits are public.
4. Pushing publishes. Push only when the requester has seen the result or has asked for it to go online. If you have no GitHub credentials, tell the requester to click "Push origin" in GitHub Desktop.
5. After the push, open the live site and confirm the change is there.

## Things to leave alone

- No custom domain is configured on GitHub, on purpose: morphotonics.de forwards to the github.io address at the domain provider. Do not add a `CNAME` file or set a custom domain in the repository settings.
- The file `.nojekyll` must stay; it makes GitHub serve the files as they are.
- The email address is written as `mario[dot]chemnitz[at]leibniz-ipht.de` throughout, to keep it away from address harvesters. Keep that form.
- The site sets no cookies and uses no analytics, fonts or scripts from other servers. The only outside request is the OpenAlex call on the Publications page, and `privacy.html` describes exactly that. If a change would make visitors' browsers contact any other service (an embedded video, a map, a web font, a badge), say so first and update `privacy.html` in the same change.
- `impressum.html` and `privacy.html` are legal texts. Change them only on request.
- This folder is synced by Nextcloud, and Git's internal data is stored outside it (the `.git` entry here is a pointer file). Do not replace it with a normal `.git` directory.
