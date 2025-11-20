# History #

### Version 5.3.1 (November 20, 2025)

* *New features:*
  * Korean translation added

* *Issues addressed:*
    * [#1444](https://github.com/pyscripter/pyscripter/issues/1444),
      [#1448](https://github.com/pyscripter/pyscripter/issues/1448),
      [#1484](https://github.com/pyscripter/pyscripter/issues/1484)

### Version 5.3 (November 10, 2025)

* *New features:*
  * [Code diagnostics](https://pyscripter.blogspot.com/2025/10/feature-preview-code-checks-and-quick.html) using Ruff a very fast linter and language server
  * File Check, with issues shown in the editor
  * Fixable issues flagged in the gutter
  * Quick Fix or Ignore fixable found issues
  * Fix all command
  * [Refactoring](https://pyscripter.blogspot.com/2025/10/feature-preview-refactoring.html) support: Organize Imports, rename, extract variable, extract function, inline
  * Built-in code formatting (Edit, Source Code, Format)
  * Added auto-refreshing project folders that mirror physical folders (*[#521](https://github.com/pyscripter/pyscripter/issues/521)*)
  * Scrollbar annotation for highlighted search term

* *Issues addressed:*
    * [#1407](https://github.com/pyscripter/pyscripter/issues/1407),
      [#1409](https://github.com/pyscripter/pyscripter/issues/1409),
      [#1411](https://github.com/pyscripter/pyscripter/issues/1411),
      [#1418](https://github.com/pyscripter/pyscripter/issues/1418),
      [#1419](https://github.com/pyscripter/pyscripter/issues/1419),
      [#1436](https://github.com/pyscripter/pyscripter/issues/1436),
      [#1438](https://github.com/pyscripter/pyscripter/issues/1438)

### Version 5.2.3 (May 10, 2025)

* *New features:*
	* Turkish translation added

* *Issues addressed:*
    * [#1382](https://github.com/pyscripter/pyscripter/issues/1382),
      [#1392](https://github.com/pyscripter/pyscripter/issues/1392),
      [#1397](https://github.com/pyscripter/pyscripter/issues/1397),
      [#1401](https://github.com/pyscripter/pyscripter/issues/1401)


### Version 5.2.2 (April 14, 2025)

* *New features:*
	* Support for Grok LLM
    * New editor commands Next/Previous change (Shft+Ctrl+Num+/-)
    * IDE option to enable/disable editor accessibility support

* *Issues addressed:*
    * [#1367](https://github.com/pyscripter/pyscripter/issues/1367),
      [#1369](https://github.com/pyscripter/pyscripter/issues/1369),
      [#1372](https://github.com/pyscripter/pyscripter/issues/1372),
      [#1373](https://github.com/pyscripter/pyscripter/issues/1373),
      [#1374](https://github.com/pyscripter/pyscripter/issues/1374),
      [#1375](https://github.com/pyscripter/pyscripter/issues/1375)


### Version 5.2 (Feburay 10, 2025)

* *New features:*
	* [LLM Suport improvements](https://pyscripter.blogspot.com/2025/02/deepseek-and-other-improvements-to-llm.html)
		* Added support for DeepSeek LLM
		* Added support for DeepSeek and OpenAI "o" LLM reasoning models
		* Improved display of LLM output
		* Synax Highligting for 300 languges
		* Exposed the temperature LLM parameter
		* Printing of LLM output
	* Debugging
		* Much [faster debugging](https://pyscripter.blogspot.com/2025/01/teaser-super-fast-debugging-is-coming.html) for python >= 3.13	
		* Debugging improvements for python >= 3.10
		* Added support for [breakpoint ignore counts](https://pyscripter.blogspot.com/2025/01/breakpoint-conditions-and-ignore-counts.html)
	* Surround editor selection with brackets and quotes
    * Added two new styles: Windows11 MineShaft (new default) and Windows 11 Impressive Light

* *Issues addressed:*
	* [#1347](https://github.com/pyscripter/pyscripter/issues/1347)


### Version 5.1.3 (January 7, 2025) 

* *New features:*
	* [Multi-caret and multi-selection editing](https://pyscripter.blogspot.com/2024/10/teaser-multi-caret-editing-is-coming-to.html) ([#483](https://github.com/pyscripter/pyscripter/issues/483))
	* [Annotated scrollbars](https://pyscripter.blogspot.com/2024/10/teaser-annotated-scrollbars-are-coming.html)
	* [Colored code structure highlight](https://pyscripter.blogspot.com/2024/10/teaser-highlight-program-structure-is.html)
	* [Display of program flow control symbols](https://pyscripter.blogspot.com/2024/10/teaser-display-of-program-flow-control.html)
	* Support for TOML files added
	* Support for Python 3.14
	* Support for [free-threaded python](https://pyscripter.blogspot.com/2024/12/free-threaded-python-support-is-coming.html)
	* New external tool "[Create venv](https://docs.python.org/3/library/venv.html)"
  * Support tqdm and similar modules in the interactive interpreter ([#812](https://github.com/pyscripter/pyscripter/issues/812))
  * The Chat Window renders Markdown
  * The Assistant can use a greater variety of Ollama models
  * Layouts now include the secondary workspace status ([#494](https://github.com/pyscripter/pyscripter/issues/494))  

* *Issues addressed:*
    * [#1307](https://github.com/pyscripter/pyscripter/issues/1307),
      [#1321](https://github.com/pyscripter/pyscripter/issues/1321),
      [#1329](https://github.com/pyscripter/pyscripter/issues/1329),
      [#1336](https://github.com/pyscripter/pyscripter/issues/1336),
      [#1341](https://github.com/pyscripter/pyscripter/issues/1341),
      [#1346](https://github.com/pyscripter/pyscripter/issues/1346),
      [#1347](https://github.com/pyscripter/pyscripter/issues/1347)



### Version 5.0.1 (September 10, 2024)

* *New features:*
	* Support for Google's Gemini LLM
* *Issues addressed:*
    * [#1227](https://github.com/pyscripter/pyscripter/issues/1227),
      [#1271](https://github.com/pyscripter/pyscripter/issues/1271),
      [#1319](https://github.com/pyscripter/pyscripter/issues/1319)


### Version 5.0.0 (July 1, 2024)

* *New features:*
	* [Integrated LLM support](LLM_Support)
	* OpenAI and local LLM models using Ollama supported.
	* New IDE Window [Chat](ChatWindow) for interacting with Large Language Models
	* Code [Assistant](Assistant) functionality (Suggest, Find bugs, Optimize, Comment)
	* Python 3.13 support added.  Dropped support for python 3.7
	* Updated and improved documentation (Help file)
* *Issues addressed:*
    * [#1164](https://github.com/pyscripter/pyscripter/issues/1164),
      [#1228](https://github.com/pyscripter/pyscripter/issues/1228),
      [#1275](https://github.com/pyscripter/pyscripter/issues/1275),
      [#1278](https://github.com/pyscripter/pyscripter/issues/1278),
      [#1296](https://github.com/pyscripter/pyscripter/issues/1296),
      [#1297](https://github.com/pyscripter/pyscripter/issues/1297),
      [#1300](https://github.com/pyscripter/pyscripter/issues/1300)
      [#1306](https://github.com/pyscripter/pyscripter/issues/1306)


### Version 4.3.3 (October 31, 2023) ###

  * **New features:**
    * Python 3.12 support
    * [Variable Inspectors](https://pyscripter.blogspot.com/2023/10/feature-preview-debug-inspectors.html) ([#1219](https://github.com/pyscripter/pyscripter/issues/1219))
    * Improved multi-monitor support (per monitor DPI awareness)
    * Customizable user interface content font size ([#1209](https://github.com/pyscripter/pyscripter/issues/1209))
    * Screen reader support in the editor
  * **Issues addressed:**
    * [#1172](https://github.com/pyscripter/pyscripter/issues/1172),
      [#1195](https://github.com/pyscripter/pyscripter/issues/1195),
      [#1197](https://github.com/pyscripter/pyscripter/issues/1197),
      [#1198](https://github.com/pyscripter/pyscripter/issues/1198),
      [#1199](https://github.com/pyscripter/pyscripter/issues/1199),
      [#1200](https://github.com/pyscripter/pyscripter/issues/1200),
      [#1208](https://github.com/pyscripter/pyscripter/issues/1208)
      [#1210](https://github.com/pyscripter/pyscripter/issues/1210),
      [#1212](https://github.com/pyscripter/pyscripter/issues/1212),
      [#1214](https://github.com/pyscripter/pyscripter/issues/1214),
      [#1221](https://github.com/pyscripter/pyscripter/issues/1221),
      [#1227](https://github.com/pyscripter/pyscripter/issues/1227),
      [#1268](https://github.com/pyscripter/pyscripter/issues/1268),
      [#1269](https://github.com/pyscripter/pyscripter/issues/1269)

### Version 4.2.2 (December 10, 2022) ###

  * **New features:**
    * Internet Explorer replaced with the Edge browser
    * Added Format Selection external tool using the "[black](https://github.com/psf/black)" module
    * New IDE option 'Automatic Restart' ([#1188](https://github.com/pyscripter/pyscripter/issues/1188))
    * Recovery of unsaved files on system shutdown or application crash
    * New IDE command "Zoom Reset" Atl+Num 0 ([#650](https://github.com/pyscripter/pyscripter/issues/650))
    * Two new styles added: Windows 11 Polar Dark and Windows 11 Polar Light
  * **Issues addressed:**
    * [#1152](https://github.com/pyscripter/pyscripter/issues/1152),
      [#1155](https://github.com/pyscripter/pyscripter/issues/1155),
      [#1157](https://github.com/pyscripter/pyscripter/issues/1157),
      [#1181](https://github.com/pyscripter/pyscripter/issues/1181),
      [#1182](https://github.com/pyscripter/pyscripter/issues/1182),
      [#1183](https://github.com/pyscripter/pyscripter/issues/1183),
      [#1185](https://github.com/pyscripter/pyscripter/issues/1185)
      [#1186](https://github.com/pyscripter/pyscripter/issues/1186),
      [#1187](https://github.com/pyscripter/pyscripter/issues/1187),
      [#1189](https://github.com/pyscripter/pyscripter/issues/1189)

### Version 4.2.0 (November 5, 2022) ###

  * **New features:**
    * Python 3.11 support added - Support for python 3.6 removed
    * [Spell checking](https://pyscripter.blogspot.com/2022/10/feature-preview-spell-checking.html) of comments and strings [#84](https://github.com/pyscripter/pyscripter/issues/84)
    * [Track changes bar](https://pyscripter.blogspot.com/2022/10/new-feature-track-changes-bar.html) as in Visual Studio
    * Editor [Unicode handling improvements](https://pyscripter.blogspot.com/2022/10/feature-preview-better-unicode-handling.html) (emojis, bi-directional text, etc.)
    * Editor [selection options](https://pyscripter.blogspot.com/2022/10/new-feature-preview-selection-color.html) (alpha blending, fill whole lines)
    * Portuguese translations (pt_PT, pt_BR) added
  * **Issues addressed:**
    * [#1140](https://github.com/pyscripter/pyscripter/issues/1140),
      [#1146](https://github.com/pyscripter/pyscripter/issues/1146),
      [#1149](https://github.com/pyscripter/pyscripter/issues/1149),
      [#1151](https://github.com/pyscripter/pyscripter/issues/1151),
      [#1163](https://github.com/pyscripter/pyscripter/issues/1163),
      [#1165](https://github.com/pyscripter/pyscripter/issues/1165)


### Version 4.1.0 (October 15, 2021) ###

  * **New features:**
    * Implementation of the Language Server Protocol
    * Python language support provided by the Jedi language server
    * Two new styles added Windows11_Light and Windows11_Dark
    * Removed support for Python 2.7, 3.2
    * Copy and paste code as html to Powerpoint and other applications
    * Removed support for python 3.3-3.5
    * Read only indicator on tabs
    * Added traditional Chinese translation
  * **Issues addressed:**
    * [#939](https://github.com/pyscripter/pyscripter/issues/939),
      [#951](https://github.com/pyscripter/pyscripter/issues/951),
      [#1116](https://github.com/pyscripter/pyscripter/issues/1116),
      [#1118](https://github.com/pyscripter/pyscripter/issues/1118),
      [#1119](https://github.com/pyscripter/pyscripter/issues/1119),
      [#1122](https://github.com/pyscripter/pyscripter/issues/1122),
      [#1123](https://github.com/pyscripter/pyscripter/issues/1123),
      [#1125](https://github.com/pyscripter/pyscripter/issues/1125),
      [#1129](https://github.com/pyscripter/pyscripter/issues/1129),
      [#1133](https://github.com/pyscripter/pyscripter/issues/1133),
      [#1136](https://github.com/pyscripter/pyscripter/issues/1136)


### Version 4.0.0 (May 5, 2021) ###

  * **New features:**
    * Major redesign of the User Interface - Material icons and new logo
    * Re-architecture the interaction with python, code-completion etc. It should
      result in a more responsive user experience without delays and freezes.
    * Added support for Python 3.10
    * Removed support for Python 2.7, 3.2
    * Installer and executable are now code-signed
    * Persian translation added
    * New IDE option "Restore open project"
    * New File Explorer command "Select Directory..." ([#1034](https://github.com/pyscripter/pyscripter/issues/1034))
  * **Issues addressed:**
    * [#824](https://github.com/pyscripter/pyscripter/issues/824),
      [#990](https://github.com/pyscripter/pyscripter/issues/990),
      [#1031](https://github.com/pyscripter/pyscripter/issues/1031),
      [#1035](https://github.com/pyscripter/pyscripter/issues/1035),
      [#1038](https://github.com/pyscripter/pyscripter/issues/1038),
      [#1039](https://github.com/pyscripter/pyscripter/issues/1039),
      [#1040](https://github.com/pyscripter/pyscripter/issues/1040),
      [#1105](https://github.com/pyscripter/pyscripter/issues/1105),
      [#1109](https://github.com/pyscripter/pyscripter/issues/1109),
      [#1111](https://github.com/pyscripter/pyscripter/issues/1111)


### Version 3.6.4 (October 6, 2020) ###

  * **New features:**
    * Added support for Python 3.9 (and removed support for Python 2.6).
    * Added support for virtualenv v20+.  Dropped support for earlier versions.
    * Added support for font ligatures
  * **Issues addressed:**
    * [#998](https://github.com/pyscripter/pyscripter/issues/998),
      [#1001](https://github.com/pyscripter/pyscripter/issues/1001),
      [#1003](https://github.com/pyscripter/pyscripter/issues/1003),
      [#1008](https://github.com/pyscripter/pyscripter/issues/1008),
      [#1009](https://github.com/pyscripter/pyscripter/issues/1009)


### Version 3.6.3 (January 25, 2020) ###

  * **New features:**
    * The status panel with text position info can now be clicked to show the "Go to line" dialog
  * **Issues addressed:**
    * [#983](https://github.com/pyscripter/pyscripter/issues/983),
      [#985](https://github.com/pyscripter/pyscripter/issues/985)



### Version 3.6.2 (November 29, 2019) ###

  * **New features:**
    * Improved compatibility with venv virtual environments
    * Restore code folding state when you start PyScripter ([#973](https://github.com/pyscripter/pyscripter/issues/973))
    * Syntax for adding and removing parameters ([#971](https://github.com/pyscripter/pyscripter/issues/971)). $[proc=?Question] adds parameter proc and $[proc=] removes it
    * Improved DPI scaling
    * Highlighters and styles are now installed under ProgramData to better support multiple users on the same computer
    * Two new styles added (Calypso and Stellar)
  * **Issues addressed:**
    * [#948](https://github.com/pyscripter/pyscripter/issues/948),
      [#962](https://github.com/pyscripter/pyscripter/issues/962),
      [#966](https://github.com/pyscripter/pyscripter/issues/966),
      [#967](https://github.com/pyscripter/pyscripter/issues/967),
      [#968](https://github.com/pyscripter/pyscripter/issues/968),
      [#972](https://github.com/pyscripter/pyscripter/issues/972)


### Version 3.6.1 (July 20, 2019) ###

  * **New features:**
    * Python 3.8 support.  Dropped support for Python 3.0 and 3.1.
    * Compatibility with conda distributions
    * JSON and YAML file templates added
    * Three new styles added (Windows10BlackPearl, Windows10BlueWhale, Windows10ClearDay)
    * Translation improvements
    * "Always Use Sockets" IDE option is True by default ([#938](https://github.com/pyscripter/pyscripter/issues/938))
  * **Issues addressed:**
    * [#311](https://github.com/pyscripter/pyscripter/issues/311),
      [#941](https://github.com/pyscripter/pyscripter/issues/941),
      [#955](https://github.com/pyscripter/pyscripter/issues/955)


### Version 3.6 (January 12, 2019) ###

  * **New features:**
    * Much faster Remote Engine using asynchronous Windows named pipes if pywin32 is available.
    * IDE option to force the use of sockets for connection to the Python server now defaults to False.
    * Enhancements to the SSH Engine - now [compatible with PuTTY](https://pyscripter.blogspot.com/2019/01/ssh-engines-using-putty.html).
    * [Execute system commands in the interpreter](https://pyscripter.blogspot.com/2019/01/system-commands-in-interpreter.html) with !. Supports parameter substitution.
    * Clickable status panels with Python version and engine type.
    * Text drag & drop between PyScripter and other applications [#554](https://github.com/pyscripter/pyscripter/issues/554)
    * Triple-click selects line and Quadraple-click selects all
    * Double-click drag selects whole words - triple-click drag selects whole lines
    * [Consistent syntax color themes](https://pyscripter.blogspot.com/2019/01/improved-consistent-syntax-highlighting.html) accross supported languages [#855](https://github.com/pyscripter/pyscripter/issues/855)
    * New IDE option "Trim trailing spaces when saving files" [#667](https://github.com/pyscripter/pyscripter/issues/667)(#667)
    * New IDE Option 'Step into open files only'.  Defaults to False. [#510](https://github.com/pyscripter/pyscripter/issues/510)
  * **Issues addressed:**
    * [#624](https://github.com/pyscripter/pyscripter/issues/624),
      [#743](https://github.com/pyscripter/pyscripter/issues/743),
      [#857](https://github.com/pyscripter/pyscripter/issues/857)
      [#904](https://github.com/pyscripter/pyscripter/issues/904)
      [#922](https://github.com/pyscripter/pyscripter/issues/922)
      [#927](https://github.com/pyscripter/pyscripter/issues/927)
      [#928](https://github.com/pyscripter/pyscripter/issues/928)
      [#929](https://github.com/pyscripter/pyscripter/issues/929)
      [#936](https://github.com/pyscripter/pyscripter/issues/936)

### Version 3.5 (November 12, 2018) ###

  * **New features:**
    * [Open and work with remote files from Windows and Linux machines as if they were local](https://pyscripter.blogspot.com/2018/10/working-with-remote-files-preview-of.html).
    * [Run and Debug scripts on remote Windows and Linux machines using SSH](https://pyscripter.blogspot.com/2018/10/new-feature-run-and-debug-files-on.html).
    * Connection to python server with Windows named pipes. Avoids firewall issues. Requires the installation of pywin32 (pip install pywin32).
    * IDE option to force the use of sockets for connection to the python server.  (default True).
    * New Editor commands Copy Line Up/Down (Shift+Alt+Up/Down) and Move Line Up/Down (Alt + Up/Down) as in Visual Studio.
    * PyScripter icons given a facelift by Salim Saddaquzzaman.
    * Upgraded rpyc to 4.x.  As a result Python 2.5 is no longer supported.
  * **Issues addressed:**
    * [#501](https://github.com/pyscripter/pyscripter/issues/501),
      [#682](https://github.com/pyscripter/pyscripter/issues/682),
      [#907](https://github.com/pyscripter/pyscripter/issues/907)

### Version 3.4.2 (September 9, 2018) ###

  * **New features:**
    * New Edit Command Read Only ([#883](https://github.com/pyscripter/pyscripter/issues/883))
    * Files opened by PyScripter from the Python directory during debugging are read only by default to prevent accidental changes.
    * Close All to the Right Editor command added ([#886](https://github.com/pyscripter/pyscripter/issues/886))
    * New editor parameter [$-CurLineNumber] ([#864](https://github.com/pyscripter/pyscripter/issues/864))
    * New IDE Option "File Explorer background processing'. Set to false if you get File Explorer errors.
    * Console output including multiprocessing is now shown in interpreter ([#891](https://github.com/pyscripter/pyscripter/issues/891))
  * **Issues addressed:**
    * [#645](https://github.com/pyscripter/pyscripter/issues/645),
      [#672](https://github.com/pyscripter/pyscripter/issues/672),
      [#722](https://github.com/pyscripter/pyscripter/issues/722),
      [#762](https://github.com/pyscripter/pyscripter/issues/762),
      [#793](https://github.com/pyscripter/pyscripter/issues/793),
      [#800](https://github.com/pyscripter/pyscripter/issues/800),
      [#869](https://github.com/pyscripter/pyscripter/issues/869),
      [#879](https://github.com/pyscripter/pyscripter/issues/879),
      [#889](https://github.com/pyscripter/pyscripter/issues/889),
      [#890](https://github.com/pyscripter/pyscripter/issues/890),
      [#893](https://github.com/pyscripter/pyscripter/issues/893),
      [#898](https://github.com/pyscripter/pyscripter/issues/898),
      [#868](https://github.com/pyscripter/pyscripter/issues/868),
      [#899](https://github.com/pyscripter/pyscripter/issues/899),
      [#906](https://github.com/pyscripter/pyscripter/issues/906)

### Version 3.4 (May 5, 2018) ###

  * **New features:**
    * Switch Python Engines without exiting PyScripter
    * Faster loading times
    * Initial support for running Jupyter notebooks inside PyScripter
    * Syntax highlighting for JSON files
    * New IDE option "Style Main Window Border"
    * Find in Files and ToDo folders can include parameters ([#828](https://github.com/pyscripter/pyscripter/issues/828))
  * **Issues addressed:**
    * [#627](https://github.com/pyscripter/pyscripter/issues/627),
      [#852](https://github.com/pyscripter/pyscripter/issues/852),
      [#858](https://github.com/pyscripter/pyscripter/issues/858),
      [#862](https://github.com/pyscripter/pyscripter/issues/862),
      [#868](https://github.com/pyscripter/pyscripter/issues/868),
      [#872](https://github.com/pyscripter/pyscripter/issues/872)

### Version 3.3 (March 22, 2018) ###

  * **New features:**
    * Thread debugging ([#455](https://github.com/pyscripter/pyscripter/issues/455))
    * Much faster python output redirection
    * Form Layout and placement stored in PyScripter.local.ini
  * **Issues addressed:**
    * [#659](https://github.com/pyscripter/pyscripter/issues/659),
      [#827](https://github.com/pyscripter/pyscripter/issues/827),
      [#848](https://github.com/pyscripter/pyscripter/issues/848),
      [#849](https://github.com/pyscripter/pyscripter/issues/849)

### Version 3.2 (January 16, 2018) ###

  * **New features:**
    * Dpi awareness ([#769](https://github.com/pyscripter/pyscripter/issues/769))
  * **Issues addressed:**
    * [#705](https://github.com/pyscripter/pyscripter/issues/705),
      [#711](https://github.com/pyscripter/pyscripter/issues/711),
      [#717](https://github.com/pyscripter/pyscripter/issues/717),
      [#748](https://github.com/pyscripter/pyscripter/issues/748)

### Version 3.1 (December 31, 2017) ###

  * **New features:**
    * Code folding
    * Indentation lines
    * New IDE option "Compact line numbers"
    * pip tool added
    * Internal Interpreter is hidden by default
    * Kabyle language added
  * **Issues addressed:**
    * [#16](https://github.com/pyscripter/pyscripter/issues/16),
      [#685](https://github.com/pyscripter/pyscripter/issues/685),
      [#690](https://github.com/pyscripter/pyscripter/issues/690),
      [#718](https://github.com/pyscripter/pyscripter/issues/718),
      [#721](https://github.com/pyscripter/pyscripter/issues/721),
      [#765](https://github.com/pyscripter/pyscripter/issues/765),
      [#814](https://github.com/pyscripter/pyscripter/issues/814),
      [#836](https://github.com/pyscripter/pyscripter/issues/836)

### Version 3.0 (October 17, 2017) ###

  * **New features:**
    * Python 3.5, 3.6 and 3.7 support
    * New Style Engine (VCL Styles) with high quality choices
    * Visual Style Preview and selection (View, Select Style)
    * Visual Source highlighter theme selection (Editor Options, Select theme)
    * German Translation added

### Version 2.6 (March 20, 2015) ###

  * **New features:**
    * Python 3.4 support added

### Version 2.5 (March 19, 2012) ###

  * **New features:**
    * This is the first joint 32-bit and 64-bit version release
    * Python 3.3 support added
    * Recent Projects menu item added
    * Expandable lists and tuples in the Variables window ([Issue 583](https://code.google.com/p/pyscripter/issues/detail?id=583))
    * Expandable watches as in the Variables window ([Issue 523](https://code.google.com/p/pyscripter/issues/detail?id=523))
    * Basic support for Cython files added ([Issue 542](https://code.google.com/p/pyscripter/issues/detail?id=542))
    * New interpreter action Paste & Execute ([Issue 500](https://code.google.com/p/pyscripter/issues/detail?id=500)) Replaces Paste with Prompt
    * New PyIDE option "Display package names in editor tabs" default True ([Issue 115](https://code.google.com/p/pyscripter/issues/detail?id=115))
    * New search option "Auto Case Sensitive" (case insensitive when search text is lower case)
    * The Abort command raises a KeyboardInterrupt at the Remote Engine ([Issue 618](https://code.google.com/p/pyscripter/issues/detail?id=618))
    * Incremental search in the Project Explorer matches any part of a filename ([Issue 623](https://code.google.com/p/pyscripter/issues/detail?id=623))
    * New IDE option "File line limit for syntax check as you type" default 1000
  * **Issues addressed:**
    * [Issue 516](https://code.google.com/p/pyscripter/issues/detail?id=516), [Issue 348](https://code.google.com/p/pyscripter/issues/detail?id=348), [Issue 549](https://code.google.com/p/pyscripter/issues/detail?id=549), [Issue 563](https://code.google.com/p/pyscripter/issues/detail?id=563), [Issue 564](https://code.google.com/p/pyscripter/issues/detail?id=564), [Issue 568](https://code.google.com/p/pyscripter/issues/detail?id=568), [Issue 576](https://code.google.com/p/pyscripter/issues/detail?id=576), [Issue 587](https://code.google.com/p/pyscripter/issues/detail?id=587), [Issue 591](https://code.google.com/p/pyscripter/issues/detail?id=591), [Issue 592](https://code.google.com/p/pyscripter/issues/detail?id=592), [Issue 594](https://code.google.com/p/pyscripter/issues/detail?id=594), [Issue 597](https://code.google.com/p/pyscripter/issues/detail?id=597), [Issue 598](https://code.google.com/p/pyscripter/issues/detail?id=598), [Issue 599](https://code.google.com/p/pyscripter/issues/detail?id=599), [Issue 612](https://code.google.com/p/pyscripter/issues/detail?id=612), [Issue 613](https://code.google.com/p/pyscripter/issues/detail?id=613), [Issue 615](https://code.google.com/p/pyscripter/issues/detail?id=615)

### Version 2.4.3 (September 20, 2011) ###

  * **New features:**
    * 100% portable by placing PyScripter.ini in the PyScripter exe directory
    * Ctrl+Mousewheel for zooming the interpreter ([Issue 475](https://code.google.com/p/pyscripter/issues/detail?id=475))
    * Show docstrings during completion list ([Issue 274](https://code.google.com/p/pyscripter/issues/detail?id=274))
    * New IDE Option "File Change Notification" introduced with possible values Full, NoMappedDrives(default), Disabled ([Issue 470](https://code.google.com/p/pyscripter/issues/detail?id=470))
    * Background color for Matching and Unbalanced braces ([Issue 472](https://code.google.com/p/pyscripter/issues/detail?id=472))
    * New IDE option "Case Sensitive Code Completion" (default True)
    * New IDE option "Complete Python keywords" (default True)
    * New IDE option "Complete as you type" (default True, [Issue 473](https://code.google.com/p/pyscripter/issues/detail?id=473))
    * New IDE option "Complete with word-break chars" (default True)
    * New IDE option "Auto-complete with one entry" (default True, [Issue 452](https://code.google.com/p/pyscripter/issues/detail?id=452))
  * **Issues addressed:**
    * Command line history not saved
    * Editing a watch to an empty string crashes PyScripter
    * Replace in Find-in-Files now supports subexpression substitution ([Issue 332](https://code.google.com/p/pyscripter/issues/detail?id=332))
    * Import statement completion does not include builtin module names
    * [Issue 461](https://code.google.com/p/pyscripter/issues/detail?id=461), [Issue 463](https://code.google.com/p/pyscripter/issues/detail?id=463), [Issue 468](https://code.google.com/p/pyscripter/issues/detail?id=468), [Issue 471](https://code.google.com/p/pyscripter/issues/detail?id=471), [Issue 474](https://code.google.com/p/pyscripter/issues/detail?id=474), [Issue 478](https://code.google.com/p/pyscripter/issues/detail?id=478), [Issue 488](https://code.google.com/p/pyscripter/issues/detail?id=488), [Issue 496](https://code.google.com/p/pyscripter/issues/detail?id=496), [Issue 504](https://code.google.com/p/pyscripter/issues/detail?id=504), [Issue 508](https://code.google.com/p/pyscripter/issues/detail?id=508), [Issue 509](https://code.google.com/p/pyscripter/issues/detail?id=509), [Issue 511](https://code.google.com/p/pyscripter/issues/detail?id=511), [Issue 512](https://code.google.com/p/pyscripter/issues/detail?id=512), [Issue 515](https://code.google.com/p/pyscripter/issues/detail?id=515), [Issue 525](https://code.google.com/p/pyscripter/issues/detail?id=525), [Issue 526](https://code.google.com/p/pyscripter/issues/detail?id=526), [Issue 527](https://code.google.com/p/pyscripter/issues/detail?id=527), [Issue 528](https://code.google.com/p/pyscripter/issues/detail?id=528), [Issue 532](https://code.google.com/p/pyscripter/issues/detail?id=532), [Issue 559](https://code.google.com/p/pyscripter/issues/detail?id=559), [Issue 560](https://code.google.com/p/pyscripter/issues/detail?id=560)

### Version 2.4.1 (December 12, 2010) ###

  * **New features:**
    * Side-by-side file editing ([Issue #214](https://code.google.com/p/pyscripter/issues/detail?id=#214))
    * Enhanced regular expression window (findall - [Issue #161](https://code.google.com/p/pyscripter/issues/detail?id=#161))
    * Open file at a specific line:column ([Issue #447](https://code.google.com/p/pyscripter/issues/detail?id=#447))
  * **Issues addressed:**
    * Reduced flicker when resizing form and panels
    * [Issue #415](https://code.google.com/p/pyscripter/issues/detail?id=#415), [Issue #437](https://code.google.com/p/pyscripter/issues/detail?id=#437), [Issue #449](https://code.google.com/p/pyscripter/issues/detail?id=#449)

### Version 2.3.4 (November 25, 2010) ###

  * **New features:**
    * Compatibility with Python 3.1.3rc, 3.2a4
    * Add watches by dragging and dropping text
    * Ctrl + Mouse scroll scrolls whole pages in print preview
    * Search for custom skins first in the Skins subdirectory of the Exe file if it exists
  * **Issues addressed:**
    * [Issue #430](https://code.google.com/p/pyscripter/issues/detail?id=#430), [Issue #434](https://code.google.com/p/pyscripter/issues/detail?id=#434), [Issue #435](https://code.google.com/p/pyscripter/issues/detail?id=#435), [Issue #439](https://code.google.com/p/pyscripter/issues/detail?id=#439), [Issue #440](https://code.google.com/p/pyscripter/issues/detail?id=#440), [Issue #441](https://code.google.com/p/pyscripter/issues/detail?id=#441), [Issue #443](https://code.google.com/p/pyscripter/issues/detail?id=#443), [Issue #446](https://code.google.com/p/pyscripter/issues/detail?id=#446)

### Version 2.3.3 (October 16, 2010) ###

  * **New features:**
    * Native unicode strings throughtout (speed improvements on XP)
    * Revamped Code Explorer ([Issue #192](https://code.google.com/p/pyscripter/issues/detail?id=#192), [Issue #163](https://code.google.com/p/pyscripter/issues/detail?id=#163), [Issue #213](https://code.google.com/p/pyscripter/issues/detail?id=#213), [Issue #225](https://code.google.com/p/pyscripter/issues/detail?id=#225))
    * Improvements to Code completion
      * Auto-completion for the import statement in python 2.5 and later ([Issue #230](https://code.google.com/p/pyscripter/issues/detail?id=#230))
      * Processing of function return statements
      * Background module parsing and caching of parsed modules
    * Start-up python scripts pyscripter\_init.py and python\_init.py. See help file for details.
    * Imporved "Match Brace" ([Issue #426](https://code.google.com/p/pyscripter/issues/detail?id=#426)) and New Editor Command "Select to brace"
    * Italian translation by Vincenzo Demasi added
    * Russian translation by Aleksander Dragunkin added
    * New IDE option "Highlight selected word" ([Issue #404](https://code.google.com/p/pyscripter/issues/detail?id=#404))
    * New IDE option "Use Python colors in IDE"
    * New Edit command "Copy File Name" available at the contex menu of the tab bar
    * New commands "Previous Frame", "Next Frame" to change frame using the keyboard ([Issue #399](https://code.google.com/p/pyscripter/issues/detail?id=#399))
    * JavaScript and PHP Syntax Highlighters added
  * **Issues addressed:**
    * [Issue #103](https://code.google.com/p/pyscripter/issues/detail?id=#103), [Issue #239](https://code.google.com/p/pyscripter/issues/detail?id=#239), [Issue #267](https://code.google.com/p/pyscripter/issues/detail?id=#267), [Issue #270](https://code.google.com/p/pyscripter/issues/detail?id=#270), [Issue #271](https://code.google.com/p/pyscripter/issues/detail?id=#271), [Issue #294](https://code.google.com/p/pyscripter/issues/detail?id=#294), [Issue #317](https://code.google.com/p/pyscripter/issues/detail?id=#317), [Issue #324](https://code.google.com/p/pyscripter/issues/detail?id=#324),  [Issue #343](https://code.google.com/p/pyscripter/issues/detail?id=#343), [Issue #378](https://code.google.com/p/pyscripter/issues/detail?id=#378), [Issue #395](https://code.google.com/p/pyscripter/issues/detail?id=#395), [Issue #403](https://code.google.com/p/pyscripter/issues/detail?id=#403), [Issue #405](https://code.google.com/p/pyscripter/issues/detail?id=#405), [Issue #407](https://code.google.com/p/pyscripter/issues/detail?id=#407), [Issue #411](https://code.google.com/p/pyscripter/issues/detail?id=#411), [Issue #412](https://code.google.com/p/pyscripter/issues/detail?id=#412), [Issue #413](https://code.google.com/p/pyscripter/issues/detail?id=#413), [Issue #419](https://code.google.com/p/pyscripter/issues/detail?id=#419), [Issue #421](https://code.google.com/p/pyscripter/issues/detail?id=#421), [Issue #422](https://code.google.com/p/pyscripter/issues/detail?id=#422), [Issue #425](https://code.google.com/p/pyscripter/issues/detail?id=#425), [Issue #432](https://code.google.com/p/pyscripter/issues/detail?id=#432)

### Version 2.1.1 (August 20, 2010) ###

  * **New features:**
    * Support for Python 3.2
    * New IDE Option added "Jump to error on Exception"  ([Issue #130](https://code.google.com/p/pyscripter/issues/detail?id=#130))
    * New IDE Option added "File template for new python scirpts"  ([Issue #385](https://code.google.com/p/pyscripter/issues/detail?id=#385))
    * New IDE Option added "Auto completion font"  ([Issue #365](https://code.google.com/p/pyscripter/issues/detail?id=#365))
    * French translation by Groupe AmiensPython added
  * **Bug fixes:**
    * [Issue #297](https://code.google.com/p/pyscripter/issues/detail?id=#297), [Issue #307](https://code.google.com/p/pyscripter/issues/detail?id=#307), [Issue #346](https://code.google.com/p/pyscripter/issues/detail?id=#346), [Issue #354](https://code.google.com/p/pyscripter/issues/detail?id=#354), [Issue #358](https://code.google.com/p/pyscripter/issues/detail?id=#358), [Issue #371](https://code.google.com/p/pyscripter/issues/detail?id=#371), [Issue #375](https://code.google.com/p/pyscripter/issues/detail?id=#375), [Issue #376](https://code.google.com/p/pyscripter/issues/detail?id=#376), [Issue #382](https://code.google.com/p/pyscripter/issues/detail?id=#382), [Issue #384](https://code.google.com/p/pyscripter/issues/detail?id=#384), [Issue #387](https://code.google.com/p/pyscripter/issues/detail?id=#387), [Issue #389](https://code.google.com/p/pyscripter/issues/detail?id=#389)

### Version 2.0 (July 30, 2010) ###

  * **New features:**
    * Support for Python 2.7
    * Moved to Rpyc v3.07, now bundled with PyScripter
    * IDE Option "Reinitialize before run" was added defaulting to True
    * The default Python engine is now the remote engine
    * Spanish translation by Javier Pim�s (incomplete) was added
  * **Bug fixes:**
    * [Issue #236](https://code.google.com/p/pyscripter/issues/detail?id=#236), [Issue #304](https://code.google.com/p/pyscripter/issues/detail?id=#304), [Issue #322](https://code.google.com/p/pyscripter/issues/detail?id=#322), [Issue #333](https://code.google.com/p/pyscripter/issues/detail?id=#333), [Issue #334](https://code.google.com/p/pyscripter/issues/detail?id=#334)

### Version 1.9.9.7 (May 20, 2009) ###

  * **New features:**
    * Updated theme engine with [customizable themes](http://code.google.com/p/pyscripter/wiki/Customization)
    * Python 3.1 support
  * **Bug fixes:**
    * [Issue #269](https://code.google.com/p/pyscripter/issues/detail?id=#269), [Issue #273](https://code.google.com/p/pyscripter/issues/detail?id=#273), [Issue #278](https://code.google.com/p/pyscripter/issues/detail?id=#278), [Issue #291](https://code.google.com/p/pyscripter/issues/detail?id=#291), [Issue #292](https://code.google.com/p/pyscripter/issues/detail?id=#292)

### Version 1.9.9.6 (Feb 16, 2009) ###

  * **New features:**
    * Remote interpreter and Debugger
    * Python 2.6 and 3.0 support
    * Project Explorer supporting multiple run configurations with advanced options
    * New debugger command: Pause
    * Execute selection command added (Ctrl-F7)
    * Interpreter command history improvements:
      * Delete duplicates
      * Filter history by typing the first few command characters
      * Up|Down keys at the prompt recall commands from history
    * Code Explorer shows imported names for (from ... import) syntax ([Issue 12](https://code.google.com/p/pyscripter/issues/detail?id=12))
    * Improved sort order in code completion
    * Save modified files dialog on exit
    * Finer control on whether the UTF-8 BOM is written
      * Three file encodings supported (Ansi, UTF-8, UTF-8 without BOM)
    * IDE option to detect UTF-8 encoding (useful for non-Python files)
    * IDE options for default linebreaks and encoding for new files
    * Warning when file encoding results in information loss
    * IDE option to position the editor tabs at the top
    * IDE Windows navigation shortcuts
    * Pretty print intperpreter output option (on by default)
    * Pyscripter is now Vista ready
    * Docking window improvements
    * PYTHONDLLPATH command line option so that Pyscripter can work with unregistered Python
    * Watches Window: DblClick on empty space adds a watch, pressing Delete deletes ([Issue 45](https://code.google.com/p/pyscripter/issues/detail?id=45))
    * Wrapping in Search & Replace ([Issue 38](https://code.google.com/p/pyscripter/issues/detail?id=38))
    * New IDE Option "Save Environment Before Run" ([Issue 50](https://code.google.com/p/pyscripter/issues/detail?id=50))
    * New IDE command Restore Editor pair to Maximize Editor (both work by double clicking the Tabbar)
    * New IDE Option "Smart Next Previous Tab" (z-Order) on by default ([Issue 20](https://code.google.com/p/pyscripter/issues/detail?id=20))
    * Word Wrap option exposed in Editor Options
    * New File Reload command
    * Import/Export Settings (Shortcuts, Highlighter schemes)
    * New IDE option "Auto-reload changed files" on by default ([Issue 25](https://code.google.com/p/pyscripter/issues/detail?id=25))
    * New menu command to show/hide the menu bar. The shortcut is Shift-F10 ([Issue 63](https://code.google.com/p/pyscripter/issues/detail?id=63))
    * New command line option --DPIAWARE (-D) to avoid scaling in VISTA high DPI displays ([Issue 77](https://code.google.com/p/pyscripter/issues/detail?id=77))
    * New command line option --NEWINSTANCE (-N) to start a new instance of PyScripter
    * You can disable a breakpoint by Ctrl+Clicking in the gutter
    * Syntax Errors are indicated by icon in the tabbar ([Issue 93](https://code.google.com/p/pyscripter/issues/detail?id=93))
    * Command to jump to the first syntax error (Shift+Ctrl+E)
    * New Firefox-like search/replace interface
    * Incremental Search ([Issue 100](https://code.google.com/p/pyscripter/issues/detail?id=100))
    * New command "Highlight search text" (Shft+Ctrl+H)
    * New command line option --DEBUG (-B) to use debug version of Python dll ([Issue 108](https://code.google.com/p/pyscripter/issues/detail?id=108))
    * New command "Word wrap" visible in the Editor toolbar ([Issue 112](https://code.google.com/p/pyscripter/issues/detail?id=112))
    * New command "Go to Debugger Position" ([Issue 118](https://code.google.com/p/pyscripter/issues/detail?id=118))
    * The size of the auto completion list is now persisted
    * Split Editor View ([Issue 31](https://code.google.com/p/pyscripter/issues/detail?id=31))
    * New parameter $[CmdLineArgs](CmdLineArgs.md) that returns the active command line arguments and can be used with external tools
    * New IDE options "Editor code completion" and "Interpreter code completion" which can be used to disable code completion
    * New IDE option "Show Tab Close Button"
    * New debugger command "Post mortem" ([Issue 26](https://code.google.com/p/pyscripter/issues/detail?id=26))
    * New IDE option "Post mortem on exception"
    * Auto-resizing the fields of list views by double clicking on column separators
    * Advanced search and replace external tool added (uses re.sub)
    * Enhanced Execute Selection command ([Issue 73](https://code.google.com/p/pyscripter/issues/detail?id=73))
    * Two new IDE options added (Dock Animation Interval and Dock Animation Move Width - [Issue 134](https://code.google.com/p/pyscripter/issues/detail?id=134))
    * Toolbar customization
    * Two new IDE options added ("Interpreter History Size" and "Save Command History") ([Issue 131](https://code.google.com/p/pyscripter/issues/detail?id=131))
    * Cut and copy without selection now cut and copy the current line (as in Visual Studio, [Issue 64](https://code.google.com/p/pyscripter/issues/detail?id=64))
    * Removed the Interpeter options "Clean up Namespace" and "Clean up sys.modules"
    * Improved HTML, XML highlighting with code completion and Web preview
    * C/C++ highlighting added
    * Two new interpreter commands added: Copy without prompts, and Paste with prompts ([Issue 183](https://code.google.com/p/pyscripter/issues/detail?id=183))
    * Localization using gettext (Japanese, Chinese and Greek translations added)
    * YAML highlighter added
  * **Bug fixes**
    * Shell Integration - Error when opening multiple files
    * Configure External Run - ParseTraceback not saved properly
    * Order of tabs not preserved in minimised docked forms
    * sys.argv contained unicode strings instead of ansi strings
    * Bug fixes and improvements in Editor Options Keystrokes tab ([Issue 6](https://code.google.com/p/pyscripter/issues/detail?id=6))
    * Better error handling of File Open and File Save
    * Page Setup Header and Footer not saved ([Issue 7](https://code.google.com/p/pyscripter/issues/detail?id=7))
    * Hidden Tabbed windows reappearing when restarting
    * Duplicate two-key editor command not detected
    * "Clean up namespace" and "Clean up sys modules" settings become effective after restarting PyScripter
    * Exception when setting the Active Line Color in Editor Options dialog
    * Raw\_input does not accept unicode strings
    * Error in docstring extraction ([Issue 11](https://code.google.com/p/pyscripter/issues/detail?id=11))
    * Fixed some problems with the toggle comment command
    * Fixed rare bug in restoring layout
    * Code tips wrong if comments are present among parameters ([Issue 15](https://code.google.com/p/pyscripter/issues/detail?id=15))
    * Notification of file changes can miss files ([Issue 17](https://code.google.com/p/pyscripter/issues/detail?id=17))
    * Certain syntax coloring options were not saved
    * ToDo List did not support encoded files and unicode
    * ToDo List did not support multiline comments ([Issue 14](https://code.google.com/p/pyscripter/issues/detail?id=14))
    * Fixed bug in IDE Shortcuts dialog
    * Swapped the positions of the indent/dedent buttons ([Issue 23](https://code.google.com/p/pyscripter/issues/detail?id=23))
    * Syntax highlighter changes to the interpreter are not persisted
    * Multiple target assignments are now parsed correctly
    * Gutter gradient setting not saved
    * Disabling a breakpoint had no effect
    * Tab order not preserved when restarting PyScripter
    * Disassembly and Documentation views not working with remote engines
    * More robust "Reinitialize" of remote Python engines (Issues 143, 145)
    * Shift-Tab does not work well with the Trim Trailing Spaces editor option
    * [Issue #28](https://code.google.com/p/pyscripter/issues/detail?id=#28), [Issue #32](https://code.google.com/p/pyscripter/issues/detail?id=#32), [Issue #39](https://code.google.com/p/pyscripter/issues/detail?id=#39), [Issue #40](https://code.google.com/p/pyscripter/issues/detail?id=#40), [Issue #41](https://code.google.com/p/pyscripter/issues/detail?id=#41), [Issue #46](https://code.google.com/p/pyscripter/issues/detail?id=#46), [Issue #47](https://code.google.com/p/pyscripter/issues/detail?id=#47), [Issue #48](https://code.google.com/p/pyscripter/issues/detail?id=#48), [Issue #49](https://code.google.com/p/pyscripter/issues/detail?id=#49), [Issue #52](https://code.google.com/p/pyscripter/issues/detail?id=#52), [Issue #55](https://code.google.com/p/pyscripter/issues/detail?id=#55), [Issue #56](https://code.google.com/p/pyscripter/issues/detail?id=#56), [Issue #57](https://code.google.com/p/pyscripter/issues/detail?id=#57), [Issue #65](https://code.google.com/p/pyscripter/issues/detail?id=#65), [Issue #66](https://code.google.com/p/pyscripter/issues/detail?id=#66), [Issue #67](https://code.google.com/p/pyscripter/issues/detail?id=#67), [Issue #70](https://code.google.com/p/pyscripter/issues/detail?id=#70), [Issue #71](https://code.google.com/p/pyscripter/issues/detail?id=#71), [Issue #72](https://code.google.com/p/pyscripter/issues/detail?id=#72), [Issue #74](https://code.google.com/p/pyscripter/issues/detail?id=#74), [Issue #75](https://code.google.com/p/pyscripter/issues/detail?id=#75), [Issue #76](https://code.google.com/p/pyscripter/issues/detail?id=#76), [Issue #81](https://code.google.com/p/pyscripter/issues/detail?id=#81), [Issue #82](https://code.google.com/p/pyscripter/issues/detail?id=#82), [Issue #83](https://code.google.com/p/pyscripter/issues/detail?id=#83), [Issue #86](https://code.google.com/p/pyscripter/issues/detail?id=#86), [Issue #88](https://code.google.com/p/pyscripter/issues/detail?id=#88), [Issue #90](https://code.google.com/p/pyscripter/issues/detail?id=#90), [Issue #91](https://code.google.com/p/pyscripter/issues/detail?id=#91), [Issue #92](https://code.google.com/p/pyscripter/issues/detail?id=#92), [Issue #94](https://code.google.com/p/pyscripter/issues/detail?id=#94), [Issue #96](https://code.google.com/p/pyscripter/issues/detail?id=#96), [Issue #98](https://code.google.com/p/pyscripter/issues/detail?id=#98), [Issue #99](https://code.google.com/p/pyscripter/issues/detail?id=#99), [Issue #100](https://code.google.com/p/pyscripter/issues/detail?id=#100), [Issue #102](https://code.google.com/p/pyscripter/issues/detail?id=#102), [Issue #105](https://code.google.com/p/pyscripter/issues/detail?id=#105), [Issue #106](https://code.google.com/p/pyscripter/issues/detail?id=#106), [Issue #107](https://code.google.com/p/pyscripter/issues/detail?id=#107), [Issue #109](https://code.google.com/p/pyscripter/issues/detail?id=#109), [Issue #113](https://code.google.com/p/pyscripter/issues/detail?id=#113), [Issue #117](https://code.google.com/p/pyscripter/issues/detail?id=#117), [Issue #119](https://code.google.com/p/pyscripter/issues/detail?id=#119), [Issue #120](https://code.google.com/p/pyscripter/issues/detail?id=#120), [Issue #120](https://code.google.com/p/pyscripter/issues/detail?id=#120), [Issue #122](https://code.google.com/p/pyscripter/issues/detail?id=#122), [Issue #123](https://code.google.com/p/pyscripter/issues/detail?id=#123), [Issue #125](https://code.google.com/p/pyscripter/issues/detail?id=#125), [Issue #132](https://code.google.com/p/pyscripter/issues/detail?id=#132), [Issue #134](https://code.google.com/p/pyscripter/issues/detail?id=#134), [Issue #135](https://code.google.com/p/pyscripter/issues/detail?id=#135), [Issue #136](https://code.google.com/p/pyscripter/issues/detail?id=#136), [Issue #137](https://code.google.com/p/pyscripter/issues/detail?id=#137), [Issue #138](https://code.google.com/p/pyscripter/issues/detail?id=#138), [Issue #139](https://code.google.com/p/pyscripter/issues/detail?id=#139), [Issue #140](https://code.google.com/p/pyscripter/issues/detail?id=#140), [Issue #141](https://code.google.com/p/pyscripter/issues/detail?id=#141), [Issue #146](https://code.google.com/p/pyscripter/issues/detail?id=#146), [Issue #147](https://code.google.com/p/pyscripter/issues/detail?id=#147), [Issue #150](https://code.google.com/p/pyscripter/issues/detail?id=#150), [Issue #153](https://code.google.com/p/pyscripter/issues/detail?id=#153), [Issue #155](https://code.google.com/p/pyscripter/issues/detail?id=#155), [Issue #160](https://code.google.com/p/pyscripter/issues/detail?id=#160), [Issue #164](https://code.google.com/p/pyscripter/issues/detail?id=#164), [Issue #165](https://code.google.com/p/pyscripter/issues/detail?id=#165), [Issue #166](https://code.google.com/p/pyscripter/issues/detail?id=#166), [Issue #167](https://code.google.com/p/pyscripter/issues/detail?id=#167), [Issue #168](https://code.google.com/p/pyscripter/issues/detail?id=#168), [Issue #169](https://code.google.com/p/pyscripter/issues/detail?id=#169), [Issue #171](https://code.google.com/p/pyscripter/issues/detail?id=#171), [Issue #174](https://code.google.com/p/pyscripter/issues/detail?id=#174), [Issue #178](https://code.google.com/p/pyscripter/issues/detail?id=#178), [Issue #182](https://code.google.com/p/pyscripter/issues/detail?id=#182), [Issue #186](https://code.google.com/p/pyscripter/issues/detail?id=#186), [Issue #193](https://code.google.com/p/pyscripter/issues/detail?id=#193), [Issue #195](https://code.google.com/p/pyscripter/issues/detail?id=#195), [Issue #196](https://code.google.com/p/pyscripter/issues/detail?id=#196), [Issue #197](https://code.google.com/p/pyscripter/issues/detail?id=#197), [Issue #198](https://code.google.com/p/pyscripter/issues/detail?id=#198), [Issue #201](https://code.google.com/p/pyscripter/issues/detail?id=#201), [Issue #202](https://code.google.com/p/pyscripter/issues/detail?id=#202), [Issue #204](https://code.google.com/p/pyscripter/issues/detail?id=#204), [Issue #206](https://code.google.com/p/pyscripter/issues/detail?id=#206), [Issue #208](https://code.google.com/p/pyscripter/issues/detail?id=#208), [Issue #212](https://code.google.com/p/pyscripter/issues/detail?id=#212), [Issue #219](https://code.google.com/p/pyscripter/issues/detail?id=#219), [Issue #226](https://code.google.com/p/pyscripter/issues/detail?id=#226), [Issue #228](https://code.google.com/p/pyscripter/issues/detail?id=#228), [Issue #229](https://code.google.com/p/pyscripter/issues/detail?id=#229), [Issue #234](https://code.google.com/p/pyscripter/issues/detail?id=#234), [Issue #235](https://code.google.com/p/pyscripter/issues/detail?id=#235), [Issue #237](https://code.google.com/p/pyscripter/issues/detail?id=#237), [Issue #253](https://code.google.com/p/pyscripter/issues/detail?id=#253), [Issue #261](https://code.google.com/p/pyscripter/issues/detail?id=#261)

> ### Version 1.7.2 (Oct 26, 2006) ###

  * **New features:**
    * Store toolbar positions
    * Improved bracket completion now also works with strings ([Issue #4](https://code.google.com/p/pyscripter/issues/detail?id=#4))
  * **Bug fixes:**
    * Bracket highlighting with non default background
    * Opening wrongly encoded UTF8 files results in empty module
    * File Format (Line End) choice not respected
    * Initial empty module was not syntax highlighted
    * Save As dialog had no default extension set
    * Unit Testing broken (regression)
    * Gap in the default tool bar ([Issue #3](https://code.google.com/p/pyscripter/issues/detail?id=#3))

### Version 1.7.1 (Oct 15, 2006) ###

  * **New features:**
    * Repeat scrolling of editor tabs
    * Massively improved start up time
    * Faster Python source file scanning
  * **Bug fixes:**
    * Infinite loop with cyclical Python imports

### Version 1.7 (Oct 14, 2006) ###

  * **New features:**
    * Unicode based editor and interactive interpreter
    * Full support for Python source file encodings
    * Support for Python version 2.5 and Current User installations
    * Check syntax as you type and syntax hints (IDE option)
    * Tab indents and Shift-Tab unindents (Editor Options - Tab Indents)
    * Editor Zoom in/out with keyboard Alt+- and Ctrl+mouse wheel
    * Improved Debugger hints and completion in the interpreter
    * work with expressions e.g. sys.path[1](1.md).
    * for debugger expression hints place the cursor on ')' or ']'
    * Improved activation of code/debugger hints
    * IDE options to Clean up Interpreter namespace and sys.modules after run
    * File Open can open multiple files
    * Syntax highlighting scheme selection from the menu
    * File filters for HTML, XML and CSS files can be customized
    * Option to disable gutter Gradient (Editor Options - Gutter Gradient)
    * Option to disable theming of text selection (Editor Options - theme selection)
    * Option to hide the executable line marks
    * Active Line Color Editor option added. Set to None to use default background
    * Files submenu in Tabs popup for easy open file selection
    * Add Watch at Cursor added to the Run menu and the Waches Window popup menu
    * Pop up menu added to the External Process indicator to allow easy termination of such processes
    * If the Ini file exists in PyScripter directory it is used in preference to the User Directory in order to allow USB storage installations
    * Editor options for each open file are persisted
    * Auto close brackets in the editor
    * Improved speed of painting the Interpreter window
    * Interactive Interpreter Pop up menu with separately persisted Editor Options
    * Toggle comment (Ctrl+^) in addition to comment/uncomment
    * File Explorer improvements (Favourites, Create New Folder)
    * File Templates
    * Windows Explorer file association (installation and IDE option)
    * Command line history
    * Color coding of new and changed variables in the Variables Window
  * **Bug fixes:**
    * Gutter glyphs painted when gutter is invisible
    * Sticky bracket highlighting in the interpreter window
    * Selecting lines by dragging mouse in the gutter sets breakpoint
    * Speed improvements and bugfixes related to layouts
    * Error in Variable Windows when showing dictionaries with non string keys
    * File notification error for Novel network disks
    * Wrong line number in External Run traceback message
    * No horizontal scroll in output window
    * Code completion Error with packages containing module with the same name
    * Problem with sys.stdin.readline() and partial line output (stdout) statements
    * Infinite loop when root of package is the top directory of a drive

> ### Version 1.5.1 (Mar 14, 2006) ###

  * **New features:**
    * Unit test integration (Automatic generation of tests, and testing GUI)
    * Added highlighting of HTML, XML and CSS files
    * Command line parameters for scripts run internally or debugged
    * IDE shortcut customization
    * Conditional breakpoints
    * Persistence of breakpoints, watches, bookmarks and file positions
    * Save and restore IDE windows layouts
    * Generate stack information when untrapped exceptions occur and give users the option to mail the generated report
    * Running scripts does not polute the namespace of PyScripter
    * Names in variables window are now sorted
    * Allow only a single Instance of Pyscripter and open command line files of additional invocations at new tabs
    * Interpreter window is now searchable
    * Added option to File Explorer to browse the directory of the Active script
    * New distinctive application icon thanks to Frank Mersmann and and Tobias Hartwich
    * File Explorer autorefreshes
    * Improved bracket highlighting
    * User customization (PyScripter.ini) is now stored in the user's Application Data direcrory to support network installations(breaking change). To restore old settings copy the ini file to the new location.
  * **Bug fixes:**
    * Resolved problems with dropping files from File Explorer
    * Restore open files options not taken into account
    * Resolved problems with long Environment variables in Tools Configure
    * Resolved problems with help files
    * Reduced problems with running wxPython scripts
    * Changing the Python Open dialog filter did not affect syntax highlighting
    * CodeExplorer slow when InitiallyExpanded is set
    * Help related issues
    * Other fixes

### Version 1.3 (Dec 18, 2005) ###

  * **New features:**
    * Code completion in the editor (Press Ctrl+Space while or before typing a name)
    * Parameter completion in the editor (Press Shift+Ctrl+Space)
    * Find definition and find references independent of BicycleRepairMan much faster and arguably better
    * Find definition by clicking works for imported modules and names
    * A new feature-rich Python code parser was developed for implementing the above
    * Improved the Variable Window (shows interpreter globals when not debugging and Doc strings)
    * Improved code and parameter completion in the interactive interpreter
    * Integrated regular expression tester
    * Code and debugger hints
    * Set the current directory to the path of the running script
    * Added IDE option MaskFUPExceptions for resolving problems in importing Scipy
    * Tested with FastMM4 for memory leaks etc. and fixed a couple of related bugs
    * Bug fixes and other improvements

### Version 1.2 (Aug 28, 2005) ###

  * **New features:**
    * Extended code editor:
      * Context sensitive help on Python keywords
      * Parameterized Code Templates (Ctrl-J)
      * Accept files dropped from Explorer
      * File change notification
      * Detecting loading/saving UTF-8 encoded files
      * Converting line breaks (Windows, Unix, Mac)
    * Editor Views
      * Disassembly
      * HTML Documentation (pydoc)
      * To Do List
      * Find and Replace in Files
      * Parameterized Code Templates
      * Choice of Python version to run via command line parameters
      * Run Python Script externally (highly configurable)
      * External Tools (External run and capture output)
      * Integration with Python tools such as PyLint, TabNanny, Profile etc.
      * Powerful parameter functionality for external tool integration
      * Find Procedure
      * Find Definition/Find references using [BicycleRepairMan](http://bicyclerepair.sourceforge.net/)
      * Find definition by clicking and browsing history
      * Modern GUI with docked forms and configurable look&feel (themes)

### Version 1.0 (Apr 13, 2005) ###

  * Initial release
