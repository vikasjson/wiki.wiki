```
Before installing the ** phpMyAdmin ** ensure that ** php ** and ** php-fpm ** is installed to your server
``` 


#### Step 1: Install Extra Packages for Enterprise Linux.
> With our LEMP platform already in place, we can begin right away with installing the phpMyAdmin software. Unfortunately, phpMyAdmin is not available in CentOS 7’s default repository.
To get the packages we need, we’ll have to add an additional repo to our system. The EPEL repo (Extra Packages for Enterprise Linux) contains many additional packages, including the phpMyAdmin package we are looking for.
Luckily, the procedure for adding the EPEL repository has gotten a lot easier. There is actually a package called epel-release that reconfigures our package manager to use the EPEL repos.
We can install that now by typing:

```
sudo yum install epel-release
```