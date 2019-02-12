# Steps to install Armbian on cart3.
[Getting Started](https://docs.armbian.com/User-Guide_Getting-Started/)

    apt install airspy osmo-sdr gr-osmosdr gnuradio

    ssh-keygen
    ssh-copy-id -i ~/.ssh/id_rsa.pub user@host

    apt install libsoapysdr-dev soapysdr-module-airspy cmake # Soapy was for POC only

# location for applications
sudo mkdir /cart
sudo chown <user> /cart
sudo chgrp <user> /cart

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

# stuff
    apt install emacs-nox

# perl
Run cpan as normal user and select "sudo" for how to install modules.

# nginx
    apt install nginx

# cart_console
    cd ~/dev
    git clone git@github.com:john-/cart_console.git

Follow INSTALL