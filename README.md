# Agentic Assessment Toolkit

Agentic Assessment Toolkit is a Python command-line tool for two related
workflows:

1. Benchmarking coding agents on university coursework.
2. Producing rubric-based grading assistance for student submissions.

Both workflows use the same assignment, reference solution, rubric, task
materialization, grading schema, and reporting machinery. A benchmark
submission comes from a coding agent. A student submission comes from an LMS
export. The toolkit is a thin layer over
[Harbor](https://github.com/harbor-framework/harbor), which runs the agents in
containers and stores their artifacts and trajectories.

Codex and Claude Code are supported as solvers, initial graders, and final
judges. Solving and grading are separate jobs, so either agent can grade the
other agent's work.

## Status and limitations

This is an actively developed research tool. Its command-line and data
contracts are documented and tested, but they may still change between
revisions.

The current security model is suitable for research over trusted
historical coursework. Grading reads untrusted submission content inside a
networked container that holds a model-provider credential. The grader is
instructed to inspect submissions without executing them, but that rule is not
enforced by a separate security boundary. Do not use the toolkit for
adversarial or institution-wide deployment without reviewing the security and
privacy model in [the design](docs/design.md).

This repository contains the toolkit only. Course materials, reference
solutions, student submissions, identity tables, credentials, and experimental
results are not included because they contain protected or institution-owned
data. The files under `tests/fixtures/` are synthetic and exist only to test the
software.

## Requirements

- A Linux x86_64 host, or an equivalent Docker environment. The shipped task
  images currently install x86_64 agent binaries.
- Python 3.12 or later. The installation commands below use Conda to create
  the Python environment.
- Git.
- Docker for live solve and grading jobs. Repository tests do not use Docker.
- A supported agent credential for live jobs. See
  [Authentication](docs/authentication.md).
- The host Codex CLI for course intake. Claude Code needs its host CLI only to
  create a subscription token.
- Pandoc 3.1.2 or later on the host for `aat export-results`. PDF rendering
  uses the Typst Python package installed with the toolkit and its bundled fonts.

## Installation

Create a Conda environment, clone the repository, and install the package in
editable mode:

```bash
conda create --name aat python=3.12 pip
conda activate aat

git clone ANONYMOUS_REPOSITORY_URL
cd agentic-assessment-toolkit
python -m pip install -e .
```

Run commands from the repository root. A bare configuration name resolves to
`configs/<name>.toml` relative to the current directory. An explicit config
path works from any directory.

For development, install the optional tools and run the full local check:

```bash
python -m pip install -e ".[dev]"
make check
```

## Data root

All real course data and generated results live in a data root outside this
repository. The default is `~/aat-data`. Use `--data-root PATH` for one command
or set `AAT_DATA_DIR` for a shell or environment.

Create the data root once:

```bash
aat init-data
```

Add `--git` to create it as a separate private Git repository. The complete
layout and immutability rules are in
[Data conventions](docs/data-conventions.md).

## Main workflow

The normal workflow processes all available courses and submissions:

```bash
aat intake --all
aat check-course --course SYN_COURSE1_F2025
aat ingest-submissions --all
aat solve --all --config codex-sol6-high
aat grade --from-solve codex-sol6-high --config codex-grader-sol6-high
aat grade --all --config codex-grader-sol6-high
aat report
```

These commands are incremental. Repeating the same sequence skips work that is
already complete and processes only new or incomplete items. Narrow a run with
`--course ID` and, where supported, `--assignment ID`.

Before a live run, check which credential the selected config will use:

```bash
aat check-auth --config codex-grader-sol6-high
```

Use `--dry-run` to inspect a selection without creating anything. Use
`--materialize-only` to write the Harbor tasks and job configuration without
launching Harbor. Both modes are offline and require no credential.

### Course intake

Place collected professor materials under `raw/<course_id>/` in the data root,
then run `aat intake`. Intake asks the host Codex CLI to create the structured
course tree, including a rubric draft for each material-backed assignment.
Intake defaults to `gpt-6.3-astra` with high reasoning effort. Override these with
`--model` and `--reasoning-effort`.

Review the generated course and `intake-notes.md`, then run `aat check-course`
until it reports no contract violations. Grading refuses an assignment without
an approved rubric. `aat check-course` also renders every handout, reference
solution, and rubric source the way the grading container does and lists any
file graders may misread. That check needs `poppler-utils` and LibreOffice
Writer and Impress on your machine (on Debian or Ubuntu:
`sudo apt install poppler-utils libreoffice-writer libreoffice-impress`);
without them it says which checks it skipped. See [Course intake](docs/course-intake.md) for the review
procedure.

### Student submission ingest

Place Brightspace download zips or Gradescope graded-copy zips under
`raw-submissions/<course_id>/`, then run `aat ingest-submissions`. Ingest is
deterministic code, not an agent. It normalizes submissions, assigns pseudonym
identifiers, stores the identity mapping under `tables/`, and removes
Gradescope grade-summary pages before a submission can reach a grader.

The command prints rows that need review and exits nonzero while anything is
skipped or frozen. Resolve ambiguous names and filenames in the course's
`manifest.toml`, then run the command again. The full contract is in
[Data conventions](docs/data-conventions.md), under "Submission ingest."

To ingest selected assignments without processing other ZIPs in the same course:

```bash
aat ingest-submissions --course SYN_COURSE1_F2025 --assignment HW11 --assignment HW12
```

For a merged class with different grading requirements, declare the eligible
rubric names in each affected assessment's `rubrics` array in `course.toml`.
Create one complete rubric per name and record verified enrollment in
`tables/<course_id>/enrollments.csv`, with columns `lms_username,rubric,source`.
Normal grading selects each student's rubric before materialization. Missing
membership blocks grading; filenames and attempted questions never determine
enrollment. Initial graders, final judges, and export use the same selection.
See [Data conventions](docs/data-conventions.md) for the exact contract.

#### Brightspace downloads

If you are using Brightspace, download one submission ZIP per assignment:

1. In the course, open **Assignments**, then the assignment being graded.
2. Open the **Users** tab. Clear search and evaluation-status filters. Select
   the intended class or section and apply the filter, if applicable.
3. Select all submissions in that scope and click **Download**. Check that the
   selection includes every results page, not just the visible students. Use
   the all-results selection or increase the page size if needed.
4. Download the ZIP into `raw-submissions/<course_id>/` in the data root. Keep
   its original filename, folder names, and structure; do not unzip it.

The supported layout has upload folders at the ZIP root, named
`<person>-<assignment> - <username> <Display Name> - <date time>`. Group
submissions and text-only submissions without downloaded files are outside
this workflow. The toolkit cannot detect submissions left out of a download;
check completeness before treating any student as missing.

For [exporting final grades](#export-final-results-to-brightspace), also save
one actual grade-export CSV per assignment:

1. Open **Grades > Enter Grades > Export**. Under **Export Grade Items For**,
   choose **All users**, or the same section as the submission download, and
   click **Apply** if shown. Include students without submissions.
2. Set **Key Field** to **Username** and **Grade Values** to **Points grade**.
   Leave **Grade Scheme** off and the **User Details** checkboxes unchecked.
3. Under **Choose Grades to Export**, select only the numeric grade item for
   this assignment. Click **Export to CSV**, then **Download**, and save it
   beside the ZIP in the data root. Keep the header intact: it supplies the
   exact grade-item name and maximum points. Use the actual class export,
   not `Grades_Sample_Import_File.csv` from the Import screen.

### Solving and grading

`aat solve` materializes one Harbor task per selected assignment. A separate
`aat grade` job grades either verified solver artifacts or normalized student
folders. Every grading produces structured per-criterion scores and a Markdown
justification.

Initial graders can be followed by a final judge. The judge receives a fixed
number of stored initial gradings and independently reconciles them against the
submission:

```bash
aat grade --all --config codex-judge-sol6-high \
  --context-from codex-grader-sol6-high --gradings 3
```

Use `--repeats N` to ensure each selected item has N valid trials. Use `--force`
to add new trials even when an item is already complete. Existing trials are
never overwritten.

Both the initial grader and final judge start with a mandatory preflight over
the submission, assignment, reference solution, and rubric source. It converts
Word, PowerPoint, OpenDocument, and RTF files to PDF with LibreOffice, then
renders every page and extracts every embedded image, so worked answers pasted
as images, equations, and diagrams are read from page images. Originals remain
unchanged.

### Export final results to Brightspace

After final judging, `aat export-results` creates a fresh directory containing
`feedback.zip`, a staff-only `manifest.json`, and, for gradebook exports,
`grades.csv`. It reads stored
results across jobs, so successful retries contribute without rerunning models.
The CSV and each student's PDF use the same final judgment.

```bash
aat export-results --course COURSE_ID --assignment HW1 \
  --config codex-judge-sol6-high \
  --context-from codex-grader-sol6-high --gradings 3 \
  --submissions-zip '/path/to/Assignment 1 Download.zip' \
  --grade-export '/path/to/GradesExport.csv'
```

Use the original Brightspace submission ZIP and an actual grade export with
**Username**, **Points grade**, and exactly one numeric grade item. The CSV
supplies the full roster, exact grade-item name, and maximum points. It is not
the sample import CSV. Repeat `--submissions-zip` if the assignment spans
multiple downloads. Complete submission ingest before exporting.

For an assignment without a gradebook item, use `--feedback-only` instead of
`--grade-export`:

```bash
aat export-results --course COURSE_ID --assignment PROJECT00 \
  --config codex-judge-sol6-high \
  --context-from codex-grader-sol6-high --gradings 3 \
  --submissions-zip '/path/to/Stage 0 Download.zip' \
  --feedback-only
```

This exports feedback only for students in the supplied ZIPs, matched through
the ingest identity table. Nonparticipants need no zero or omission decision.
PDFs label the raw rubric total, including earned bonus points, as a diagnostic
score against the rubric base maximum. No five-percentage-point grade adjustment
or gradebook scaling applies, and no `grades.csv` is produced. The score is not
a course grade or an approval decision. `--grade-export`, `--zero-missing`, and
`--can-exceed` cannot be combined with this mode. Both modes reuse stored final
judgments and require no regrading.

For reviewed resubmissions, record an exact upload selection in the course's
`manifest.toml` and rerun ingest. Export uses that same selection and records
the excluded uploads. See [upload selection rules](docs/data-conventions.md#submission-ingest).

Missing or ambiguous judgments block export. Use `--zero-missing` only after
confirming the downloads are complete and roster students without a submission
should receive zero. Submitted work with failed grading still needs a successful
judgment. `--allow-partial` explicitly omits unresolved students from both upload
files and lists them in the manifest. This also applies to submitted students
with unresolved judgments in feedback-only mode; missing or ambiguous judgments
block that export by default. Multiple eligible judgments require
`--trial JOB/TRIAL`; multiple stored config versions require the displayed
identity selectors. Bonus grades above the gradebook maximum require Brightspace's
**Can Exceed** setting and `--can-exceed`.

Outputs default to `analysis/exports/` in the data root. `--out PATH` selects
another parent directory outside the repository and source-data trees. Each run
creates a new snapshot, including when you rerun the same command after grading
more students. Read [the export contract](docs/design.md#brightspace-results-export)
for selection, validation, and PDF details.

For alternative versions of one assessment, use repeated `--variant ID=ZIP`
options instead of `--assignment` and `--submissions-zip`. Repeating an ID
adds another download for that version. This exports one combined `grades.csv`
and a separate `feedback_<ID>.zip` per version, all addressed to the same
Brightspace assignment. A student appearing in more than one version blocks
export. The destination's numeric `db=` ID is required:

```bash
aat export-results --course COURSE_ID \
  --variant 'EXAM1=/path/to/Exam A.zip' \
  --variant 'EXAM1B=/path/to/Exam B.zip' \
  --brightspace-assignment-id 12345 \
  --config codex-judge-luna6-max \
  --context-from codex-grader-luna6-max --gradings 5 \
  --grade-export '/path/to/Exam grade export.csv' \
  --score-policy earned-points --allow-partial
```

The default `--score-policy scaled` retains the ordinary adjustment and scale
conversion. Select `earned-points` when rubric points already use the course's
earned-point scale, such as 110 available points graded out of 100. It adds up
to 5% of the gradebook maximum, stops the adjustment at that maximum, and
preserves earned totals above it without rescaling. With a 100-point grade item,
60 becomes 65, 98 becomes 100, and 105 stays 105. Scores above the maximum still
require `--can-exceed` and the corresponding Brightspace setting.

The destination override changes feedback folder names only. It retains each
student's internal LMS person ID and uses the destination assignment ID;
source archives, normalized submissions, and recorded gradings stay unchanged.
Prepared scan archives with placeholder assignment ID `0` require this override.
No student upload is required to construct these feedback folders; verify
attachment for one student in the target Brightspace instance before bulk release.
`--allow-partial` omits unresolved recipients from the CSV and ZIPs, records
them in `manifest.json`, and never substitutes zero. Review those omissions.

Upload the **feedback ZIPs** through the assignment's **Add Feedback Files**. Import
**grades.csv** through **Grades > Enter Grades > Import**, matching the existing
grade item. Keep **manifest.json** locally. Review both files before import:
Brightspace synchronizes imported grades for linked assignments as published
feedback. See [D2L's grade import documentation](https://community.d2l.com/brightspace/kb/articles/3538-importing-grades)
and [the feedback attachment workflow](https://community.d2l.com/brightspace/kb/articles/5175-evaluate-assignments-using-the-assignments-tool).
The maintainer validates a small upload in the target Brightspace instance;
repository checks cover local generation only.

## Experiment configurations

Committed configs live under [`configs/`](configs/). Selection, repeat count,
concurrency, and dry-run behavior are command-line options. Agent, model,
reasoning effort, prompt, rubric, and agent arguments belong to the config and
form part of its recorded identity.

For scanned work, initial graders and final judges score readable answers
and flag illegible answers in `justification.md` for staff review. When
judging, set `--context-from` to the initial grader config used for those
submissions.

Initial-grader and final-judge configs use the same model matrix:

| Model and reasoning | Initial grader | Final judge |
| --- | --- | --- |
| GPT-6 Sol, high | `codex-grader-sol6-high` | `codex-judge-sol6-high` |
| GPT-6 Luna, high | `codex-grader-luna6-high` | `codex-judge-luna6-high` |
| GPT-6 Luna, max | `codex-grader-luna6-max` | `codex-judge-luna6-max` |
| Opus 5.5, high | `claude-grader-opus5-5-high` | `claude-judge-opus5-5-high` |
| Opus 5.5, max | `claude-grader-opus5-5-max` | `claude-judge-opus5-5-max` |
| Sonnet 5, high | `claude-grader-sonnet5-high` | `claude-judge-sonnet5-high` |
| GPT-5.6 Sol, high | `codex-grader-sol-high` | `codex-judge-sol-high` |
| GPT-5.6 Luna, high | `codex-grader-luna-high` | `codex-judge-luna-high` |
| GPT-5.6 Luna, max | `codex-grader-luna-max` | `codex-judge-luna-max` |
| GPT-5.6 Terra, high | `codex-grader-terra-high` | `codex-judge-terra-high` |
| Opus 5, high | `claude-grader-opus5-high` | `claude-judge-opus5-high` |
| Opus 5, max | `claude-grader-opus5-max` | `claude-judge-opus5-max` |

The solve configs are `codex-sol6-high`, `claude-opus5-5-high`, and
`claude-sonnet5-high`. The earlier `codex-high` and `claude-opus5-high`
configs remain available for comparisons with GPT-5.6 Sol and Opus 5.

For a rubric experiment, `aat grade --rubric NAME` selects
`rubrics/<assignment_id>/NAME.md`. The rubric name and bytes enter the config
and item identities, so results from different rubric variants never pool.

## Reporting and inspection

`aat report` reads stored Harbor jobs and writes one timestamped report
directory under `analysis/` in the data root. It contains tidy trial and
criterion tables, benchmark and grading summaries, failure accounting, review
queues, a Markdown report, and provenance. Use `--out PATH` to choose another
destination outside this repository.

For staff review, add `--include-identities`:

```bash
aat report --course COURSE_ID --assignment ASSIGNMENT_ID --include-identities
```

This adds `display_name` and `lms_username` beside `student_id` in student-level
CSVs and Markdown tables, using the local course identity table. The default
does not read identity tables or add these columns. Missing mappings leave
blank identity fields and are listed in the report and provenance. Grades
and stored grading artifacts are unchanged; no regrading is needed.

Harbor can inspect one job or a whole stage:

```bash
harbor view ~/aat-data/grading/20260801T044338Z__codex-grader-sol-high__44292e75
harbor view ~/aat-data/solving
```

Do not use Harbor's upload suggestion for real coursework unless every input,
submission, result, and transcript is authorized for disclosure or has been
sanitized.

Optimization tasks can use a Gurobi WLS license mounted from outside both the
repository and data root. See [Gurobi WLS setup](docs/gurobi.md).

## Documentation

- [Authentication](docs/authentication.md): Codex and Claude Code credential
  setup and selection.
- [Course intake](docs/course-intake.md): raw professor materials to a reviewed
  course tree.
- [Data conventions](docs/data-conventions.md): data-root layout, course and
  submission contracts, privacy boundaries, and immutability.
- [Design](docs/design.md): implemented decisions, task contracts, identities,
  results, statistics, and CLI behavior.
- [Gurobi WLS setup](docs/gurobi.md): licensed optimization runs.
- [Roadmap](docs/roadmap.md): work deferred until a concrete need appears.

## Development

`make check` runs formatting verification, linting, strict type checking, and
the deterministic offline test suite. Useful individual targets are
`make format`, `make lint`, `make typecheck`, `make test`, and `make package`.

Live Harbor runs, Docker builds, and model-provider calls are intentionally not
part of repository validation.

## License

Agentic Assessment Toolkit is licensed under the Apache License 2.0. See
[`LICENSE`](LICENSE).
