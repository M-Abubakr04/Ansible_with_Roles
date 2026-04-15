# 📘 Lab 4: Using Ansible Roles

## 🧑‍💻 Overview

In this lab, we learned how to use **Ansible Roles** to automate the installation and configuration of a web server (Apache). We created a structured, reusable role and applied it using playbooks.

---

## 🎯 Objectives

By completing this lab, we achieved:

* Understanding Ansible Roles and their benefits
* Creating a custom role for a web server
* Using templates and variables
* Managing services with handlers
* Testing and validating deployments

---

## ⚙️ Step 1: Environment Setup

First, we prepared our system:

* Updated package repositories
* Installed Python3 and pip
* Installed required tools like `curl`, `wget`
* Installed Ansible using pip

Then we verified installation:

```bash
ansible --version
```

---

## 📁 Step 2: Ansible Configuration

We created a working directory:

```bash
mkdir ~/ansible-lab4
cd ~/ansible-lab4
```

Then configured:

* `ansible.cfg` for settings
* `inventory` file for localhost

Tested connectivity:

```bash
ansible all -m ping
```

---

## 🏗️ Step 3: Role Structure Creation

We created a standard Ansible role structure:

```
roles/webserver/
├── tasks/
├── handlers/
├── templates/
├── files/
├── vars/
├── defaults/
├── meta/
```

Each folder has a specific purpose:

* tasks → main automation steps
* handlers → service actions (restart/reload)
* templates → dynamic files (Jinja2)
* vars/defaults → variables
* meta → role information

---

## ⚙️ Step 4: Role Development

### 🔹 Metadata

Defined role info like author, description, supported OS.

### 🔹 Default Variables

Defined reusable variables such as:

* package name (apache2)
* port (80)
* document root

### 🔹 Templates

Created:

* `index.html.j2` → dynamic web page
* `vhost.conf.j2` → Apache configuration

---

## 🧠 Step 5: Tasks Implementation

We defined automation steps:

* Update system packages
* Install Apache
* Start and enable service
* Create document root
* Deploy website using template
* Configure virtual host
* Open firewall port
* Validate Apache config

---

## 🔁 Step 6: Handlers

Handlers were used to manage services:

* Restart Apache
* Reload Apache

These only run when changes occur (efficient automation).

---

## 📜 Step 7: Playbook Execution

We created a playbook:

```yaml
- hosts: webservers
  become: yes
  roles:
    - webserver
```

Executed it:

```bash
ansible-playbook webserver-playbook.yml
```

---

## 🌐 Step 8: Testing Web Server

We verified:

```bash
curl http://localhost
```

Checked:

* Web page output
* Port 80 listening
* Apache service status

---

## 🎨 Step 9: Customization

We created a custom playbook with variables:

* Custom site title
* Custom message
* Custom server name

This showed how roles are flexible and reusable.

---

## 🏷️ Step 10: Using Tags

We added tags to run specific parts of playbook:

```bash
ansible-playbook playbook.yml --tags "configuration"
```

---

## 🧪 Step 11: Testing & Validation

We created a test playbook to:

* Check Apache installation
* Verify service status
* Test HTTP response
* Validate config files

---

## 🧹 Step 12: Cleanup

We created a cleanup playbook to:

* Stop Apache
* Remove packages
* Delete config files
* Remove firewall rules

---

## 📄 Step 13: Documentation

We documented the role with:

* Variables
* Usage examples
* Requirements

---

## ✅ Key Learnings

* Roles make Ansible **organized and reusable**
* Templates allow **dynamic configuration**
* Handlers ensure **efficient service management**
* Variables make roles **flexible**
* Testing ensures **reliability**

---

## 🚀 Real-World Use

This lab is useful for:

* DevOps automation
* Infrastructure as Code
* Server provisioning
* Deployment pipelines

---

## 📌 Conclusion

In this lab, we successfully built and deployed a **complete Apache web server using Ansible Roles**. This approach improves scalability, maintainability, and automation in real-world environments.
