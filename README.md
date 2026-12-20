# default-setups

A repository with all the initial tools I need upon installing a new laptop.  
I have different scripts for windows, mac and ubuntu, as I use different OS on my different computers.  

# Project defaults

* [`.editorconfig`](.editorconfig) is my default [EditorConfig](https://editorconfig.org) for new repositories: copy it to
  a project's root and add project-specific sections at the end. It also governs this repository's own scripts.
  * UTF-8, LF, 4-space indents, final newline, trailing whitespace trimmed.
  * Python at 120 columns (matching black); 2 spaces for YAML, JSON and web files.
  * Tabs for Makefiles; CRLF and tabs for `.bat`/`.cmd`.
  * UTF-8 with BOM and CRLF for PowerShell, so Windows PowerShell 5.1 reads non-ASCII characters correctly.
  * Markdown keeps trailing spaces (line breaks); diffs, patches and `LICENSE` are left as they are.

# Acknowledgements

* [preslavmihaylov/default-setups](https://github.com/preslavmihaylov/default-setups)