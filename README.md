# Creator Impersonation Help: Express server

## Use it when

You run a site for creators whose photos are copied for fake accounts and want a face search or detector right on the page: Find places your own photos appear so you can report fake accounts quickly.

## Do not use it when

- you want to find out who a stranger is
- you will search with photos you have no right to use
- a wrong match could hurt someone and nobody will check it

## What is inside

A tiny Express app that renders the page with the widgets, plus `/health`. `widgetHtml()` is exported so you can reuse it in your own templates.

## Quick start

- [ ] `npm install`
- [ ] `FACESEEK_REF=YOURCODE npm start` (or copy `.env.example` and export the variables).

```bash
FACESEEK_REF=YOURCODE npm start
```

## Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## Also worth a look

If you want to compare with a hosted search, there is https://faceecho.com.

A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).

MIT licensed. Work in progress; see the roadmap.
