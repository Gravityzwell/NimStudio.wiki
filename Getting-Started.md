---
- A [compiled VSIX](https://github.com/Gravityzwell/NimStudio/blob/master/Install/NimStudio.vsix) is included in the repository [`Install`](https://github.com/Gravityzwell/NimStudio/tree/master/Install) folder. Download and run.

- Download [nstest1.nim](https://github.com/Gravityzwell/NimStudio/blob/master/Install/nstest1.nim) and [nstest2.nim](https://github.com/Gravityzwell/NimStudio/blob/master/Install/nstest2.nim) from the [`Install`](https://github.com/Gravityzwell/NimStudio/tree/master/Install) folder. Open `nstest1.nim` in Visual Studio via `File->Open`, or drag and drop.

- [Intellisense](https://github.com/Gravityzwell/NimStudio/wiki/Intellisense) and highlighting work as expected with any `.nim` file.

- NimStudio requires the [development](https://github.com/Araq/Nim) version of Nim.exe and Nimsuggest.exe. Windows binaries are not currently provided via the [download page](http://nim-lang.org/download.html). To build the development version, download the pre-built 0.10.2 binaries, and use these to build the development version. More info [here](https://github.com/Araq/Nim/blob/devel/readme.md). I might include binaries at some point.

- NimStudio must be able to find Nim.exe and Nimsuggest.exe. If these are in the path, or c:\nim\bin, then NimStudio will detect them automatically. If not, enter the paths manually via:<br/> 
`Tools->NimStudio->Options Edit`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;Then <br/>
`Tools->NimStudio->Options Load`