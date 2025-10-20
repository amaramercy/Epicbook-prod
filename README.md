# 📚 EpicBook Production Deployment on Azure

This repository automates the **infrastructure provisioning** and **application deployment** of the EpicBook Node.js web app on **Microsoft Azure** using **Terraform** and **Ansible**.

---

## 🧱 Project Overview

### 🧩 Components
- **Terraform** → Provisions Azure resources (VM, MySQL, Networking)
- **Ansible** → Configures the VM, deploys the EpicBook app, and sets up Nginx
- **EpicBook** → Node.js + Express bookstore application using Sequelize ORM

---

## 📂 Folder Structure

epicbook-prod/
│ README.md
│
├───ansible/
│ ├───inventory.ini # Defines target VM
│ ├───site.yml # Main playbook
│ ├───group_vars/web.yml # Environment variables
│ └───roles/ # Role-based automation
│ ├───common/ # Common setup tasks
│ ├───epicbook/ # Node.js app deployment
│ └───nginx/ # Nginx reverse proxy setup
│
└───terraform/
└───azure/
├───main.tf # Infrastructure definition
├───variables.tf # Input variables
├───outputs.tf # Useful output values
├───modules/ # Modular Terraform design
│ ├───network/
│ ├───compute/
│ └───database/
└───terraform.tfstate # State tracking (auto-generated)

yaml
Copy code

---

## ⚙️ Infrastructure Setup (Terraform)

1. **Navigate to Terraform directory**
   ```bash
   cd terraform/azure
Initialize Terraform

bash
Copy code
terraform init
Preview the infrastructure plan

bash
Copy code
terraform plan
Apply the configuration

bash
Copy code
terraform apply -auto-approve
This provisions:

Azure Resource Group

Virtual Network + Subnets

MySQL Database (bookstore)

Ubuntu Virtual Machine for EpicBook

🪄 Application Deployment (Ansible)
Navigate to Ansible folder

bash
Copy code
cd ansible
Set your inventory

ini
Copy code
[web]
epicbook-vm ansible_host=<VM_PUBLIC_IP> ansible_user=azureuser ansible_ssh_private_key_file=~/.ssh/id_rsa
Run playbook

bash
Copy code
ansible-playbook site.yml
This will:

Install Node.js and dependencies

Clone EpicBook into /var/www/epicbook

Configure environment variables

Set up Nginx reverse proxy

Start and enable epicbook.service

🧰 Environment Variables
Configured automatically by Ansible or manually via .env:

env
Copy code
DB_HOST=epicbook-mysql.mysql.database.azure.com
DB_PORT=3306
DB_USER=epicuser
DB_PASSWORD=Berry123!@
DB_NAME=bookstore
DB_SSL=true
PORT=3000
🧪 Database Sync
After deployment, SSH into your VM and sync Sequelize models:

bash
Copy code
ssh azureuser@<VM_PUBLIC_IP>
cd /var/www/epicbook
node -r dotenv/config -e "const sequelize = require('./config/database'); require('./models'); sequelize.sync({ alter: true }).then(() => console.log('✅ Tables synced')).catch(err => console.error('❌ Sync failed:', err)).finally(() => process.exit());"
Expected tables:

nginx
Copy code
author
book
cart
cartbook
checkout
🌍 Access the App
Open your browser:

cpp
Copy code
http://<VM_PUBLIC_IP>
The app runs through Nginx (port 80) and serves EpicBook frontend from Node.js backend on port 3000.

🧠 Reflection
Through this deployment I learned how to:

Combine Terraform + Ansible for end-to-end automation

Securely connect a Node.js app to Azure Database for MySQL

Use systemd to manage app uptime

Configure Nginx for reverse proxying and SSL

Troubleshoot DB connectivity and sync issues

I think I prefer Ansible for deployment — it’s simple, repeatable, and powerful ⚙️