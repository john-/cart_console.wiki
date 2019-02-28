# Steps to install Armbian on cart3.
[Getting Started](https://docs.armbian.com/User-Guide_Getting-Started/)

Run armbian-config to set timezone and hostname.   I also disabled ipv6 which caused issue with gpsd (see below for workaround).

    apt install airspy osmo-sdr gr-osmosdr gnuradio

    ssh-keygen
    ssh-copy-id -i ~/.ssh/id_rsa.pub user@host

    apt install libsoapysdr-dev soapysdr-module-airspy cmake # Soapy was for POC only

# location for applications
    sudo mkdir /cart
    sudo chown <user> /cart
    sudo chgrp <user> /cart
    mkdir /cart/data

# database
    apt install postgresql
    su postgres
    psql -f dumped.sql

    # change /etc/postgresql/9.6/main/pg_hba.conf to "trust"
    # "local" is for Unix domain socket connections only                                               
    local   all             all                                     trust
    # IPv4 local connections:                                                                          
    host    all             all             127.0.0.1/32            trust
    # IPv6 local connections:                                                                          
    host    all             all             ::1/128                 trust

For doing backups:

    # Database administrative login by Unix domain socket
    local   all             postgres                                trust

Yes, find a different way.

# stuff
    apt install emacs-nox

# perl
Run cpan as normal user and select "sudo" for how to install modules.

# nginx
    apt install nginx

# cart_console
    cd /cart
    git clone git@github.com:john-/cart_console.git

Follow INSTALL

# rtl_fm-scanner
    cd /cart
    git clone git@github.com:john-/rtl_fm-scanner.git
    cd rtl_fm-scanner
    git checkout -t origin/move_to_file_watcher   # only if this branch is needed

Follow INSTALL

# ham2mon
    cd /cart
    git clone git@github.com:john-/ham2mon.git
    git checkout -t origin/gain_changes_squashed   # only if this branch is needed

Run volk_profile to optimize gnuradio.

# leaderboard
    cd /cart
    git clone git@github.com:john-/leaderboard.git

Follow INSTALL

# telem_control
    cd /cart
    git clone git@github.com:john-/telem_control.git

Follow INSTALL

# tail_log
    cd /cart
    git clone git@github.com:john-/tail_log.git

Follow INSTALL

# cart_cli
    cd /cart
    git clone git@github.com:john-/cart_cli.git

follow INSTALL