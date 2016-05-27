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

##Wireless

    pacman -S iw wpa_supplicant
    # config /etc/wpa_supplicant/wpa_supplicant.conf
    systemctl start wpa_supplicant@wlan0.service
    systemctl enable wpa_supplicant@wlan0.service

    # manual method
    ip link set wlan0 up
    wpa_supplicant -D nl80211,wext -i wlan0 -c <(wpa_passphrase "<ssid>" "<passprase>")
    dhcpcd wlan0
    iw dev wlan0 link


##Software

    pacman -S hackrf gnuradio-osmosdr gnuradio screen sudo

    pacman -S postgresql
    https://wiki.archlinux.org/index.php/PostgreSQL   # initilize DB, etc
    systemctl enable postgresql.service
    sudo su - postgres
    psql -f /home/pub/backups/backup_cart1.sql postgres

###Perl

cpanplus-dist-arch is now giving mkpkg --asroot errors.

    pacman -S  core/make perl-cpanplus-dist-arch
    setupdistarch
    cpanp i Mojolicious

perl attempt number two:

    sudo pacman -Sy base-devel   # needed as some modules have c code to compile
    cpanp i <modules>

Note:  Do not run cpanp as root it will error out

###nginx

from https://wiki.archlinux.org/index.php/nginx, see Managing server entries.

create file /etc/nginx/servers-available/cart:

ln -s /etc/nginx/servers-available/cart /etc/nginx/servers-enabled/cart

##Per User

for each user

    useradd -m username
    passwd username
    chsh username
    usermod -aG users plugdev username


##HackRF

1. create plugdev group
2. add user to plugdev group
3. create udev rules (see hackrf faq)

##Cart Services

for rtl_fm-scanner:

    cpanp i Mojo::Pg Mojo::IOLoop::ForkCall Mojolicious::Plugin::RenderFile Mojolicious::Plugin::CORS Linux::Inotify2 EV AnyEvent


