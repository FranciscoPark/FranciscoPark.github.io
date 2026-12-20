Source for [franciscopark.github.io](https://franciscopark.github.io) — built with Jekyll and the [online-cv](https://github.com/sharu725/online-cv) theme.

Edit `_data/data.yml` to update resume content.

## Blog

The blog lives at `/blog/` and uses the same nav, EN/KR toggle and footer as the home page. It starts with no posts.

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

The post is published at `/blog/slug/` and appears in the Korean list. A post with only a Korean version has no English part: it is left out of the English list, and opened directly in EN mode it simply shows the Korean text.

**Add the English version later:** create `_posts_en/YYYY-MM-DD-slug.md` with the **same file name**, its own `title` and `summary`, and the English body. Tags, date and URL come from the Korean file. The post then appears in the English list too, and the EN/KR toggle on the post switches between the two versions.

**Categories (tags):** list them in the Korean file's front matter, several allowed, written exactly as they should appear (they are not translated): `tags: [Agent, RL, LLM]`. The list page shows a row of category chips (All plus every category in use, with post counts) that filters the list; a filter can be linked as `/blog/?tag=RL`. In EN mode the chips count only posts that have an English version. Clicking a tag on a post or a list row opens the filtered list.

**Images:** put them in `assets/blog/YYYY-MM-DD-slug/` and link them as `![alt](/assets/blog/YYYY-MM-DD-slug/figure.png)`. A line of `*italic text*` right under an image is shown as its caption.

**Wide figures (diagrams):** an image that needs more than the text column (large diagrams, wide charts) is written as raw HTML with the `figure-wide` class, put in the post body between paragraphs:

```html
<figure class="figure-wide">
<p class="figure-wide__label">optional label</p>
<div class="figure-wide__scroll"><a href="/assets/blog/YYYY-MM-DD-slug/x.svg" target="_blank" rel="noopener"><img src="/assets/blog/YYYY-MM-DD-slug/x.svg" alt="description"></a></div>
<figcaption>Caption text</figcaption>
</figure>
```

On desktop it spans the full content width (the same as the header rule) while the caption stays on the text column; clicking opens the file full size. On narrow screens the image keeps a readable width and scrolls sideways inside its own box. Several `figure-wide__scroll` blocks (each with its own `figure-wide__label`) can be stacked in one figure. Plain `![alt](...)` images stay at column width.
