Tested and working on Ubuntu 16.04 LTS and wine 2.0. I had to use an older version as StealthBot 2.7 does not work on wine. Credits to [Crash3r](http://forum.war2.ru/index.php?topic=2165.15).

# Step 1
Create a 32 bit wine prefix (or use an old one, I like to keep things separate). I used ~/SB in this example.

`export WINEARCH=win32 WINEPREFIX=~/SB`  
`winecfg`

Close when wine configuration is done.

# Step 2
Insall Visual Basics 6 and other dependencies.

`winetricks vb6run`  
`wintetricks msxml6`  
(and if Microsoft Core Fonts is not installed)  
`sudo apt-get install ttf-mscorefonts-installer`  

# Step 3
Install [StealthBot](https://github.com/SlashFap/SlashDiabloOnLinux/blob/master/StealthBot%20v2.6R3.exe).

`wine StealthBot v2.6R3.exe`

# Step 4 
Manual install of other libraries begins here.  

Go [here](http://www.stealthbot.net/forum/index.php?/topic/189-needed-files/) or use links below.  

Download [SSubTmr6.dll](https://github.com/SlashFap/SlashDiabloOnLinux/blob/master/SSubTmr6.dll), [BNCSutil.dll](https://github.com/SlashFap/SlashDiabloOnLinux/blob/master/BNCSutil.dll), and [MSSCRIPT.OCX](https://github.com/SlashFap/SlashDiabloOnLinux/blob/master/msscript.ocx)  

(from download directory)  
`cp BNCSutil.dll ~/SB/drive_c/Program\ Files/StealthBot`  
`cp msscript.ocx ~/SB/drive_c/windows/system32`  
`cp SSubTmr6.dll ~/SB/drive_c/windows/system32`  

(back to wine console with prefix if changed to copy the files)  
run  
`regsvr32 SSubTmr6.dll`  
  
**Edit**  
After a while I started to have receive an error message `system error &H80004001` on launch. Fix was to run `regsvr32 msscript.ocx`, perhaps this command should be part of the installation as well.  

# Step 5
Game files

From your D2 install folder, copy Bnclient.dll D2Client.dll and Game.exe in `~/SB/drive_c/Program\ Files/StealthBot/D2XP`

# Step 6
Final configuration

Run StealthBot and create the configuration file using Settings > Bot Settings >

Once configured, it failed to connect for me. I had to edit config.ini and change to 
`UseBNLS=N`
and possibly
`ProxyPort=1000`

And then it should connect flawless. At this stage I am not sure what features work or not but I can use the program to connect, chat and run commands by pasting stuff in the chat box. Good enough for me !
