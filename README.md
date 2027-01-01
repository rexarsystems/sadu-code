<p align="center"><img src="logo.svg" width="110" alt=""></p>
<h1 align="center">Sadu Code</h1>
<p align="center">The desktop editor of the <a href="https://sadulang.com">Sadu programming language</a>, by Rexar Systems.<br>Arabic code runs right to left, English code left to right.</p>
<p align="center"><a href="https://code.sadulang.com/en">code.sadulang.com</a> · <a href="README.ar.md">العربية</a></p>

![A program in the editor, with its output and a table of the top customers below](pictures/main-en.png)

Version 1.0, for Windows 10 and 11. It comes out with version 0.2 of the language. The Sadu engine is inside, so there is nothing else to install.

## Install

**With one command:** open PowerShell from the Start menu, paste this and press Enter.

```powershell
irm https://sadulang.com/code.ps1 | iex
```

It downloads the installer from this repository, checks that it arrived whole, installs it and opens the editor. You can [read the whole command](https://sadulang.com/code.ps1) before you run it.

**Or with the installer:** download [Sadu-Code-Setup.exe](https://github.com/rexarsystems/sadu-code/releases/latest/download/Sadu-Code-Setup.exe) and run it. An "unknown publisher" message appears because the program is new and has no publisher certificate yet.

It needs no administrator rights and is installed for your account only. To remove it: Settings, then Apps. Your settings, and texts you have not saved, stay.

## Both languages, side by side

One button shows the same program in the other language next to it, and it follows as you type. You can save that copy to a file.

![The same program in English and Arabic](pictures/both-en.png)

## Mistakes, and how to fix them

The editor checks the program as you write. It says where the mistake is and what to do, and when it knows the fix, a button makes it.

![A misspelled variable, with the fix and a button](pictures/error-en.png)

## A real terminal

PowerShell inside the editor, with the `sadu` command ready. Open several, use `ssh`, and read Arabic with its letters joined.

![Running a program from the terminal](pictures/terminal-en.png)

## It asks before it runs

A program can read and change your files. Opening a folder runs nothing, and the first time you run a program from a folder someone else made, the editor shows its path and asks whether you trust it.

![The question, with the path of the folder](pictures/trust-en.png)

## Export a project

The whole project goes into one ZIP file. Data files and secrets are listed first, so you choose which go in. Hidden files such as `.env` stay out.

![The data files, each with a box to tick](pictures/zip-en.png)

## Everything it does

**Writing**

- Coloured code, in the direction of its language.
- Completes words and names, in Arabic and English.
- Indents new lines, and formats the whole program with one button.
- Find and replace, folding, and several open files.

**Files**

- Make, rename and move files and folders. Deleting sends them to the recycle bin.
- Drag files inside the project, or into it from Windows. Moving and copying never replace an existing file.
- The Sadu icon on Sadu files in Windows, opened by a double click. You can turn this off in the settings.

**Running**

- Output below the code. The CSV and JSON a program writes are shown as tables.
- A list of problems, a log of what ran, and a button that stops a program.
- When a program receives values, the editor asks for them first.

**The window**

- Fully in Arabic or English.
- Several windows, each returning to what was open in it.
- When a new version is out, a bar tells you. One press downloads it, installs it and opens the editor again with your texts as they were.

The editor goes online for one thing: asking GitHub about a new version. It sends nothing about you or your files, and you can turn it off in the settings. It takes no version without our signature.

## Shortcuts

| Command | Keys |
|---|---|
| Run | `F5` |
| Format | `Shift+Alt+F` |
| Terminal | <code>Ctrl+`</code> |
| New file | `Ctrl+N` |
| New window | `Ctrl+Shift+N` |
| Open a file | `Ctrl+O` |
| Open a folder | `Ctrl+K` |
| Save | `Ctrl+S` |
| Save as | `Ctrl+Shift+S` |
| Find | `Ctrl+F` |
| Settings | `Ctrl+,` |

## Try it

The [example/en](example/en) folder has five small programs. Open it with the Folder button and press `F5`.

## What it does not do yet

- It does not run on Mac or Linux.
- It does not pull projects from GitHub. That is for a later version.
- It has no debugger that stops at a line.
- The terminal runs what you type without asking about trust, like any terminal.

## Licence

© 2026 Rexar Systems. All rights reserved. The editor is free to use, for learning or for work. It may not be republished or sold ([terms](https://sadulang.com/en/terms)). The libraries it uses, and their licences, are in [THIRD-PARTY.md](THIRD-PARTY.md).
