# ⚓: **Step-by-Step WordPress Deployment.**

## 📍:**Introduction**

This project provides a comprehensive guide to deploying a WordPress website on a server using a web server
(Apache) and a database (MariaDB). It walks through environment setup, installation of required
dependencies, WordPress configuration, and final deployment steps to make the site publicly accessible.
Following this guide ensures a secure, scalable, and production-ready WordPress deployment.

### **Feature**

- Dynamic Website – WordPress provides a fully functional CMS for blogs, portfolios, or business
websites.
- Database-Driven – Uses MySQL/MariaDB to store content, user data, and settings.
- Theme and Plugin Support – Easily customize the site with themes and plugins.
- Scalable – Supports multiple users and high traffic when deployed on a proper server.

### **Prerequisites**

Before deploying the WordPress website, ensure the following are installed and configured:

- Linux Server – Amazon Linux
- Web Server – Apache installed and running.
- PHP – Along with required PHP extensions.
- Database – MariaDB for storing WordPress data.

## **Steps for Delpoyment**


## Step 1: Launch EC2 instance and Establishing a secure connection to your EC2 instance

![Reference Image](/img/instance.png)
---


- **Executing an SSH command in Git Bash to establish a secure remote connection from the local machine to the EC2 instance using the private key file and instance credentials.**


![Reference Image](/img/ssh.png)

## Step 2: Automating LAMP Stack Setup on AWS EC2

**1. Create a LAMP.sh file**
    
    
     sudo vim LAMP.sh 
    

**2. Insert the code for installing apache, mysql and php**

 ```bash
     sudo yum update
     sudo yum install httpd mariadb-server php -y
     sudo system start httpd mariadb-server php-fpm
     sudo system enable httpd mariadb-server php-fpm
```

![Reference Image](/img/sshfile.png)

**3. Run the file**

```bash
sudo bash LAMP.sh
```
----

## Step 3: Download and Configure WordPress

 ```bash
# Download WordPress
sudo wget https://wordpress.org/latest.tar.gz
# Extract the archive
sudo tar -xvzf latest.tar.gz
```

![Reference Image](/img/wget.png)


 ## Step 4: Remove latest.tar.gz and  go to the wordpress folder
```bash
sudo rm -rf latest.tar.gz
ls
cd wordpress/
```
![Reference Image](/img/rmand_cd_ls.png)


-----
## Step 5: Create WordPress Database

**1. Generate the username and password.**
```sql
sudo mysql
alter user root@localhost identified by 'root';
```
![Reference Image](/img/alteruser.png)

**2. Login to Mysql (mariadb105-server) and Create Database**

```sql 
sudo mysql -u root -p
--Create Database
create database wordpressdb;
--Show database
show databases;
```
![Reference Image](/img/createdbandmysql-u.png)

### Step 6: Install conector

```bash
sudo yum install php8.4-mysqlnd.x86_64
```
![Reference Image](/img/conector.png)

### Step 7: Change ownership of the files

![Reference Image](/img/chown.png)

### Step 8: Hit the public ip in the browser

**1. Click on Continue**

![Reference Image](/img/wordpress-1.png)

**2. Click on Let,s go**
![Reference Image](/img/wordpress-2.png)
**3. Fill the information and click on Submit**
![Reference Image](/img/w-3.png)
---
**4. Run the Installation**
![Reference Image](/img/w-4.png)
**5. Fill the information and cilck on Install Wordpress**
![Reference Image](/img/w-5.png)
---
**6. Login to Wordprees**
![Reference Image](/img/w-6.png)
![Reference Image](/img/w-7.png)
---
**7. Deployed Wordpress Successfully**
![Reference Image](/img/w-8.png)
**8. Table automatically added to Database**
![Reference Image](/img/last.png)

### 🔴: **Summary**

This project provides a complete guide to deploying a WordPress website on a Linux server using a web
server (Apache) and a database (MariaDB). It covers downloading and installing WordPress, configuring file
permissions, setting up the database, and configuring the web server for production use. Following this guide
ensures a secure, scalable, and fully functional WordPress site ready for public access.
