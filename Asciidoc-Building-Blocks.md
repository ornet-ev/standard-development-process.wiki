## Introduction

The Asciidoc IEEE Word backend used to create IEEE standards supports a subset
of Asciidoc markup. This page introduces the main building blocks to set up and
author an IEEE standard.

### The Word template

The Word template used by the IEEE Word backend is provided by the IEEE
Standards Association and can be downloaded here:

https://mentor.ieee.org/myproject/Public/mytools/draft/wordtemp.zip

The IEEE Word backend configuration uses the terms defined by this Word
template.

### Get to know Asciidoc

Learn more about the basics of Asciidoc by checking out the official Asciidoc
documentation: https://docs.asciidoctor.org/asciidoc/latest/

This article requires the reader to know basic terms and definitions of Asciidoc
markup such as the concepts of _blocks_, _attributes_, _sections_, _paragraphs_
and _cross-references_. 

### Use this project as a template

To start a new project, it is best to use the _Use this template_ option at
https://github.com/ornet-ev/standard-development-process:

![Template View](images/template_view.png)

This provides you with a starting point having a basic document outline and
build environment. Editors like IntelliJ or VSCode support you in writing
Asciidoc and performing build actions.

## Document header

### Title

In order to initiate an IEEE standard document, use the Asciidoc book
instruction:

```asciidoc
= P{ieee_metadata_designation}™/D{ieee_metadata_draft_number} -- Draft {ieee_metadata_trial_use} {ieee_metadata_gde_rec_prac_std} for {ieee_metadata_par_title}
```

