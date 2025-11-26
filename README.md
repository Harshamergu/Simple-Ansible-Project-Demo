# Ansible Web Server Demo

This project is a simple Ansible example I created while learning Ansible on WSL (Windows Subsystem for Linux).  
It shows how to:

- Use an **inventory file** (`inventory.ini`)
- Write a basic **Ansible playbook** (`first-playbook.yaml`)
- Deploy a simple **HTML page** (`index.html`) to a web server

---

## 📁 Project Files

### 1. `index.html`
- A simple web page that will be served by the web server.
- This file is copied to the web server by the Ansible playbook.
- You can open it in a browser after the playbook runs (e.g. `http://<server-ip>`).

---

### 2. `inventory.ini`
- This is the **Ansible inventory file**.
- It contains the details of the target server(s) where the playbook will run.

Example structure (your actual file may be similar):

```ini
[webservers]
your-server-ip-or-hostname ansible_user=your-ssh-username
