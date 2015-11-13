#Odroid

##One Time Changes
- # timedatectl set-timezone Zone/SubZone
- pacman -Syu
- hostname cart1
- pacman -S zsh

##Per User
for each user
- useradd -m username
- passwd username
- chsh username

##Software

- pacman -S hackrf gnuradio-osmosdr gnuradio screen
