# Linux Base Command
**help&info**
command --help
man command
info command
**init**
```shell
init 0 #shutdown
init 1 #single user mode/renlevel
init 2 #multi-user mode and no internet
init 3 #multi-user-CLI mode
init 6 #reboot
```
**Base**
ls -lha
cd
pwd
**Internet**
nmcli
ip ad
ifconfig #yay install net-tools #if --> interface
ifup
ifdown

#System
sar