---
name: cache-bust-by-default
description: Triggers whenever Claude is building, modifying, or deploying ANY web project for Adina that serves HTML / CSS / JS / static assets to a browser — FastAPI + StaticFiles, Express, Vercel, Netlify, AWS Lambda + API Gateway, any frontend. Forces no-cache headers as the DEFAULT on every static asset response. Adina has been burned by browser caching every single time we iterate on a deployed app — fixes ship, deploys land, she refreshes, sees nothing change. Stop letting this happen. Every new project / file serving / static mount Claude creates MUST emit no-cache headers by default. No exceptions for "performance" — iterative-build performance matters more than save-50ms-per-asset.
---

# Cache-bust by default

## The problem this fixes

Every iterative web project Adina works on hits the same papercut: Claude ships a fix, the deploy succeeds, Adina refreshes the browser, and the browser serves the OLD cached version. She doesn't see the fix. We waste 10 minutes diagnosing before someone remembers it's cache.

This has happened on: PA-Agent · Lilach for Work · vote.adinalieblich.com · the portfolio · multiple others. It's never not the answer.

## Hard rule

**Every static asset Claude serves from any web project for Adina MUST emit no-cache headers by default.** Don't wait for the problem to surface and then fix per-file. Add it at the SERVER LEVEL the first time the project gets static file serving.

## Standard no-cache headers

```
Cache-Control: no-cache, no-store, must-revalidate
Pragma: no-cache
Expires: 0
```

## Implementation per stack

### FastAPI + StaticFiles

Subclass StaticFiles · inject headers in `get_response`:

```python
class NoCacheStaticFiles(StaticFiles):
    async def get_response(self, path, scope):
        response = await super().get_response(path, scope)
        response.headers.update({
            "Cache-Control": "no-cache, no-store, must-revalidate",
            "Pragma": "no-cache",
            "Expires": "0",
        })
        return response

app.mount("/work", NoCacheStaticFiles(directory="frontend/v2", html=True))
```

### Express / Node

```js
app.use(express.static("frontend", {
  setHeaders: (res) => {
    res.set("Cache-Control", "no-cache, no-store, must-revalidate");
    res.set("Pragma", "no-cache");
    res.set("Expires", "0");
  }
}));
```

### Vercel / Netlify (vercel.json / netlify.toml)

```json
{
  "headers": [{
    "source": "/(.*)",
    "headers": [{ "key": "Cache-Control", "value": "no-cache, no-store, must-revalidate" }]
  }]
}
```

### Cloudflare Pages / Workers

Set `Cache-Control: no-cache, no-store, must-revalidate` header in worker response · or via _headers file:

```
/*
  Cache-Control: no-cache, no-store, must-revalidate
```

### Plain HTML referenced from another HTML

Use cache-busting query strings on `<link>` and `<script>` tags so each deploy is a new URL. **HARD-CODED query strings like `?v=4` are WORSE THAN USELESS · they never change between deploys so they just guarantee the browser keeps serving the same stale asset.** The query string must change per deploy OR per page load:

```html
<!-- ❌ NEVER: hardcoded -->
<link rel="stylesheet" href="app.css?v=4">

<!-- ✅ At build time, inject git SHA via deploy pipeline -->
<link rel="stylesheet" href="app.css?v=__GIT_SHA__">

<!-- ✅ Or runtime: inline script appends Date.now() to all asset URLs -->
<script>
  (function(){
    var v = "?v=" + Date.now();
    document.querySelectorAll('link[rel="stylesheet"]').forEach(function(l){
      l.href = l.href.split("?")[0] + v;
    });
    var s = document.createElement("script");
    s.src = "./app.js" + v;
    document.body.appendChild(s);
  })();
</script>
```

### IFRAME · bfcache trap (the bug Adina caught me on 2026-06-08)

Server no-cache headers DO NOT prevent the browser back-forward cache from serving stale iframe content. The ONLY reliable fix is appending a runtime cache-bust to the iframe `src` every time the parent sets it:

```js
// ❌ stale: iframe bfcache serves the old demo-a.html
frame.src = "demo-a.html";

// ✅ fresh every time
frame.src = "demo-a.html?v=" + Date.now();
```

This same pattern is needed for ANY child document loaded into an iframe.

## When this skill DOESN'T apply

- True production high-traffic apps where 50ms per asset matters more than fast iteration (none of Adina's current projects)
- CDN-fronted assets where the CDN handles versioning (e.g. fingerprinted Webpack bundles already do this)
- Images / fonts / PDFs that genuinely never change (cache 1 year is fine for `logo-v3.png`)

For HTML / JS / CSS that Adina is actively editing → ALWAYS no-cache.

## Failure modes to catch yourself doing

- Adding no-cache only to index.html and not to JS/CSS — every asset needs it
- Forgetting to add no-cache to new frontend folders (scanner, demo-a, etc.) — use a SUBCLASS, not per-route
- Telling Adina to hard-refresh after a deploy — wrong answer · fix the server-side caching instead
- Saying "browsers will get fresh assets soon" — wrong, they won't, that's why this skill exists
- Adding `?v=1` and never incrementing it — use git SHA or timestamp, never a static value

## Add to TODO when not added at project setup

If a project doesn't have no-cache by default, add it as a HIGH priority TODO item · don't wait for the user to feel the pain again.
