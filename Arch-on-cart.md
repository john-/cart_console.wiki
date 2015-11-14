#Odroid

##One Time Changes

Some basics

    timedatectl set-timezone Zone/SubZone
    pacman -Syu
    hostname cart1
    pacman -S zsh

Location to put stuff

    mkdir /home/pub
    chgrp users pub
    chmod 775 pub/
    chmod g+s pub/

Do stuff as root

    /etc/sudoers.d/local "%users ALL=(ALL) ALL"

Perl

    pacman -S  core/make perl-cpanplus-dist-arch
    setupdistarch
    cpanp i Mojolicious

Note:  Do not run cpanp as root it will error out


##Per User

for each user

    useradd -m username
    passwd username
    chsh username
    add to group "users"

##Software

    pacman -S hackrf gnuradio-osmosdr gnuradio screen sudo

##HackRF

1. udev rules were created when installing hackrf from git
2. create plugdev group
3. add user to plugdev group
4. create udev rules (see hackrf faq)