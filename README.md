# ddevpac

Reach the [DDEV](https://ddev.com) sites running on another machine from a browser,
using a proxy auto-config (PAC) file, a small HTTP proxy on the DDEV host and an SSH port forward.

Only `*.ddev.site` traffic goes through the proxy; everything else connects directly.
The proxy listens on `127.0.0.1` on the DDEV host only, so nothing is exposed to the network:
clients reach it through SSH.

```
browser ──PAC──▶ 127.0.0.1:8888 ══ssh -L══▶ DDEV host 127.0.0.1:8888 (proxy.py) ──▶ ddev-router
```

PAC URL: `https://raw.githubusercontent.com/Kqten/ddevpac/refs/heads/main/ddevpac`

## On the DDEV host

Run an HTTP proxy on `127.0.0.1:8888`, for example [proxy.py](https://github.com/abhinavsingh/proxy.py):

```bash
pipx install proxy.py
cp systemd/ddev-http-proxy.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now ddev-http-proxy
```

## On each client

1. Forward local port 8888 to the host's proxy (SSH key login to the host, here the alias `laptop`):

   ```bash
   ./ddev-tunnel            # default host: $DDEVPAC_HOST or "laptop"
   ./ddev-tunnel otherhost  # or name the SSH host
   ```

   Or keep it running from login with the systemd user unit:

   ```bash
   cp systemd/ddev-tunnel.service ~/.config/systemd/user/
   systemctl --user daemon-reload
   systemctl --user enable --now ddev-tunnel
   ```

   On a phone or tablet, use an SSH app's local port forward: `8888 → 127.0.0.1:8888` on the host.

2. Point the system or browser at the PAC URL.
   - **GNOME (Brave, Chrome and most apps follow it):** Settings → Network → Network Proxy → Automatic,
     or `gsettings set org.gnome.system.proxy autoconfig-url '<PAC URL>'` and
     `gsettings set org.gnome.system.proxy mode auto`. Restart the browser.
   - **Firefox:** Settings → Network Settings → Automatic proxy configuration URL.
   - **Android / iOS:** Wi-Fi network → Proxy → Automatic / Auto-config → the PAC URL.

3. Open `https://<project>.ddev.site`.

## HTTPS certificates

DDEV signs its sites with a local mkcert CA that only the DDEV host trusts. To avoid
certificate warnings, copy that CA over and trust it:

```bash
ssh laptop 'cat "$(mkcert -CAROOT)/rootCA.pem"' > ~/ddev-rootCA.pem
```

- **Brave / Chrome:** Settings → Privacy and security → Security → Manage certificates →
  Custom / Authorities → Import `ddev-rootCA.pem`, trusted for websites.
- **Firefox:** Settings → Privacy & Security → View Certificates → Authorities → Import.

Only trust a CA from a machine you own: it can sign certificates for any domain.

## Test without a browser

```bash
curl -I -x http://127.0.0.1:8888 --cacert ~/ddev-rootCA.pem https://<project>.ddev.site/
```
