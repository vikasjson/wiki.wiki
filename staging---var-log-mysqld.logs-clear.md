[refer here 1](https://dev.mysql.com/doc/refman/5.7/en/log-file-maintenance.html)

[refer here 2](https://knowledge.broadcom.com/external/article/106971/varlog-full-because-of-very-large-mysqld.html)

[refre here youtube link](https://www.youtube.com/watch?v=Nwr0A0U2LV4)

````
mysql -u username -p
SET GLOBAL general_log = 'ON';
SET GLOBAL slow_query_log = 'ON';
mysql> show variables like '%log%';
sudo service MySQL restart



````