This models the title based on various IEEE SA meta information. The meta
information is specified as part of the global document attributes definition
seen in the [Metadata section](#metadata) below.

### Metadata

Right after the title, there is a good deal of Asciidoc configuration
attributes, which should not be altered:

```asciidoc
= P{ieee_metadata_designation}™/D{ieee_metadata_draft_number} -- Draft {ieee_metadata_trial_use} {ieee_metadata_gde_rec_prac_std} for {ieee_metadata_par_title}
:doctype: book
:xrefstyle: short
:toc-title: Contents
:toc: left
:toclevels: 2
:sectnums:
:icons: font
:imagesdir: images/
:docinfo: shared
```

> [!WARNING]
> The document header may not contain empty lines. The first empty line
> the processor encounters after the document header begins marks the end of the
> document header and the start of the document body. As document attributes are
> part of the document header, their definitions must not contain empty lines.

Further attributes are specific to the IEEE Word backend:

```asciidoc
:ieee_amendment_corrigenda: tbd (1)
:ieee_amendment_corrigenda_number: tbd (2)
:ieee_metadata_designation: tbd (3)
:ieee_metadata_draft_number: tbd (4)
:ieee_metadata_trial_use: (5)
:ieee_metadata_gde_rec_prac_std: Standard (6)
:ieee_metadata_par_title: tbd (7)
:ieee_metadata_committee_name: IEEE 11073 Standard Committee (8)
:ieee_metadata_society_name: IEEE Engineering in Medicine and Biology Society (9)
:ieee_metadata_draft_date: tbd (10)
:ieee_metadata_working_group_name: Point of Care Devices (11)
:ieee_metadata_chair_name: tbd (12)
:ieee_metadata_subgroup_chair_name: tbd (13)
// comma separated list of keywords
:document_keywords: keyword1, keyword2, keyword3 (14)
```

<details>
<summary>Description of attributes</summary>

1. Choose from `Amendment`, `Corrigenda` or leave empty if this document is a
baseline / revision.
2. Amendment/corrigenda number as specified in PAR.
3. Designation such as `11073-10207`.
4. Draft number such as `1`.
5. Set to `Trial-Use` if a trial standard, or leave empty.
6. Choose from `Standard`, `Recommended Practice` or `Guide`.
7. Project title as specified in PAR.
8. Committee as specified in PAR.
9. Society as specified in PAR.
10. Draft date in the form of `YYYY-MM`.
11. Working group name as specified in PAR.
12. Chair name as specified in PAR.
13. Vice chair's name as specified in PAR - or, as in case of the SDC subgroup,
the subgroup chair's name.
14. The list of keywords, separated by commas.

</details>

## Document body

Please get yourself comfortable with the following Asciidoc block types:

- [Paragraphs](https://docs.asciidoctor.org/asciidoc/latest/blocks/paragraphs/)
- [Sections](https://docs.asciidoctor.org/asciidoc/latest/sections/titles-and-levels/)
- [Unordered lists](https://docs.asciidoctor.org/asciidoc/latest/lists/unordered/)
- [Ordered lists](https://docs.asciidoctor.org/asciidoc/latest/lists/ordered/)
- [Images](https://docs.asciidoctor.org/asciidoc/latest/macros/images/)
- [Tables](https://docs.asciidoctor.org/asciidoc/latest/tables/build-a-basic-table/)
- [Admonitions](https://docs.asciidoctor.org/asciidoc/latest/blocks/admonitions/)
- [Sidebars](https://docs.asciidoctor.org/asciidoc/latest/blocks/sidebars/)
- [Listings](https://docs.asciidoctor.org/asciidoc/latest/verbatim/listing-blocks/)
- [PlantUML](https://docs.asciidoctor.org/diagram-extension/latest/diagram_types/plantuml/)

It is also recommended to know the following markup:

- [Text formatting](https://docs.asciidoctor.org/asciidoc/latest/text/)
- [Includes](https://docs.asciidoctor.org/asciidoc/latest/directives/include/)
- [Footnotes](https://docs.asciidoctor.org/asciidoc/latest/macros/footnote/)
- [Cross-references](https://docs.asciidoctor.org/asciidoc/latest/macros/xref/)
- [Links](https://docs.asciidoctor.org/asciidoc/latest/macros/links/)

> [!CAUTION]
> There are plenty of other block types and markup available from the Asciidoc
> spec that may not be supported at this time. To ensure the IEEE Word
> backend correctly renders the output, please stick to the building blocks
> described in this section.

### Paragraphs

The IEEE Word backend renders paragraphs, however, there is no support for hard
line breaks and paragraph alignment.

### Sections

The IEEE Word backend renders sections up to 5 levels and supports setting
section identifiers and _reftext_ attributes. The numbering of sections needs to
be triggered manually by Word in the course of a [post-processing step](#document-post-processing).

### Unordered lists

Word documents styled according to IEEE guidelines support for level 1
unordered lists only.

### Ordered lists

The IEEE Word backend supports ordered lists of multiple levels.

### Images

The IEEE Word backend supports Asciidoc's image inclusion.

> [!CAUTION]
> Note that images are represented as figures in the resulting IEEE Word
> document and hence require a figure title to be rendered correctly.

### Tables

The IEEE Word backend supports Asciidoc tables including row span, column span,
relative width alignment using the `cols` attribute and table orientation.

There is limited support for cells other than those marked with an "a". Whenever
there is any markup in a cell, make sure to tag it with `a` to make sure the
cell is rendered correctly. Example:

```asciidoc
.Table title
[cols="1,2"]
|===
a|Cell in **column 1, row 1** 
a|Cell in _column 2, row 1_ 

|Cell in column 1, row 2
a|Cell in xref:refId[] column 2, row 2

|Cell in column 1, row 3
|Cell in column 2, row 3 
|=== 
```

> [!CAUTION]
> Note that tables are represented as tables in the resulting IEEE Word
> document and hence require a table title to be rendered correctly.

### Admonitions (notes)

There is support for adding IEEE Word-formatted notes to the resulting Word
output by using the NOTE admonition. Contiguous NOTE admonitions will be
rendered as numbered IEEE Word-formatted notes.

Other admonitions are currently not in scope of the IEEE Word backend.

NOTE admonitions are supported at term definitions and [requirements](#sidebars).

### Sidebars (requirement blocks)

The IEEE Word backend supports a special sidebar block _requirement_. The
requirement block is used to insert requirements containing requirement
keywords. Generic sidebars are not recognized.

> [!IMPORTANT]
> Even though any paragraphs inside an IEEE standard is normative except when
> being part of a note or informative annex, requirement keywords should only
> be used in requirement blocks.

The following excerpt shows a requirement block with nested notes.

```asciidoc
.R255
[requirement#r255, keyword='shall', sdc_role='provider', category='technical', ics_assignments='custom_feature']
****

A <<PROVIDER>> SHALL lorem ipsum dolor sit amet.

[NOTE#r255_NOTE1]
====
This is the first note associated with <<r255>>.
====

[NOTE#r255_NOTE2]
====
This is the first note associated with <<r255>>.
====

****
```

<details>
<summary>Description of attributes</summary>

- `id`: unique requirement identifier, starting with an `r` followed by a number
- `keyword`: `shall`, `should` or `may`; `required to`, `recommended to` and
`can` are not recognized. In accordance with the keyword attribute, the 
requirement text needs to contain a case-sensitive `SHALL`, `SHOULD` or
`MAY` respectively.
- `sdc_role`: special attribute for SDC-related standards, being `provider`,
`consumer` or `participant`. The SDC role is also an implicit ICS assignment.
- `category`: `technical`, `process` or `documentation`; depending on the 
category marker, the prefix number is prefixed with `T`, `P` or `D`
respectively.
- `ics_assignments`: comma-separated list of [ICS assignments](#ics-assignments).

</details>

> [!CAUTION]
> Title: the block title must match its ID. 'R' is uppercase, 'r' in the ID is
> lowercase.

> [!NOTE]
> Note that the requirement makes use of a reference to a term.
> 
> All notes of the requirement are linkable by using the cross-reference
> concept.

### Listings

The IEEE Word backend currently supports listings as computer code with no
particular syntax highlighting.

### PlantUML

There is also support for PlantUML listings, which allows for the document
author to insert figures based on PlantUML code. The recommended way of
using PlantUML is laid out in the following excerpt.

> [!CAUTION]
> Note that diagrams are represented as figures in the resulting IEEE Word
> document and hence require a figure title to be rendered correctly.

```asciidoc
.Outline of an exemplary PlantUML figure
[plantuml#fig_plantumlexample, target='generated/plantuml/custom/fig_plantumlexample', format='png']
....
@startuml

' use high dpi to produce better output
skinparam dpi 300

Alice -> Bob: Authentication Request
Bob --> Alice: Authentication Response

Alice -> Bob: Another authentication Request
Alice <-- Bob: Another authentication Response

@enduml
....
```

<details>
<summary>Description of attributes</summary>

- `id`: a unique figure identifier.
- `target`: path of the generated image, which should equal to the id.
- `format`: recommended to be `png`; there is no support for SVGs yet.

</details>

> [!NOTE]
> See `skinparam dpi 300`, which designates the resulting image resolution.
> While 300 dpi is pretty high for digital display purposes, print copies of
> the document may benefit from it.

### Text formatting

The IEEE Word backend supports the following text formatting rules:

- `*` (bold)
- `**` (bold alternative)
- `_` (italic)
- `__` (italic alternative)
- `^` (superscript)
- `~` (subscript)

> [!WARNING]
> It is recommended to not use the bold text formatting as it is also used to
> render requirement texts. Generally, italic text should be preferred over bold
> text.

It is also possible to refer to any Unicode character by using the character
reference `&#` notation.

Examples:

- `&#x2020;` or `&#8224;` displays as †
- `&#x20AC;` or `&#8364;` displays as €
- `&#x25CA;` or `&#9674;` displays as ◊

> [!WARNING]
> The IEEE Word backend may not correctly parse named characters such as `&gt;`,
> `&euro;` or `&dagger`.

### Includes

The include preprocessing macro is fully supported.

### Footnotes

The footnote macro is fully supported.

### Cross-references

Cross-references are fully supported, however, there is a somewhat different
interpretation of the `reftext` and `refstyle` attribute on `xref` macros,
which is depicted in the following lists.

#### Cross-references to numbered elements

Numbered elements are clauses, tables and figures.

- Insert a cross-reference with the `reftext` attribute of the referenced block
  being present (shorthand): `<<ref_name>>`
  - Example result: `Reftext of the ref_name block`
- Insert a cross-reference with the `reftext` attribute of the referenced block
  being present (xref macro): `xref:ref_name[]`
  - Example result: `Reftext of the ref_name block`
- Insert a cross-reference with the implicit `reftext` attribute of the
  cross-reference being present (shorthand):
  `<<clause_requirements, Custom Label>>`
  - Result: `Custom Label`
- Insert a cross-reference with the `reftext` attribute of the
  cross-reference being present (xref macro): `xref:ref_name[Custom Label]`
  - Result: `Custom label`
- Insert a cross-reference to a numbered element with the `reftext`
  attribute of the referenced block being present:
  `xref:ref_name[xrefstyle=short]`
  - Example result: `Reftext of the ref_name block`
- Insert a cross-reference without the `reftext` attribute of the referenced
  block being present (shorthand): `<<ref_name>>`
  - Example result: `Clause 5.4`
- Insert a cross-reference without the `reftext` attribute of the referenced
  block being present (xref macro): `xref:ref_name[]`
  - Example result: `Clause 5.4`

#### Cross-references to different block items

- A default reference to a clause: `<<clause_id>>`
  - Example result: `Clause 5.4`
- A default reference to a table: `<<table_id>>`
  - Example result: `Table 11`
- A default reference to a figure: `<<figure_id>>`
  - Example result: `Figure 11`
- A default reference to a requirement: `<<requirement_id>>`
  - Example result: `R1462`
- A default reference to a term: `<<term_id>>`
  - Example result: `SDC SERVICE PROVIDER`
- A default reference to an abbreviation: `<<abbrev_id>>`
  - Example result: `MDIB`

### Links

The link macro is fully supported.

## Document post-processing

After the IEEE Word backend generated a Word document, it needs to be opened
with Word, so that Word can perform its numbering and label resolution magic.

Open the file, select all lines by pressing `CTRL+A`, followed by `F9`. Word
asks you to select the table of contents update function. Select `Update
entire table` and confirm:

![Update references](images/update_references.png)

Word will perform cross-reference resolution and updates the table of contents.
You can save the file, and it is ready to be shipped. 