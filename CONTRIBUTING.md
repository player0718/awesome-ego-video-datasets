# Contribution Guidelines

Thanks for helping improve this repository.

The [README](README.md#overview) groups datasets and benchmarks into eight research themes and also lists surveys and tools. Keep entries concise and link to their sources.

## What To Update

1. Choose the theme that matches the main training objective or evaluation task. For example, a benchmark that asks which step comes next belongs under Planning, Procedures & Assistance.
2. Add each core dataset to its theme’s summary table and detailed entries, using the same name and date in both. Distinct data releases from one paper can have separate entries.
3. Give each dataset or benchmark one primary theme. Add an italic *See also* reference in other relevant themes and link directly to the primary entry.
4. List starred entries (⭐) first in summary tables, detailed entries, benchmark tables, and Papers & Surveys. Sort each group from newest to oldest and use alphabetical order for tied dates.

## Entry Rules

- Prefer official dataset, project, paper, benchmark, or code links.
- Keep descriptions factual and compact.
- Order available badges as `arXiv`, `Site`/`Project`, `Code`, and `🤗`.
- Use the publication date for the cited edition, the first submission date for an arXiv preprint, or the official data card or announcement date for a data release. Record only the verified precision (`YYYY-MM-DD`, `YYYY-MM`, or `YYYY`). Within each group, put a year-only entry after dated entries from that year, and a month-only entry after dated entries from that month.
- For resources documented by a data card or project page alone, enter `N/A` in the Paper column and link to the official resource.
- If a resource is not ego-only, say so directly in the description.

## Benchmarks

- Add benchmarks in the `### Benchmarks built on these datasets` table inside the relevant topic section.
- Use short capability labels and point to the official challenge, benchmark, or project page.
- Mark a starred dataset’s own benchmark suite with ⭐ in the benchmark table.
- Place related robot-only and simulation-only policy evaluations in [Related robot and simulation benchmarks](README.md#robot-simulation-benchmarks), after the core Human-to-Robot entries and benchmarks. Identify how the demonstrations or evaluation views were collected.
- Use the [3D motion generation subsection](README.md#3d-motion-generation-benchmark) for extensions whose primary output is a 3D motion sequence. Name the generated output.
- Apply the same ordering within each supplementary table and include the scale and official links of any accompanying dataset in its benchmark row.

## Pull Requests

Before opening a PR, check the following.

1. The rendered Markdown still looks correct on GitHub.
2. Every new dataset has one primary topic and any needed cross-links.
3. Badge links resolve to official resources.
4. Section ordering and topic framing remain intact.
5. No removed legacy files or old navigation references are reintroduced.

## Code Of Conduct

Please be respectful and constructive in issues and pull requests.
