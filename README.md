# Azure-VM-Web-Hosting-using-Nginx
Hosted a static HTML website on an Ubuntu Virtual Machine in Microsoft Azure using the Nginx web server. Demonstrates Azure VM deployment, Linux administration, Nginx configuration, SSH access, and basic web hosting.
## Project Overview

This project demonstrates how to host a static HTML website on an Ubuntu Virtual Machine in Microsoft Azure using the Nginx web server.

## Technologies Used

- Microsoft Azure
- Ubuntu Linux VM
- Nginx
- HTML
- SSH

## Project Steps

1. Created an Ubuntu Virtual Machine in Microsoft Azure.
2. Connected to the VM using SSH.
3. Updated the system packages.
4. Installed the Nginx web server.
5. Enabled the Nginx service.
6. Replaced the default index.html with a custom HTML webpage.
7. Allowed HTTP (Port 80) in the Azure Network Security Group (NSG).
8. Accessed the website using the VM's Public IP address.

## Commands Used

### Update Packages

bash
sudo apt update


### Install Nginx

bash
sudo apt install nginx -y


### Enable Nginx

bash
sudo systemctl enable nginx


### Start Nginx

bash
sudo systemctl start nginx


### Check Nginx Status

bash
sudo systemctl status nginx


### Edit Website

bash
sudo nano /var/www/html/index.html


## Project Structure


Azure-Nginx-Web-Hosting/
│
(a.)README.md
(b.) screenshots
(c.)index.html


## Output

Open your browser and visit:


http://104.214.170.74


Your custom HTML webpage will be displayed.

## Learning Outcomes

- Azure Virtual Machine deployment
- Linux server management
- Installing and managing Nginx
- Hosting a static website
- Basic web server administration
- SSH remote access

## Author

*Devwarth*
