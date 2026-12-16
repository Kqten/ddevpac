# ddevpac

Reach the [DDEV](https://ddev.com) sites running on another machine from your browser,
using a proxy auto-config (PAC) file and an SSH SOCKS tunnel.

Only `*.ddev.site` traffic goes through the tunnel; everything else connects directly.
Nothing gets installed on the DDEV machine and no ports are opened: the tunnel listens
on `127.0.0.1` only and runs over your normal SSH connection.

```
browser ──PAC──▶ 127.0.0.1:8888 (SOCKS) ══ssh══▶ DDEV host ──▶ ddev-router (127.0.0.1:80/443)
```

## Requirements

- SSH key login to the DDEV host (here an alias `laptop` in `~/.ssh/config`).
- The DDEV host reachable over SSH: same LAN, or via VPN when you're away.

## Use

1. Start the tunnel:

   ```bash
   ./ddev-tunnel            # default host: $DDEVPAC_HOST or "laptop"
   ./ddev-tunnel otherhost  # or name the SSH host
   ```

   To keep it running in the background and start it at login, use the systemd user unit:

   ```bash
   cp systemd/ddev-tunnel.service ~/.config/systemd/user/
   systemctl --user daemon-reload
   systemctl --user enable --now ddev-tunnel
   ```

2. Point the browser at the PAC file.
   **Firefox:** Settings → Network Settings → *Automatic proxy configuration URL* →
   `file:///home/<you>/Work/ddevpac/ddevpac`.
   **Chrome / GNOME:** `gsettings set org.gnome.system.proxy mode auto` and
   `gsettings set org.gnome.system.proxy autoconfig-url 'file:///home/<you>/Work/ddevpac/ddevpac'`.

3. Open `https://<project>.ddev.site`.

## HTTPS certificates

DDEV signs its sites with a local mkcert CA that only the DDEV host trusts. To avoid
certificate warnings, copy that CA over and trust it in the browser:

```bash
ssh laptop 'cat "$(mkcert -CAROOT)/rootCA.pem"' > ~/dlen-ddev-rootCA.pem
```

Firefox: Settings → Privacy & Security → Certificates → View Certificates → Authorities →
Import, then tick *Trust this CA to identify websites*.

Only trust a CA from a machine you own: it can sign certificates for any domain.

## Test without a browser

```bash
curl -I --socks5-hostname 127.0.0.1:8888 --cacert ~/dlen-ddev-rootCA.pem https://<project>.ddev.site/
```
