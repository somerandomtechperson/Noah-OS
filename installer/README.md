# NoahOS Installer

## Status

Planning and integration scaffold. This directory documents the installer design before any destructive installation workflow is enabled.

The installer must not be considered production-ready until the live image, target filesystem layout, bootloader installation, initramfs generation, and first boot have all been tested in virtual machines.

## Engine

Use Calamares as the initial installer-engine candidate. Keep NoahOS branding and configuration separate from the upstream Calamares application, under `/etc/calamares` in the live image. Do not patch upstream example configuration in place.

Before enabling the launcher, verify that the Calamares package and all required modules are available for the target Arch repositories and that the exact installed module set matches the configured workflow.

## NoahOS installation requirements

1. Preserve the existing live session; launching the installer must not change the running live system.
2. Provide a clear welcome page, language and keyboard selection, timezone, user creation, installation summary, progress, and completion.
3. Offer guided disk setup and an advanced/manual partitioning path only when both paths can be validated safely.
4. Clearly identify the selected target disk and explain that installation can erase data. Require explicit confirmation immediately before any disk-writing operation.
5. Never silently select a disk based only on device ordering or assume that the live USB is safe to overwrite.
6. Install the system bootloader for the firmware mode used to boot the installer. Detect and report unsupported or inconsistent firmware/partition layouts rather than guessing.
7. Generate a valid installed-system fstab and initramfs, enable the intended display manager and network services, and ensure the installed system does not inherit live-only accounts or services.
8. Preserve NoahOS branding, packages, repository configuration, signing trust, and update-agent integration where appropriate.
9. Work offline for the base system install when the live image contains all required files. Any optional online package stage must clearly report its network requirement.
10. Keep logs useful for debugging without exposing user passwords or other secrets.

## Proposed workflow

- Welcome and release notes
- Language
- Keyboard
- Location and timezone
- Installation method and disk layout
- User account
- Summary and final destructive-action confirmation
- Installation progress
- Completion and reboot

## Implementation gates

### Gate A — Inventory (current)

- Inspect the Archiso profile, package list, live filesystem, systemd configuration, and existing first-boot setup.
- Confirm the live image's actual filesystem image path and boot modes.
- Confirm Calamares package availability and module names for the target repositories.

### Gate B — Non-destructive integration

- Add the installer and its separately maintained configuration to the live image.
- Add a desktop launcher that starts the installer with the required privileges.
- Validate that the installer opens in a VM and that all pages load.
- Do not permit disk writes until the complete install path is implemented and reviewed.

### Gate C — Installation implementation

- Implement the target filesystem and package deployment strategy.
- Configure bootloader, initramfs, fstab, users, services, and NoahOS first-boot behavior.
- Verify the installation summary accurately describes every destructive operation.

### Gate D — Virtual-machine validation

- Test UEFI installation on a blank virtual disk.
- Test manual partitioning and supported filesystem choices.
- Test cancellation before disk changes and failure handling.
- Test reboot into the installed system, networking, Plasma login, package updates, and recovery/logging.
- Test legacy BIOS separately before advertising BIOS installation support.

### Gate E — Release

- Only advertise installation support after repeatable clean-install tests pass.
- Keep the live-only environment bootable and usable if installation is cancelled or fails.

## Initial acceptance criteria

- A user can boot the ISO and start the installer from the desktop.
- The installer identifies the boot firmware mode and available storage devices accurately.
- No disk is modified before the user reviews and confirms the exact target and planned changes.
- A successful install boots into a working NoahOS desktop without relying on the USB.
- The live environment remains unchanged and usable after cancelling the installer.
