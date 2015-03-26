######Intellisense
---
NimStudio uses nimsuggest.exe to process intellisense completions.
* The 0.10.2 binary does not include nimsuggest. Use the development version. This will require building the source yourself, or find a pre-built binary.
* _Auto saving code files_: Nimsuggest needs to parse the file. NimStudio will automatically save changes (if any) before an intellisense operation. An option to override this might be added. Another approach would be for NimStudio to save the active text buffer to a temp file (dirty file) for use by Nimsuggest. I'm satisfied with just saving changes automatically. Undo capability remains after a save. Comments welcome.