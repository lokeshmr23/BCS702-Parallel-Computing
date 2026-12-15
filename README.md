# BCS702 · Parallel Computing — free VTU exam-prep site

Static, dependency-free course site for **BCS702 Parallel Computing** — the
exam-preparation hub: **one exam preparation notes PDF per module (5 PDFs)** with a
**notes video for every module**, the **syllabus** and **text book**, and **two previous
question papers** — **11 free downloads** in total, all on Google Drive.

Branding and design are identical to the BCG701 / BCS701 / BIS701 / BAI702 sites: *VTU
Lecturer Notes by Dr. Lokesh M R*.

## What is on the page

| Section | Contents |
| --- | --- |
| Hero | Course title, facts (5 notes videos · 10 solved answers · 11 PDFs · ₹0), lazy Module-1 player, jump chips M1–M5 |
| `#downloads` | Three labelled groups: **Syllabus & reference** (syllabus, text book) · **Exam prep notes** (Module 1–5) · **Previous papers** (both papers + both answer keys) |
| `#notes` | 5 lazy YouTube player cards — each with its own **Notes PDF** link beside the video, plus a module strip for quick jumps |
| `#paper` | Two paper blocks: `#p1` Dec 25–Jan 26 (paper + answers PDFs; **no answer videos** — the page says so) and `#p2` June 26–July 26 (paper + answers PDFs + 5 solved-answer video cards, answers 1–10) |
| `#prepare` | 4-step routine (ends with attempting both papers), usage tips, final-week revision table, disclaimer |
| `#about` | About the course (fact grid) + about the lecturer + social pills |
| `#instructor` | Dr. Lokesh M R profile + social pills |
| `#resources` | YouTube · Telegram · WhatsApp · Instagram · GitHub |
| `#faq` | 7 questions — including "why does one paper have answer videos and the other only a PDF?" |

## Files

```
bcs702-exam-repo/
├── index.html                  the whole site (HTML + CSS + vanilla JS, one file)
├── dr_lokesh_professor_new.png portrait used by the instructor card / og:image
├── logo.svg / logo.png         VTU Lecturer Notes logo (header, footer, favicon)
├── render.yaml                 Render static-site blueprint
├── robots.txt                  allow all
├── README.md
├── .gitignore
└── .nojekyll                   harmless here; needed if you ever use GitHub Pages
```

Zip for download: `bcs702-exam-repo.zip`.

## Link table (verbatim — verified against the source table)

| Resource | Link |
| --- | --- |
| Syllabus | `drive.google.com/file/d/1AI_cKxqg1_RzwAx7yQJJSMsx4FwiRCQ2/view` |
| Text Book | `1cqLhjc6HAWM_MwHCgBWPrHTvzPBDx0iB` |
| Exam Prep Module 1–5 Notes | `1d6zmz7Ta9iYogHXd4Buxie5H9i_0pVfC` · `1b920FwrjgKn2Xu7BL9zVbKXyzCG-6Qfh` · `12Q2oqHoV1Jj2RNnWQBiF4tW9l-GnxZEZ` · `14uQdCxkIdZjmdQSbJByIS5W6GvJCAwOo` · `1m73fuBAl7rZnH-YNc3fQ3QqbOkXJs3JF` |
| Notes video M1–M5 | `Ykzbzpcyw9c` · `hoTEUR0o8sI` · `FIoJ1i_8WpQ` · `cD9YBzme0j4` · `BwF4wm8oLFU` |
| Dec 25–Jan 26 QP / Answers | `1S7fcgJGnPddlXX3r2iWCzCtNLJHxx2gh` / `1cfA8yMHN2bXkNjz5kjbo3hT0bspB74qd` |
| June 26–July 26 QP / Answers | `1z_1aOg-KQUb9dprRKwgNng-Dp-RnL6Tv` / `1i7BOjZJjNqpCNCo0nDS7t9Mza2rWkKkJ` |
| June 26–July 26 answer videos Q1–10 | `6mgQ_He021s` · `3pC0hxUnF-c` · `Q0dvNHuewgk` · `ZxS_gdaEUss` · `nmokL-H2vxQ` |

## Rebuild

The page is generated — do not hand-edit `index.html`.

```bash
python3 build_bcs702_exam.py      # writes bcs702-exam-site/index.html
```

The builder reads the design system from `bcs703-site/index.html` and keeps all
link data in one block at the top of `build_bcs702_exam.py`.

## Deploy

1. Push this folder as a new GitHub repository named `bcs702-parallel-computing`.
2. On Render: **New → Blueprint**, pick the repo — `render.yaml` creates the static site
   (publish path `.`, no build command).
3. The expected URL is `https://bcs702-parallel-computing.onrender.com/` — it is already
   set as `canonical` and `og:url` in `index.html`. If Render assigns a different
   subdomain (the name was taken), change `SITE_URL` in `build_bcs702_exam.py`, rebuild,
   and commit.

Full walkthrough with a pre-share checklist and troubleshooting table: see
`DEPLOY-GITHUB-RENDER.md`.

## Placeholders still open

- [ ] `[Add institution]` — instructor role line and footer (2 occurrences).
- [ ] Optional: a 1200×630 `og-image.jpg` for richer link previews.
