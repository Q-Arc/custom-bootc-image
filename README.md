# Fedora bootc Workstation Image

Custom image built on `quay.io/fedora/fedora-bootc:45` configured as a GNOME workstation with development tools, virtualization support, `keyd`, and automatic updates.

## What's Included

- **Base:** Fedora 45 bootc (`quay.io/fedora/fedora-bootc:45`)
- **Desktop & Apps:** GNOME Desktop, LibreOffice (including optional packages), and Flathub remote enabled
- **Dev & Virtualization:** `container-management`, `workstation-product`, `virtualization`, `development-tools`, `c-development`, and `fonts`
- **CLI & Editor:** `vim` with `emacs-pgtk` as alternative
- **Key Remapping:** `keyd` (from COPR `alternateved/keyd`), with `keyd.service` enabled
- **System Defaults:** Graphical boot target (`graphical.target`), `bootc-fetch-apply-updates.timer` enabled, and `bootc container lint` run during build

## Build

```bash
podman build -t fedora-bootc-workstation:45 -f CONTAINERFILE .
```

## Usage

Push the image to a container registry, then switch or rebase a `bootc` host to it:

```bash
podman push fedora-bootc-workstation:45 <registry>/<namespace>/fedora-bootc-workstation:45
bootc switch <registry>/<namespace>/fedora-bootc-workstation:45
```

Reboot to apply the new image.