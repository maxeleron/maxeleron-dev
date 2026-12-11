# maxeleron-dev
Personal website and project hub for maxeleron.dev

## Search and social previews

The homepage, project catalog, and four project detail pages are listed in [sitemap.xml](sitemap.xml). Keep their production canonical URLs, Open Graph URLs, and sitemap entries in sync. The separately deployed apps manage their own indexing. [robots.txt](robots.txt) points crawlers to the website sitemap.

All seven pages share [social-preview.png](social-preview.png) and the lightning favicon. After publication, check the production SEO files, image URL, and social previews. Manager’s Embedded Static server serves the branding images and HTML, but its extension allowlist returns HTTP 404 for `robots.txt` and `sitemap.xml`. Both files are in the production publication manifest.

## Adding an approved resource

1. Review the exact file for public distribution. Remove secrets, credentials, environment files, private paths, and personal data. Use a meaningful filename and extension, and identify scripts and executables in their labels.
2. For a local file, place it under `downloads/<category>/`, add its exact relative path to the site publication manifest in `../deploy/deploy.ps1`, and link to it from the resource card with an ordinary `../downloads/…` link and the `download` attribute. For an externally hosted file, use a verified release or download URL. Prefer external release hosting for large binaries and installers.
3. Add a static card to `#resource-grid` in [resources/index.html](resources/index.html) using the structure below. Remove `#resource-library-empty` when adding the first card. Keep category labels consistent because the filter derives its options from the cards.
4. Confirm the format, size, version or update date, and prerequisites where applicable. For executable files and archives, generate a SHA-256 checksum from the release file when appropriate. Omit unavailable optional fields.
5. Refresh targets and restart the `site` Embedded Static server in Manager → Local Development. Open `/resources/` and verify the card, link, and filters.
6. When the resource library is ready for indexing, remove its `noindex, follow` meta tag and add the canonical Resources URL to the sitemap.

Embedded Static serves a fixed set of file types. For example, it supports JSON and JavaScript but excludes `.zip`, `.ps1`, and `.exe`. Use a verified external release for unsupported formats if the download needs to work from the local page.

```html
<article class="project-card">
    <p class="project-category">Category</p>
    <h2>Resource name</h2>
    <p class="project-description">Short description.</p>
    <div class="project-details">
        <dl class="resource-metadata">
            <div><dt>Format</dt><dd>Verified file format and size</dd></div>
            <div><dt>Version</dt><dd>Verified version or update date</dd></div>
            <div><dt>Requirements</dt><dd>Supported platform or prerequisites</dd></div>
            <div><dt>SHA-256</dt><dd><code>Verified checksum</code></dd></div>
        </dl>
        <div class="project-actions">
            <a class="text-link" href="REPLACE_WITH_VERIFIED_URL">Download resource name</a>
            <!-- Optionally link to resource documentation here. -->
        </div>
    </div>
</article>
```
