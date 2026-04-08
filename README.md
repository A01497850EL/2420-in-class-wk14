# In-class Lab for Week 14

## cloud-config.yaml

```yaml
#cloud-config
# You will need to edit this file before creating your new servers
users:
  - name: enock
    primary_group: enock
    groups: sudo
    shell: /bin/bash
    sudo: ["ALL=(ALL) NOPASSWD:ALL"]
    ssh-authorized-keys:
      - ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIJqqHBvNtMuFvcBxkPx+T16SQ1BLt3IkJ638NlcL+VLH digitalocean zenbook
write_files:
  - owner: root:root
    path: /etc/caddy/Caddyfile
    content: |
      :80 {
        root * /mnt/share
        file_server browse
      }

package_update: true
package_upgrade: true

packages:
  - ripgrep
  - rsync
  - git
  - nfs-common

disable_root: true

runcmd:
  - sed -i -e '/^PermitRootLogin/s/^.*$/PermitRootLogin no/' /etc/ssh/sshd_config
  - systemctl restart ssh
  - useradd -rmd /home/caddy -s /usr/sbin/nologin caddy
  - mkdir -p /mnt/share
```

## mnt-share.mount (ro)

```ini
[Unit]
Description=Mount NFS Share /mnt/share
After=network-online.target
Wants=network-online.target

[Mount]
What=10.100.0.3:/31619718/d4141b28-04e9-4d3f-b136-7f5524465f87
Where=/mnt/share
Type=nfs
Options=nconnect=8,ro
TimeoutSec=30

[Install]
WantedBy=multi-user.target
```

## Droplet Web Console

![droplet web console](./img/droplets.png)

## NFS Web Console

![NFS web console](./img/nfs.png)

## systemctl status screenshots

**share-rw: mnt-share.mount**<br>
![rw status of mount](./img/rw-mount.png)

**share-ro: mnt-share.mount**<br>
![ro status of mount](./img/ro-mount.png)

**share-ro: caddy.service**<br>
![ro status of caddy](./img/ro-caddy.png)

## caddy on browser

![browser interface for caddy](./img/caddy.png)
