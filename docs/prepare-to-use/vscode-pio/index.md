# Installing the Software with VSCode and PlatformIO

*PLACEHOLDER*

==TODO== URGENT - Page for Installing EX-CommandStation using VSCode and PlatformIO. Needs screenshots and a lot more detail.

Visual Studio Code (VSCode) with the PlatformIO (PIO) extension is the recommended way for advanced users to install the **EX-CommandStation** software if **EX-Installer** is not sufficient for their needs.

!!! IMPORTANT "Arduino IDE is not supported from v5.9"

    The Arduino IDE cannot be used to install the **EX-CommandStation** software from  version 5.9.  

!!! IMPORTANT "Not Recommended for novice users"

    While it is possible install the software using VSCode/PlatformIO (or with the Arduino up to version 5.8) we seriously ***DO NOT RECOMMEND IT*** for a novice users. It is an order of magnitude more complex, much slower, and with a very high probability of getting something wrong unless you really know what you are doing.  

    The **EX‑Installer** will meet 100% of the needs of a most users with considerably less effort.

## Installation

Visual Studio Code (VSCode) with the PlatformIO (PIO) needs to be installed on a Windows, macOS or Linux PC or laptop.

We also recommend installing *git command line* or *GitHub Desktop* to be able to manage your local copy of the **EX-CommandStation** GitHub repository.

### One time requirement

* Download and install [VSCode and PlatformIO](installing-vsc-and-pio.md) if you have not already done so
* Either
    * download the CommandStation-EX zip file and extract it to a folder

        or

    * [Clone the CommandStation-EX github repository](#cloning-the-commandstation-ex-github-repository) to a local folder (recommended) using the [git command line](#using-the-git-command-line) or [GitHub Desktop](#using-github-desktop)

!!! Note " CommandStation-EX VS EX-CommandStation"

    Historically what is now called **EX-CommandStation** was originally called 'CommandStation-EX', and as a result the GitHib repository it is stored in is still called 'CommandStation-EX' even though it has a new name.

### Ongoing requirements

* Updating the local CommandStation-EX folder. Either:
    * Download a new CommandStation-EX zip file and extract it to same folder again

        or

    * pull the changes the CommandStation-EX github repository to a local folder (recommended) using the [git command line](#updating-using-the-git-command-line) or [GitHub Desktop](#updating-using-github-desktop)

* Connect your device (**EX-CSB1** or microcontroller) to your PC
* Select the correct [microcontroller type](#microcontroller-types)
* Select the correct USB port
* Add your 'myConfig.h'
* Add your 'myAutomation.h' if needed
* Compile and download

etc. TODO

----

## Getting a specific version of EX-CommandStation

Getting the correct (required) version of the CommandStation-EX repository...

TODO

----

## Cloning the CommandStation-EX github repository

Cloning, rather then simply downloading a nw zip file,  has the advantages of...

TODO

### Using the git command line

TODO

### Using GitHub Desktop

TODO

----

## Pulling CommandStation-EX updates from the github repository

TODO

### Updating using the git command line

TODO

### Updating using GitHub Desktop

TODO
----

## Microcontroller Types

TODO

----

etc. TODO
