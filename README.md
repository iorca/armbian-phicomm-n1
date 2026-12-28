<div align="center">
    <img alt="Armbian" src="https://github.com/user-attachments/assets/74e55052-031b-48f8-9aca-e5f1dd9e256a" />
</div>

# Armbian for Phicomm N1

This repository is a fork of [ophub/amlogic-s9xxx-armbian](https://github.com/ophub/amlogic-s9xxx-armbian),
trimmed to support **only the Phicomm N1** (Amlogic S905D) TV box. It preserves the full
build / repackaging infrastructure so you can build and rebuild Armbian images for the N1.

- SOC: Amlogic S905D (meson-gxl)
- Board codename: `s905d` (and `s905d-n1-thresh` for the DMA-threshold DTB variant)
- RAM: 2 GB, Ethernet 1 Gb, Wi-Fi (brcm43455)
- Default login: `root` / `1234`, SSH port `22`

## Supported Device

| SoC | Device | Kernel |
| --- | --- | --- |
| s905d | [Phicomm-N1](https://github.com/ophub/amlogic-s9xxx-armbian/issues/925) | [stable](https://github.com/ophub/kernel/releases/tag/kernel_stable) |

## Install Armbian to eMMC

Write the Armbian image to a USB stick with [Rufus](https://rufus.ie/) or
[balenaEtcher](https://www.balena.io/etcher/), boot the N1 from it, then:

```shell
armbian-install
```

| Optional | Default | Options | Description |
| --- | --- | --- | --- |
| -m | no | yes/no | Use mainline u-boot |
| -a | yes | yes/no | Use [ampart](https://github.com/7Ji/ampart) partition adjustment tool |
| -l | no | yes/no | Show full device list |

Example: `armbian-install -m yes -a no`

## Update Armbian Kernel

```shell
# Run as root user (sudo -i)
armbian-update
```

| Optional | Default | Options | Description |
| --- | --- | --- | --- |
| -r | ophub/kernel | `<owner>/<repo>` | Kernel repository on github.com |
| -u | Automation | stable/flippy/beta | Kernel tags suffix |
| -k | Latest version | Kernel version | Kernel version |
| -b | yes | yes/no | Back up current kernel before updating |
| -d | deb | tar/deb | Preferred kernel package format |
| -m | no | yes/no | Use mainline u-boot |
| -s | none | none/DiskName | Restore system kernel on eMMC/NVMe/sdX |
| -h | none | none | View help |

Example: `armbian-update -k 6.1 -u stable -d deb`

## Other Management Commands

```shell
armbian-apt      # Replace Armbian sources
armbian-software # Install common software (Docker, desktop, services, ...)
armbian-config   # Modify Armbian configuration
armbian-swap 1   # Create 1 GB swap
armbian-ddbr     # Backup / restore original eMMC Android system
armbian-sync     # Update all service scripts to latest version
```

For details see the [Armbian User Documentation](./documents).

## Local Packaging

1. Clone this repository: `git clone https://github.com/iorca/armbian-phicomm-n1.git`

2. Install build dependencies (Ubuntu 24.04 example):

```shell
sudo apt-get update -y
sudo apt-get full-upgrade -y
sudo apt-get install -y $(cat compile-kernel/tools/script/ubuntu2404-build-armbian-depends)
```

3. Create `build/output/images` and put an Armbian image there (e.g.
   `Armbian_23.02.0_amlogic_s905d_jammy_6.1.4_server.img`), keeping the release
   and kernel version numbers in the filename.

4. Build the N1 image:

```shell
sudo ./rebuild -b s905d -k 6.1.y
```

Output is written to `build/output/images`.

### Local Packaging Parameters

| Parameter | Meaning | Description |
| --- | --- | --- |
| -b | Board | Target board codename. For this repo use `s905d` (N1) or `s905d-n1-thresh`. Default `all` builds every enabled board (here: N1). |
| -r | KernelRepo | Kernel repo `<owner>/<repo>`. Default `ophub/kernel`. |
| -u | kernelUsage | Kernel tags suffix: `stable` / `flippy` / `beta`. Default `stable`. |
| -k | Kernel | Kernel version, e.g. `6.1.y`. Multiple joined with `_`. |
| -a | AutoKernel | Auto use latest kernel in series. Default `true`. |
| -t | RootfsType | `ext4` or `btrfs`. Default `ext4`. |
| -s | Size | Partition sizes, e.g. `512/3000` (MiB). |
| -n | BuilderName | Builder signature. |

## Build with GitHub Actions

Workflows live in [.github/workflows/](.github/workflows/):

- `build-armbian-arm64-server-image.yml` — fresh build
- `build-armbian-using-releases-files.yml` — repackage from existing release images
- `compile-kernel.yml` — compile the kernel

Use the composite action from this repository:

```yaml
- name: Build Armbian for N1
  uses: iorca/armbian-phicomm-n1@main
  with:
    build_target: armbian
    armbian_path: build/output/images/*.img
    armbian_board: s905d
    armbian_kernel: 6.1.y
```

## Compile the Kernel

See [compile-kernel](./compile-kernel). Example:

```yaml
- name: Compile the kernel
  uses: iorca/armbian-phicomm-n1@main
  with:
    build_target: kernel
    kernel_version: 6.1.y
    kernel_auto: true
    kernel_sign: -yourname
```

## Credits

Built on top of [ophub/amlogic-s9xxx-armbian](https://github.com/ophub/amlogic-s9xxx-armbian),
which itself thanks [150balbes](https://github.com/150balbes) and the Armbian project.
Kernel and u-boot come from [ophub/kernel](https://github.com/ophub/kernel) and
[ophub/u-boot](https://github.com/ophub/u-boot).

## License

GPL-2.0 — see [LICENSE](LICENSE).
