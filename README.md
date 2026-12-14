# Folk Lab — maintainable Markdown website

A migration of the public December 14, 2026 Folk Lab website snapshot into the real **Minimal Mistakes** Jekyll theme, pinned to release 4.28.1. The original page paths are retained, with shared styling, navigation and editable Markdown. Captured uploaded files have been reorganized into image, PDF and audio folders; the old-to-new file map is in `migration/asset-map.csv`. This migration was prepared with the help of ChatGPT 6.2.

## Deploy to GitHub Pages

The folder is a repository root, not generated web output. For a new repository called `folk-lab`, use GitHub Desktop to clone your empty repository, extract the ZIP into it, commit all the files, and push to `main`. If replacing the previous HTML-only version, remove the previous site's files, including the old `.nojekyll` file, first. Do **not** put both old `.html` and new `.md` pages at the repository root, and do not overwrite the repository's `.git/` folder.

In the repository's **Settings → Pages**, choose **Deploy from a branch → main → / (root)**, and save. GitHub runs Jekyll automatically. A project repository called `folk-lab` typically has these two different URLs:

- Source/editing: https://github.com/YOUR-USERNAME/folk-lab
- Published website: https://YOUR-USERNAME.github.io/folk-lab/

A repository named `YOUR-USERNAME.github.io` instead publishes at https://YOUR-USERNAME.github.io/. Use the actual URL shown on the Pages settings screen. The project base path is handled by GitHub Pages; no username or repository name is hardcoded.

The first build requires GitHub Pages access to the specified public Minimal Mistakes theme. If an old deployment exists, allow a new Pages deployment to finish before visiting the URL. GitHub Free generally requires a public source repository for Pages. Publish only with appropriate rights to the original site's material.

## How to edit

- **Page prose:** edit the corresponding root Markdown file. Change headings or write ordinary Markdown paragraphs, lists and links. All original page permalinks are declared in the YAML at the top of each file. Leave these valid if incoming links matter.
- **News:** edit `index.md`. Dated entries are normal paragraphs.
- **Publications:** edit `publications.md`; year headings and numbered citation labels are ordinary Markdown. The names, formatting, DOI URLs and entries come from the archived source, not a newly verified bibliography.
- **People:** one file per person in `_people/`. Edit the name, group, order and portrait in the YAML front matter, then the bio in Markdown. The members page automatically reads the collection. Group labels/order are in `_data/people_groups.yml`; the undergraduate recruitment note is in `members.md`. For a new profile, copy an existing profile and give it a unique file name and order.
- **Galleries:** edit the `gallery:` list at the top of `lab-photos.md`, `illustrations.md`, `illustrations1.md`, or `members.md`. Put pictures in `assets/images/galleries/` (or an appropriate image folder), then specify `image_path` for the preview, `url` for the full-size picture, and `alt` / `title` for the label. Minimal Mistakes' native gallery helper displays them.
- **Header photos:** change `header.overlay_image` in a page's front matter. The splash layout gives full-width pages; the single layout is suited to long text.
- **Music:** edit `hobbies.md`; audio goes in `assets/audio/`, sheet music and other PDFs go in `assets/documents/`. Links are ordinary Markdown. Browsers can play/download the audio directly.
- **Navigation:** edit `_data/navigation.yml` once. Old pages not in the main navigation are linked from the all-pages index.
- **Appearance:** edit the shared `minimal_mistakes_skin` setting in `_config.yml`. The only custom styling is the small people-card component in `assets/css/main.scss`. No legacy Weebly CSS or runtime JavaScript is needed.
- **Links:** Markdown bodies in the root pages use ordinary root-folder-relative paths (e.g. `assets/documents/file.pdf` or `projects.html`). They are served correctly under a GitHub Pages project path. Member bio bodies render on `members.html` as well. Theme front matter (gallery, portrait and header image fields) uses slash-prefixed site paths and the theme's base-URL-aware helpers.

## Local preview (optional)

With Ruby and Bundler installed:

```sh
bundle install
bundle exec jekyll serve
```

Open http://localhost:4000/. To simulate a project subpath, run `bundle exec jekyll serve --baseurl /folk-lab` and open http://localhost:4000/folk-lab/.

## Preserved content and design notes

The migration retains 11 original pages plus an all-pages index, the published prose, publications, member bios, headers, gallery thumbnails and original images, local downloadable documents and audio. Historical news and membership information, including older institutional affiliations, is preserved as captured; update it as needed. Image display, layout, and navigation are native Minimal Mistakes rather than the old Weebly theme. Third-party live social widgets were replaced with stable external links. External destinations were retained, not crawled or verified for uptime. The old public upload paths have changed; the asset map documents them. Keep the separate original recovery archive if you need to restore literal Weebly-era paths or source bodies.

Theme docs: https://mmistakes.github.io/minimal-mistakes/docs/quick-start-guide/
GitHub Pages docs: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Validation

The package was built with the actual Minimal Mistakes 4.28.1 remote theme and GitHub Pages gem 232 (Jekyll 3.10.0) at the simulated project base path `/folk-lab`. All 12 rendered pages, 33 member cards, 84 numbered publications, 61 gallery images, generated stylesheet and 421 rendered local references passed structural checks. The local test disabled GitHub repository metadata network lookup because the local sandbox could not reach its API; the repository configuration remains unchanged. This was not a live GitHub deployment or visual browser inspection. Reports are in `migration/`.
