# zhihu-publish

`zhihu-publish` is a Codex skill for publishing Markdown articles to Zhihu with the repo-local browser automation pipeline.

It is designed for workflows that need to:

- verify `cookies.json`
- choose between text-only and multimodal publishing
- upload Markdown images into the Zhihu editor
- overwrite an existing Zhihu article when needed
- debug failures by stage instead of treating publishing as one opaque step

## What this repository is

This repository exports the skill instructions and helper notes only.

It does **not** bundle:

- Zhihu cookies
- article drafts
- image assets
- the underlying `wemedia/zhihu/*.js` publishing scripts

Those stay in the target workspace. The skill is meant to travel as a reusable operator playbook, not as a full Zhihu automation product.

## Package contents

- `SKILL.md`
- `agents/openai.yaml`
- `references/pipeline-notes.md`

## Install shape

This repository is packaged so it can be copied or installed into:

```text
~/.codex/skills/zhihu-publish/
```

## Install from GitHub

```bash
skill install https://github.com/Harzva/zhihu-publish-skill
```

After installation, restart Codex so the skill is loaded.

## External prerequisites

The skill assumes the target workspace already contains a Zhihu publishing toolchain similar to:

- `wemedia/zhihu/publish_article_text.js`
- `wemedia/zhihu/publish_article_multimodal.js`
- `wemedia/zhihu/edit_article_multimodal.js`
- `wemedia/zhihu/cookies.json`
- `wemedia/zhihu/articles/*.md`

The runtime environment should also provide:

- Node.js for the browser automation scripts
- a Chromium-capable browser environment
- either a desktop session or `xvfb-run` when running headful automation on a server

Do not commit live cookies into this repository.

## Quick workflow

1. Confirm `wemedia/zhihu/cookies.json` still works.
2. Check that the target Markdown file exists.
3. Verify every referenced local image exists if the article is image-rich.
4. Choose the safest pipeline:
   - text pipeline for first-pass stability
   - multimodal pipeline for Markdown with local images
   - edit pipeline for overwriting an existing Zhihu article URL
5. If publishing fails, classify the break by stage before attempting fallback.

## Recommended usage

Example prompt:

```text
Use zhihu-publish and first check whether wemedia/zhihu/cookies.json still works.
Then publish wemedia/zhihu/articles/24-Superset解构外层调度-知乎图文.md with the safest viable path.
If the Markdown contains local images, prefer the multimodal pipeline unless the risk is high enough to justify a text-only baseline first.
```

## Pipeline decision rule

- first-time validation or low-risk baseline: text pipeline
- local images in Markdown: multimodal pipeline
- update an existing Zhihu post without changing its URL: edit pipeline

## Failure-stage checklist

If automation fails, debug by stage instead of treating the run as one opaque error:

- cookie / login
- selector / editor load
- human verification
- image upload
- final publish step

That distinction matters because the next safest action changes by stage:

- expired cookie: refresh auth before rerunning
- selector drift: inspect the current write page and patch the script
- human verification: switch to headful / `xvfb-run` or finish manually
- image upload failure: keep multimodal debug evidence and consider a text fallback baseline
- final publish failure: preserve the draft state and avoid rerunning blind

## Related skills

This skill works well with:

- `gen-zhihu-article` for turning a mature site page into a Zhihu-style draft
- `webpage-screenshot-md` for section-level screenshots
- `html-card-to-png` for compact explainer graphics when Mermaid is too weak

See [`references/pipeline-notes.md`](./references/pipeline-notes.md) for the broader draft -> visuals -> publish chain.

## Design source

This skill was extracted from the `learn-likecc` repo's local Zhihu publishing workflow.
