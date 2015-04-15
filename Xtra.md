Temp stuff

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
