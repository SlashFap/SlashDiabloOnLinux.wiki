# Required
* Tested with Wine v2.0, I believe 1.9 or more is required    
* Diablo II v1.12 installer found [here](https://drive.google.com/open?id=0B_se9HO5tNEvcm9wS0IwTlFKSUU)  
* Gateway Editor [here](https://drive.google.com/open?id=1QhaN7Di6kZmwvxX0TukzvkL9p8JCvaIG)  
  
# 1) Configuration  
Create a wine bottle under 32bit arch (location `~/SlashD` - You can obviously pick another location and change line accordingly)  

     export WINEARCH=win32 WINEPREFIX=~/SlashD  
     winecfg

# 2) Install the game  
     cd <path to Installer>  
     wine Installer.exe  
(same for expansion)  
  
Note : 26 character keys are required for the 1.12 installer, if you have an older (legit) key, you can redeem it on blizzard's web site [here](https://eu.battle.net/login/en-us/?ref=https://eu.battle.net/account/management/claim-code.html&app=bam&cr=true) and get a shiny new 26 key.  
  


#2) Patch the game  

     cd <path to LODPatch_113c>  
     wine LODPatch_113c.exe  

# 3) Edit gateway
     cd <path to BNGatewayEditor>
     wine BNGatewayEditor.exe  
  
Run and add the following(UNDER Diablo2/Diablo2EXP):

    Name: Slash

    Zone: -6 (Seems this is only for the time shown in-game(?))

    IP: play.slashdiablo.net

    OK, Click on it and then hit Set to Chosen Gateway or ALT+C

If you play on multiple servers, this seems to break a registry entry in such a way that the realm selector in the game is not properly working anymore. To fix this, run regedit and delete this entry (on wine `wine regedit` opens the GUI) : `HKEY_CURRENT_USER>Software>Blizzard Entertainment>Diablo II>BNETIP`  

# 4) Test your Installation  
     cd ~/SlashD/drive_c/Program\ Files/Diablo\ II/
     wine Game.exe -w
  
If everything works properly and you can see mods/chatbots in lobby, congratulations you made it to Slash !
  
# Optional  
  
## HD installation (Includes latest planqi BH maphack)  
  
Download everything that is [here](https://drive.google.com/open?id=1hLbrYs_U7eVcK-bWOom_Lr2_Y839AVba) and copy in your d2 install folder (note, the BH 1.9.2 is not working for me, clicks are borked. If it does that for you, [get 1.9.1 instead](https://github.com/planqi/slashdiablo-maphack/releases/tag/1.9.1)  **EDIT** 1.9.3 is now available and this problem is solved, will update g-drive archive soon). Run the client once, create game and go to Options > Video and change game resolution to whatever you like. Client will likely crash the first time that you select a HD resolution but it will carry over next game, so this is only once. The BH in-game graphical interface might not appear where you want it to be, this can be fixed by changing/adding `minimizedX=0` and `minimizedY=0` parameters in UI.ini located in D2 folder.  

This HD mod is based on a modified D2Win.dll that loads D2Template.dll which in turn tells the game to load the HD files as well as the BH maphack. If you want to disable either or all, simply restore the initial D2Win.dll or rename/remove either D2HD.dll (disabling HD) or BH.dll (disabling maphack), or D2Template.dll so it will stop doing it's job. If you wish to use a different maphack, you will have to use this trick as planqi BH is the only BH version that can be injected with D2Template with full functionality. You would then inject maphack using old fashion method involving injector.exe (and likely tabbed diablo).  
  
Note : the C++ redistribuables 2013 is no longer needed but windows users might still need to add DEP exceptions BOTH for Game.exe and Diablo II.exe and restart pc.  

Note 2 : If for some reason you wish to use v1.13d, you will need to use [this version](https://drive.google.com/open?id=1IPfE9vEwvfdjGeY87Yv6HrtCKnPe5oWi) of D2Win.dll instead. **Edit** v1.13d is broken on latest versions of the maphack.  

Note 3 : This also works with [PlugY](http://plugy.free.fr/en/index.html). You will need to copy D2MultiRes.mpq into `Mod PlugY` subfolder and run PlugY.exe from that subfolder.

## Multibox  
  
You may want to have a separate install for HD to run only on your main box and then extra boxes for muling/utility without HD as four boxes in full HD can be very demanding. Anyhow, wherever you want multibox capabilities, simply copy [this](https://drive.google.com/open?id=1pCMMT4HdpkBbXU2mNwGQxFQg2eOEMvGG) to your root D2 directory.  
  
## Glide  
  
This nice addons allows to resize the client window to whatever you like, allows to play/toggle fullscreen and adds some glitter to the game.  

Download it [here](http://www.svenswrapper.de/gl32ogl14e.zip). Extract the files to your D2 root folder, you will need to overwrite the existing glide3x.dll, at least I needed to or the client would not run properly.  
Run video test (from D2 folder) and set video mode to glide  
  
     wine D2VidTst.exe  

Run glide settings utility

     wine glide-init.exe   
  
If your are not a german speaker, there is a convenient english/german switch button for you ! Default config is usually just right but you might want to get a few things tweaked. Most notable changes are :  
  
* Settings > Window mode : check this box. It overrides the -w flag in target line but you should keep it since -w fixes weird issues on modern computers. This will allow to toggle fullscreen window mode using alt+enter (dont use the window button or click titlebar it's broken with HD).  
* Settings > Windows extra : This allows to resize the window to any custom size using the mouse. It also add a somewhat ugly white border to the game client, but that's the price to be paid to be able to resize in windowed mode.  
* Renderer > no gamma : this fixes the color offset on some machines if you feel like you Diablo have gotten extremely bright and light color, this is for you.  
  
Once you are done configuring glide, click the exit button and you are ready to play. It may be required to add the `-3dfx` flag to the target line

     wine Game.exe -w -3dfx  



[Preview](https://imgur.com/gallery/tbpPRjh)