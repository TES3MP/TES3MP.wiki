# Microsoft Windows 64-bit

**TES3MP 0.0.1 Server binary build 001 for 64-bit Windows:**

https://drive.google.com/open?id=0B3seKO55c2U_RVBNYzk1dEVSMjQ

**TES3MP 0.0.1 Client binary build 003b for 64-bit Windows:**

https://drive.google.com/open?id=0B3seKO55c2U_MUc4c0R0cTl6RW8

**TES3MP 0.0.1 Client binary build 002 for 64-bit Windows:**

https://drive.google.com/open?id=0B3seKO55c2U_LVF4cEhycHdneFk

Note that no Server binary is currently available for Windows. That means that, for the time being, you need to join a server hosted by someone on Linux.


Change log for client binaries:

build 003b: [Changelog](http://steamcommunity.com/groups/mwmulti#announcements/detail/817785431545592294)

build 002: Fixes transition between exterior cells for non-local players.

build 001: Original release.



# GNU/Linux (and maybe Mac OS X)
**Distro agnostic install and upgrade script**

https://github.com/GrimKriegor/Misc/tree/master/TES3MP-deploy

https://raw.githubusercontent.com/GrimKriegor/Misc/master/TES3MP-deploy/install.sh
https://raw.githubusercontent.com/GrimKriegor/Misc/master/TES3MP-deploy/upgrade.sh

Download both install.sh and upgrade.sh into an empty folder. Run install.sh via the terminal.
It will install the needed system dependencies, take care of RakNet and Terra and build TES3MP.
Finally the script will autoconfigure the config files, edit _keepers/tes3mp-client-default.cfg_ and set _server = <IP OF YOUR FAVOURITE SERVER>_.
Running upgrade.sh will get the latest code changes and allow you to rebuild TES3MP

Tested on Arch Linux, Debian, Ubuntu and Linux Mint currently. Can work on any Unix system if you install the system dependencies for OpenMW and RakNet yourself.



# Quick instructions for using the Client:

1) If you haven't already, install OpenMW and link it to your Morrowind installation.

2) Download the TES3MP client from above and unpack it somewhere. The Windows version currently has no launcher of its own, but will use the same configuration that you set up in OpenMW.

3) In your TES3MP folder, edit the following configuration file:

tes3mp-client-default.cfg

Change the following line in it:

server = mp.tes3mp.com

And replace "mp.tes3mp.com" with the IP of the server that you want to join.

4) Start up the openmw or openmw.exe in your TES3MP folder. You will spawn next to a Scamp and will have to input your name.

If you have not put in a valid server address in step 3, you will crash.

Otherwise, if the server is using a registration script, you may be asked to register on it similar to how you register on Minecraft servers. If that is the case, open up the chat using Right Alt and type in the following:

> /reg password

Where "password" is the password you wish to use.

The next time you join that server using the same name, write this in chat to log in:

> /login password

If you do not register or log in quickly enough, your game will crash.

Note that F2 can be used to hide the chat area. Simply press it again to reveal it.


**Where do I find a server to join?**

Currently, you can only host a server if you have compiled TES3MP on Linux. I will try to create a Windows binary of the server executable soon, but it's trickier than the client.

If you're willing to spend a lot of time in the group's chat during European hours, you may be able to get Grim Kriegor or Norc to host a server for you.
