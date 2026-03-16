# Custom Bluefin (GNOME) Image

My bluefin image

This repository builds a custom Universal Blue image on GitHub Actions.

| Setting | Value |
|---------|-------|
| Repository | `Suvalis/bluefin-image` |
| Base Image | `Bluefin (GNOME)` |
| Base Image URI | `ghcr.io/ublue-os/bluefin:stable` |
| Published Image | `ghcr.io/Suvalis/bluefin-image:latest` |
| Build Method | `Containerfile` |

## Installed Packages

- `extremetuxracer`
- `nethack`

## COPR Repositories

- None.

## Enabled Services

- None.

## Removed Base Packages

- None.

## Using The Image

After the first successful GitHub Actions build finishes, switch to it with:

```bash
sudo bootc switch ghcr.io/Suvalis/bluefin-image:latest
systemctl reboot
```
