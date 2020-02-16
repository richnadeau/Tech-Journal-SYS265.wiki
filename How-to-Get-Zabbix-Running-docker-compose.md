Zabbix Docker-Compose Tutorial

**Prerequisites**

Make sure you have docker, docker-compose, and git all installed on your ubuntu.

1. In your user's home directory, Git clone Zabbix's docker-compose repository

#git clone https://github.com/zabbix/zabbix-docker

2. Change Directory into zabbix-docker, and edit the file you need use (if using Ubuntu 18.04 use docker-compose_v3_ubuntu_mysql_latest.yaml) using vi or nano. We will need to comment out two lines of code using #. Both lines of code are start_period and you can find them on line 203 and line 256

#cd zabbix-docker

#sudo vi docker-compose_v3_ubuntu_mysql_latest.yaml

3. After editing the file,
