# Writing a post: cheat sheet

This file is for you. It isn't published on the site.

## 1. Create the file

Put it in `_posts/`, named `YYYY-MM-DD-short-name.markdown`.
The short name becomes the URL: `_posts/2026-03-01-my-new-post.markdown` → `/my-new-post/`.

## 2. Front matter (the block at the top)

```yaml
---
layout: post
title: 'Main title of the post'
subtitle: 'Optional second line, shown in italics under the title'
date: '2026-03-01T07:00:00.000+01:00'
author: Method Matters
tags:
- data analysis
- R
series: Data Jobs in Europe   # optional, see below
toc: false                    # optional, only to hide the contents list
---
```

- **Title**: plain text only. Put a second line in `subtitle:`, not in the title.
- **Tags**: posts tagged `R` also go to the R-bloggers feed.
- **Series**: give every part exactly the same `series:` name. The box listing all
  parts appears on each part once there are two or more, oldest first. An unfinished
  series is fine: it just lists the parts that exist.
- **Contents list** ("On this page"): built automatically from your `#` headings
  when a post has two or more. Use `#` for chapters and `##` for anything that
  shouldn't be listed. `toc: false` hides it.

## Links

Write links as plain markdown: `[text](https://example.com)`. Links to other
websites open in a new tab automatically, so `{:target="_blank"}` isn't needed
(older posts that have it still work). Links within the blog open in the same tab.

## 3. Images

Put them in `assets/img/<post file name without .markdown>/` and link them like this:

```markdown
![Short description of the chart]({{site.baseurl}}/assets/img/2026-03-01-my-new-post/chart.png)
```

Images are centered automatically. Large ones show up to 900px wide (a bit wider
than the text); smaller ones keep their own size. On phones they fill the screen.
In dark mode, charts with a transparent background get a white background so they
stay readable.

**Click to enlarge:** if an image file is at least 15% larger than its displayed
size, readers can click it to see it full-screen. Nothing to do in the post.

### Size and resolution

Only the size in **pixels** matters on the web; the dpi number in the file doesn't.

| Kind of image | Save at | Format |
|---|---|---|
| Charts, word clouds, heatmaps | **1800px wide** (about 1800 × 1200 for a 3:2 chart) | PNG |
| Photos, screenshots | 1800px wide | JPG (quality 80–85) for photos, PNG for screenshots |
| Small images (album covers, logos) | their own size; show smaller with `width="320"` | JPG or PNG |

Why 1800px: the widest an image is shown is 900px, and Retina screens use two pixels
per point, so 1800px stays sharp and still gives readers more detail when they
click to enlarge. Bigger files are fine but only make the page slower; aim for
under ~500 KB per image.

R (ggplot2):

```r
ggsave("chart.png", plot, width = 9, height = 6, dpi = 200)   # 1800 × 1200 px
```

Python (matplotlib / seaborn):

```python
fig, ax = plt.subplots(figsize=(9, 6))
# ... plot ...
fig.savefig("chart.png", dpi=200, bbox_inches="tight")          # ~1800 × 1200 px
```

Tips:

- Keep the figure **about 8–10 inches wide** with default font sizes. Text then reads
  well at 900px; a much wider figure (e.g. 15 inches) makes the labels tiny.
- **Trim empty margins.** Word clouds especially come out with lots of white space
  around them, which makes the cloud itself small. In R, `par(mar = c(0, 0, 0, 0))`
  before plotting, or `magick::image_trim(magick::image_read("cloud.png"))`.
- A **white background** is the safest choice; transparent works too (see dark mode above).

## 4. Code

Use fences with the language name:

````markdown
```r
fit <- lm(steps ~ temp, data = df)
```

```python
df.groupby("genre").size()
```

```text
Console output goes in a text block.
```
````

To hide a long block behind a click:

````html
<details markdown="1">
<summary>Click here to view the R code</summary>

```r
# code here
```

</details>
````

Code (including hidden code) doesn't count toward the reading time.

## 5. Tables

Paste a plain table, with no `<style>` block and no colors. The site styles it.

- R: `knitr::kable(df, format = "html")` or `knitr::kable(df, format = "pipe")`
- Python: `df.to_html(index=False, border=0)` or `df.to_markdown(index=False)`

Alignment you set per column (e.g. `kable(..., align = "lr")`) is kept.
Wide tables scroll sideways on phones. Tables don't count toward the reading time.

## 6. Preview locally

```bash
cd ~/Documents/GitHub/methodmatters.github.io
PATH=/opt/homebrew/opt/ruby@3.3/bin:$PATH LANG=en_US.UTF-8 bundle exec jekyll serve --livereload
```

Then open http://127.0.0.1:4000. The page reloads by itself when you save.

## 7. Publish

```bash
git add -A
git commit -m "New post: short name"
git push
```

GitHub Pages rebuilds the site within a minute or two.

## To do: About page bio

The About page (`about.md`) has a hidden placeholder where the bio goes:

```html
<!-- BIO: add 3–5 sentences here: what you do, your background, and why the blog is called Method Matters. -->
```

Replace that line with your text. It shows under the welcome line. The idea is to
stay semi-anonymous: no name and no employer on the page, while the LinkedIn link
lets anyone who checks confirm the blog is yours.

Starting points to rewrite in your own words:

**A. Short**

> I work with data in Belgium. Here I write about the methods behind data analysis:
> statistics, R and Python, text analysis, and the occasional side project. How you
> get to a result matters as much as the result itself, hence the name.

**B. Short, with a nod to LinkedIn**

> (A), plus: If you'd like to know who's behind the blog, you'll find me on
> [LinkedIn](https://www.linkedin.com/in/mike-friedman).

**C. Fuller**

> I work with data in Belgium, and I've been writing this blog since 2013, first on
> Blogger and since 2019 here. The posts are about the methods behind data analysis:
> statistics, R and Python, text analysis, and whatever data I happen to be curious
> about, from step counters to song lyrics. How you get to a result matters as much
> as the result itself, hence the name. I'm on [LinkedIn](https://www.linkedin.com/in/mike-friedman)
> if you'd like to know more.

Things to decide: how to describe your job (kept vague above), the real reason for
the name, and whether the blog history in (C) is right.
