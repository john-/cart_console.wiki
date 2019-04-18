For the N2 (cart4) starting with stock lubuntu.   Change default runlevel to be multiuser (instead of graphic)
    systemctl set-default multi-user.target

    dpkg-reconfigure tzdata

Edit /etc/hostname to change hostname

    apt-get update
    apt-get dist-upgrade

    apt install airspy osmo-sdr gr-osmosdr gnuradio zsh

    usermod -aG sudo <user>

From random hosts:

   ssh-copy-id -i ~/.ssh/id_rsa.pub user@host

# database
Do things like /cart/data/backup/README on previous system to generate a DB dump.   Copy over dump file and README to new system.

    apt install postgresql
    su postgres
    psql -f dumped.sql

