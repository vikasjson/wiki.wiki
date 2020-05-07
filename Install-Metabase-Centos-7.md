#### Step 1: Install java 1.8 or above in your machine before installing the Metabase.

#### Step 2: 
https://www.metabase.com/docs/latest/operations-guide/running-the-metabase-jar-file.html

#### Step 3: Create systemd service
```
[Service]
WorkingDirectory=/home/pulse/clients/shoppre/metabase     // create a working directory for metabase for logs 
                                                          // and other stuf
ExecStart=/usr/bin/java -jar /usr/bin/metabase.jar
ExecReload=/usr/bin/kill -HUP $MAINPID
Restart=always
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=shoppre_metabase
User=pulse
Group=pulse
#Environment="MB_DB_TYPE=mysql"
#Environment="MB_DB_DBNAME=shoppre_metabase"
#Environment="MB_DB_PORT=3306"
#Environment="MB_DB_USER=shoppre_metabase"
#Environment="MB_DB_PASS=Easy@2020"
#Environment="MB_DB_HOST=localhost"


[Install]
WantedBy=multi-user.target

```