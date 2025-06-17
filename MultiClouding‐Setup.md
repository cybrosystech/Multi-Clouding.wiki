# MultiClouding
### Table of Contents
[Introduction](https://github.com/cybrosystech/Multi-Clouding/wiki/MultiClouding%E2%80%90Setup#introduction)

[System Architecture](https://github.com/cybrosystech/Multi-Clouding/wiki/MultiClouding%E2%80%90Setup#system-architecture)

[Prerequisites](https://github.com/cybrosystech/Multi-Clouding/wiki/MultiClouding%E2%80%90Setup#prerequisites)

[Connecting the Servers using Ansible](https://github.com/cybrosystech/Multi-Clouding/wiki/MultiClouding%E2%80%90Setup#connecting-the-servers-using-ansible)

[Configuration is done using the SSH connection](https://github.com/cybrosystech/Multi-Clouding/wiki/MultiClouding%E2%80%90Setup#configuration-is-done-using-the-ssh-connection)

[Server 1](https://github.com/cybrosystech/Multi-Clouding/wiki/MultiClouding%E2%80%90Setup#-server1)

[Install & Setup Odoo18](https://github.com/cybrosystech/Multi-Clouding/wiki/MultiClouding%E2%80%90Setup#install--setup-odoo18)

## Introduction

This document outlines the implementation of a real-time synchronization mechanism across three servers—Server1, Server2, and Server3. By leveraging inotifywait for monitoring filesystem events and Ansible for executing tasks, this setup ensures that any changes (creation, modification, deletion, or movement of files, git cloning, package installation) in a specified directory on Server1 are promptly and accurately reflected on Server2 and Server3.

## System Architecture

The architecture consists of:

* Server1: The primary server where file changes are monitored.
* Server2 & Server3: Secondary servers that mirror the specified directory from Server1.

The synchronization process is initiated by inotifywait detecting changes on Server1, which then triggers Ansible playbooks to replicate those changes on Server2 and Server3.

## Prerequisites

### Before proceeding, ensure the following:

* Operating System: All servers should be running a Unix-like OS (e.g., Ubuntu, CentOS).

* User Access: SSH access with appropriate permissions between Server1 and the other servers.

### Installed Tools:

* inotify-tools: For monitoring filesystem events.

* Ansible: For automating tasks across servers.

## Connecting the Servers using Ansible

* Server1: primary server
``
* Server2 and Server3: secondary servers

## Configuration is done using the SSH connection

### Set up the /etc/hosts file on all 3 servers:

`$ sudo nano /etc/hosts`

Add:

`127.0.0.1       localhost`
`127.0.1.1       cybrosys`
`192.168.1.10    server1`
`192.168.1.11    server2`
`192.168.1.12    server3`
`::1     ip6-localhost ip6-loopback`
`fe00::0 ip6-localnet`
`ff00::0 ip6-mcastprefix`
`ff02::1 ip6-allnodes`
`ff02::2 ip6-allrouters`

### Set up users:

`sudo adduser user`

### Remove the password

`sudo passwd -d user`

### Make the user a sudo user

`sudo usermod -aG sudo user`


## Server 1:

### Install OpenSSH server:

`sudo apt-get install openssh-server`
`sudo systemctl start ssh`
`sudo systemctl enable ssh`

### Configure UFW:

`sudo ufw enable`
`sudo ufw start`
`sudo ufw allow 22/tcp`
`sudo ufw reload`
`sudo systemctl restart ssh`

### Install Ansible:

`sudo apt update`
`sudo apt-get install -y ansible`

### Create Ansible inventory:

`mkdir -p /home/cybrosys/inventories`

### Create the ansible hosts file

`sudo nano /home/cybrosys/inventories/hosts`

Add:

`server2 ansible_host=192.168.1.11 ansible_user=user`
`server3 ansible_host=192.168.1.12 ansible_user=user`

### SSH key setup:

`ssh-keygen -t rsa -b 4096`

### Get the public key

`cat ~/.ssh/id_rsa.pub`

### Copy key manually to server2 and server3

`$ sudo -i -u user
$ mkdir -p ~/.ssh
$ chmod 700 ~/.ssh
$ echo "<PASTE_THE_KEY_HERE>"
$ chmod 600 ~/.ssh/authorized_keys
$ chown -R user:user ~/.ssh
$ sudo systemctl restart ssh
$ ssh user@server2`

### Test connections:

`ansible all -m ping -i inventories/hosts`

### Install inotify tools:

`sudo apt install -y ansible inotify-tools git`
`Set up monitoring scripts and cron jobs as shown in your .rst file (same commands).`


## Install & Setup Odoo18

Create install script:

sudo nano install_odoo18.sh
Add content (same as .rst but formatted in bash):


#!/bin/bash
# Exit on any error
set -e

echo "=== Updating system packages ==="
sudo apt update
sudo apt upgrade -y

# ... (full script continues as in .rst)
Make executable and run:

sudo chmod +x install_odoo18.sh
sudo ./install_odoo18.sh