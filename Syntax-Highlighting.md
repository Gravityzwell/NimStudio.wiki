***
######NimStudio Syntax Highlighting:

- Keywords and standard data types
- Procedures
- Punctuation
- Strings and Numerics<br/>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![This](https://github.com/Gravityzwell/NimStudio/blob/master/wiki/img/syntaxhigh1.png)

- Custom Color Types

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![This](https://github.com/Gravityzwell/NimStudio/blob/master/wiki/img/syntaxhigh2.png)

<br/>
***
######Notes<br/>
* The tokenizer is basic, but performs well, even for large files.
* The defaults for NimLang Procedures and DataTypes may not be ideal. The available defaults are very limited (and I haven't figured out how to use RGB for defaults). Set them to your preference via:<br/> `Tools->Options->Environment->Fonts and Colors->NimLang *`
* Once a NimLang color has been customized, it will be retained after installing a newer VSIX.
* Procedure and data type highlighting can be improved. Imports could be scanned to parse procedure/data types to improve highlighting.
* User defined types could be supported via XML/INI.
