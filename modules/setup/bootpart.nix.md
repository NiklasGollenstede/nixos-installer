/*

# Boot(-loader) File Systems

This is a simple shortcut to define and mount a boot/firmware/EFI partition and file system, such that they can get created automatically.


## Implementation

```nix
#*/# end of MarkDown, beginning of NixOS module:
dirname: inputs: moduleArgs@{ config, pkgs, lib, ... }: let lib = inputs.self.lib.__internal__; in let
    types = moduleArgs.lib.types;
    cfg = config.setup.bootpart;
in {

    options = { setup.bootpart = {
        enable = lib.mkEnableOption "configuration of a boot partition as GPT partition 1 on the »primary« disk and a FAT32 filesystem on it";
        name = lib.mkOption { description = ''
            The boot partition's label.
            Should contain a host-dependent ID; defaults to »boot-« plus a shortened hash over the host name.
        ''; type = types.strMatching "^[a-zA-Z0-9_-]+$"; default = "boot-${builtins.substring 0 8 (builtins.hashString "sha256" config.networking.hostName)}"; defaultText = lib.literalExpression ''"boot-''${builtins.substring 0 8 (builtins.hashString "sha256" config.networking.hostName)}"''; };
        mountpoint = lib.mkOption {
            description = "Path at which to mount a vfat boot partition.";
            type = types.str; default = "/boot";
        };
        createMbr = lib.mkOption {
            description = "Whether to create a hybrid MBR with (only) the boot partition listed as partition 1.";
            type = types.bool; default = true;
        };
        size = lib.mkOption {
            description = "Size of the boot partition, should be *more* than 32M(iB).";
            type = types.str; defaultText = "5% of the primary disk size, or 8GiB, whichever is smaller";
            default = let
                _5percent = config.setup.disks.devices.primary.size / 20; _8GB = 8589934592;
            in "${toString ((lib.min _5percent _8GB) / 1024)}K";
        };
    }; };

    config = let
    in lib.mkIf cfg.enable (lib.mkMerge [ ({

        setup = {
            disks.partitions.${cfg.name} = { type = lib.mkDefault "ef00"; size = lib.mkDefault cfg.size; index = lib.mkDefault 1; order = lib.mkDefault 1500; disk = lib.mkOptionDefault "primary"; }; # require it to be part1, and create it early
            disks.devices = lib.mkIf cfg.createMbr { primary = { mbrParts = lib.mkDefault "1"; extraFDiskCommands = ''
                t;1;c  # type ; part1 ; W95 FAT32 (LBA)
                a;1    # active/boot ; part1
            ''; }; };
        };
        fileSystems.${cfg.mountpoint} = { fsType = "vfat"; device = "/dev/disk/by-partlabel/${cfg.name}"; neededForBoot = true; options = [ "nosuid" "nodev" "noexec" "noatime" "umask=0027" "discard" ]; formatArgs = [ "-F" "32" ]; };

    }) ]);

}
