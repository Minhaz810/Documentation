# ERPNext - Frappe Installation
---
### Install Node
[Node Installation](https://nodejs.org/en/download/package-manager)

### Install Python Dev Dependencies
```bash
sudo apt update
sudo apt install -y build-essential python3-dev
```


### Install Yarn 
```bash
npm install -g yarn
```


### Install Redis
```bash
sudo apt install -y redis-server
sudo systemctl start redis-server
sudo systemctl enable redis-server
```


### Install MySQL 
```bash
sudo apt install -y mariadb-server libmysqlclient-dev
sudo mysql_secure_installation
sudo nano /etc/mysql/my.cnf
```

if ERROR happened on mysql_secure_installation "access 'root'@'localhost'" then completely delete mariadb and mysql including database. kill any process running in port 3306. 
Install only mariadb but not mysql as they run on same port and same config.

add these lines:
```bash
[mysqld]
character-set-client-handshake = FALSE
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci

 
[mysql]
default-character-set = utf8mb4
```
restart mysql
```bash
systemctl restart mysql

change mysql root user
```
```bash
sudo mysql
ALTER USER 'root'@'localhost' IDENTIFIED VIA mysql_native_password USING PASSWORD('root');
```
### Install Dependencies
```bash
sudo apt install -y wkhtmltopdf xvfb libfontconfig


### Create a Virtual Environment
- create a directory and create a python virtual environment in that directory  
- activate the virtual environment
```
### Install Frappe Bench
```bash
pip install frappe-bench
bench init --frappe-branch version-14 frappe-bench
sudo chown -R azureuser:azureuser /path/to the folder where you want to install frappe bench  #in case of permission error
cd frappe-bench
```

### Install ERPNext 
```bash
bench get-app erpnext --branch version-14
```

### Create a New Site
```bash
bench new-site <my-site-name>
```

### Link Site to ERPNext 
```bash
bench --site <my-site-name> install-app erpnext
```

### Enable Schedular 
```bash
bench --site <my-site-name> enable-scheduler
```

### Edit Site Configuration
- go to <b>/sites</b> and open <b>common_site_config.json</b> on text editor
- chnages:
  ```bash
  ...
  "redis_cache": "redis://127.0.0.1:6379",
  "redis_queue": "redis://127.0.0.1:6379",
  "redis_socketio": "redis://127.0.0.1:6379",
  ...
  "db_host": "127.0.0.1",
  "bind_address": "0.0.0.0"
  ```
### Start the Server
```bash
bench --site <my-site-name> serve
```
