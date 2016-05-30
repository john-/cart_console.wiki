#Odroid

##One Time Changes

Some basics

    timedatectl set-timezone Zone/SubZone
    pacman -Syu
    hostnamectl set-hostname <hostname>
    hostname cart1
    pacman -S zsh emacs
    pacman -S hackrf gnuradio-osmosdr gnuradio screen sudo git nginx
    groupadd plugdev # for Hack RF

Location to put stuff

    mkdir /home/pub
    chgrp users pub
    chmod 775 pub/
    chmod g+s pub/

Do stuff as root

    /etc/sudoers.d/local "%users ALL=(ALL) ALL"

##Per User

    useradd -m username
    passwd username
    chsh username
    usermod -aG users plugdev username

##Wireless

    pacman -S iw wpa_supplicant
    # config /etc/wpa_supplicant/wpa_supplicant.conf
    # do not enable any wpa_supplicant services otherwise dhcpcd hooks will not work

    # looks like eth0 needs to be unplugged for routing or something to work.
    # using dhcpd hooks to start wpa_supplicant
    systemctl start dhcpcd@wlan0.service
    systemctl enable dhcpcd@wlan0.service
    
    #systemctl start wpa_supplicant@wlan0.service
    #dhcpd wlan0

    # systemctl enable dhcpcd@wlan0.service
    #systemctl enable wpa_supplicant@wlan0.service

    # manual method
    ip link set wlan0 up
    wpa_supplicant -D nl80211,wext -i wlan0 -c <(wpa_passphrase "<ssid>" "<passprase>")
    dhcpcd wlan0
    iw dev wlan0 link


##Database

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

create file /etc/nginx/servers-available/[cart](https://raw.githubusercontent.com/wiki/john-/cart_console/cart):

ln -s /etc/nginx/servers-available/cart /etc/nginx/servers-enabled/cart

##HackRF

1. create plugdev group
2. add user to plugdev group
3. create udev rules (see hackrf faq)

##Cart Services

###rtl_fm-scanner:

    cpanp i Mojo::Pg Mojo::IOLoop::ForkCall Mojolicious::Plugin::RenderFile Mojolicious::Plugin::CORS Linux::Inotify2 EV AnyEvent

/etc/systemd/system/rtl_fm-scanner.service

    [Unit]
    Description=Radio scanner (rtl_fm-scanner)

    [Service]
    ExecStart=/usr/bin/site_perl/morbo /home/pub/rtl_fm-scanner/bin/rtl_fm-scanner

    [Install]
    WantedBy=multi-user.target

###ham2mon

Start in a screen session:

    screen -dmS scanner /home/pub/ham2mon/apps/ham2mon.py -a "file=/home/pub/spectrum_dumps/gqrx_20150809_205946_465500000_1000000_fc.raw,rate=1E6,repeat=false,throttle=true,freq=465.5E6" -r 1E6 -w -m -b 16

