Use the below-mentioned steps if
- you need to generate an initial `hardware-configuration.nix` for a new machine
- you want to refresh/update an existing `hardware-configuration.nix` for one of your machines

# Step 1

Generate a fresh `/etc/nixos/hardware-configuration.nix` (the generation of `/etc/nixos/configuration.nix` will be skipped if the file already exists):
```
$ nixos-generate-config
```
(Hint: This step overwrites your existing `/etc/nixos/hardware-configuration.nix`. Using this NixOS configuration, any `hardware-configuration.nix` is stored machine-dependently, i.e. at `/etc/nixos/machines/<HOSTNAME>/hardware-configuration.nix`. This way, no machine-dependent `hardware-configuration.nix` will be overwritten except you explicitely do so in step 3.)

# Step 2

Review the generated configuration options in `/etc/nixos/hardware-configuration.nix` and modify the file to your liking.

# Step 3

Move the generated and reviewed `hardware-configuration.nix` to `/etc/nixos/machines/<HOSTNAME>/hardware-configuration.nix`:
```
$ mv /etc/nixos/hardware-configuration.nix
     /etc/nixos/machines/<HOSTNAME>/hardware-configuration.nix
```

# Step 4

Rebuild NixOS with the updated `hardware-configuration.nix`:
```
$ nixos-rebuild switch
```

# Step 5

Don't forget to update your config repository!