<p align="center">
  <img src="https://github.com/EIvimeyCook/TADA-Wiki/blob/main/assets/Wizard.png" width = "200"/>
</p>

<h1 align="center">TADA-Wiki</h1>

<p align="center">
  <em>Best practice for sharing analytical code: a bookdown wiki built on the
  TADA guidelines.</em>
</p>

<p align="center">
  <a href="LICENSE"><img alt="Code: MIT" src="https://img.shields.io/badge/code-MIT-blue.svg"></a>
  <a href="LICENSE-data.md"><img alt="Content: CC BY 4.0" src="https://img.shields.io/badge/content-CC%20BY%204.0-lightgrey.svg"></a>
  <img alt="Built with bookdown" src="https://img.shields.io/badge/built%20with-bookdown-1f6feb.svg">
</p>

---

## Description

The TADA-Wiki is a practical reference on **how to share the analytical code
behind a paper** so that someone else can actually run it.

It is built around **TADA** (Transferable, Available, Documented, Annotated) and
sets those four guidelines alongside the practices that go with them: metadata,
licences, repository choice, the SORTEE guidelines for data and code quality
control, and code review.

The wiki exists because the gap between policy and practice is wide. In ecology
and evolutionary biology, 88% of journals in a sample of 95 had code-sharing policies by 2024, yet
only 5–35% of articles share code. Shared code often does not run either: of
over 9,000 R files archived in the Harvard Dataverse, 74% failed to run without
error. TADA sets a **minimum standard** aimed at that gap, and is achievable by
researchers at any level of coding experience.

Read it at: <https://eivimeycook.github.io/TADA-Wiki/>

## Contents

| Chapter | What it covers |
|---|---|
| Welcome | Quick links to the most-used sections and the four TADA principles |
| About this wiki | What the wiki is, the evidence for it, who it is for, where the guidance comes from, who maintains it |
| Start here | Pre-submission checklist, project layout, three common causes of failure |
| TADA at a glance | Why TADA exists, the evidence, how it maps onto FAIR |
| Transferable | File types, relative paths, `here` / `pyprojroot`, dependency managers, containers and workflow managers |
| Available | Persistent identifiers, why GitHub is not an archive, repository comparison, embargoes, and how to anonymise data and code for double-blind review on each platform |
| Documented | The README field by field, a worked example, choosing and attaching code and data licences |
| Annotated | Chunk-level comments, signposting, collapsible sections, dynamic documents (R Markdown, Quarto, Jupyter) |
| Data & code sharing | Raw vs processed data, file formats, metadata, licences in brief |
| The SORTEE guidelines | The six stages a data editor checks, common failures, advice for authors |
| Code review | The four Rs, when review happens, running a code club, a reviewer's script |
| Further reading | Guides, tools, repositories, communities |
| Glossary | Plain-language definitions of the terms used across the wiki |
| Contribute | How to add a page, with a template |
| References | Everything cited |

## Sources

The wiki is a synthesis of three papers:

- **Ivimey-Cook, E. R., Culina, A., Dimri, S., Grainger, M. J., Kar, F.,
  Lagisz, M., Moran, N. P., Nakagawa, S., Roche, D. G.,
  Sánchez-Tójar, A., Tattan, S., Windecker, S. M., & Pick, J. L.** (2025b). *TADA! Simple
  guidelines to improve analytical code sharing for transparency and
  reproducibility.* EcoEvoRxiv (preprint). <https://doi.org/10.32942/X2D93K>.
  Example repository, base project-level DOI (otherwise known as a concept DOI
  on Zenodo): <https://doi.org/10.5281/zenodo.20752886> (on GitHub:
  <https://github.com/EIvimeyCook/TADA>)

- **Pick, J. L., et al.** (2026). *The SORTEE guidelines for data and code
  quality control in ecology and evolutionary biology.* Peer Community Journal
  6: e20. <https://doi.org/10.24072/pcjournal.687>

- **Ivimey-Cook, E. R., et al.** (2023). *Implementing code review in the
  scientific workflow: Insights from ecology and evolutionary biology.* Journal
  of Evolutionary Biology 36: 1347–1356. <https://doi.org/10.1111/jeb.14230>

Where the wiki extends beyond these papers, with worked examples, comparison
tables, checklists and the reviewer's script, that material is the wiki's own
rather than a finding of the papers. Practical advice of this kind is flagged in
a **Wiki Tip** box, or introduced with one, and claims from the papers are cited inline. That separation is
the sourcing rule for contributors.

Every claim taken from the source papers, or from other published work, is
linked inline: click a citation to go to its DOI, or hover over it to see the full
reference (title, journal, DOI) without leaving the page.

## Contributing

Corrections, additions and new chapters are all welcome — especially
language-specific guidance and adaptations to disciplines beyond ecology and
evolutionary biology.

- **Something wrong or out of date?** Open an
  [issue](https://github.com/EIvimeyCook/TADA-Wiki/issues).
- **Adding a page?** The *Contribute* chapter on the wiki has the full
  conventions — cross-references, callouts, tabs, the sourcing rule above, and
  how to register a new chapter.

## Citation

If this wiki is useful to you, please cite the underlying papers rather than
the wiki. Cite the TADA guidelines for the code-sharing advice, the SORTEE
guidelines for data and code quality control, and Ivimey-Cook et al. (2023) for
code review — full details in `CITATION.cff` and in the *References* chapter.

To cite the wiki itself, GitHub's *Cite this repository* button reads
`CITATION.cff`, or:

> Ivimey-Cook, E. R. (2026). *TADA-Wiki: Best practice for sharing analytical
> code.* <https://github.com/EIvimeyCook/TADA-Wiki>

## Contact

Edward R. Ivimey-Cook — e.ivimeycook@gmail.com
[![ORCID](https://img.shields.io/badge/ORCID-0000--0003--4910--0443-A6CE39.svg)](https://orcid.org/0000-0003-4910-0443)

## Licence

- **Code**, meaning the build script (`render.R`), the CSS, JavaScript and
  HTML includes in `assets/`, `tools/`, and the templates, under the
  [MIT License](LICENSE).
- **Content**, meaning the wiki text in the `.Rmd` chapters and the rendered
  site in `docs/`, under [CC BY 4.0](LICENSE-data.md).

Figures reproduced from the source papers (`assets/figures/fig-*.png`) remain
under those papers' licences.
The SORTEE guidelines paper is open access under CC BY 4.0.

## AI declaration

Claude (Anthropic) was used to draft and structure the wiki chapters from the
three source papers, and to write the CSS and JavaScript in `assets/`. All
content was subsequently checked against the source papers by the author.
