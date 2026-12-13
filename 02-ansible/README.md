# Task 2: Ansible, deploy the whole web application

Ansible installs and configures the complete web application on a fresh Ubuntu server with a single command: system packages, application user, code from GitHub, Python virtual environment, secrets from Ansible Vault, a systemd service (gunicorn) and nginx as a reverse proxy.

## Lab setup (AWS, us-east-1)

| Machine | Role |
|---|---|
| `ansible-control` (t3.micro, Ubuntu) | Control node, where Ansible runs |
| `web-server` (t3.micro, Ubuntu) | Target node, where the app gets installed |

Both use the security group `ansible-sg`: SSH (22) from my own IP and from the group itself, HTTP (80) from my own IP only. The control node reaches the target over SSH with a key pair. Elastic IPs give both machines a stable public address.

![Control node launch settings](screenshots/01-control-node-security-group.jpg)
![Web server launch](screenshots/02-web-server-launch.jpg)
![Both instances running](screenshots/03-both-instances-running.jpg)
![Security group rules](screenshots/04-security-group-rules.jpg)
![Elastic IP](screenshots/05-elastic-ip.jpg)

## 1. Control node: install Ansible and connect

```bash
sudo apt update && sudo apt install -y ansible-core git
ansible --version
ssh ubuntu@<web-server-private-ip>      # key copied to the control node
```

![SSH to control node](screenshots/06-ssh-control-node.jpg)
![Ansible version](screenshots/07-ansible-version.jpg)
![SSH to web server](screenshots/08-ssh-to-web-server.jpg)

## 2. Playbook

The playbook is in this folder and is also pulled onto the control node with `git clone`.

```
02-ansible/
├── ansible.cfg
├── inventory.ini.example        # copy to inventory.ini and put your server IP
├── group_vars/webservers/vars.yml
├── vault.yml.example            # copy to vault.yml and encrypt it
├── site.yml
└── roles/webapp/
    ├── tasks/main.yml           # 13 tasks
    ├── handlers/main.yml
    └── templates/               # env file, systemd unit, nginx site
```

![Playbook on GitHub](screenshots/09-playbook-on-github.jpg)

## 3. Secrets with Ansible Vault

The Flask secret key and the admin password are never stored in plain text in the repo. They live in `vault.yml`, encrypted with `ansible-vault`; only the encrypted file would ever be committed (and `vault.yml` is in `.gitignore` anyway).

```bash
cp vault.yml.example vault.yml
ansible-vault encrypt vault.yml
```

![Encrypted vault](screenshots/10-vault-encrypted.jpg)

## 4. Connectivity test

```bash
ansible webservers -m ping --ask-vault-pass
```

![Ping pong](screenshots/11-ping-pong.jpg)

## 5. First run: a failure and the fix

The first run **failed** at *Download the application from GitHub*. I had set the application user's home directory to `/opt/webapp`, so Ansible's own `~/.ansible` temp folder was created inside it, and `git clone` refuses to clone into a non-empty directory.

Fix: give the user a normal home (`/home/webapp`, `create_home: true`), remove the stray `/opt/webapp/.ansible`, and run again.

![First run failed](screenshots/12-first-run-failed.jpg)

```bash
ansible-playbook site.yml --ask-vault-pass
```

Result: `ok=16 changed=11 failed=0`.

![First run success](screenshots/13-first-run-success.jpg)

## 6. Services and website

```bash
ansible webservers -b -a "systemctl status webapp nginx --no-pager" --ask-vault-pass
```

![Services running](screenshots/14-services-running.jpg)

The application is served by nginx on port 80 and runs in the browser:

![Website](screenshots/15-website-home.jpg)
![Admin dashboard](screenshots/16-admin-dashboard.jpg)

## 7. Idempotency

Running the same playbook again changes nothing: `ok=13 changed=0`. That shows the playbook describes a desired state instead of repeating commands.

![Second run](screenshots/17-second-run-idempotent.jpg)

## 8. Check mode (dry run)

```bash
ansible-playbook site.yml --ask-vault-pass --check
```

The run reports `changed=2` and `skipped=1`. This is a limitation of check mode, not a real change: the pip task cannot be fully simulated, so it reports "changed" and notifies the *Restart webapp* handler, and the final HTTP check is skipped because nothing is actually running a new version. The real second run above is the proof of idempotency.

![Check mode](screenshots/18-check-mode.jpg)

## What this shows

- Whole application installed from scratch by one command
- Roles, templates, handlers, variables
- Secrets handled with Ansible Vault
- Idempotent re-runs, dry run with `--check`
- Troubleshooting a real failure and fixing it

IPs, account details and the application's brand name are hidden in the screenshots.
