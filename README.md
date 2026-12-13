# Palo Alto Networks VM-Series Deployment on Azure (Ansible)

Automates deploying an active/active pair (or N-node set) of **Palo Alto Networks VM-Series** firewalls behind internal and external **Azure Standard Load Balancers**, followed by declarative **PAN-OS** baseline configuration via `paloaltonetworks.panos`.

## Architecture & Modernization Highlights

- **Single self-contained ARM template** ([paloalto.json](roles/azure-deploy-paloalto/files/armtemplates/paloalto.json)): deploys NSGs, Standard Public IPs, internal/external Standard Load Balancers, Accelerated Networking data-plane NICs, and `vmseries-flex` VMs across Availability Zones without requiring a staging Storage Account or SAS tokens.
- **First-class firewall inventory hosts** ([inventories/prd/hosts.yml](inventories/prd/hosts.yml)): each firewall runs as its own Ansible host (`ansible_connection: local`) so PAN-OS configuration executes in parallel across firewalls and supports `--limit` and `--tags`.
- **Native idempotent PAN-OS modules**: uses `paloaltonetworks.panos` declarative modules (`panos_check`, `panos_management_profile`, `panos_virtual_router`, `panos_interface`, `panos_zone`, `panos_static_route`, `panos_mgtconfig`, `panos_log_forwarding_profile`, `panos_pg`, `panos_security_rule`, `panos_nat_rule2`) and triggers `panos_commit_firewall` via a handler only when configuration changes occur.
- **Secret hygiene**: credentials are read via Ansible Vault (or Azure Managed Identity / Azure CLI / OIDC for Azure) with `no_log: true` on sensitive tasks.

## Prerequisites

- Python 3.10+
- An existing Azure Virtual Network with `mgmt`, `trust`, and `untrust` subnets
- Azure Marketplace terms accepted for `paloaltonetworks:vmseries-flex:byol` (or your chosen SKU):
  ```bash
  az vm image terms accept \
    --publisher paloaltonetworks \
    --offer vmseries-flex \
    --plan byol
  ```

## Installation

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt

# Install required Ansible collections
ansible-galaxy collection install -r requirements.yml

# Install Azure collection's pinned Python SDK requirements
pip install -r ~/.ansible/collections/ansible_collections/azure/azcollection/requirements.txt
```

## Configuration

1. **Inventory & variables:** Update placeholder values (`<...>`) in:
   - [inventories/prd/hosts.yml](inventories/prd/hosts.yml)
   - [inventories/prd/group_vars/all/main.yml](inventories/prd/group_vars/all/main.yml)
   - [inventories/prd/group_vars/azure.yml](inventories/prd/group_vars/azure.yml)
   - [inventories/prd/group_vars/paloalto/main.yml](inventories/prd/group_vars/paloalto/main.yml)

2. **Secrets (Ansible Vault):**
   ```bash
   cp inventories/prd/group_vars/all/vault.yml.example inventories/prd/group_vars/all/vault.yml
   # Edit vault.yml with strong credentials, then encrypt it:
   ansible-vault encrypt inventories/prd/group_vars/all/vault.yml
   ```

3. **Azure Authentication:** `azure.azcollection` automatically supports:
   - Azure CLI (`az login`)
   - Managed Identity / Workload Identity (OIDC in CI/CD)
   - Service Principal environment variables (`AZURE_CLIENT_ID`, `AZURE_SECRET`, `AZURE_SUBSCRIPTION_ID`, `AZURE_TENANT`)

> **Health Probe Note:** Both Azure Load Balancers default to TCP port `443` (`alb_probe_port: 443`), matching `https: true` on `intmgtprofile-default` and the `Allow Azure ALB health probe to PA` security rule (`service-https` from `168.63.129.16`). Adjust all three together if you use a different probe port.

## Usage

### Full deployment + PAN-OS configuration
```bash
ansible-playbook site.yml --ask-vault-pass
```

### Deploy Azure infrastructure only
```bash
ansible-playbook site.yml --tags deploy --ask-vault-pass
```

### Configure PAN-OS firewalls only
If running without the Azure play, set `panos_alb_public_ips` in `inventories/prd/group_vars/paloalto/main.yml` or pass `-e '{"panos_alb_public_ips":["..."]}'`:
```bash
ansible-playbook site.yml --tags configure --ask-vault-pass
```

### Configure a single firewall or subset of tasks
```bash
ansible-playbook site.yml --tags security_rules --limit vm-prd-we-pa01 --ask-vault-pass
```

## Validation & Linting

```bash
yamllint .
ansible-lint
ansible-playbook site.yml --syntax-check
```
