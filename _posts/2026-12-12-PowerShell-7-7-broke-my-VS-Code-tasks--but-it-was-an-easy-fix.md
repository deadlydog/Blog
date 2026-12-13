---
title: "PowerShell 7.7 broke my VS Code tasks, but it was an easy fix"
permalink: /PowerShell-7-7-broke-my-VS-Code-tasks--but-it-was-an-easy-fix/
#date: 2099-01-15T00:00:00-06:00
#last_modified_at: 2099-01-22
comments_locked: false
toc: false
categories:
  - PowerShell
  - Visual Studio Code
tags:
  - PowerShell
  - Visual Studio Code
---

Visual Studio Code allows you to define custom tasks in a `.vscode/tasks.json` file.
This is useful for automating repetitive tasks like building and publishing your project, running tests, or running any custom scripts you frequently use.

## The problem

PowerShell 7.7 GA became available on November 10th, 2026.
Shortly after updating from PowerShell 7.6 to 7.7, I noticed that my VS Code tasks using `pwsh` stopped working.
They would all fail with the error message:

> The terminal process failed to launch: A native exception occurred during launch (File not found: ).

## The solution

The fix was to use `pwsh.exe` instead of `pwsh` for the shell executable in the `tasks.json` file for each PowerShell task.
That is, change:

```json
"executable": "pwsh",
```

to:

```json
"executable": "pwsh.exe",
```

## Example tasks

I have many PowerShell projects where I use custom tasks to quickly run PSScriptAnalyzer, Pester tests, and more.
Even in non-PowerShell projects I often have PowerShell scripts to automate repetitive tasks, and I kick them off using VS Code tasks.

Here is an example of 3 custom tasks in one of my project's `.vscode/tasks.json` file:

```json
{
  "label": "Run PSScriptAnalyzer linter",
  "type": "shell",
  "options": {
    "shell": {
      "executable": "pwsh.exe",
      "args": [
        "-NoProfile",
        "-Command"
      ]
    }
  },
  "command": "Invoke-ScriptAnalyzer -Path . -Recurse -EnableExit",
  "group": "build",
  "presentation": {
    "reveal": "always",
    "panel": "dedicated",
    "clear": true,
    "group": "build"
  },
  "problemMatcher": [
    "$func-powershell-watch"
  ]
},
{
  "label": "Run all Pester tests",
  "type": "shell",
  "options": {
    "shell": {
      "executable": "pwsh.exe",
      "args": [
        "-NoProfile",
        "-Command"
      ]
    }
  },
  "command": "Invoke-Pester -Configuration (New-PesterConfiguration @{ Output = @{ Verbosity = 'Detailed' }})",
  "group": "test",
  "presentation": {
    "reveal": "always",
    "panel": "dedicated",
    "clear": true
  },
  "problemMatcher": [
    "$func-powershell-watch"
  ]
},
{
  "label": "Create new blog post",
  "type": "shell",
  "options": {
    "shell": {
      "executable": "pwsh.exe",
      "args": [
        "-NoProfile",
        "-Command"
      ]
    }
  },
  "command": "${workspaceFolder}/Scripts/NewBlogPost.ps1",
  "group": "none",
  "presentation": {
    "reveal": "always"
  },
  "problemMatcher": [
    "$func-powershell-watch"
  ]
},
```

Previously, instead of using:

```json
"executable": "pwsh.exe",
```

I was just using:

```json
"executable": "pwsh",
```

Which led to the `File not found` error.
It's a quick and easy fix, but took me a while to figure it out.

## Why it possibly broke

I'm not 100% certain, but I believe it broke because starting in PowerShell 7.7, the primary installation method is via an MSIX package ([read the announcement here](https://devblogs.microsoft.com/powershell/powershell-msi-deprecation/)); PowerShell 7.6 and prior used an MSI installer.

The difference is that the old MSI installer would install all versions of Pwsh to the predictable system directory at `C:\Program Files\PowerShell\7\pwsh.exe`.
The new MSIX package installs PowerShell in a random location within the user directory and Program Files directory.

For example, on my machine Pwsh 7.7 shows up at:

- C:\Users\My-Username\AppData\Local\Microsoft\WindowsApps\pwsh.exe (0 bytes)
- C:\Users\My-Username\AppData\Local\Microsoft\WindowsApps\Microsoft.PowerShell_8wekyb3d8bbwe\pwsh.exe (0 bytes)
- C:\Program Files\WindowsApps\Microsoft.PowerShell_7.7.1.0_x64__8wekyb3d8bbwe\pwsh.exe (208 KB)

The user directory paths look to just be shortcuts to the new random Program Files path, as they are 0 bytes in size.

Even after adding these 3 directories to my PATH environment variable, VS Code tasks still couldn't locate the Pwsh executable unless I included the file extension.
The odd thing is that just using `pwsh` works fine from Pwsh, Windows PowerShell, and Command Prompt, so I'm not certain why VS Code needs to have the `.exe` extension specified for its tasks.

I did find a user reported this bug to [the VS Code GitHub repository here](https://github.com/microsoft/vscode/issues/320669), but as of this writing there has been no response from the VS Code team.
It does mention this as the likely cause of the issue, which supports my theory that the MSIX installer caused the problem:

> Copilot tells me that VS Code's task runner uses Node.js's child_process.spawn which bypasses the MSIX execution alias resolution and therefore can no longer find the executable to run.

## Conclusion

Hopefully this helps you fix up your VS Code PowerShell tasks quickly.

Happy coding!

![Pwsh breaks VS Code tasks logo](/assets/Posts/2026-12-12-PowerShell-7-7-broke-my-VS-Code-tasks--but-it-was-an-easy-fix/pwsh-breaks-vs-code-tasks-logo.png)
