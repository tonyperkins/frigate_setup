# Ansible: Coral PCIe + Docker/Portainer + Frigate (Ubuntu 24.04)

This playbook sets up the Google Coral PCIe accelerator, installs Docker and Portainer CE, and deploys Frigate with Coral TPU on Ubuntu 24.04 (Noble).

## Files
- `ansible/site.yml` — main playbook
- `ansible/inventory.example` — example inventory
- `ansible/templates/frigate/docker-compose.yml.j2` — Frigate Docker Compose template
- `ansible/templates/frigate/config.yml.j2` — Frigate config template (minimal)

## Requirements
- Target: Ubuntu 24.04 (Noble) with Coral PCIe installed
- Control node: Ansible 2.14+ recommended
- SSH access with sudo privileges

## Usage

1. **Update Configuration Files**:

   Edit `inventory` file:
   ```
   [all]
   your-hostname ansible_user=your-username
   ```
   - Replace `your-hostname` with your server's hostname or IP
   - Replace `your-username` with your SSH username

2. **Update Frigate Configuration** (`templates/frigate/config.yml.j2`):
   - Set MQTT connection details (host, port, username, password)
   - Configure camera settings including RTSP URLs and credentials
   - Update any IP addresses or network paths

3. **Run the Playbook**:
   ```bash
   ansible-playbook -i ansible/inventory ansible/site.yml --ask-become-pass
   ```
   - You'll be prompted for your sudo password
   - Use `-v` flag for verbose output if needed

## Verify
- Coral driver loaded: `lsmod | egrep "apex|gasket"`, device at `/dev/apex_0`
- Portainer: https://<host>:9443
- Frigate: http://<host>:5000

## Notes
- If `/dev/apex_0` is missing after install, reboot the host.
- Frigate config at `/opt/frigate/config.yml`. Media directory at `/media/frigate` by default.
