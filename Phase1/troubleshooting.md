# Troubleshooting

Common problems with the Raspberry Pi 5, Nextcloud, and Tailscale setup, and how to fix them.

## Quick Diagnostic Commands

```bash
# Is Nextcloud running?
snap services nextcloud

# Nextcloud logs
sudo snap logs nextcloud

# Tailscale connection and Tailscale Serve status
tailscale status
tailscale serve status

# Disk space
df -h

# CPU temperature
vcgencmd measure_temp

# Power problems (0x0 means none detected)
vcgencmd get_throttled

# Pi's local IP
hostname -I
```

## Nextcloud

### "Access through untrusted domain" error

**Cause:** The address in the browser is not in Nextcloud's trusted domains list.

**Fix:** Add the Tailscale DNS name (or the local IP):

```bash
sudo snap run nextcloud.occ config:system:set trusted_domains 1 --value="<YOUR-TAILSCALE-DNS-NAME>"
```

Use a new index number (2, 3, ...) to add more domains.

### Login page loops or redirects back to HTTP

**Cause:** Nextcloud doesn't know it is being served over HTTPS through the proxy.

**Fix:**

```bash
sudo snap run nextcloud.occ config:system:set overwriteprotocol --value=https
sudo snap run nextcloud.occ config:system:set trusted_proxies 0 --value=127.0.0.1
```

### Nextcloud won't load at all

- Check the service: `snap services nextcloud`
- Restart it: `sudo snap restart nextcloud`
- Review errors: `sudo snap logs nextcloud`
- Confirm there is free disk space with `df -h`

### Uploads fail or are very slow

- Check free space on the NVMe drive
- Check the CPU temperature (see below)
- Large files over a slow connection may time out. Try the desktop sync client instead of the browser.

## Tailscale

### Can't reach the HTTPS address

- Confirm the Pi shows as connected: `tailscale status`
- Confirm HTTPS Certificates and MagicDNS are enabled in the admin console (DNS page)
- Confirm the tunnel is running: `tailscale serve status`
- If it isn't, re-run: `sudo tailscale serve --bg --https=443 http://localhost:80`

### Works at home but not away

- The device must have Tailscale installed, running, and signed into the same account
- Check that the Tailscale app shows as connected on the phone or laptop
- Use the Tailscale `https://` address, not the local IP

### Pi disappeared from the admin console

- The device key may have expired. Re-authenticate with `sudo tailscale up`
- Consider disabling key expiry for the Pi in the admin console, since it is a server

## Raspberry Pi Hardware

### Pi won't boot from the NVMe drive

- Confirm the NVMe HAT is seated properly and the ribbon cable is fully inserted
- Confirm the boot order prefers NVMe (`sudo raspi-config` > Advanced Options > Boot Order)
- Verify the clone to NVMe completed without errors
- Try booting with the microSD card removed after the clone

### NVMe drive not detected

- Reseat the ribbon cable and the drive
- Check `lsblk` to see whether the drive appears
- Confirm the PCIe interface is enabled in `/boot/firmware/config.txt`

### Overheating or throttling

- Check the temperature with `vcgencmd measure_temp`
- Confirm the active cooler fan is connected and spinning
- Make sure the case allows airflow

### Random crashes or reboots

- Run `vcgencmd get_throttled`. A value other than `0x0` points to a power or heat problem
- Use the official 27W Raspberry Pi power supply. Weaker supplies can cause instability with an NVMe drive

## Sync Client Issues

- Sign in with the Tailscale HTTPS address
- Confirm Tailscale is running on that device
- Check the Nextcloud server for available storage
- Remove and re-add the account if sync stalls

## My Notes

| Problem | What happened | How I fixed it |
|---------|---------------|----------------|
| [fill in] | [fill in] | [fill in] |
