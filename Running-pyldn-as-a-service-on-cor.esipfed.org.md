# Introduction

This guide documents how pyldn can be run as a service on the existing cor.esipfed.org machine.

# Installation
pyldn is installed at `/home/cor-admin1/pyldn/`. It is simply cloned from this repository and then installed with the `run.sh` script. 

# Crontab configuration

Edit the crontab as follows `crontab -e` and then add the following line
```
@reboot cd /home/cor-admin1/pyldn/ && ./run.sh >> pyldn.cronjob.out
```
This ensures that pyldn is started whenever the machine is rebooted and also simply redirects std output to the `pyldn.cronjob.out`

# Add entry to HTTPD virtual host
Open `/etc/httpd/conf.d/orr.conf` and add the following four line entry within the `<VirtualHost *:80>` XML block
```
<VirtualHost *:80>

    # Pyldn Flask server running on 8088 started with 'python pyldn.py'
    # Source for pyldn resides at https://github.com/ESIPFed/pyldn
    ProxyPass        /ldn http://localhost:8088
    ProxyPassReverse /ldn http://localhost:8088
```
You can then gracefully restart HTTPD `sudo service httpd graceful`

# Start the pyldn service
Using `screen` simply start a new service
```
screen
cd /home/cor-admin1/pyldn/ && ./run.sh >> pyldn.cronjob.out
```
This will start the pyldn service. You can exit the screen as follows
`CTRL + a + d`

# Result
If all has gone well, you will now have a pyldn service running on `http://cor.esipfed.org/ldn/` which you can interact with as per The [REST Worked Example](https://github.com/ESIPFed/pyldn/wiki/LDN-Service-REST-Worked-Example)