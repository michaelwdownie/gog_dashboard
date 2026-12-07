Thumbnail images — why this folder holds no .jpg files (run 2026-12-07)
======================================================================

This sandbox has NO network egress to YouTube's image CDNs. Re-verified THIS
run: i.ytimg.com (and img.youtube.com, yt3.ggpht.com) failed CONNECT with the
agent proxy reporting HTTP 403 / connect_rejected — blocked by this
environment's egress policy. Only www.googleapis.com (YouTube Data API v3) is
reachable, which is how all metrics were fetched.

This run also PROPOSED a fix automatically: an update_environment request to
allow-list i.ytimg.com on the Default environment. Because this is an
unattended scheduled run with nobody present to approve, the request was
refused and nothing changed. Approval is the only remaining step.

Consequence: thumbnail image files could NOT be downloaded to disk this run, so
a fresh pixel-level inspection (contrast, face expression, text legibility,
clutter, palette) was NOT possible. This has been the case on every run to date.

Instead, docs/index.html references each thumbnail at thumbnails/<videoId>.jpg
but falls back (via an <img onerror> handler) to the live YouTube CDN
(https://i.ytimg.com/vi/<videoId>/hqdefault.jpg) when the local file is absent.
Those URLs render normally in any browser viewing the published GitHub Pages
dashboard — only the sandbox is blocked, not your browser. Thumbnail guidance
in the dashboard is therefore grounded in title/format/subject/metric patterns,
NOT a fresh pixel read, and is labelled as such. No visual claims are fabricated.

To enable a true visual grade on a future run, either:
  (a) start this routine with "Run now" and approve the network-access request
      that appears during the run, or
  (b) allow-list i.ytimg.com in the environment's Network access settings
      (cloud environment menu -> Edit -> Network access -> Allowed domains).
Docs: https://code.claude.com/docs/en/cloud-environments#network-access
