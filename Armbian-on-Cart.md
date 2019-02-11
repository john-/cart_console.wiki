# Steps to install Armbian on cart3.
[Getting Started](https://docs.armbian.com/User-Guide_Getting-Started/)

    apt install airspy osmo-sdr gr-osmosdr gnuradio

    ssh-keygen
    ssh-copy-id -i ~/.ssh/id_rsa.pub user@host

    apt install libsoapysdr-dev soapysdr-module-airspy cmake # Soapy was for POC only

    apt install postgresql
    su postgres
    psql -f dumped.sql