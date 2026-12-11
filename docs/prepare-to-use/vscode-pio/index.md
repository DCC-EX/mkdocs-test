# Installing the Software with VSCode and PlatformIO

<!-- ==TODO== URGENT - Page for Installing EX-CommandStation using VSCode and PlatformIO. Needs screenshots and a lot more detail. -->

Visual Studio Code (VSCode) with the PlatformIO (PIO) extension is the recommended way for advanced users to install the **EX-CommandStation** software if **EX-Installer** is not sufficient for their needs.

!!! NOTE inline end "The Arduino IDE is not supported from v5.9"

    The Arduino IDE cannot be used to install the **EX-CommandStation** software from version 5.9. Hence the need for VSCode.

!!! IMPORTANT "Not Recommended for novice users"

    While it is possible install the software using VSCode/PlatformIO (or with the Arduino IDE up to version 5.8) we seriously ***DO NOT RECOMMEND IT*** for novice users. It is an order of magnitude more complex, much slower, and with a very high probability of getting something wrong unless you really know what you are doing.  

    The **EX‑Installer** will meet 100% of the needs of a most users with considerably less effort.

## Installation

[Visual Studio Code (VSCode)](https://code.visualstudio.com/) with the PlatformIO (PIO) needs to be [installed](installing-vsc-and-pio.md) on a Windows, macOS or Linux PC or laptop.

We also recommend [installing](installing-vsc-and-pio.md) *git command line* or *GitHub Desktop* to be able to manage your local copy of the **EX-CommandStation** GitHub repository.

### One time requirement

!!! Note inline end "CommandStation-EX VS EX-CommandStation"

    Historically what is now called **EX-CommandStation** was originally called 'CommandStation-EX', and as a result the GitHib repository it is stored in is still called 'CommandStation-EX' even though it has a new name.

1. Download and install [VSCode and PlatformIO](installing-vsc-and-pio.md) if you have not already done so.
2. Either:
    * [Download the CommandStation-EX zip file](#downloading-the-commandstation-ex-github-repository-not-preferred) and extract it to a folder

        or

    * [Clone the CommandStation-EX github repository](#cloning-the-commandstation-ex-github-repository) to a local folder (recommended) using the [git command line](#using-the-git-command-line) or [GitHub Desktop](#using-github-desktop)

    The local folder must be named ``CommandStation-EX``

### Ongoing requirements

1. Update the local CommandStation-EX folder. Either:
    * [Download a new CommandStation-EX zip file](#pulling-commandstation-ex-updates-from-the-github-repository) and extract it to same folder again

        or

    * Pull the changes the CommandStation-EX github repository to a local folder (recommended) using the [git command line](#updating-using-the-git-command-line) or [GitHub Desktop](#updating-using-github-desktop-recommended)

2. Connect your device (**EX-CSB1** or microcontroller) to your PC
3. Select the correct [Environment (microcontroller type)](#environments-microcontroller-types) for your device
4. Select the correct USB port
5. Add or update your ``myConfig.h`` if needed
6. Add or update your ``myAutomation.h`` if needed
7. Open ``CommandStation-EX.ino``, or any .cpp file
8. Build and upload. ('Arrow' button in the top right)<br/>*(A/any file must be open or the button will not show.)*

    ![Upload](../../_static/images/vscode-and-pio/vscode-upload.png){ width=200px }

etc. TODO

----

## Getting a local clone or copy of the CommandStation-EX github repository 

### Downloading the CommandStation-EX github repository (not preferred)

* Open the [releases page](https://github.com/DCC-EX/CommandStation-EX/releases)
* Download the associated zip file of the latest release
* Extract the contents of the zip file to a new `CommandStation-EX` folder

### Cloning the CommandStation-EX github repository

Cloning, rather then simply downloading a new zip file, has the advantage of only requiring a single command or action to retrieve the latest, updated, version of the code.

#### Using the git command line

[Git command line tools](https://git-scm.com/) must be installed to do this.

* Create a new local folder that you want the new folder to be created in. (The new folder will be created below the folder you choose here)
* Open a terminal and navigate to that folder
* Issue the command `git clone https://github.com/DCC-EX/CommandStation-EX.git`

#### Using GitHub Desktop

[GitHub Desktop](https://github.com/apps/desktop) (Recommended) must be installed to do this.

* Open GitHub Desktop
* Select `File` -> `Clone Repository...`
* Enter the URL for the *EX-CommandStation* project: `https://github.com/DCC-EX/CommandStation-EX`
* Select folder to put the new folder in. (The new folder will be created below the folder you choose here)
* click `Clone`

----

## Pulling CommandStation-EX updates from the github repository

### Updating using the zip files (not preferred)

* Open the [releases page](https://github.com/DCC-EX/CommandStation-EX/releases)
* Download the associated zip file of the latest release
* Extract the contents of the zip file to your `CommandStation-EX` folder

Any personalised `myAutomation.h` or `myConfig.h` will not be overwritten.

### Updating using the git command line

TODO

Any personalised `myAutomation.h` or `myConfig.h` will not be overwritten.

### Updating using GitHub Desktop (recommended)

* Open GitHub Desktop
* Make sure the `CommandStation-EX` folder is selected
* Select the branch you want to pull (normally `master`)
* click `Fetch origin`

![GitHub Desktop Branches](../../_static/images/github-desktop/github-desktop-branches.png){ width=400px }

Any personalised `myAutomation.h` or `myConfig.h` will not be overwritten.

----

## Getting a specific version of EX-CommandStation

The default will always be to retrieve the latest version (production or development) of the code. Getting a specific, not current, version of the CommandStation-EX repository requires additional steps.

### List available releases

To see the list of available *production* releases, on the [GitHub website](https://github.com/DCC-EX/CommandStation-EX):

* Open the [releases page](https://github.com/DCC-EX/CommandStation-EX/releases)

To see the list of available *development* and *production* releases, on the [GitHub website](https://github.com/DCC-EX/CommandStation-EX):

* Select `devel` in the dropdown and select the `tags` tab

    ![GitHub Tags](../../_static/images/vscode-and-pio/github-tags.png){ width=300px }

### Retrieve a specific release

#### To retrieve a specific production release

By retrieving the zip files:

* Open the [releases page](https://github.com/DCC-EX/CommandStation-EX/releases)
* Find the release you require
* Download the associated zip file
* Extract the contents of the zip file to your `CommandStation-EX` folder

By Using the git command line:

* Open a terminal and navigate to your `CommandStation-EX` folder
* Issue the command `git checkout <tag-name>` replacing `<tag-name>` with the release you require

Any personalised `myAutomation.h` or `myConfig.h` will not be overwritten.

#### To retrieve a specific development release

By Using the git command line:

* Open a terminal and navigate to your `CommandStation-EX` folder
* Issue the command `git checkout <tag-name>` replacing `<tag-name>` with the release you require

Any personalised `myAutomation.h` or `myConfig.h` will not be overwritten.

----

## Environments (Microcontroller Types)

You must select the correct 'environment', which includes the microcontroller type, depending on your hardware and the variant of the **EX-CommandStation** software you want to download.

![VSCode Environment List](../../_static/images/vscode-and-pio/vscode-enviroment-list.png){ width=400px }

| Environment | Description |
| -- | -- |
| env:CSB1 | **EX-CSB1** without the optional **EX-8874** motor shield |
| env:CSB1-4Tracks | **EX-CSB1** *with* the optional **EX-8874** motor shield |
| env:ESP32-CS | ESP32 as a EX-CommandStation |
| env:ESP32-NODE | ESP32 as a Node |
| env:matouch_esp32c3 | |
| env:esp32c5 | |
| env:esp32c6 | |
| env:waveshare_esp32_s3_audio | |
| env:elecrow_esp32_s3_5inch | |
| env:Nucleo-F411RE | |
| env:Nucleo-F446RE | |
| env:Nucleo-F401RE | |
| env:Nucleo-F446ZE | |
| env:Nucleo-F429ZI | |
| env:Nucleo-F439ZI | |

----

## Branches

### PROD

TODO - provide an a explanation of PROD

### DEVEL

TODO - provide an a explanation of DEVEL

### Other branches

TODO - generally avoid unless you really know what you are doing.

etc. TODO- provide an a explanation of the other branches
