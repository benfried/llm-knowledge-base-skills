---
name: clip-link
description: Turn a link-only note (a bare URL or a lone markdown/org link) into a full web clipping matching Obsidian Web Clipper conventions — same frontmatter, same markdown rendering of the page. Use when asked to clip, expand, or fill in bookmark or link notes.
---
# Clip link

Turn a note that is only a link into the clipping the [Obsidian Web Clipper](https://obsidian.md/clipper) would have produced. Works on one note by path, or sweeps a folder when given one — clip every link-only note it contains.

## 1. Recognize a link-only note

A note qualifies when, ignoring frontmatter and blank lines, its whole content is a single link:

- a bare URL — `https://example.com/post`
- a markdown link — `[Some title](https://example.com/post)`
- an org-mode link — `[[https://example.com/post][Some title]]`

A stray word or two around the link is fine. A note with real prose is **not** link-only — leave it alone.

If the URL is a YouTube video, hand off to [clip-youtube](../clip-youtube/SKILL.md) — a video page has no article to extract; that skill clips its transcript instead.

## 2. Check for an existing clipping first

Before fetching, grep the vault's frontmatter for a `source:` matching the URL (ignore a trailing-slash difference). If a clipping already exists, **do not re-clip**: leave the bookmark note untouched and report the duplicate so the user can decide whether to delete the redundant bookmark.

Run the check once per URL as a fixed-string search, from the vault root. Never batch several URLs into one multi-pattern `grep`: a combined form once returned no matches for four URLs that were present, and four bookmarks were overwritten with duplicate clippings.

```sh
u="${URL%/}"   # drop a trailing slash so both forms match
grep -rlF --include='*.md' --exclude-dir=Private -- "$u" .
```

The bookmark note itself will match, so ignore it. Any other hit whose frontmatter `source:` or `url:` is this URL counts as an existing clipping. Trust an empty result only when `grep` exited 1 (no match). An exit status of 2 is an error, so treat it as unknown and skip the note this run.

## 3. Fetch and convert

Fetch the raw HTML (a web-fetch tool is fine for reading, but pull the real HTML for a faithful conversion):

```sh
curl -sL -A "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36" "$URL"
```

Extract the main article the way a readability extractor would — drop navigation, sidebars, subscribe prompts, footers, comments — and convert it to markdown the way the Web Clipper does:

- Keep the article's heading structure (`##`, `###`, …); don't repeat the page title as a body heading unless the article body itself did.
- Preserve inline links, emphasis, lists, tables, blockquotes, and code blocks.
- Keep images as remote references: `![](https://…)`, with relative URLs resolved to absolute. Keep figure captions as adjacent italic lines.
- Reproduce the content faithfully and completely — this is a clipping, not a summary. Don't editorialize, condense, or annotate.

While you have the HTML, collect metadata for the frontmatter: `<title>`/`og:title`, author (meta tags, byline, JSON-LD), `article:published_time` or a visible publish date, and the meta/`og:description`.

## 4. Write the clipping

Replace the note's content with Web Clipper frontmatter followed by the markdown body. Keys always appear, in this order, left blank when unknown — never invented:

```md
---
title: "Page Title"
source: "https://example.com/post"
author:
  - "[[Author Name]]"
published: 2026-01-15
created: 2026-07-15
description: "The page's meta description."
tags:
  - "clippings"
---
Article body…
```

- `author` is a list of wikilinked names; leave the key empty (`author:`) when there's no identifiable author. Same for `published` and `description`.
- `created` is today's date.
- Merge, don't clobber: if the link note already had frontmatter (tags, notes-to-self), carry those fields over; add `clippings` to its tags rather than replacing them.
- Inline `#tags` count too: if the original note body had tags typed next to the link (e.g. a workflow flag like `#acm-queue` — see the vault's `tags.md` Flags section), move each one into the frontmatter tag list before replacing the body. Replacing the body must never lose a tag the user typed. The Flags section may define shorthands (e.g. `queue` for `acm-queue` in this vault) — write the canonical form to frontmatter, not the shorthand.

File handling: overwrite the note in place and keep it in its folder. Keep its filename if it's already human-readable; if it's a raw URL or slug, rename to the page title with filename-illegal characters (`\ / : * ? " < > |`) replaced — the Web Clipper's naming rule.

## 5. Paywalls the user has access to

Some sources are paywalled but the user has an account (Substack subscriptions, for instance). clip-link reads session cookies from a Netscape-format jar at `~/.config/clip-link/cookies.txt` (`chmod 600`). When a fetch comes back paywalled or truncated and that jar exists, retry with it and re-check:

```sh
curl -sL -b ~/.config/clip-link/cookies.txt -A "Mozilla/5.0 …" "$URL"
```

A Substack post is fully unlocked when the `"isAccessibleForFree":"False"` marker **and** the "This post is for paid subscribers" tail are both gone from the retried HTML. The full article sits in `<div class="available-content">…</div>`. If it's still truncated, treat it as a failed fetch (§6). Substack's per-publication session cookie is `connect.sid` on the custom domain (e.g. `newsletter.pragmaticengineer.com`); the master account cookie is `substack.sid` on `.substack.com` — include both in the jar.

**Populating the jar from a browser (macOS).** Cookies in a signed-in Chromium browser are AES-encrypted with a key in the login Keychain. [references/extract-cookies.py](references/extract-cookies.py) decrypts them into the jar. First, map the account email to its profile directory (Chrome keeps one dir per account, and `Default` is not always the right one):

```sh
python3 -c 'import json,sys;d=json.load(open(sys.argv[1]));[print(k,v.get("user_name")) for k,v in d["profile"]["info_cache"].items()]' \
  "$HOME/Library/Application Support/Google/Chrome Dev/Local State"
```

Then extract (the Keychain service is `Chrome Safe Storage` for every Chrome channel — Dev included; Brave/Chromium use their own name). The first run pops a macOS Keychain prompt the user must approve:

```sh
python3 references/extract-cookies.py \
  --profile "$HOME/Library/Application Support/Google/Chrome Dev/<Profile Dir>" \
  --keychain "Chrome Safe Storage" \
  --host substack.com --host pragmaticengineer.com --host groundlevel-ai.com \
  --out "$HOME/.config/clip-link/cookies.txt"
```

Session cookies expire; if authenticated fetches start hitting the paywall again, re-run the extractor to refresh the jar.

Cookie hygiene: the jar is a credential. Never copy it — or any cookie value — into the vault, a repo, or your output; only send a cookie to the site that issued it. For scheduled cloud runs there's no browser or Keychain: supply the jar from a platform secret during environment setup instead of extracting it there.

## 6. When the fetch fails

Paywall you can't unlock, JS-only shell, bot block, 404: **leave the note's content exactly as it was** and report the URL and the failure. A link-only note is still a bookmark; a broken half-clipping is worse.

Do record the failure, though, so repeated runs don't retry the same dead URL forever (one bookmark once burned 24 straight nightly runs). Add bookkeeping keys to the note's frontmatter — content untouched:

```md
---
clipAttempts: 3
lastClipError: "reddit 403 bot block"
lastClipTry: 2026-08-27
---
```

- `clipAttempts`: increment on every failed attempt (start at 1). Reset to nothing — remove all three keys — on a successful clip.
- `lastClipError`: a short, *stable* reason string ("paywall", "cloudflare turnstile", "reddit 403 bot block", "js-only shell", "404"). Keep the wording consistent across runs so identical failures are recognizable.
- `lastClipTry`: today's date.

**Parking.** When `clipAttempts` reaches 5 with the same `lastClipError`, add `clipParked: true` and stop retrying — the URL needs something a plain fetch can't provide (a real browser, a human click, or the content simply doesn't exist). Parked bookmarks are skipped by [enrich-notes-loop](../enrich-notes-loop/SKILL.md) and swept instead by [clip-link-browser](../clip-link-browser/SKILL.md), which drives a real logged-in browser. Removing `clipParked` (or a successful browser-assisted clip) puts the note back in circulation. Media-only links that can never yield an article (Google Photos shares and the like) may be parked immediately with `lastClipError: "media-only link"` — no five-strike wait.
