***
NimStudio supports the following intellisense features:
- **_List Members_**<br/>
  Lists relevant procedures. Overloaded signatures are automatically condensed. If help text is available, it is displayed, along with overloads.

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![This](https://github.com/Gravityzwell/NimStudio/blob/master/wiki/img/intell-statement2-1.png)
<br/>
<br/>
- **_Parameter Info_**<br/>
  Displays signature and parameter help. Overloads and procedure help are included if available.<br/>

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![This](https://github.com/Gravityzwell/NimStudio/blob/master/wiki/img/intell-sighelp1.png)<br/><br/>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![This](https://github.com/Gravityzwell/NimStudio/blob/master/wiki/img/intell-sighelp2.png)
<br/>
<br/>
- **_Word Completion_**<br/>
  Completes a partially entered symbol:<br/>

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![This](https://github.com/Gravityzwell/NimStudio/blob/master/wiki/img/intell-word.png)
<br/>
<br/>
- **_Quick Info_**<br/>
  Displays variable type:<br/>

  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![This](https://github.com/Gravityzwell/NimStudio/blob/master/wiki/img/intell-quickinfo.png)

<br/>
***
######Notes<br/>
NimStudio uses nimsuggest.exe to process intellisense completions.
* The 0.10.2 binary does not include nimsuggest. Use the development version. This will require building the source yourself, or find a pre-built binary.
* NimStudio does not (yet) automatically initiate intellisense, either by mouse hover, or by typing.
  `Edit->Intellisense` lists the commands, and their keystrokes. The defaults are:<br/>
  &nbsp;&nbsp;&nbsp;List Members: `Ctrl+J`<br/>
  &nbsp;&nbsp;&nbsp;Parameter Info: `Ctrl+Shift+Space`<br/>
  &nbsp;&nbsp;&nbsp;Quick Info: `Ctrl+K,Ctrl+I`<br/>
  &nbsp;&nbsp;&nbsp;Complete Word: `Ctrl+Space`<br/>

* NumStudio automatically creates, and updates, a file "nimstudio_base.nim" in the folder of the first code file. It contains an import statement for all open code files, and is used by nimsuggest.
