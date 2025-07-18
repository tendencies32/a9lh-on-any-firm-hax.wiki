if i do this correctly, there should(?) be multiple pages for different firmwares.. but i'm lazy lmao

# This is a guide on how to install a9lh on any firmware version of 3ds, without b9s

*do this at your own risk, if you brick it's not my fault*

I'm heavily going to be relying on already written guides for this.. i'm not sure if i'll copy the text or link to them yet though..

i hope you don't mind my rambling it helps me structure this
 ## step 1.. chaos

*don't go immediately i have stuff to tell you*

11.15-11.17 o3ds, and 11.14 n3ds go here: [mset9](https://3ds.hacks.guide/installing-boot9strap-(mset9).html)

11.4-11.13 o3ds/n3ds go here: [ssloth](https://3ds.hacks.guide/installing-boot9strap-(ssloth-browser))

11.4-11.13 o3ds with wrong browser/no browser, and 11.14 o3ds go here: [safecert](https://3ds.hacks.guide/installing-boot9strap-(safecerthax))

1.0-2.0, 2.2-8.1 o3ds/n3ds go here: [soundhax](https://3ds.hacks.guide/installing-boot9strap-(soundhax))

9.0-11.3 skip to the last part of step 2

2.1 skip to

download [the latest d9wip release](https://github.com/d0k3/Decrypt9WIP/releases/tag/20170607), extract it, rename Decrypt9WIP.bin to SafeB9SInstaller.bin , or in the case of mset9 rename it to SafeB9S, and place it on the SD card root, *AFTER* the files from the guide, replacing anything it asks

Follow the guide, and if all goes well, you should be in Decrypt9WIP!, unmount your SD card, place it back in your computer and get the correct 9.2 ctr transfer from [here](https://quantumcat1.github.io/9.2.0-ctrtransfer.html) , and place it on the SD card root

## step 2... (sound)hax time

Put the sd card back into your 3ds, and remount it in d9wip

Go to SYSNand options > CTRNand transfer > [Auto Ctrtransfer], do the button thingy, and select the ctrimage file, do the button combo(if there is one), and if all goes well, it should say successful, go back to the main menu, and click start to reboot.

You could also do this next bit with a game exploit but i'm not gonna cover that.. yet(?)

go to [here](https://quantumcat1.github.io/homebrew-launcher-(soundhax)) and follow this guide in full.

## step 3... hax²

you should now be in the hblauncher, **READ ALL WARNINGS ON THE PAGE FIRST** follow [this guide](https://quantumcat1.github.io/safectrtransfer-(homebrew-launcher)) in whole, and now you're on 2.1!

## step 4... (browser)hax³

follow [this guide](https://quantumcat1.github.io/installing-arm9loaderhax) , but instead of the latest versions of luma and safea9lhinstaller. Use [luma 7.0.5](https://github.com/LumaTeam/Luma3DS/releases/tag/v7.0.5) and [safea9lhinstaller v2.0.3](https://github.com/AuroraWright/SafeA9LHInstaller/releases/tag/v2.0.3)

*if this works fine, skip the next (half) step, if it doesn't work, continue*

### step 4.5... broken hax

Getting weird errors on 2xrsa? no worries, put your sd card back





