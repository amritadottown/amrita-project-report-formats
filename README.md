# Project Reports for Amrita University

Report templates for B.Tech project courses at Amrita School of Computing and Amrita School of Artificial Intelligence, Bengaluru.

Available in Word, LaTeX and Typst.

## What it looks like

[![Three title pages: CSE, CSE-AI and AIDS](docs/preview-courses.png)](typst/preview.pdf)

[![Table of contents and a chapter page](docs/preview-pages.png)](typst/preview.pdf)

## Try it

One command installs Git and Typst if missing, clones the template into `~/amrita-report-demo`, compiles the demo and opens it.

**Linux / macOS**

```sh
u=https://raw.githubusercontent.com/nithitsuki/amrita-project-report-formats/main/scripts/bootstrap.sh; f="${TMPDIR:-/tmp}/amrita-bootstrap.sh"; rm -f "$f"; if command -v curl >/dev/null 2>&1; then curl -fsSL "$u" -o "$f" || true; fi; if [ ! -s "$f" ] && command -v wget >/dev/null 2>&1; then wget -qO "$f" "$u" || true; fi; if [ -s "$f" ]; then bash "$f"; else echo "Could not download the bootstrap script. Install curl or wget and check the repository URL."; fi
```

**Windows (PowerShell)**

```powershell
$u='https://raw.githubusercontent.com/nithitsuki/amrita-project-report-formats/main/scripts/bootstrap.ps1'; $p=Join-Path $env:TEMP 'amrita-bootstrap.ps1'; Remove-Item $p -Force -ErrorAction SilentlyContinue; if (Get-Command curl.exe -ErrorAction SilentlyContinue) { curl.exe -fsSL $u -o $p }; if ((Test-Path $p) -and ((Get-Item $p).Length -eq 0)) { Remove-Item $p -Force }; if (-not (Test-Path $p) -and (Get-Command wget.exe -ErrorAction SilentlyContinue)) { wget.exe -qO $p $u }; if (-not (Test-Path $p)) { Invoke-WebRequest -UseBasicParsing $u -OutFile $p }; if (Test-Path $p) { powershell -NoProfile -ExecutionPolicy Bypass -File $p } else { Write-Host "Could not download the bootstrap script. Install curl or wget and check the repository URL." }
```

Run it again to pull updates. It never overwrites your `report.typ`.

### Choose your programme

Set `course` in `demo/report.typ`:

```typ
#let course = "CSE" // "CSE" | "CSE-AI" | "AIDS" | "custom"
```

Then compile:

```sh
cd amrita-report-demo/demo
typst compile report.typ
```

The cover picks the roll-number prefix, degree, branch, school and footer for the programme.

### Custom programme

Set `course` to `"custom"` and fill `custom` with `roll-prefix`, `degree`, `branch`, `school` and `footer`. `branch` is an array; add a second string for a two-line branch name.

For a built-in programme, `overrides` changes any single field.

### Your details

Set `title`, `guide`, `month` and `students`. Leave `students` as `none` to keep the placeholder rows for your programme, or pass `(roll, name)` pairs.

## Guidelines

From the project coordinators' circular of 13 October 2026.

- Follow the template strictly. Deviations are rejected.
- Replace all red placeholder text with your details.
- Turnitin similarity under **10%**; AI-generated content under **20%**.
- Submit **(team size + 1)** spiral-bound copies, signed by the guide.

## Format differences

Word, LaTeX and Typst differ slightly in page count and line breaks. Pick one format and use it throughout.

## Course-project reports

A separate course-project format is included for courses that ask for it rather than the main project report. It has no Word version; use `latex/Course-Project.tex` or `typst/course-report.typ`.

Run the demo with `--course` (Linux/macOS) or `-Course` (Windows).

## Disclaimer

These templates were circulated by the UG Project Coordinators at Amrita School of Computing and Amrita School of Artificial Intelligence, Bengaluru. This is not an official Amrita repository. Contact your project coordinator for authoritative instructions.
