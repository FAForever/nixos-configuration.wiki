# Enter rescue system
![image](https://github.com/FAForever/nixos-configuration/assets/5960575/2d0dc875-b0df-44f6-afaf-a3d3e1e175c1)
![image](https://github.com/FAForever/nixos-configuration/assets/5960575/118504a3-3bfd-49bc-bcb0-5570feea8876)

# SSH into rescue system
The rescue system can be accessed with the credentials given by Hetzner.

Get inside, save this script somewhere and execute it. It will kexec into a NixOS live system. Swap the SSH key as needed.
```
# Let root run the nix installer
mkdir -p /etc/nix
echo "build-users-group =" > /etc/nix/nix.conf

# Install Nix in single-user mode
curl -L https://nixos.org/nix/install | sh
. $HOME/.nix-profile/etc/profile.d/nix.sh

# Install nixos-generators
# This might take a while, so the verbose flag `-v` is included to monitor progress
nix-env -f https://github.com/nix-community/nixos-generators/archive/master.tar.gz -i -v

# Create a initial config, just to kexec into
cat <<EOF > /root/config.nix
{
  services.openssh.enable = true;
  users.users.root.openssh.authorizedKeys.keys = [
    # Replace with your public key
    "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIDs+LyhedR8+3W2xjQglnL9ZQMkpA/69rE9nyPptcj4a hal@arch"
  ];
}
EOF

# Generate the kexec script
nixos-generate -o /root/result  -f kexec-bundle -c /root/config.nix

# Switch to the new system
/root/result
```

You will most likely need to delete the host key entry in authorized_hosts after it hangs. SSH again into the system...

The live system may have a pending shutdown. Cancel it.
`shutdown -c`

# Install NixOS


## Prepare disks
```
#!/usr/bin/env bash

# Installs NixOS on a Hetzner server, wiping the server.
set -euox pipefail

# Replace with your key
SSH_PUB_KEY="ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIGyQSeQ0CV/qhZPre37+Nd0E9eW+soGs+up6a/bwggoP raphael@RAPHAELs-MacBook-Pro.local"
MY_HOSTNAME=fafserver
MY_HOSTID=f4f4f4f4

# Undo existing setups to allow running the script multiple times to iterate on it.
# We allow these operations to fail for the case the script runs the first time.
umount /mnt || true

devices=(/dev/nvme0n1 /dev/nvme1n1)
efi_size=512M

for device in "${devices[@]}"; do
    sgdisk --zap-all "$device"

    sgdisk --clear \
           --new=1:0:"+$efi_size" \
           --typecode=1:ef00 \
           --change-name=1:"EFI System Partition" \
           --new=2:0:0 \
           --typecode=2:8300 \
           --change-name=2:"Your Second Partition" \
           "$device"

done
```