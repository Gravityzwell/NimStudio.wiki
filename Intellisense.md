***
NimStudio supports the following intellisense features:
- *_List Members_*

   Lists relevant procedures. Overloaded procs are automatically condensed. If a procedure has help text, it is displayed, along with overloaded signatures (if any).

      ![This](https://github.com/Gravityzwell/NimStudio/blob/master/wiki/img/intell-statement2-1.png)

- *Signature Help*

   Displays signature help, with overloads and procedure help.

      ![This](https://github.com/Gravityzwell/NimStudio/blob/master/wiki/img/intell-sighelp1.png)

- *Quick Info*

   Displays variable type:

      ![This](https://github.com/Gravityzwell/NimStudio/blob/master/wiki/img/intell-quickinfo.png)

######Notes
***
NimStudio uses nimsuggest.exe to process intellisense completions.
* The 0.10.2 binary does not include nimsuggest. Use the development version. This will require building the source yourself, or find a pre-built binary.
* NumStudio automatically creates, and updates, a file "nimstudio_base.nim" in the folder of the first code file. It contains an import statement for all open code files, and is used by nimsuggest.