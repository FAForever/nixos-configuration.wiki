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

##
## Partition disks
##

# Generate "NixOS1", "NixOS2" etc for each device and store in the labels list
labels=()
for i in "${!devices[@]}"; do
    labels+=("NixOS$((i+1))")
done

efi_size=512M


for i in "${!devices[@]}"; do
    device="${devices[$i]}"
    label="${labels[$i]}"

    sgdisk --zap-all "$device"

    sgdisk --clear \
           --new=1:0:"+$efi_size" \
           --typecode=1:ef00 \
           --change-name=1:"EFI System Partition" \
           --new=2:0:0 \
           --typecode=2:8300 \
           --change-name=2:"$label" \
           "$device"

done

##
## Create ZFS pool
##
zpool_args=(
    "-m none"
    "-o ashift=12"
    "-f"
    "tank mirror"
)

for i in "${!labels[@]}"; do
    disk_path="/dev/disk/by-partlabel/${labels[$i]}"
    zpool_args+=("$disk_path")
done

echo Waiting for disks to appear
sleep 2
eval "zpool create ${zpool_args[@]}"

# Create datasets, NixOS will be installed to its corresponding one
zfs create -o mountpoint=legacy -o atime=on -o relatime=on -o compression=lz4 -o xattr=sa -o acltype=posixacl tank/nixos

# This is ancient wisdom about reserving space that may not be needed anymore
# But we've encountered issues with full disks before, so it doesn't hurt to keep a gig spare
zfs create -o refreservation=1G -o mountpoint=none tank/reserved

# this creates a special volume for db data see https://wiki.archlinux.org/index.php/ZFS#Databases
zfs create -o mountpoint=legacy \
    -o recordsize=8K \
    -o primarycache=metadata \
    -o logbias=throughput \
    tank/postgres

##
## NixOS pre-installation mounts
##

# Mount the filesystems manually. The nixos installer will detect these mountpoints
# and save them to /mnt/nixos/hardware-configuration.nix during the install process.
mount -t zfs tank/nixos /mnt

# With the OS ready
for device in "${devices[@]}"; do
    partition="${device}p1"  # Assuming the first partition is suffixed with "p1"
    mount_path="/mnt/boot$((i+1))"

    mkfs.vfat "$partition"

    mkdir -p "$mount_path"
    mount "$partition" "$mount_path"

done
```