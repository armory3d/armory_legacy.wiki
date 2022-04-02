# How it Works

The Armory engine is distributed as a Blender add-on & external SDK.

# Installation

**1. [Download](https://www.blender.org/download/lts/2-93) Blender 2.93 LTS (earlier and 2.93+ versions are not supported).**

**2. [Download](https://armory3d.org/download) and unpack the Armory SDK.**

   > ## **"Where should I unpack the SDK?"**
   >
   > **You can unpack the SDK virtually everywhere, but to prevent strange errors:**
   > - **Make sure it is not in a location where Blender or Armory do not have the permission to read, write or execute files (e.g. in `C:\Program Files\` on Windows).**
   > - **Do not save the SDK in a path that is handled by a cloud software (e.g. OneDrive), the software might remove files on your local drive after synchronization with the cloud.**
   >
   > **The same goes for your personal project files!**

**3. In Blender, navigate to the `User Preferences` Editor:**

![image](https://user-images.githubusercontent.com/69180012/161357087-ed567968-efb4-41d8-a9ab-93827cf3fa55.png)

**4. Navigate to the `Add-ons` panel:**

![image](https://user-images.githubusercontent.com/69180012/161357265-1bec525b-77be-44f5-a2d5-8188b5d60e80.png)

**5. Click the `Install...` button:**

![image](https://user-images.githubusercontent.com/69180012/161357286-b4134fa9-2d42-4cdb-b33b-c02af1f6216b.png)

**6. Navigate to your extracted `armsdk` folder, then select the addon script `armory.py`:**

![image](https://user-images.githubusercontent.com/69180012/161357354-7855bed9-95f1-49bc-a64c-91d9e4425c7d.png)

**7. Once the addon is successfully installed, enter the keyword "armory" into the search-bar:**

![image](https://user-images.githubusercontent.com/69180012/161357518-4ab63880-0c84-45c2-aa40-b551ccf0504c.png)

**8. Finally, enable the Armory add-on via the `checkbox` that should now be accessible/visible:**

![image](https://user-images.githubusercontent.com/69180012/161357705-60a7fc5c-e0e6-4ba3-b669-40fd5772a5e0.png)

# How to Verify is Armory Installed Correctly

<details>
<summary><b>(click to expand)</b></summary>
<ul>
  <li>Click on the small arrow that is to the left of the enabled addon checkbox in order to open the Armory settings page.</li>

  <li>Check whether the <code>SDK Path</code> field that points to the Armory SDK folder is correct.</li><br />
  The SDK folder is the folder that contains all of the sub-folders: <code>armory</code>, <code>iron</code>, <code>Kha</code>, <code>Krom</code>, etc).

  <li>In case the <code>SDK Path</code> is blank: fill in the <code>SDK Path</code> field by clicking on the folder icon, then navigate to the file-path you have stored the Armory SDK folder at and then click on the <code>Accept</code> button.</li>

  <li>Save your <code>.blend</code> file and hit the <code>Play</code> (F5) button, located in the <code>Properties > Render > Armory Player</code> panel to test whether the installation was successful.</li>

  <li>If you do not see any user-interface relating to Armory in Blender, check the console for error messages.</li>
</ul>
</details>

> If you experience issues installing or using Armory, please look at [Wiki: Troubleshooting](https://github.com/armory3d/armory/wiki/troubleshooting) first. You can also open an issue in the [issue tracker](https://github.com/armory3d/armory/issues) on GitHub.

# Next Steps

Armory comes with a version of [Haxe](https://www.haxe.org/) and [Kha](https://kha.tech/), so you do not need to install those components independently.

Continue to the [Playground tutorial](playground) to learn more. There is also a [list of tutorials](https://www.github.com/armory3d/armory/wiki/community_tutorials) made by the community.

## Code Editor

You can choose which external code-editor Armory should open scripts in.

- In Blender, navigate to the `User Preferences`Editor.

- Navigate to the `Add-ons` tab.

- Locate to your installed Armory add-on.

- Toggle `Show Advanced`.

- Under `Code Editor`, select the external editor you wish to use.

## System Default

Armory tries to automatically select the correct editor. This works as follows:  
If an environment variable `VISUAL` is set, the editor is selected from the path specified there. If `VISUAL` does not exist, the environment variable `EDITOR`; which is actually intended for console-based editors, is used instead.
If both variables do not exist, the operating system tries to choose the correct editor itself.

## VS Code (recommended) | Kode Studio

**1. Download and install [Visual Studio Code](https://code.visualstudio.com/) and the [Kha Extension pack](https://marketplace.visualstudio.com/items?itemName=kodetech.kha-extension-pack) or [Kode Studio](https://github.com/Kode/KodeStudio/releases).**

**2. Open Armory addon's settings on the Blender Settings.**

**3. Toggle `Show Advanced` if it's disabled.**

**4. Select the `VS Code | Kode Studio` option in the `Code Editor` dropdown.**

**5. Point `Code Editor Executable` to the executable file of your installed copy:**

   - For **Windows**, it may be in one of the following directories, depending of the version you have installed:

     - `C:\Program Files (x86)\Microsoft VS Code\`

     - `C:\Program Files\Microsoft VS Code\`

     - `C:\Users\{UserName}\AppData\Local\Programs\Microsoft VS Code\`

   - For **Linux**, by default it's installed in `/usr/bin/code` or `snap/bin/code` if you are using snap.<br />

You can check the install dir by running `which code` or `whereis code` in the terminal.<br/><br/>

   ![Setting up VS Code](https://github.com/armory3d/armory_wiki_images/blob/master/setup/code.gif "Setting up VS Code, as seen on Linux")

**6. Finally, to make sure the *Kha Extension Pack* uses the correct versions of Haxe, Kha and Krom:**

   1. Open the command palette by pressing F1.

   2. Then type `Preferences: Open Settings (JSON)` and click on the option with that label.

   3. Paste the following three lines at the end of the now opened `settings.json` file inside the brackets (**make sure to replace `<ArmorySDK>` below with your SDK path!**):
      ```json
      "haxe.executable": "<ArmorySDK>/Kha/Tools/haxe/haxe-linux64",
      "kha.khaPath": "<ArmorySDK>/Kha",
      "krom.kromPath": "<ArmorySDK>/Krom"
      ```
      Save the file after adding and modifiying these lines and you're good to go!

## Sublime Text

- Download [Sublime Text](https://www.sublimetext.com/) + (optional) [Haxe Bundle](https://packagecontrol.io/packages/Haxe) from Sublime's [PackageControl](https://packagecontrol.io/installation)

- In the Armory preferences, point `Code Editor Executable` to the executable file of your installed copy like it is explained in the section for [VSCode](#vs-code-recommended--kode-studio) above.

- Then, for each project a basic `_[project_name].sublime-project_` file gets created upon export if it doesn't exist yet.

## Custom

- Point `Code Editor Executable` to the executable file of your custom editor.
