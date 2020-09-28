````
sudo nano .my.cnf

## add following configuration to it

[mysql]
host=
user=backup
password='abcd@'

[mysqldump]
host=
user=backup
password='abcd@'
---------------------------------------------

cd ~
cd shoppre/scripts/
sudo nano live_mysql.sh

## add following commands into it

````
mysqldump shoppreparcels_parcel --ignore-table={shoppreparcels_parcel.logs,shoppreparcels_parcel.email_logs,shoppreparcels_parcel.socket_sessions} | gzip > /home/pulse/shoppre/scripts/mysqlBa$

mysqldump shopprecouriers_courier --ignore-table={shopprecouriers_courier.logs,shopprecouriers_courier.email_logs,shopprecouriers_courier.socket_sessions} | gzip > /home/pulse/shoppre/scripts$

mysqldump shoppre_login --ignore-table={shoppre_login.logs,shoppre_login.email_logs,shoppre_login.socket_sessions} | gzip > /home/pulse/shoppre/scripts/mysqlBackup/login/login-$( date '+%Y-%m$

sudo find /home/pulse/shoppre/scripts/mysqlBackup/parcel/ -type f -mtime +3 -exec rm -rf {} \;
sudo find /home/pulse/shoppre/scripts/mysqlBackup/courier/ -type f -mtime +3 -exec rm -rf {} \;
sudo find /home/pulse/shoppre/scripts/mysqlBackup/login/ -type f -mtime +3 -exec rm -rf {} \;

````
crontab -e

add cron for this script live_mysql.sh for every hour

0 * * * * /home/pulse/shoppre/scripts/live_mysql.sh

````