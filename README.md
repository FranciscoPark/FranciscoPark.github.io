Source for [franciscopark.github.io](https://franciscopark.github.io) — built with Jekyll and the [online-cv](https://github.com/sharu725/online-cv) theme.

Edit `_data/data.yml` to update resume content.

## Blog

The blog lives at `/blog/` and uses the same nav, EN/KR toggle and footer as the home page.

**Add a post (Korean first):** create `_posts/YYYY-MM-DD-slug.md`.

```markdown
---
title: "글 제목"
summary: 목록에 보이는 한 줄 요약
tags: [LLM, Data]
math: true        # optional, turns on KaTeX for $$...$$
---

본문 (Markdown)
```

The post is published at `/blog/slug/`. Until an English version exists, the EN view shows the Korean text with a short "Korean only for now" note.

**Add the English version later:** create `_posts_en/YYYY-MM-DD-slug.md` with the **same file name**, its own `title` and `summary`, and the English body. Tags, date and URL come from the Korean file. The EN/KR toggle on the post then switches between the two.

**Images:** put them in `assets/blog/YYYY-MM-DD-slug/` and link them as `![alt](/assets/blog/YYYY-MM-DD-slug/figure.png)`. A line of `*italic text*` right under an image is shown as its caption.

**Sample post:** `_posts/2026-12-20-sample-post.md`, `_posts_en/2026-12-20-sample-post.md` and `assets/blog/2026-12-20-sample-post/` are a layout sample (`sample: true`). Delete all three before publishing real posts.
