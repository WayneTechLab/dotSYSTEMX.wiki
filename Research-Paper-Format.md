# Research paper format

The .SYSTEMX white paper uses a reusable **branded MLA-style publication format**.
Read or download the current edition from [White paper](White-Paper).

## Publication identity

**.SYSTEMX** is the product mark. The publication credit is **A product of Wayne
Tech Lab LLC**. The author credit is **Lucas (SatoshiUNO)**.

- [Networks.Chat](https://Networks.Chat): author portfolio.
- [WayneTechLab.com](https://WayneTechLab.com): business website.
- [dotSYSTEMX repository](https://github.com/WayneTechLab/dotSYSTEMX): source and releases.
- [Wiki home](Home): the public user manual.

Credits are publication metadata. Reusable project context, tasks and agent memory
remain blank until a user adopts the template for a real project.

## Page and research structure

US Letter pages use one-inch text margins, twelve-point Times-family research
text, double spacing and half-inch paragraph indents. The author/page running
header and product header accompany a company/edition footer. Footer links open
the portfolio, business, repository and wiki; Contents returns to the linked index.

The reading order is cover, abstract/keywords, contents, figure list and reading
routes, research chapters, technical appendices, visual atlas, publication notes
and Works Cited. Captions identify each figure and its source. The four workflow
cards open their full-resolution export when clicked in the PDF.

Parenthetical source references link to alphabetized Works Cited entries with
hanging indents. Repository citations pin the reviewed version; unpaginated
sources do not receive invented page numbers. The paper distinguishes observed
implementation, local validation, hypothetical examples and future proposals.

This is an MLA-style public white paper, with **deliberate publication adaptations**:
cover and contents, numbered chapters, company branding, navigation footer, color,
and compact tables/code/captions. It is not a strict classroom submission template.
See the [official MLA guidance](https://style.mla.org/works-cited/works-cited-a-quick-guide/)
and follow a receiving institution's submission rules.

## Reuse the template

The [publishing guide](https://github.com/WayneTechLab/dotSYSTEMX/blob/main/docs/media/README.md)
explains the format contract and build commands. Edit the
[publication configuration](https://github.com/WayneTechLab/dotSYSTEMX/blob/main/docs/media/publication-template.json)
for identity, edition, URLs and typography; maintain the Markdown and bibliography
entries together. Build with optional ReportLab and Pillow dependencies. These
are publishing tools and are not required by the portable .SYSTEMX runtime.

A new published edition must use a new filename. Keep only the latest paper and the selected 4K outputs in the active media tree.
Preserve older editions and source artwork in immutable releases; update raw-byte
checksums and the distribution inventory. The builder
optimizes image representations inside the PDF without changing source images.
The existing published PDF is protected from same-edition rebuilds because PDF
creation metadata may change its checksum. Use a private draft directory and
explicit output filename, as shown in the [publishing guide](https://github.com/WayneTechLab/dotSYSTEMX/blob/main/docs/media/README.md).
The media tools require POSIX directory-descriptor operations for safe output
replacement; they fail closed on native Windows. Run the local publishing
security tests before a new edition. These restrictions apply to publication
maintenance, not to adopting the portable template.
Inspect every rendered page and validate internal/external links, text bounds,
question parity and package limits. This PDF is selectable and linked, but is not
a tagged PDF/UA export; the Markdown remains available as editable text.

Existing edition 1.1 audio is kept under its original label. It is not a recording
of edition 1.2. Publication changes do not create measured token savings, AGI,
peer review, vendor endorsement or production certification.
