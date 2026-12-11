# Portfolio V2.0 — Browser-only migration

This is a source package for the existing GitHub Pages repository, not a compiled website. The current live site and public URL are unchanged until you merge. No terminal is needed. Use a school-permitted browser and file manager.

## 1. Back up and prepare

1. Visit https://github.com/nf4d1l/nf4d1l.github.io and check the selected branch is `main`.
2. Select Code > Download ZIP to keep a complete backup. Record the latest commit hash from the commit history.
3. Download and extract `portfolio_jekyll_v2.zip` in the Chromebook Files app. On ChromeOS, open the ZIP, select its contents, and copy them to a new folder. If you cannot extract archives, use the separate file-copy helper included with the package delivery instead.
4. In the repository branch selector, type `jekyll-v2` and create the branch from `main`. Switch to `jekyll-v2` before uploading.

## 2. Upload the migration branch

Open https://github.com/nf4d1l/nf4d1l.github.io/upload/jekyll-v2 after creating the branch. Drag **the contents** of the extracted archive into the upload area, including underscore-prefixed directories and `assets`. Do not upload the ZIP or an enclosing folder. Confirm the file list includes `_config.yml`, `_layouts/default.html`, `_data/publications.yml`, `_projects/gpu-kernels.md`, `assets/css/site.css` and `index.html` at their correct paths. Commit directly to `jekyll-v2`, not main. If browser upload cannot preserve directory paths, use the file-copy helper to create files by exact path in the GitHub Add file > Create new file editor, or use github.dev if your school permits it. Empty folders need not be uploaded: creating the first article at its exact path creates the folder.

The package overwrites only files with matching paths, such as `index.html`, `sitemap.xml` and `robots.txt`; the existing README and all Google verification HTML files remain untouched. Do not delete a `google*.html` verification file or a verification meta tag. Public repository inspection at packaging time showed no verification file. If you have subsequently added a Google verification meta tag inside index.html, copy the exact existing tag into `_layouts/default.html` before merging. Never invent a verification token. Preserve any CNAME if you later add one. If `.nojekyll` exists, delete it on the migration branch so GitHub Pages runs Jekyll; none was visible at inspection. Do not remove other unrelated files. The generated sitemap replaces the prior static file at the same URL.

## 3. Review and merge

1. Open a pull request with base `main` and compare `jekyll-v2`. Check Files changed; confirm root paths and preserved verification files. No Google token is included in this archive.
2. GitHub Pages branch-source publishing may only build after merging. A pull request alone does not establish that Jekyll builds. Review and merge when ready.
3. Open Settings > Pages. Source: Deploy from a branch. Branch: main. Folder: / (root). If these were already selected, leave them unchanged. Do not switch to a custom Actions workflow.
4. Open Actions and check `pages build and deployment`. Confirm success, then check the site and endpoints below. If deployment fails, read the build log and revert the migration merge (PR > Revert, if available, then merge the revert PR), or restore the backup. A failed build normally leaves the last successful site in place; verify this yourself. The original commits remain in Git history.

## 4. Verify after deployment

- https://nf4d1l.github.io/ — existing design, research, activity, old section anchors
- /about/, /research/, /projects/, /projects/gpu-kernels/, /cv/ — individual pages
- /blog/, /papers/, /learning/ — empty archives until you publish
- /tags/ — existing project tags and links
- /search/ — search for `Triton` or `GPU`; check results and links
- /search.json — valid JSON served, not raw Liquid
- /rss.xml — valid RSS 2.0 feed across all writing collections (empty until published)
- /feed.xml — Jekyll Feed Atom feed (blog); collection feeds are also configured
- /sitemap.xml — lists content pages and project pages, not the search JSON
- /robots.txt — same sitemap location as before
- any existing `google*.html` — still reachable; recheck Google Search Console if already verified
- switch dark/light mode; reload and verify it persists; check mobile width.

After confirming the deployment, submit the same `sitemap.xml` in Search Console. The homepage URL and verification method are unchanged. Do not request indexing before the build succeeds.

## 5. Everyday editing in the browser

Open https://github.dev/nf4d1l/nf4d1l.github.io or press `.` from the repository. Edit several files, open Source Control, commit/push once. This is optional: normal GitHub Add file > Create new file and the pencil editor work too. Every published change still needs a commit. Never put unpublished confidential material in a public repo, including drafts or excluded templates: excluded from the generated website does not mean private.

| What to change | Source file |
|---|---|
| Biography and interests | `about.md`, homepage hero in `index.html` |
| Research entries | `_data/publications.yml` |
| Academic activities | `_data/activity.yml` |
| Project pages | `_projects/slug.md` |
| Blog | `_posts/YYYY-MM-DD-slug.md` |
| Paper notes | `_paper_notes/slug.md` |
| Learning notes | `_learning/slug.md` |
| Navigation | `_data/navigation.yml` |
| Design and dark mode | `assets/css/site.css`, `assets/js/site.js` |

Use `templates/article.md` as a starting point. Replace sample data and write your own text before publishing. For example, copy its contents into `_posts/2026-12-11-my-first-post.md` and set an accurate date. The front matter at the top is required. In a collection file use an explicit ISO date, title, description, tags and optionally `math: true`. Use `$$x^2$$` within a paragraph for inline math; surround a separate block by `$$` on its own lines for display math. MathJax is only loaded for pages with `math: true` and needs access to cdn.jsdelivr.net (math falls back to TeX text if blocked). Code fences with a language name use Rouge. Reference list entries are in `references:` and can be cited using `[1](#ref-1)`; references and suggested BibTeX are generated by the article layout. This is a lightweight citation system, not a full BibTeX/CSL database manager. Use consistent hyphenated lower-case tags (e.g. `machine-learning`). Automatic archives, tags, search, feeds and sitemap update after every successful build. The public search index contains published content only, with each article's indexed body capped at 50,000 characters.

For publications, add an entry with a unique id, year, title, description, status and optional verified `authors`, `paper_url`, `doi` or `url`/`url_label`. The conference website is not a paper link. Keep accepted poster proposals separate from archival publications. For projects copy `templates/project.md` to `_projects/your-project.md` and adjust the status. The CV page is a concise activity page, not a full CV or PDF.

## 6. Content and validation limitations

Existing public research titles, project descriptions and activities were carried over. The personal about page uses a short proposed biography; review it before merging. No school, private contact details, unconfirmed Exea Labs role, unpublished articles or claims of completed new research were added. The archive source is prepared for GitHub Pages' supported Jekyll plugins. Local Jekyll compilation could not be completed because Ruby gems could not be downloaded in the generation environment. Source configuration, JavaScript syntax and a separate browser-script fixture were checked; actual Liquid rendering, MathJax CDN and GitHub deployment still require the live build and checks above.
