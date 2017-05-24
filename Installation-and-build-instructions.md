# Microsoft Windows 64-bit

**2017-02-25 - release 006b:**


https://github.com/TES3MP/openmw-tes3mp/releases/download/tes3mp-0.5.1/tes3mp.Win64.release.0.5.1.006b.zip


# GNU/Linux (and maybe Mac OS X)
**Distro agnostic install and upgrade script**

https://github.com/GrimKriegor/Misc/tree/master/TES3MP-deploy

https://raw.githubusercontent.com/GrimKriegor/Misc/master/TES3MP-deploy/install.sh
https://raw.githubusercontent.com/GrimKriegor/Misc/master/TES3MP-deploy/upgrade.sh

Download both install.sh and upgrade.sh into an empty folder. Run install.sh via the terminal.
It will install the needed system dependencies, take care of RakNet and Terra and build TES3MP.
Finally the script will autoconfigure the config files, edit _keepers/tes3mp-client-default.cfg_ and set _server = <IP OF YOUR FAVOURITE SERVER>_.
Running upgrade.sh will get the latest code changes and allow you to rebuild TES3MP

Tested on Arch Linux, Debian, Ubuntu and Linux Mint* currently. Can work on any Unix system if you install the system dependencies for OpenMW and RakNet yourself.

*Linux Mint has some problems with permissions, even as SU. 

# Quick instructions for using tes3mp on 64-bit Windows:

**1)** Download tes3mp from above and unpack it somewhere.

**2)** Run _openmw-wizard.exe_ from the tes3mp folder and point it to your Morrowind installation.

(This step is not necessary if you already have OpenMW installed and working, because tes3mp will simply use the same settings as it.)

**3)** Run _openmw-launcher.exe_ and select your expansions and plugins from the Data Files section.

Although there are no restrictions in place as of now, you should probably disable everything other than Tribunal and BloodMoon when joining public servers so as to minimize incompatibilities.

**4)** Either click the Play button from _openmw-launcher.exe_ or run _tes3mp-browser.exe_ to start the server browser.

If there are no servers in the list, start your own using _tes3mp-server.exe_ and then connect to it after refreshing the browser.

**5)** If nothing goes wrong, you will spawn in Pelagiad and will have to input your name.

If your name has never been used on that server, you will be asked to register it by putting in a password. If it has been used before, you will need to know its password.

If it takes you more than 60 seconds to put in your password, you will be disconnected from the server.

With the passwords currently being stored in plain text, try to avoid using one that you use elsewhere.

Note that F2 can be used to hide the chat area. Simply press it again to reveal it.

