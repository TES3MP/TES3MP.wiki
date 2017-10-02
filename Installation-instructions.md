# Microsoft Windows 64-bit

**Latest pre-built package**

https://github.com/TES3MP/openmw-tes3mp/releases/download/tes3mp-0.6.1/tes3mp.Win64.release.0.6.1.zip

**Build instructions**

https://steamcommunity.com/groups/mwmulti/discussions/1/343788552545812491/

# GNU/Linux (and maybe Mac OS X)

**Latest pre-built package**

https://github.com/TES3MP/openmw-tes3mp/releases/download/tes3mp-0.6.1/tes3mp-GNU.Linux-x86_64-release-0.6.1-f5e23d5fc6-p5.tar.gz

**Distro agnostic install and upgrade script**

https://github.com/GrimKriegor/TES3MP-deploy

Since TES3MP is such a leviathan, the community has been using this script to easily build it and its dependencies across multiple different GNU/Linux distros, following are some suggestions on how to use it

**Download** either via git or manually

    git clone https://github.com/GrimKriegor/TES3MP-deploy

    cd TES3MP-deploy

OR

    mkdir TES3MP-deploy

    cd TES3MP-deploy

    wget https://raw.githubusercontent.com/GrimKriegor/TES3MP-deploy/master/tes3mp-deploy.sh


**Check** the available parameters and options

    ./tes3mp-deploy.sh --help

**Install** TES3MP client, server and its dependencies

    ./tes3mp-deploy.sh --install

Alternatively instal only the server

    ./tes3mp-deploy.sh --install --server-only

**Run** it

Run the client browser

    ./tes3mp-browser.sh

Or the server
 
    ./tes3mp-server.sh

**Other** useful features

Upgrade the TES3MP code and rebuild

    ./tes3mp-deploy.sh --upgrade

Auto upgrade if there are code changes upstream, particularly useful on server setups

    ./tes3mp-deploy.sh --auto-upgrade --cores 1

Upgrade the script itself regardless of how you downloaded it

    ./tes3mp-deploy.sh --script-upgrade

Build a specific TES3MP version by specifying the commit/tag

    ./tes3mp-deploy.sh --install --commit tags/tes3mp-0.6.1

--

This may also work on Mac OS X provided you manually install the dependencies for building TES3MP and its major dependencies, such as RakNet

# Quick instructions for using tes3mp on 64-bit Windows:

**1)** Download tes3mp from above and unpack it somewhere.

**2)** Run _openmw-wizard.exe_ from the tes3mp folder and point it to your Morrowind installation.

(This step is not necessary if you already have OpenMW installed and working, because tes3mp will simply use the same settings as it.)

**3)** Run _openmw-launcher.exe_ and select your expansions and plugins from the Data Files section.

By default, servers require you to only use Morrowind, Tribunal and Bloodmoon.

**4)** Either click the Play button from _openmw-launcher.exe_ or run _tes3mp-browser.exe_ to start the server browser.

You can also start your own server using tes3mp-server.exe and then connect to it after refreshing the browser.

**5)** If nothing goes wrong, the game will load up and you will have to input your name.

If your name has never been used on that server, you will be asked to register it by putting in a password. If it has been used before, you will need to know its password.

If it takes you more than 60 seconds to put in your password, you will be disconnected from the server.

Note that F2 can be used to hide the chat area. Simply press it again to reveal it.

