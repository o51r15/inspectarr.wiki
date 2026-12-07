Inspectarr can ask for a username and password before showing anything. Sign-in is off on a fresh install so you can get in the first time; turn it on as one of your first steps.

---

## Turning it on

Open **Settings → System → Login**, choose a username and a password, tick **Ask for a username and password to open Inspectarr** and save. The password is stored only as a hash. Sign-in can't be saved as on without a password, so you can't lock yourself out by accident.

From then on every page asks you to sign in first, on Inspectarr's own sign-in page. After signing in you go back to the page you were trying to open.

![The Inspectarr sign-in page](https://raw.githubusercontent.com/o51r15/inspectarr/main/assets/screenshots/sign-in.jpg)

- **Keep me signed in for 30 days** keeps that browser signed in for 30 days. Without it a session lasts 12 hours.
- **Sign out** is at the bottom of the sidebar.
- **Changing the username or password signs every browser out**, including any you forgot to sign out of.
- A restart does not sign anyone out.
- If a session ends while a page is open, the next thing you do there (a Save, the live event view) takes you to the sign-in page and back.

Password managers can fill the sign-in page. The password boxes inside Settings are deliberately shielded from them, so a password manager cannot overwrite your API keys with your login password.

---

## Forgot the password

Set a new one from the server. It asks for the new password twice (at least 8 characters), keeps the username, and signs every browser out:

```bash
docker exec -it inspectarr python inspectarr.py --reset-password
```

From source, run `python3 inspectarr.py --reset-password` in the Inspectarr folder.

The sign-in page points you here too if sign-in is on but no password was ever set (possible with settings from an older version).

---

## Wrong passwords

After five wrong passwords from one address, sign-in pauses for 30 seconds. Each further wrong password doubles the pause, up to 15 minutes. A correct sign-in clears the count, and so does restarting Inspectarr.

Sign-ins, failed attempts (with the address they came from) and sign-outs are written to **System → Events**.

---

## API keys for scripts

Scripts, dashboards and other tools use an API key instead of your password.

1. Open **Settings → System → API key** and press **Create a key**.
2. Copy the key. It is shown **once**; Inspectarr keeps only a fingerprint (hash) of it.
3. Send it with each request in the `X-Api-Key` header:

```bash
curl -H "X-Api-Key: ia_..." http://your-server:8585/api/status
```

The key opens `/api/*` only, not the pages or Settings. **Replace the key** makes a new one and stops the old one working; **Revoke** removes it. Both are written to System → Events.

See [API](API) for the endpoints.

---

## Always open

These work without signing in, whether sign-in is on or not:

| Path | Why |
|---|---|
| `/api/health` | Docker's health check. Adding `?deps=1` (which contacts your services) needs sign-in |
| `/webhook/*` | Sonarr, Radarr and Lidarr. Protected by their own secret, see [Configuration](Configuration) |
| `/login`, `/static/*` | The sign-in page and its styles |

---

## If the settings cannot be read

If Inspectarr cannot read its settings, it refuses every request with a "could not read its settings" message rather than letting anyone in. Check the container log (`docker logs inspectarr`) for the cause.

---

## Behind a reverse proxy

Behind a proxy (nginx, Caddy, Traefik, SWAG...) every visitor seems to come from the proxy's address. Set `INSPECTARR_TRUSTED_PROXIES` to the number of proxies in front, usually `1`. Inspectarr then takes the visitor's address, scheme and host from the proxy's `X-Forwarded-*` headers, so:

- the wrong-password pause applies to that visitor, not to everyone at once;
- System → Events records the real address;
- saving still works when the proxy sends Inspectarr's internal name as `Host` (nginx does by default), as long as it sends `X-Forwarded-Host`.

Only set it when there really is a proxy in front: without one, anyone could send those headers and pick their own address.

## Over the internet

The sign-in cookie cannot be read by page scripts and is not sent with requests started by other sites. For anything reachable beyond your own network:

- put Inspectarr behind a reverse proxy with HTTPS, and
- set `INSPECTARR_SECURE_COOKIES=1`, so the cookie is never sent over plain HTTP.

---

## Upgrading from 2.x

2.x used the browser's own username and password pop-up (HTTP Basic auth). 3.0 no longer accepts it:

- in a browser there is nothing to do: you get the sign-in page instead, with the same username and password;
- scripts or tools that sent a username and password (`curl -u`, an `Authorization: Basic` header, a dashboard widget) get "401 Sign in to Inspectarr first" until you give them an API key.
