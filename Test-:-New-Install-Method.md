This method uses a pre-installed 1.13c game client already configured to connect to Slash Diablo with default multibox, maphack and HD configuration.  

**Installation Steps**  
- Prerequisites : Linux OS of your choice. Recent [Wine](https://www.winehq.org/) installation. Sudo (for link script).  
- Download the archived wine bottle  
- Move to home folder and extract  
`tar -zxf Slash.tar.gz`
- From terminal : Execute configure and link scripts (use `chmod +x ~/Slash/scripts/*.sh` if needed)  
`./Slash/scripts/configure.sh`  
This will run winecfg to update system information. It will open a new window when finished. You can just close it. You then run   
`./Slash/scripts/link.sh `  
It will ask for sudo password to create sym link in `/usr/bin`, this is how you execute game after that.
- Ready to play ! Run `Diablo` in terminal or a custom launcher if applies to your desktop environement.