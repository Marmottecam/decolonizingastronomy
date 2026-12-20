# Decolonizing Astronomy — CMS-ready version (v4)

This is a source package for GitHub Pages and Pages CMS. No site or account has been modified. It is NOT a standalone static preview: it requires the GitHub Pages Jekyll build. The v3 preview remains useful for reviewing appearance and content.

## One-time setup

1. Review all content, article bylines, photographic permissions and the external animation link. Existing four articles are enabled for publication in this source. The current GitHub repository is public, so content uploaded to ANY branch is publicly readable even before website deployment. Do not upload confidential or unapproved material. The Publish switch controls rendered posts, not GitHub repository visibility.

2. Back up the repository. Use GitHub Desktop (recommended) or a Git client to clone Marmottecam/decolonizingastronomy and create a branch named cms-setup. Extract this ZIP and copy its CONTENTS to the repository root, including the hidden .pages.yml and every underscore-prefixed folder.

3. Remove .nojekyll if present: Jekyll must be enabled. If v3 was previously deployed, delete the old static article files in blog/ and old individual project files in projects/ to avoid conflicts with Jekyll-generated pages. Retain the new index.html files, CNAME, assets, _posts, _projects, _includes, _layouts, _data, _config.yml, .pages.yml. Commit the complete migration together. Do not push any material until cleared for public access.

4. After approving the content and migration, push the new branch and merge it into main, which will publish the full site. Settings > Pages should retain Deploy from a branch, main, /(root). Check the build in the Actions tab and verify every page. CNAME remains decolonizingastronomy.ca; DNS does not change.

5. Open https://app.pagescms.org/ and choose Sign in with GitHub. Authorize the Pages CMS GitHub App only for the decolonizingastronomy repository, then open it and select main. Review permissions independently before granting access. Pages CMS reads the included .pages.yml.
6. Open an article in the Blog articles collection. Verify rich text, original images and captions. Make a small test edit only after the entire site is approved, Save, then verify the GitHub Pages deployment and the live article. You can undo errors through Git history. No credentials or access tokens are in the package.

## Daily use
- Blog articles: edit title, date, category, summary, author, cover image, alt text, and rich text. Create new articles through the same collection. New articles default to Publish to website off; enable for public website display once approved.
- Projects: edit existing project content or create new projects; Display order sets the order of project cards.
- Homepage: edit heading, lead, introduction and related-initiatives content. The most recent blog posts and project cards appear automatically.
- About and Resources: edit the title, subtitle and rich text.
- Media: upload images to the repository's assets directory from the editor. Include appropriate alt text, credits and captions.
- Existing post URLs and project URLs are preserved provided filenames are not renamed. Use distinct titles/filenames for new posts; inspect internal links when unpublishing or renaming.
- Website design/layout changes remain in the shared Jekyll templates and stylesheet, rather than editable content fields.

## Verification notes
The original text, captions, dates, titles, links, image files, source paths and template include targets have been checked. Jekyll is not installed in the preparation environment, so an actual GitHub build and Pages CMS live editor round-trip have not yet been tested. Some structural HTML (figure wrappers, captions and definition lists) is configured to be preserved by the visual editor; test one article in Pages CMS before relying on it. The live website is unchanged.

Official documentation:
- https://pagescms.org/docs/quick-start/
- https://pagescms.org/docs/integrations/jekyll/
- https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/about-github-pages-and-jekyll
