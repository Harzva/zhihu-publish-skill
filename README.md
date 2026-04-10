# zhihu-publish

`zhihu-publish` is a Codex skill for publishing Markdown articles to Zhihu with the repo-local browser automation pipeline.

It is designed for workflows that need to:

- verify `cookies.json`
- choose between text-only and multimodal publishing
- upload Markdown images into the Zhihu editor
- overwrite an existing Zhihu article when needed
- debug failures by stage instead of treating publishing as one opaque step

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

## What this skill expects

The skill assumes the target workspace already contains a Zhihu publishing toolchain similar to:

- `wemedia/zhihu/publish_article_text.js`
- `wemedia/zhihu/publish_article_multimodal.js`
- `wemedia/zhihu/edit_article_multimodal.js`
- `wemedia/zhihu/cookies.json`
- `wemedia/zhihu/articles/*.md`

## Recommended usage

Example prompt:

```text
Use zhihu-publish and first check whether wemedia/zhihu/cookies.json still works.
Then publish wemedia/zhihu/articles/24-Superset解构外层调度-知乎图文.md with the safest viable path.
If the Markdown contains local images, prefer the multimodal pipeline unless the risk is high enough to justify a text-only baseline first.
```

## Publishing rule of thumb

- first-time validation or low-risk baseline: text pipeline
- local images in Markdown: multimodal pipeline
- update an existing Zhihu post without changing its URL: edit pipeline

If automation fails, debug by stage:

- cookie / login
- selector / editor load
- human verification
- image upload
- final publish step

## Design source

This skill was extracted from the `learn-likecc` repo's local Zhihu publishing workflow.
