# DDES-DTE website

This is the source for the website of the Data-Driven Engineering and Sciences PhD programme at the University of Bristol. It is built with [Hugo](https://gohugo.io) using local templates in `layouts/`.

- [Where everything is](#where-everything-is)
- [Preview your changes](#preview-your-changes)
- [Add a news post](#add-a-news-post)
- [Add or edit a biography](#add-or-edit-a-biography)
- [Using an AI assistant](#using-an-ai-assistant)
- [Publishing](#publishing)

## Where everything is

Text lives in `content/`, images in `static/img/`. You rarely need to touch anything else.

```
content/
├── _index.md               Home page introduction
├── programme.md            Pages in the main menu
├── research.md
├── people.md               Directors, plus the list of cohorts
├── admissions.md
└── posts/
    ├── _index.md           The News page
    ├── news/               News posts: YYYY-MM-DD-short-title.md
    ├── admissions/         Past admissions calls (listed on the Admissions page)
    └── bios/
        ├── 2025/           Student biographies, one folder per cohort:
        └── 2026/           first-last.md

static/img/
├── news/                   Images used in news posts
├── people/                 Portraits: first-last.jpg
└── site/                   Logo and photos used by the page layouts

archetypes/                 Templates used by `hugo new` (news.md, bio.md)
layouts/                    Page templates (HTML)
static/css/site.css         Styles
```

The folders only organise the files. Every post is published at `/posts/<file name>/`, so moving a post between folders doesn't change its address. Renaming the file does.

## Preview your changes

Install Hugo (on macOS, `brew install hugo`), then run this from the repository folder:

```sh
hugo server
```

Open the address it prints. The page reloads every time you save a file. Before you publish, check that `hugo` on its own finishes without errors.

## Add a news post

1. Create the file from the template. Name it with the date and a short title in lower case, joined by hyphens:

   ```sh
   hugo new content --kind news posts/news/2027-01-15-short-title.md
   ```

   You can also copy an existing post in `content/posts/news/` and replace its text.

2. Fill in the front matter (the block between the `+++` lines):

   ```toml
   +++
   title = 'Modelling Week takes on air taxis and virtual wards'
   date = 2026-12-20
   author = 'DDES DTE'
   description = 'One or two sentences summarising the post.'
   +++
   ```

   | Field | What it does |
   | --- | --- |
   | `title` | Headline. Use sentence case: capitalise only the first word and names. |
   | `date` | Publication date, `YYYY-MM-DD`. Posts dated in the future are hidden until that day. |
   | `author` | Shown under the headline. Use `'DDES DTE'` for posts from the programme. |
   | `description` | Shown by search engines and in link previews. |

3. Write the post in [Markdown](https://www.markdownguide.org/basic-syntax/). Start with a short opening paragraph, then the line `<!--more-->`. Only the text above that line appears as the summary. Use `##` for section headings.

4. To add an image, put it in `static/img/news/` and refer to it from the post with a path starting `/img/`:

   ```
   {{< figure class="article-photo" src="/img/news/your-image.jpg" alt="What the image shows" >}}
   ```

   Always describe the image in `alt`. Keep files under about 500 KB: export photos at 1600 px wide as `.webp` or `.jpg`.

5. To link to another page on the site, use `relref` with the file's path inside `content/`. A broken link then stops the build, so you notice it straight away:

   ```
   [Modelling Week]({{< relref "/posts/news/2026-12-20-modelling-week" >}})
   [the 2026 cohort]({{< relref "/people#cohort-2026" >}})
   ```

   External links are written as usual: `[BBC News](https://www.bbc.co.uk/news)`.

The post appears automatically on the News page and in the "Latest news" list on the home page.

## Add or edit a biography

Each student has one file: `content/posts/bios/<cohort>/<first-last>.md`, where `<cohort>` is the year you started. For example, `content/posts/bios/2026/iker-caballero-bragagnini.md`.

**To edit your bio**, open your file and change the text below the second `+++`. Write in the first person, in two to four short paragraphs: your research interests, your background and what you worked on before. You can update the front matter too:

```toml
+++
title = 'Biography: Iker Caballero Bragagnini'
date = 2025-09-25
author = 'Iker Caballero Bragagnini'
photo = 'img/people/iker-caballero-bragagnini.jpg'
photoCropTop = 8
website = 'https://ikercb2000.github.io/'
linkedin = 'https://www.linkedin.com/in/iker-ca-br'
type = 'profile'
cohort = 2026
description = 'Uncertainty quantification and sequential decision-making in multi-agent systems.'
+++
```

| Field | What it does |
| --- | --- |
| `author` | Your name as it should appear. |
| `description` | One line on your research, shown on your card on the People page. |
| `photo` | Optional. A portrait in `static/img/people/`, named `first-last.jpg`, about 400 × 500 px (4:5). |
| `photoCropTop` | Optional. Crops this percentage off the top of the photo, if your face sits too low. |
| `website`, `linkedin`, `scholar`, `university`, `research` | Optional links, shown as icons beside your photo. Delete any you don't use. |
| `type`, `cohort` | Leave as they are. They place your bio in the right cohort. |

Don't rename your file: its name is part of your bio's address.

**To add a new student**, create the file from the template inside the right cohort folder:

```sh
hugo new content --kind bio posts/bios/2026/first-last.md
```

It fills in the name, date and cohort from the path. Check the name's capitalisation and accents, and remove the `#` from any optional field you use. The bio appears on the People page automatically.

**For a new cohort**, create its folder (for example `content/posts/bios/2027/`) and add a section for it at the top of the student list in `content/people.md`:

```
### Cohort 3 · September 2027 {#cohort-2027}

{{< students 2027 >}}
```

## Using an AI assistant

An AI coding assistant opened in this repository, such as Claude Code, can do these steps for you. Paste in the text, give the paths to any images, and use a short prompt like these:

> Add a news post following the README. Title: "…". Date: 2027-01-15. Author: "…". Image: ~/Downloads/photo.jpg (alt text: "…"). Text below. Don't change the wording, then run `hugo` to check it builds.
>
> [paste the text]

> Update my biography, content/posts/bios/2026/first-last.md, following the README. Replace the text with the version below and set my LinkedIn to … Keep the front matter format, then run `hugo` to check it builds.
>
> [paste the text]

> Add a biography for a new student in the 2026 cohort following the README. Name: … Research line: "…". Photo: ~/Downloads/portrait.jpg. Text below. Then run `hugo` to check it builds.
>
> [paste the text]

Review what it changed with `hugo server` before publishing.

## Publishing

The live site, https://engmaths.github.io/ddes-dte/, is rebuilt automatically when changes are merged into `main` of [engmaths/ddes-dte](https://github.com/engmaths/ddes-dte). To propose a change, push it to a branch of your fork and open a pull request.

To share a preview before opening the pull request:

1. In your fork, go to Settings → Pages and set the source to GitHub Actions.
2. Push your changes to a branch named `preview`.

The workflow in `.github/workflows/preview-pages.yml` then publishes the site at `https://<your-username>.github.io/<fork-name>/`. Search engines are asked not to index it. The workflow never runs in the main repository.

## Credits

The [campus photograph](https://commons.wikimedia.org/wiki/File:Merchant-Venturers-Building.jpg) by Ben Mills is in the public domain. The Bristol Robotics Laboratory photograph is credited where it appears on the home page. [DM Sans](static/fonts/OFL.txt) is distributed under the SIL Open Font License. Icons are from [Bootstrap Icons](static/icons/bootstrap/LICENSE) (MIT).
