# What even is simpleroot?
simpleroot is a script that simplifies the chroot process!
It mounts the virtual filesystems automatically and unmounts them on exit too so you don't have to do it yourself.
Pretty useful huh?

Make sure you are root first before using this script!
Check by typing ```whoami``` in a terminal, or look at the shell prompt!
```whoami``` should return 'root'.
Returns anything else? Either switch to the root account (`su -`) or add doas/sudo in front of the command.

# Installation
Just copy these commands:
```sh
git clone https://github.com/Avianca17/simpleroot.git
cd simpleroot
chmod +x simpleroot
cp simpleroot /usr/bin/
```
# Usage
simpleroot: Launches it normally

simpleroot --help|-h|help: Shows a help message

simpleroot --umount-all|-ua: Unmounts everything, including the filesystem itself.


# Some pictures I took of it cause why not:
![first image](imgs/img1.png)
![second one](imgs/img2.png)
![third one](imgs/img3.png)
