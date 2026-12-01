# Resume tailoring

The public resume is a one-page full-stack application resume with ViralSignal (Reachspan product),
SoloMock, Gasolytics, and Amex Roofing. The complete collection of `resume` records in
`src/lib/projects.data.json` is the editable master. A project's homepage
placement does not determine whether a resume profile selects it.

## Generate a resume

The existing command continues to update `public/resume.pdf`:

```sh
make resume
```

Use a separate output path for a tailored application:

```sh
python3 scripts/build-resume.py /tmp/To-Yin-Yu-Resume-Frontend.pdf --profile frontend
```

The generator needs Python 3.10+, WeasyPrint 70.0, pypdf 6.10.0, and the
native Pango libraries. Install build dependencies in a virtual environment:

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r scripts/requirements-resume.txt
make resume PYTHON=.venv/bin/python
```

On Ubuntu, install `libpango-1.0-0`, `libpangoft2-1.0-0`, `libharfbuzz0b`,
and `libharfbuzz-subset0` first. On macOS,
install Pango with `brew install pango`; an Apple Silicon Python environment may
also need `DYLD_FALLBACK_LIBRARY_PATH=/opt/homebrew/lib`. See the maintained
[WeasyPrint installation instructions](https://doc.courtbouillon.org/weasyprint/stable/first_steps.html#installation)
for other platforms. These dependencies are only used during PDF generation and
validation; the website serves the committed static PDF.

The renderer uses semantic HTML generated in memory from the existing facts.
Public Sans is bundled under its OFL license in `scripts/fonts/` and embedded in
the PDF with Unicode mappings. No network fetches or system fonts are needed
when generating the resume. ReportLab was replaced because its automatic PDF
tagging is a commercial ReportLab Plus feature.

The output is written to a staging file beside the destination, checked, and
atomically replaced only after it passes. A failed build preserves the previous
file and removes its staging file. Unchanged inputs produce identical bytes
within the same installed rendering toolchain. Font shaping library differences
between operating systems can change PDF bytes; CI compares source content and
structure rather than demanding byte equality with the committed Mac build.

## Profiles

| Profile    | Project order                              | Emphasis                                                       |
| ---------- | ------------------------------------------ | -------------------------------------------------------------- |
| `default`  | ViralSignal → SoloMock → Gasolytics → Amex | Full-stack product, realtime AI, data systems, client delivery |
| `frontend` | Gasolytics → SoloMock → Amex               | Interactive UI and client-facing pages                         |
| `product`  | Amex → Gasolytics → SoloMock               | Useful flows and product delivery                              |
| `ai`       | SoloMock → ViralSignal → Gasolytics        | Realtime AI, AI-assisted product features, web engineering     |
| `backend`  | all-in-one-URL → Amex → SoloMock           | Data services, auth, APIs, integrations                        |

The AI profile leads with SoloMock's OpenAI Realtime API work, followed by
ViralSignal's AI-assisted relevance checks and drafting. It does not imply
that every selected project uses AI, claim Claude API experience, or describe
Amex's disputed AI chat feature. Job Fit stays outside these presets until its
current runtime and precise document-privacy wording are reconciled. Role
profiles adapt the selection and skills, not the underlying facts. They are
starting points for a real posting, not a guarantee of suitability for every
role with that label.

## Edit the master

Edit project facts only in `src/lib/projects.data.json`. Selected records use:

- `resume.id`: a unique, stable selector such as `amex-roofing`; it does not change
  the project's public URL.
- `resume.relationship`: `Client project`, `Independent product`, or `Reachspan product`.
- `resume.title`, `resume.date`, `resume.stack`, and exactly two `resume.bullets`.
  Existing HTML entities are accepted as text; formatting markup is not needed.
- The parent project's `live` link, falling back to `github`. The displayed link
  and PDF annotation derive from that URL, not a separate HTML override.

The generator's `PROFILES` contains presentation choices: project IDs in order,
role headings, and skills emphasis. It does not duplicate project bullets.
Existing master entries can remain unselected. `resume.order` is legacy master
metadata; the explicit profile order controls the PDF. Hidden, missing, or
incomplete selected records cause the build to fail.

Keep the heading accurate. All selected work sits under "Independent projects",
which describes self-directed work and is not a job title. The resume lists no role
at Reachspan; it appears only as the relationship label on its product. Amex appears
as a client project, and no paid contract or title at Amex is inferred. Keep existing
year dates until exact dates are supported.
Do not add problem counts from a different SoloMock version, hard global cost-cap
claims, Amex Solar/AI-chat claims, blanket Job Fit “stores nothing” language, or
unmeasured business results.

## Layout and checks

The document uses one Letter page, a single reading column, 10.5 pt body text
with 13.5 pt leading, and explicit separation between projects. Contact details
are unchanged apart from "Open to relocation", which moved from the summary to
the location line. Each project shows its relationship, year, link and stack on
one line under the title. The default profile selects four projects and fills the
page, so its summary takes two lines. If new content overflows, edit the copy or
project selection before reducing the type size. The checks count the selected
projects, so a profile can select three or four.

Every generation checks page size/count, full project bullets, source link
destinations, actual heading hierarchy, semantic bullet lists, English language,
structure-based tab order, visible content coverage, annotation ownership, and
embedded Unicode fonts. It traverses the tag tree and extracts the marked
content in logical order; a `Tagged: yes` metadata flag alone is insufficient.
The regression tests compare the complete semantic reading order with source
HTML for every profile and for the committed public PDF. They also deliberately
break tags, language, linked annotations, Unicode mappings, and reading order
to ensure these regressions are rejected.

The current default PDF passed veraPDF 1.30.2's PDF/UA-1 machine-verifiable
profile (106 rules, 5,938 checks, zero failures). This is not a substitute for
manual assistive-technology testing, a universal PDF/UA certification, or an ATS
parsing guarantee. The checks do not test external website availability.

For an independent validation after renderer, font, or layout changes, install
[veraPDF](https://docs.verapdf.org/install/) and run:

```sh
verapdf --flavour ua1 --format text public/resume.pdf
```

Run the focused regression checks after generator or profile changes:

```sh
python3 -m unittest discover -s scripts -p 'test_resume.py'
```

After factual or visual changes, render and inspect the entire produced page at
a normal reading size. Check bold weights, line breaks, metadata, links, and the
absence of clipping. Inspect the chosen profile rather than assuming that a
successful default render proves every variation. Use the existing website's
`/resume.pdf` link for the public version; keep tailored PDFs separate. Update
`HANDOVER.md` alongside source changes as required by the repository.

## ViralSignal master entry

ViralSignal is a `resumeOnly` project record, not an employment entry or a new public portfolio route. The default full-stack preset selects it first, before SoloMock, Gasolytics and Amex Roofing. The AI preset selects it second, after SoloMock. The product preset retains Amex, Gasolytics and SoloMock. The record labels the relationship Reachspan product and is dated 2026. Its bullets describe the actual contribution: from September 2026, auditing and reworking an app that already existed, with AI coding agents like every project here. Do not describe the application as built from scratch, and do not call its credit system billing. The wording makes no claim about the landing-page design, users, or revenue.

## AI assistance

Every project on the resume is built AI-native, and the resume says so. The candidate's own description, given on December 1, 2026: AI agents write most of the code; the candidate can write simple code, plans each feature, and reviews, tests and fixes the code before deploying it and keeping it running. The wording follows from that:

- Every title line says "(AI-native)". The default reads "Full-Stack Developer (AI-native)", the title the candidate chose.
- The shared summary says the code is built with AI coding agents, names Claude Code and Codex, and names the candidate's part: planning, review, testing and fixes, in apps the candidate ships and maintains.
- Every profile's skills begin with the same `AI coding tools` row (`AI_TOOLS` in the generator) and end with the shared `Spoken languages` row. Keep both when tailoring.
- Bullets lead with what was built and what was checked, the way the candidate describes the work. The summary states the method once, so the bullets do not repeat it.

Do not imply that the candidate hand-writes most of the code. Do not shrink the candidate's part to "directing" agents either: that wording, used from November 25 to December 1, read as "does not code" to fast resume screens.

## Gasolytics traffic figure

The Gasolytics bullet cites about 10,000 visitors a month in September and October 2026. The source is Vercel Web Analytics (10,748 and 9,808 visitors). The figure is dated on purpose: traffic has been lower since, so do not present it as current.
