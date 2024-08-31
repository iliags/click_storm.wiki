# Getting Started

## Clicker Mode

![Screenshot](./images/Screenshot.png)

### 1. Top Bar

Clicking on the cog wheel will bring up the settings menu where you can change the language, start/stop hotkey, and other settings. The looping arrow icon will reset the current modes' settings to default. The `Clicker` and `Script` radio buttons changes between the different application modes.

### 2. Click Interval

The application will wait the amount of time set here between clicks. The variation number is in milliseconds only which is added to the originally specified duration as a random range.

### 3. Click Options

The mouse button is the button clicked while the clicker is active, the click type can be either single or double click.

### 4. Repeat Options

- Infinite: Constantly clicks the mouse using the interval and click settings until the stop hotkey or button is pressed.
- Turbo: Behaves the same as infinite, but only clicks when the primary mouse button is down.
- Count: Behaves like infinite, but stops after the specified number of clicks.

### 5. Cursor Position

- Cursor Position: Clicks wherever the mouse cursor currently is.
- Fixed Position: Moves the mouse and clicks at the specified location
  - Pick Position: Use this to select a position on the screen instead of entering X/Y coordinates

### 6. Action

Starts or stops the clicker.

## Script Mode

There are two ways to write scripts, first is to use the built-in script editor, second is to use [VSCode](https://code.visualstudio.com/).

An example script can be found [here](https://github.com/iliags/click_storm/blob/main/scripts/example.rhai).

### Built-In Editor

![Screenshot](./images/ScreenshotScripting.png)

#### 1. Top Bar

- New: Create a new script
- Open: Open a file from disk
- Reload: Reloads the current script from disk
- Save: Saves the file to disk

#### 2. Script

Type the script here. Common code writing features are not available, but it does have limited highlighting.

#### 3. Misc Tools

Miscellaneous tools to help with development, currently only displays the mouse position.

#### 4. Log

Script output and errors will appear here.

### VSCode

Install [VSCode](https://code.visualstudio.com/), install the Rhai Language extension (see screenshot), and download the click storm [definition file](https://github.com/iliags/click_storm/blob/main/scripts/click_storm_api.d.rhai) (right-click on the link, save target as).

![Screenshot](./images/ScreenshotRhaiVSCode.png)

Place the definition file in the same folder as the script you will be working on for the Rhai extension to automatically load it when you write the script. VSCode contains common code writing capabilities (auto-complete, better input handling, etc.) and is currently recommended over the built-in editor. The example script was written using the built-in editor to ensure it's usable.
