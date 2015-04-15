---
- **_Install NimStudio_**<br/>
A [VSIX](https://github.com/Gravityzwell/NimStudio/blob/master/Install/NimStudio.vsix) installer is included in the repository [`Install`](https://github.com/Gravityzwell/NimStudio/tree/master/Install) folder. Download and run.

- **_Install Nim.exe and Nimsuggest.exe_**<br/>
NimStudio requires the [development](https://github.com/Araq/Nim) version of Nim.exe and Nimsuggest.exe. These are not currently provided via the [download page](http://nim-lang.org/download.html). The 0.10.2 binaries are available, but these won't work with NimStudio. Specifically, 0.10.2 does not include nimsuggest.

  Unofficial development binaries (use at your own risk) are provided [here](https://github.com/Gravityzwell/NimStudio/blob/master/Install/NimBin2015-04-14.zip?raw=true).<br/>These were built from the development branch on Apr-14-2015. Extract to `c:\nim`.

  To build the development version yourself, see [this](https://github.com/Araq/Nim/blob/devel/readme.md).

- **_Configure_**<br/>
NimStudio must be able to find Nim.exe and Nimsuggest.exe. If these are in the path, or c:\nim\bin, then NimStudio will detect them automatically. If not, enter the paths manually via:<br/> 
`Tools->NimStudio->Options Edit`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;Then <br/>
`Tools->NimStudio->Options Load`

 <i>Note</i>: nimsuggest.exe should be placed in the same folder as nim.exe.

- **_Test Files_**<br/>
Download [nstest1.nim](https://github.com/Gravityzwell/NimStudio/blob/master/Install/nstest1.nim) and [nstest2.nim](https://github.com/Gravityzwell/NimStudio/blob/master/Install/nstest2.nim) from the [`Install`](https://github.com/Gravityzwell/NimStudio/tree/master/Install) folder. Open `nstest1.nim` in Visual Studio via `File->Open`, or drag and drop.

- **_Compile/Run_**<br/>
NimStudio does not yet support projects (and a lot of other things).

 To compile/run `.nim` files, two entries are added to `Tools->External Tools`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![](https://github.com/Gravityzwell/NimStudio/blob/master/wiki/img/tools1.png)<br/>

 Results are piped to the Output window:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![](https://github.com/Gravityzwell/NimStudio/blob/master/wiki/img/tools2.png)

 *NOTE*: The External Tools entries currently assume default paths to nim.exe and vcvars32.bat. If necessary, update these for your configuration.

Also see the [Intellisense](https://github.com/Gravityzwell/NimStudio/wiki/Intellisense) page.