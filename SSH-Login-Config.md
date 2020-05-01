#### Enable ssh login for any new user
Step 1: Login to your server using ssh and execute the below commands.

```
$ cd /etc/ssh
$ sudo nano sshd_config

Change:
PasswordAuthentication no 
to
PasswordAuthentication yes.
```
#### For other info follow the below article
http://ramlaxman.co.in/blog/Creating-aws-instance-and-login-without-pem-with-new-user/

#### For SSH Session timeout follow the below article
https://www.thegeekdiary.com/centos-rhel-how-to-setup-session-idle-timeout-inactivity-timeout-for-ssh-auto-logout/