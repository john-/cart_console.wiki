#Odroid

##One Time Changes
- # timedatectl set-timezone Zone/SubZone
- pacman -Syu
- hostname cart1
- pacman -S zsh

- mkdir /home/pub
- chgrp users pub
- chmod 775 pub/
- chmod g+s pub/

- /etc/sudoers.d/local "%users ALL=(ALL) ALL"

##Per User
for each user
- useradd -m username
- passwd username
- chsh username
- add to group "users"

##Software

- pacman -S hackrf gnuradio-osmosdr gnuradio screen sudo
