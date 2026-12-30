# VS Code PhpStorm Islands

Make VS Code look like PhpStorm's Islands theme: rounded panels, JetBrains icons, glowing top and bottom bars, and a clean terminal.

![VS Code with rounded dark panels, glowing top and bottom bars, and a full-width terminal](preview.png)

The preview uses a similar color theme and VS Code's default icons. Yours will show the JetBrains icons.

> Unofficial project, not affiliated with or endorsed by JetBrains or Microsoft.

## What's in here

| File | What it does |
| --- | --- |
| `settings.json` | Theme, icons, layout, editor and terminal settings |
| `phpstorm.css` | Glowing bars, project badge, hamburger menu and side icons |

## Before you start

- You need Windows 10 or 11 with winget, and VS Code 1.129 or later.
- The style file needs an extension that **changes VS Code's own files**. VS Code then warns that your installation "appears to be corrupt", and every VS Code update removes the style until you apply it again. To avoid both, see [Use it without the style file](#use-it-without-the-style-file).

## Install

### 1. Install the extensions, PowerShell 7 and the font

```powershell
code --install-extension ericgomez.phpstorm-theme
code --install-extension fogio.jetbrains-file-icon-theme
code --install-extension fogio.jetbrains-product-icon-theme
code --install-extension be5invis.vscode-custom-css
winget install Microsoft.PowerShell --source winget
```

Download the free [JetBrains Mono font](https://www.jetbrains.com/lp/mono/), unzip it, select the `.ttf` files, then right-click and choose **Install**.

Close every VS Code window and reopen it.

### 2. Copy the style file

Download this repo, open PowerShell in its folder and run:

```powershell
Copy-Item phpstorm.css $HOME
```

Open the copy and change `ML` to your project's initials.

### 3. Add the settings

1. In VS Code, press `Ctrl+Shift+P` and run **Preferences: Open User Settings (JSON)**.
2. Save a copy of that file somewhere safe, so you can undo this later.
3. Add the settings from this repo's `settings.json` to yours. Don't replace your whole file, or you will lose your own settings. If a setting appears twice, the lower one wins.
4. In `vscode_custom_css.imports`, replace `YOUR-NAME` with your Windows user folder name. Write any space in it as `%20`.

### 4. Turn on the style file

1. Close every VS Code window. Right-click VS Code in the Start menu and choose **Run as administrator**, just this once.
2. Press `Ctrl+Shift+P` and run **Reload Custom CSS and JS**.
3. Close VS Code and open it normally.
4. When the "corrupt" warning appears, click its gear and choose **Don't Show Again**. Don't reinstall.

### 5. Arrange the layout

1. Press `Ctrl+Shift+P` and run **Set Panel Alignment to Justify** for a full-width terminal.
2. Right-click the **Explorer** title and untick the sections you don't use.
3. Right-click the bottom bar and untick the items you don't use.

### 6. Add the terminal prompt (optional)

This shows your folder and git branch in color. In a PowerShell 7 terminal, run:

```powershell
if (!(Test-Path $PROFILE)) { New-Item -Path $PROFILE -Type File -Force }
notepad $PROFILE
```

Paste this at the end of the file, save it and open a new terminal:

```powershell
Set-PSReadLineOption -PredictionSource History -PredictionViewStyle InlineView
function prompt {
    $e = [char]27
    $text = "$e[94m$(Split-Path -Leaf $PWD)$e[0m"
    $branch = git branch --show-current 2>$null
    if ($branch) { $text += " $e[32m$branch$e[0m" }
    "$text $e[35m>$e[0m "
}
```

## Use it without the style file

You keep the theme, icons, rounded panels and terminal colors, but not the glow, badge or side icons.

1. Skip the `be5invis.vscode-custom-css` extension and steps 2 and 4.
2. Leave out the `vscode_custom_css.imports` setting.
3. Set `window.menuBarVisibility` to `"classic"` and `panels.spacing` to `2`.

## Change the colors

Edit the values at the top of `phpstorm.css`, run **Reload Custom CSS and JS** and restart VS Code.

| Value | What it changes |
| --- | --- |
| `--ps-initials` | Letters in the project badge, the same in every project |
| `--ps-badge` | Badge color |
| `--ps-glow` | Glow on the top bar |
| `--ps-bottom` | Glow on the bottom bar |
| `--ps-frame` | Gray around the panels |

To make the bottom glow follow your status bar color, set `--ps-bottom` to `var(--vscode-statusBar-background)`.

## After a VS Code update

An update replaces the files the style is written into, so apply it again:

1. Press `Ctrl+Shift+P` and run **Reload Custom CSS and JS**. If you get a permission error, open VS Code as administrator and run it again.
2. Restart VS Code.

To choose when updates happen, add `"update.mode": "manual"` to your settings and run **Check for Updates** about once a month. Updates include security fixes, so don't leave it much longer.

## Fix common problems

| What you see | What to do |
| --- | --- |
| Icons did not change | Run **Preferences: File Icon Theme** and **Preferences: Product Icon Theme**, and pick the JetBrains ones |
| No glow or side icons | Check the file address in `vscode_custom_css.imports`, then repeat step 4 |
| Side icons disappeared | They only show while the bottom panel is open; press `Ctrl+J` |
| Panels are not rounded | Update VS Code and check that `window.density.layout` is `default` |
| Left icon bar is still wide | Search settings for `activity bar compact` and tick it, in the **Workspace** tab too if there is one |
| Running scripts is disabled | Run `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`, which lets your own local scripts run |

## Undo it

1. Press `Ctrl+Shift+P` and run **Disable Custom CSS and JS**.
2. Put your saved settings back.
3. Remove the prompt lines from your PowerShell profile, if you added them.
4. Restart VS Code.

## Known limits

- PhpStorm's Run and Debug buttons and its right-hand icon bar are not included.
- Clicking the project name opens VS Code's search, not a list of projects or branches.
- A large VS Code update can move parts of the window and break the style file until it is adjusted.
