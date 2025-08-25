# IAC with Ansible

Install Docker + Caddy server on RockyLinux 9

# Struct
```
ansible-docker-swarm-caddy/
├─ inventory.ini
├─ site.yml
├─ files/
│  ├─ caddy/
│  │  ├─ Caddyfile
│  │  └─ stack.yml
```

1.	Cài Ansible
```
python3 -m venv .venv && source .venv/bin/activate
pip install ansible ansible-posix
```

2.	Chạy playbook
```
ansible-playbook -i inventory.ini site.yml
```