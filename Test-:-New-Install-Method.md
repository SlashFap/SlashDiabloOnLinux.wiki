This method uses a pre-installed 1.13c game client already configured to connect to Slash Diablo with default multibox, maphack and HD configuration.  

**Installation Steps**  
- Prerequisite : Linux OS of your choice. Recent [Wine](https://www.winehq.org/) installation. Sudo (for link script)  
- Download the [archived wine bottle](https://drive.google.com/open?id=13JR0G_m8ZHeNF2OPJCALh0qtpBWexY8r)  
- Move to home folder and extract  
`tar -zxf Slash.tar.gz`
- From terminal : Execute configure and link scripts (use `chmod +x ~/Slash/scripts/*.sh` if needed)  
`./Slash/scripts/configure.sh`  
`./Slash/scripts/link.sh `  
It will ask for sudo password to create sym link in `/usr/bin`, this is how you execute game after that.
- Ready to play ! Run `Diablo` in terminal or a custom launcher if applies to your desktop environement.