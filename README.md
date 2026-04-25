# BCI Blog Hero Assets

Public asset bucket for BCI Innovation Labs blog hero images, hot-linked from
SmartSocial drafts via `https://raw.githubusercontent.com/drmweyers/bci-blog-hero-assets/main/<path>`.

## Why a repo, not a CDN?

We already had:
- SmartSocial `/api/upload` — requires browser CSRF; super-admin API key blocked.
- DO Spaces / S3 / fal.ai — credentials not available in the headless agent
  environment that publishes blog drafts.
- A working `GITHUB_BCI_TOKEN` with `repo` scope.

A public repo with `raw.githubusercontent.com` URLs is the lowest-friction host
that the agent pipeline can write to today. Permanent, reusable, free, and
versioned. If we ever migrate to DO Spaces, the URLs can be swapped via a
batch `PATCH` against the SmartSocial drafts.

## Layout

```
peptides/
  2026-04-25-peptide-revolution.png
  2026-04-25-bpc-157-gut-healing.png
  ...
```

Filenames map 1:1 to article slugs so the binding is human-debuggable.

## Adding new hero images

1. Drop the .png in `peptides/` (or a topic folder).
2. Commit + push to `main`.
3. PATCH the SmartSocial draft `mediaUrls` with the raw URL:
   `https://raw.githubusercontent.com/drmweyers/bci-blog-hero-assets/main/peptides/<filename>.png`

## License

Images are © BCI Innovation Labs and licensed for SmartSocial / EvoFit / BCI use.
Redistribution outside BCI properties is not permitted without written permission.
