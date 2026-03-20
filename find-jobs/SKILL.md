---
name: find-jobs
description: Search for jobs using the go-jobs CLI, tailor a Typst resume to each posting, and compile PDFs. Trigger on /find-jobs, "find me jobs", "search for jobs", "tailor my resume to job postings", or "generate tailored resumes".
---

# find-jobs

Search for jobs, tailor a resume to each one, and compile PDFs — all from the command line.

**Uses:** [`go-jobs`](https://www.npmjs.com/package/@justestif/go-jobs) CLI + [Typst](https://typst.app/)

---

## Prerequisites

Before first use, confirm these are installed:

```
go-jobs --version
typst --version
pdftotext -v   # part of poppler-utils
```

If `go-jobs` is missing: `npm install -g @justestif/go-jobs`
If `typst` is missing: https://github.com/typst/typst#installation

---

## Configuration

Config is stored in `.find-jobs.json` in the current working directory. One config per resume project.

### Config schema

```json
{
  "resume_path": "./resume.typ",
  "canvas_path": "./canvas.md",
  "go_jobs_base_url": "https://your-go-jobs-instance.example.com",
  "output_dir": "./output",
  "template_path": "./template.typ",
  "active_profile": "default",
  "profiles": {
    "default": {
      "query": "backend engineer Go TypeScript",
      "role": "engineering",
      "seniority": "mid",
      "preferences": ["Go", "TypeScript", "Node.js", "backend", "API", "platform"],
      "skip": []
    }
  }
}
```

### `active_profile`

Points to the profile in `profiles` to use when no `--profile` flag is given.

### Profile fields

| Field | Description |
|---|---|
| `query` | Search string passed to `go-jobs search --query` |
| `role` | Role filter (`engineering`, `design`, `product`, etc.) |
| `seniority` | Seniority filter (`junior`, `mid`, `senior`) |
| `preferences` | Technologies/keywords to prefer when ranking results |
| `skip` | Keywords that disqualify a job (e.g. `["crypto", "pure infra"]`) |

---

## Usage

```
/find-jobs [num_jobs=5] [days=14] [--profile <name>] [--setup] [--add-profile]
```

| Flag | Default | Description |
|---|---|---|
| `num_jobs` | 5 | Number of tailored resumes to produce |
| `days` | 14 | Only consider jobs posted within this many days |
| `--profile` | `active_profile` from config | Which search profile to use |
| `--setup` | — | Re-run the setup wizard |
| `--add-profile` | — | Add a new search profile to the config |

---

## Step 0 — Load config

Check for `.find-jobs.json` in the CWD.

**If found:** load it. If a `--profile` flag was given, use that profile. Otherwise use `active_profile`. Confirm the profile name with the user before proceeding.

**If not found (or `--setup` was passed):** run the setup wizard below, then continue.

**If `--add-profile` was passed:** skip to the Add Profile flow, then exit.

---

## Setup Wizard

Run this when `.find-jobs.json` does not exist or `--setup` is passed.

Ask the user for each of the following. Show the suggested value in brackets — accept it on Enter.

1. **Resume path** — path to the `.typ` resume file
   _Suggest: `./resume.typ` if it exists in CWD_

2. **Canvas/career doc path** — full career document (any format: `.md`, `.txt`, `.pdf`)
   _Suggest: `./canvas.md` if it exists_

3. **go-jobs base URL** — the URL of their go-jobs instance
   _No default. Example: `https://jobs.example.com`_

4. **Output directory** — where compiled PDFs will be saved
   _Suggest: `./output`_

5. **Typst template** — path to a `template.typ` file
   _If the user has none, write the bundled default template (from the same directory as this SKILL.md) to `./template.typ` and use that path_

6. **Search profile** — ask the user to describe their target role (tech stack, seniority, role type)
   _Read the canvas doc first. Suggest a profile based on what you find. Let the user confirm or edit each field._
   _Profile name: ask the user, default `"default"`_

After collecting all values, write `.find-jobs.json` and confirm to the user.

---

## Add Profile Flow

Run when `--add-profile` is passed.

1. Load `.find-jobs.json` (error if not found — run setup first)
2. Read the canvas doc
3. Ask the user to describe the new profile target (or let them free-form describe it)
4. Suggest a full profile object based on the canvas + their description
5. Ask for a profile name
6. Ask if this should become the new `active_profile`
7. Merge into `.find-jobs.json` and save

---

## Step 1 — Fetch the Job Coach framework

```
go-jobs --base-url <go_jobs_base_url> system-prompt
```

Read this output fully. It defines how to analyze job fit and tailor content. Use it as your framework for all resume tailoring in Step 3.

---

## Step 2 — Search for jobs

```
go-jobs --base-url <go_jobs_base_url> search \
  --query "<profile.query>" \
  --role <profile.role> \
  --seniority <profile.seniority> \
  --posted-within <days>d \
  --limit <num_jobs * 4> \
  --format json
```

### Pick the best `num_jobs` matches

Score each result against the active profile:

- **Prefer** jobs that mention technologies in `profile.preferences`
- **Skip** jobs that match any term in `profile.skip`
- **Skip** jobs that require significantly more experience than the seniority level implies (e.g. "8+ years required" for a mid-level profile)
- Rank by keyword overlap with `profile.preferences` + recency

Tell the user which jobs you selected and why (one line each). Confirm before proceeding, or let them swap any out.

---

## Step 3 — Tailor resume for each job

For each selected job:

### 3a. Extract job description

From the search results JSON, use the `Description` field for this job. Strip HTML tags.

### 3b. Read source documents

- Resume: `<config.resume_path>`
- Canvas: `<config.canvas_path>`

### 3c. Apply the Job Coach framework

Using the system prompt from Step 1, analyze the job description against the canvas and produce a tailored `resume.typ`:

- Reorder or rewrite bullets to surface the most relevant experience first
- Add keywords from the job description that appear (truthfully) in the canvas
- Adjust the skills section to match the job's tech stack
- Keep the same Typst template structure (`#import "template.typ": ...`)
- Do NOT fabricate anything — only use what's in the canvas

### 3d. Derive output path

```
slug = company name → lowercase, spaces replaced with hyphens
id8  = first 8 characters of the job's ID field
dir  = <output_dir>/<slug>-<id8>/
```

### 3e. Compile

```bash
mkdir -p <dir>
cp <config.template_path> <dir>/template.typ
# write tailored resume to <dir>/resume.typ, then:
typst compile <dir>/resume.typ <dir>/Firstname_Lastname_Resume.pdf
```

Use the candidate's actual name from the canvas for the PDF filename (spaces replaced with underscores).

### 3f. Verify

```bash
pdftotext <dir>/Firstname_Lastname_Resume.pdf - | head -5
```

If this fails or returns empty output, note the error and continue to the next job.

---

## Step 4 — Results table

After all jobs are processed, output:

| # | Company | Job Title | Job ID | Job Posting | PDF |
|---|---------|-----------|--------|-------------|-----|
| 1 | ... | ... | ... | [Link](url) | `output/...` |

Also list any jobs that failed to compile and the reason.

---

## Notes

- Never fabricate resume content. The canvas is the only source of truth.
- If the canvas is thin on a topic the job emphasizes, note the gap in the results table rather than inventing content.
- The `template.typ` in the output folder must be a sibling of `resume.typ` for the Typst import to resolve correctly.
- Re-running `/find-jobs` does not overwrite existing output folders — it creates new ones.
