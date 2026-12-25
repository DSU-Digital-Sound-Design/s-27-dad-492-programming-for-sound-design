# DAD 492: Programming for Sound Design (Spring 2027)

MWF 9:00–9:50 a.m., Tunheim Classroom Building (TCB) 209, January 11 to May 7,
2027. Final exam: Wednesday, May 5, 8:00–10:00 a.m.

Course site built with Hugo, the [Console theme](https://github.com/DSU-Digital-Sound-Design/t-console-theme)
for course pages, and [reveal-hugo](https://github.com/dzello/reveal-hugo) for
lecture decks. Same setup as the Fall 2026 DAD 310 site.

```bash
git submodule update --init --recursive
hugo server
```

## Where things go

| What | Where |
|---|---|
| Day-by-day plan | `content/schedule.md` (`## 1/20` starts a class day; tags are set in `hugo.toml`) |
| Slide deck | `content/lectures/week-N/<name>/_index.md` |
| Lab handout | `content/lectures/week-N/<name>.md` |
| Published patches (.pd) | `static/patches/week-NN/`, listed with `{{< patches dir="week-04" prefix="tremolo-" >}}`. Generated and released from the private instructor repo. This repo is public: no answers here |
| Projects | `content/assignments/*.md` (rendered by the theme's projects layout) |
| Resource links | `data/resources.yaml` |
| Syllabus | `content/syllabus.md`; put the signed PDF at `static/syllabus.pdf` |

New pages from templates (both start as drafts; remove `draft: true` to publish):

```bash
hugo new content lectures/week-2/messages-and-signals/_index.md --kind lectures
hugo new content lectures/week-2/utility-plugin.md --kind lab
```

When a deck or handout exists, link the matching schedule item to it.

## Still to fill in

- Office hours (`content/syllabus.md` points to D2L)
- Signed syllabus PDF
- AI policy wording (marked TODO in the syllabus)
- Where portfolios are submitted (marked TODO in the portfolio page)
- Toolchain install and export menu labels, to check against the final plugdata
  0.9.4 (marked TODO in the week 1 setup and week 5 first export pages)

## Deploy

`.github/workflows/hugo.yml` builds and deploys to GitHub Pages on every push
to `main`, and rebuilds daily so the "this week" markers stay current.
