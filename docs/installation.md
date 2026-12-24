# Installation

This is the official installation tutorial for LONGTMC. There are two ways to install: **Prism Launcher** and **manual install**. I highly recommend Prism Launcher: it's a one-click install with everything already configured.

> [!NOTE]
> The screenshots are from the Lithium Mining Reborn (v1.0) tutorial. The steps are the same for v1.1; only the file names have changed.

## Pick a profile

| Profile | Mods | Download |
|---|---|---|
| [True Bare Bones](profiles/true-bare-bones.md) | 18 | [LTMC-v1.1-True-Bare-Bones.zip](https://github.com/mage-matrix/LONGTMC/releases/download/v1.1/LTMC-v1.1-True-Bare-Bones.zip) |
| [Potato](profiles/potato.md) | 38 | [LTMC-v1.1-Potato.zip](https://github.com/mage-matrix/LONGTMC/releases/download/v1.1/LTMC-v1.1-Potato.zip) |
| [Potato Plus](profiles/potato-plus.md) | 71 | [LTMC-v1.1-Potato-Plus.zip](https://github.com/mage-matrix/LONGTMC/releases/download/v1.1/LTMC-v1.1-Potato-Plus.zip) |
| [Michaels Potato](profiles/michaels-potato.md) | 97 | [LTMC-v1.1-Michaels-Potato.zip](https://github.com/mage-matrix/LONGTMC/releases/download/v1.1/LTMC-v1.1-Michaels-Potato.zip) |

Not sure which? See [Profiles](profiles/README.md).

## Prism Launcher install

**Step 1:** Download and install [Prism Launcher](https://prismlauncher.org/) from their website.

**Step 2:** Download the profile zip you picked above. Open Prism Launcher and sign in with your Microsoft account using the button in the top right.

![Signing in to Prism Launcher](images/installation/step-1.jpg)

**Step 3:** Drag the zip file you downloaded into Prism Launcher.

![Dragging the zip into Prism Launcher](images/installation/step-2.jpg)

**Step 4:** A menu will appear (it might be behind another window; move your other windows). Click **OK** and the instance installs automatically.

![The import menu](images/installation/step-3.jpg)

**Step 5:** Press **Launch**. The game boots up completely configured.

![Launching the instance](images/installation/step-4.jpg)

**Step 6:** Join the server. When it asks to download its resource packs, choose **Yes**; they're required. If you're on Michaels Potato, run `/vss clearcache` once after your first join so distant terrain loads.

## Manual install (good luck)

**Get started:** use your preferred launcher to start a **1.21.11 Fabric** instance (Fabric Loader 0.20.1). Run the game once without mods first, or this method won't work.

**Step 1:** Download a profile zip from the table above and unzip it. Open your Minecraft instance's folder on one side, and the unzipped files on the other.

![The instance folder next to the unzipped files](images/installation/step-5.jpg)

**Step 2:** Enter the `minecraft` folder of your instance.

**Step 3:** Open the `minecraft` folder inside the unzipped profile, and drag everything in it (`mods`, `config`, `resourcepacks`, `options.txt` and the rest) into your instance's `minecraft` folder. If it asks to replace a file, choose **yes**: you want to replace the existing `options.txt`.

![Dragging the files into the minecraft folder](images/installation/step-6.jpg)

Your files should now look like this:

![The finished minecraft folder](images/installation/step-7.jpg)

You can now start the game. Every mod, with a link to download it, is also in the [mod list](mods.md).

**Voice chat:** use **Simple Voice Chat 2.6.28** to match the server.

**Congrats!**
