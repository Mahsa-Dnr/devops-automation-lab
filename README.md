# DevOpsLab – Docker Swarm Automation

A small infrastructure automation lab built with Vagrant, VirtualBox, Ansible, Docker Engine, and Docker Swarm.

The project provisions two Ubuntu virtual machines, configures Docker Swarm, deploys an Nginx service, and verifies the deployment through Ansible Playbooks.

## Architecture

- **Manager Node:** Ubuntu 22.04, Docker Engine, Ansible, Swarm Manager
- **Worker Node:** Ubuntu 22.04, Docker Engine, Swarm Worker
- **Container Service:** Nginx Unprivileged
- **Replicas:** 8

## Technology Stack

| Technology | Purpose |
|---|---|
| Vagrant | Virtual machine provisioning |
| VirtualBox | Virtualization provider |
| Ubuntu 22.04 | Operating system |
| Ansible | Configuration management and automation |
| Docker Engine | Container runtime |
| Docker Swarm | Container orchestration |
| Nginx | Sample application |

## Project Structure

```text
devops-automation-lab/
├── README.md
└── vagrant/
    ├── Vagrantfile
    ├── ansible/
    │   ├── inventory.ini
    │   ├── group_vars/
    │   │   └── docker_nodes.yml
    │   ├── site.yml
    │   └── playbooks/
    │       ├── install-docker.yml
    │       ├── setup-swarm.yml
    │       ├── deploy-nginx.yml
    │       └── verify-deployment.yml
    └── nginx-unprivileged.tar
```

## Automation Workflow

1. Provision two Ubuntu virtual machines.
2. Install and configure Docker Engine on both nodes.
3. Initialize Docker Swarm on the Manager.
4. Join the Worker to the Swarm using a worker join token.
5. Ensure the Nginx image exists on both nodes.
6. Deploy the Nginx service with the configured replica count.
7. Verify the desired and running replica counts.
8. Verify the HTTP response.

## Running the Automation

Run the following command from the Manager node:

```bash
ansible-playbook /vagrant/ansible/site.yml -i /vagrant/ansible/inventory.ini
```

## Verification

Check Swarm node status:

```bash
docker node ls
```

Check Nginx service tasks:

```bash
docker service ps web
```

Check the HTTP response:

```bash
curl -I http://127.0.0.1:8080/
```

## Configuration

The desired Nginx replica count is defined in:

`ansible/group_vars/docker_nodes.yml`

Example:

```yaml
---
web_replicas: 8
```

## Important Notes

- The lab uses one Swarm Manager and one Worker. It is not a highly available production cluster.
- The Nginx image is transferred to the Worker using a shared archive to avoid relying on registry access from every node.
- The deployment currently manages the service existence and replica count.
- The verification Playbook checks the desired replica count, running tasks, and HTTP availability.
- The project is intended for learning and demonstration, not production deployment.
