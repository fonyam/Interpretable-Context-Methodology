# Document-Conversion CLI Setup

A document-conversion CLI turns client documents into Markdown the agent can read.

## Install

1. Install a Markdown document-conversion CLI (for example markitdown or pandoc) for your operating system.
2. Add it to your PATH.
3. Confirm the CLI can read the client's common file formats (Word, Excel, PowerPoint, PDF).

## Verify

Convert a sample `.docx` or `.pdf` file to Markdown and confirm the text is readable.

## How the Workspace Uses It

Stages 01, 03, 04, 05, and 06 use it when client documents or generated deliverables need conversion. Store converted files in the stage output or working folder, not in `shared/`.
