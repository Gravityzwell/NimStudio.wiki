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

 <i>Note</i>: nimsuggest.exe should be placed in the bin folder with nim.exe.

- **_Test Files_**<br/>
Download [nstest1.nim](https://github.com/Gravityzwell/NimStudio/blob/master/Install/nstest1.nim) and [nstest2.nim](https://github.com/Gravityzwell/NimStudio/blob/master/Install/nstest2.nim) from the [`Install`](https://github.com/Gravityzwell/NimStudio/tree/master/Install) folder. Open `nstest1.nim` in Visual Studio via `File->Open`, or drag and drop.

- **_Compile/Run_**<br/>
NimStudio does not yet support projects (and a lot of other things). To compile+run a .nim file, add a Visual Studio "External Tool" as follows:

  `Tools->External Tools->Add`<br/>

<ul><ul TYPE="disc">
<li>Title: <code>NimStudio Compile</code>
<li>Command: <code>cmd.exe</code>
<li>Arguments: (<i><u>Note</u>: The following is a single line. Copy/paste does work.</i>. Substitute your path to nim.exe and vcvars if necessary)<br/>
<code>/c ""c:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\bin\vcvars32.bat" & del $(ItemDir)$(ItemFileName).exe 2>nul & "c:\Nim\bin\nim.exe" c $(ItemPath) & echo ****Running**** & $(ItemDir)$(ItemFileName).exe"</code>
<li>Initial Directory: <code>$(ItemDir)</code>
<li>Use Output window: <code>Checked</code>
</ul></ul>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![This](https://github.com/Gravityzwell/NimStudio/blob/master/wiki/img/compile1.png)

Also see the [Intellisense](https://github.com/Gravityzwell/NimStudio/wiki/Intellisense) page.