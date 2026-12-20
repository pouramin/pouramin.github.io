# TunnelLab video companion template

Use this folder as the baseline for future per-video companion repositories.

## Required conventions

1. Keep the published site at the repository root in index.html.
2. Add this marker so pouramin.dev/prompts/ can include the site even if automatic content detection changes later:

~~~html
<meta name="pouramin-prompt-hub" content="include">
~~~

3. Keep a useful page description:

~~~html
<meta name="description" content="Short description of the video's prompts and companion resources.">
~~~

4. Include Cloudflare Web Analytics before the closing body tag:

~~~html
<!-- Cloudflare Web Analytics -->
<script type="module"
  src="https://static.cloudflareinsights.com/beacon.min.js"
  data-cf-beacon='{"token":"3f433bf073514d6999f1cbee2dfc770e"}'></script>
<!-- End Cloudflare Web Analytics -->
~~~

5. Link back to the central prompt library:

~~~html
<a href="https://pouramin.dev/prompts/">More TunnelLab prompts</a>
~~~

## Prompt-library behavior

The main site periodically scans Amin's public GitHub repositories. A repository is included when either the explicit prompt-hub marker is present, or the root page contains both TunnelLab branding and prompt content.

Entries are sorted by repository creation time, newest first.

## Analytics

The same Cloudflare Web Analytics site token is intentionally reused across companion sites under pouramin.dev. This allows traffic to be separated by URL path in the Cloudflare dashboard.

## Google AdSense

The template includes the site-wide publisher script in `<head>`. Use it once per public content page served under pouramin.dev. The root domain owns `/ads.txt`; do not create an ads.txt file in each path-based companion repository.

Before serving ads, configure and publish a Google-certified consent message for applicable regions in AdSense Privacy & messaging, and confirm the website privacy policy covers advertising data use. Keep the template preview, login/private pages, redirects and raw experiment outputs free of ad placements. Do not insert ads alongside copy/download controls or above the prompt content/hero. Start with Auto ads off; if enabling them, use exclusions and low ad load, and test mobile and desktop layout shifts (CLS) before and after consent and ad loading. For manual ad units, reserve their dimensions in the initial layout.

Every public companion page must link to the central privacy and cookie notice at https://pouramin.dev/privacy/ in its visible footer. Keep that notice free of ad and analytics scripts. Review data disclosures when adding external services.
