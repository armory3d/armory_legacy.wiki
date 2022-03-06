## Installation

The Armory engine is distributed as a Blender add-on:
1. [Download](https://www.blender.org/download/lts/2-93) Blender 2.93 LTS (earlier versions are not supported).
2. [Download](https://armory3d.org/download.html) and unpack the Armory SDK.<br/><br/>
   > ## "Where should I unpack the SDK?"
   >
   > You can unpack the SDK virtually everywhere, but to prevent strange errors:
   > - Make sure it is not in a location where Blender or Armory do not have the permission to read, write or execute files (e.g. in `C:\Program Files\` on Windows).
   > - Do not save the SDK in a path that is handled by a cloud software (e.g. OneDrive), the software might remove files on your local drive after synchronization with the cloud.
   > <br/>
   > The same goes for your personal project files!
3. In Blender, select `Edit > Preferences...` and navigate to the `Add-ons` tab.
4. Click the `Install...` button.
5. Select the `armory.py` file located in the extracted `ArmorySDK` folder.
6. Enable the Armory add-on in Blender: Simply click the checkbox next to `Render: Armory` from within `Preferences: Add-ons`.

Armory comes with a version of [Haxe](https://haxe.org/) and [Kha](https://kha.tech/), so you don't need to install those components separately.

---

<details>
<summary><b>To verify that Armory was installed correctly (click to expand)</b></summary>
<br>
  <ul>
  <li>Click on the small arrow that's on the left next to the now enabled checkbox in order to open the Armory settings page.</li>
  <li>Check whether the <code>SDK Path</code> field contains the path to the Armory SDK folder (the SDK folder is the one that contains all the sub-folders: <code>armory</code>, <code>iron</code>, <code>Kha</code>, <code>Krom</code>, etc).</li>
  <li>In case the <code>SDK Path</code> is blank: fill in the <code>SDK Path</code> field by clicking on the folder icon, then navigate to the location you have stored the Armory SDK folder and click on <code>Accept</code>.</li>
  <li>Save your .blend file and hit the <code>Play</code> (F5) button, located in the <code>Properties > Render > Armory Player</code> panel to test whether the installation was successful.</li>
  <li>If you don't see any user interface for Armory in Blender, check the console for error messages.</li>
</details>

> If you experience issues installing or using Armory, please look at [Wiki: Troubleshooting](https://github.com/armory3d/armory/wiki/troubleshooting) first. You can also open an issue in the [issue tracker](https://github.com/armory3d/armory/issues) on GitHub.

## Next Steps
Continue to the [Playground tutorial](playground) to learn more. There is also a [list of tutorials made by the community](https://github.com/armory3d/armory/wiki/community_tutorials).

## Code Editor

You can choose with which code editor Armory should open scripts.

- In Blender, select `Edit - Preferences...` and navigate to the `Add-ons` tab.
- Locate the Armory add-on.
- Activate `Show Advanced`
- Under `Code Editor` you can select the editor you want to use.

### System default
Armory tries to automatically select the correct editor. This works as follows:  
If an environment variable `VISUAL` is set, the editor is selected from the path specified there. If `VISUAL` does not exist, the environment variable `EDITOR`, which is actually intended for console-based editors, is used instead.
If both variables do not exist, the operating system tries to choose the correct editor itself.

### VS Code (recommended) | Kode Studio
1. Download and install [Visual Studio Code](https://code.visualstudio.com/) and the [Kha Extension pack](https://marketplace.visualstudio.com/items?itemName=kodetech.kha-extension-pack) or [Kode Studio](https://github.com/Kode/KodeStudio/releases).
2. Open Armory addon's settings on the Blender Settings.
3. Toggle `Show Advanced` if it's disabled.
4. Select the `VS Code | Kode Studio` option in the `Code Editor` dropdown.
5. Point `Code Editor Executable` to the executable file of your installed copy:
   - For **Windows**, it may be in one of the following directories, depending of the version you have installed:
     - `C:\Program Files (x86)\Microsoft VS Code\`
     - `C:\Program Files\Microsoft VS Code\`
     - `C:\Users\{UserName}\AppData\Local\Programs\Microsoft VS Code\`
   - For **Linux**, by default it's installed in `/usr/bin/code` or `snap/bin/code` if you are using snap. You can check the install dir by running `which code` or `whereis code` on the terminal.<br/><br/>
   ![Setting up VS Code](https://github.com/armory3d/armory_wiki_images/blob/master/setup/code.gif "Setting up VS Code, as seen on Linux")
6. Finally, to make sure the *Kha Extension Pack* uses the correct versions of Haxe, Kha and Krom:
   1. Open the command palette by pressing F1.
   2. Then type `Preferences: Open Settings (JSON)` and click on the option with that label.
   3. Paste the following three lines at the end of the now opened `settings.json` file inside the brackets (**make sure to replace `<ArmorySDK>` below with your SDK path!**):
      ```json
      "haxe.executable": "<ArmorySDK>/Kha/Tools/haxe/haxe-linux64",
      "kha.khaPath": "<ArmorySDK>/Kha",
      "krom.kromPath": "<ArmorySDK>/Krom"
      ```
      Save the file after adding and modifiying these lines and you're good to go!

### Sublime Text
- Download [Sublime Text](https://www.sublimetext.com/) + (optional) [Haxe Bundle](https://packagecontrol.io/packages/Haxe) from Sublime's [PackageControl](https://packagecontrol.io/installation)
- In the Armory preferences, point `Code Editor Executable` to the executable file of your installed copy like it is explained in the section for [VSCode](#vs-code-recommended--kode-studio) above.
- Then, for each project a basic _[project_name].sublime-project_ file gets created upon export if it doesn't exist yet.

### Custom
- Point `Code Editor Executable` to the executable file of your custom editor.
