<h1 align="center">Altova Authentic 2026 - XML and XBRL Content Editor on Windows 10/11</h1>

<p align="center"><i>Altova Authentic 2026 is a document editor from Altova that lets people work with XML and XBRL content through a visual, form-based interface instead of raw markup. It is built for business analysts, regulatory reporting teams, and content authors who need to fill in structured data correctly and export it as clean PDFs or schema-valid files.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-44cc11?style=flat" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Altova Authentic 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://richardson-arkady.github.io/altova-authentic-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Altova Authentic 2026

Altova Authentic 2026 is an XML and XBRL content editor from Altova, a vendor known for its XML, data integration, and reporting tools. What sets it apart from plain text editors and generic XML tools is the way it presents structured documents as visual forms driven by their schemas, so authors interact with fields and tables rather than tags and angle brackets.

The program was built for the everyday reality of business data: documents that must match a schema, reports that must follow a regulatory taxonomy, and content that gets reused across systems. On Windows it opens XML, XBRL, and related structured files, edits them through a WYSIWYG view or a schema-aware form, and saves them back without breaking validation. It sits comfortably next to Office-style tools and developer editors, handling the structured-document part of the workflow those tools leave to specialists.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU or network | 1280x800 display | 1920x1080 display |
| Storage | 500 MB free space | 1 GB free space on an SSD |
| Product-specific | Schema or DTD for the documents you edit | XBRL taxonomy package installed for reporting work |

## What It Does

* Opens XML and XBRL documents in a visual word-processor-style view so you can edit content without touching markup.
* Renders schema-driven forms that show only the fields allowed by the document's schema or DTD.
* Validates documents against their schema as you work and flags elements that break the rules.
* Runs XPath and XQuery expressions against the open document to filter, select, or inspect content.
* Generates PDF output directly from the visual document view for review and distribution.
* Edits XBRL instance documents and taxonomy-aware reports with element guidance built in.
* Switches between visual, form, and source views of the same file without leaving the editor.

## Why It's Useful

Anyone who has opened an XML file in Notepad knows the problem: the content is buried in tags, one misplaced bracket breaks the whole document, and non-technical authors have no safe way to make changes. Authentic 2026 solves that by showing the document the way it will read, while the schema quietly enforces what is allowed. A compliance analyst can fill in a report form without learning XPath or worrying about well-formedness.

Regulatory reporting is where this matters most. XBRL filings require specific elements, contexts, and taxonomy references, and a single wrong tag can cause a rejection. Editing those files in a schema-driven form keeps authors inside the allowed structure, and the built-in validation catches mistakes before submission rather than after.

Teams also use it as the authoring step in a larger pipeline. Content authored in Authentic can be exported to PDF for sign-off, passed to downstream systems as valid XML, or reused in publishing workflows, which means the same document serves both the human reviewer and the machine consumer.

## Getting Started

1. Download the Authentic 2026 installer from the Altova download page and run it, accepting the default install location.
2. Launch Authentic from the Start menu and choose File > Open to load an XML or XBRL file, or File > New to start from a schema.
3. When prompted, point the editor at the schema or DTD that defines your document so the form view and validation work correctly.
4. Switch to the Authentic view using the view tabs at the bottom of the editing pane and make your first content change in the form fields.
5. Press the validation button on the toolbar to confirm the document is still valid against its schema.
6. Use File > Save As to keep the edited XML, or File > Export to PDF to produce a review copy.

## Common Tasks

**Fill in an XBRL report from a taxonomy.** Open the instance document, let Authentic load the associated taxonomy, and work through the form fields for each reporting concept. Validation runs against the taxonomy so context and unit errors surface before you save.

**Edit an XML document without seeing tags.** Open the file and switch to the Authentic view tab, where the document appears as formatted text. Change the content in place and save; the underlying markup is rewritten for you.

**Pull a subset of records with XPath.** Open the XML file, open the XPath/XQuery panel from the toolbar, and enter an expression such as a filter on a repeated element. The matching nodes are highlighted in the document view for inspection.

**Produce a PDF for sign-off.** With the document open in Authentic view, choose File > Export to PDF, pick a destination folder, and confirm. The PDF reflects the visual layout, giving reviewers a readable copy while the XML remains the source of truth.

## FAQ

### Does Authentic 2026 support editing XBRL instance documents directly?

Yes. It opens XBRL instance documents, loads the referenced taxonomy, and presents concepts as form fields so you can edit values with validation against the taxonomy.

### Can I use it without knowing XPath?

Yes. The visual and form views let you edit content through fields and formatted text. XPath and XQuery are available when you want them, but they are not required for basic authoring.

### What file types can Authentic open?

It handles XML documents, XBRL instances and related taxonomy files, and documents defined by DTDs or XML Schemas. PDF is available as an export format.

### Does it validate my document while I edit?

Validation runs against the document's schema or DTD, and you can trigger a full check from the toolbar at any time. Errors are listed with the offending element so you can jump straight to it.

## Notes

Altova and Authentic are trademarks of Altova GmbH. This page describes Altova Authentic 2026 for Windows 10 and Windows 11; feature availability and system requirements may change between releases, so consult Altova's official documentation for the current details.