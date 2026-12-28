# Bacterial Effector Molecules Lab — website

Website of the **Bacterial Effector Molecules Lab** (Aftab Nadeem Lab), Department of Molecular Biology,
Umeå University — bacteria secreted effector molecules: role in host pathogenesis and biotechnological
applications.

**Live site** → https://aftabnadim.github.io/NadeemLab/

Built with Jekyll on the [AcademicPages](https://github.com/academicpages/academicpages.github.io) fork of
the [Minimal Mistakes](https://mademistakes.com/work/minimal-mistakes-jekyll-theme/) theme, following the
layout and component structure of the Li Yu Lab site
(https://github.com/LiYu-Lab-Tsinghua/LiYu-Lab-Tsinghua.github.io), re-skinned and rewritten for this lab.

## Local preview

```bash
bundle install
bundle exec jekyll serve --baseurl ""
# open http://localhost:4000
```

## Structure

```
_config.yml              Site configuration (title, author, baseurl, collections)
_data/navigation.yml     Top navigation menu
_pages/
  about.md               Home page (hero, research focus, overview, stats, latest news)
  research.md            Research aims and model effectors
  publications.md        Publication list
  members.md             Lab members
  join-us.md             Recruitment
  news.html              News archive
_news/                   One Markdown file per news item
_sass/                   Theme styles (_custom-variables.scss holds the colour palette)
images/lab-logo.png      Logo shown in the header
figures/members/         Member photographs (referenced from members.md)
```

## Editing

- **Add a news item**: create `_news/news-N.md` with front matter `title`, `excerpt`, `collection: news`, `date`.
- **Add a member**: copy a `member-card` block in `_pages/members.md`; place the photo in `figures/members/`
  and reference it as `{{ base_path }}/figures/members/NAME.jpg`.
- **Change colours**: edit `$lab-primary` in `_sass/_custom-variables.scss`; the page styles are in `_sass/_custom-theme.scss`.
- **After changing styles or scripts**: raise the `?v=` number in `_includes/head.html` or `_includes/scripts.html` so browsers load the new file.
- **Internal links** must go through `{{ base_path }}` because the site is served from a repository sub-path.

## Deployment

Pushing to `master` triggers `.github/workflows/` to build the site with Jekyll and publish it to GitHub Pages.
In the repository settings, Pages must be set to **Source: GitHub Actions**.
