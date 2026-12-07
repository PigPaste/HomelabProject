
# Tailscale Setup

Tailscale creates a private, encrypted network between your devices, so you can reach the Nextcloud server from anywhere without opening ports on your router or exposing the Pi to the public internet.

## Why Tailscale

- No port forwarding or public IP required
- Traffic is encrypted end to end
- Only devices signed into your Tailscale network can reach the server
- Provides a free HTTPS address for the Pi

## Prerequisites

- A Tailscale account
- Nextcloud running on the Pi (see `nextcloud.md`)
- SSH access to the Pi

## 1. Install Tailscale on the Pi

```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

## 2. Connect the Pi to Your Tailnet

```bash
sudo tailscale up
```

Open the login URL it prints and sign in. The Pi should now appear in the Tailscale admin console.

## 3. Enable HTTPS Certificates

In the Tailscale admin console:

1. Open the **DNS** page
2. Make sure **MagicDNS** is enabled
3. Enable **HTTPS Certificates**

## 4. Find the Tailscale DNS Name

```bash
tailscale status
```

The name looks like `<device-name>.<tailnet-name>.ts.net`. This is the value used for `<YOUR-TAILSCALE-DNS-NAME>` in the Nextcloud trusted domain setting.

## 5. Set Nextcloud to Trust Tailscale

Run the three `occ` commands from step 6 in `nextcloud.md` using your DNS name.

## 6. Turn On the Secure Tunnel

```bash
sudo tailscale serve --bg --https=443 http://localhost:80
```

This publishes Nextcloud on the Pi's Tailscale HTTPS address, visible only inside your tailnet. The `--bg` flag keeps it running in the background.

Check that it is active:

```bash
tailscale serve status
```

## 7. Access Nextcloud From Any Device

1. Install Tailscale on the device (phone, laptop, tablet) and sign in to the same account
2. Open `https://<YOUR-TAILSCALE-DNS-NAME>` in a browser, or enter it in the Nextcloud app

## Verification

- [ ] Pi shows as connected in the Tailscale admin console
- [ ] `tailscale serve status` shows the proxy to port 80
- [ ] Nextcloud loads over HTTPS from a device on a different network (for example, phone on cellular)
- [ ] The file sync client connects through the Tailscale address

## Security Notes

- Access works only for devices on your tailnet
- Keep Tailscale updated on all devices
- Use a strong Nextcloud admin password, and consider enabling two-factor authentication in Nextcloud

## My Notes

- Tailscale device name: [fill in]
- Devices connected: [list]
- Issues I ran into: [add here]

## Reference

Based on Enrique Neyra's [Raspberry Pi 5 Nextcloud and Tailscale guide](https://www.youtube.com/watch?v=jOYG10CvZZA). Official docs: [tailscale.com/kb](https://tailscale.com/kb).
