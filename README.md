# LanPossible

Network inventory and map for Windows and Linux, as a desktop app or a web server in a container.

- Finds the devices on the networks you name, with their open ports and services.
- Draws them as a map you can arrange, and keeps notes, tags, links and relationships.
- Plans IP addresses.
- Signs in over SSH with credentials you save, read-only, to learn what a host runs, including its
  virtual machines and containers. Saved credentials are encrypted.
- Checks that hosts and HTTPS services are up, and can tell you by webhook, email, Telegram or
  Pushbullet.
- Lets an AI agent use your inventory over MCP, if you allow it.

## Download

Get the latest release from [Releases](https://github.com/DevPossible/LanPossible/releases/latest):

| System | File |
| --- | --- |
| Windows 10 and 11, x64 | `LanPossible-Windows-x64.msi` |
| Debian 13, Ubuntu 24.04 or newer | `LanPossible-Debian-amd64.deb` |
| Fedora | `LanPossible-Fedora-x86_64.rpm` |

Check a download against `SHA256SUMS`. The desktop app tells you when a newer version is out.

## Container

The image is [devpossible/lanpossible](https://hub.docker.com/r/devpossible/lanpossible) on Docker
Hub, for Linux amd64 and arm64.

```sh
docker run -d --name lanpossible --restart unless-stopped \
  -p 127.0.0.1:8443:8443 -v lanpossible-data:/data \
  --cap-drop ALL --security-opt no-new-privileges \
  devpossible/lanpossible:latest
docker logs lanpossible
```

Open <https://localhost:8443>, accept the certificate the server made for itself, and enter the setup
code from the log. To update, pull the new image and replace the container; your data stays in the
volume.

## AI agents (MCP)

Agent access is off until you set it up in Settings, and can be read-only. Saved passwords, keys
and tokens are never given to an agent.

- Desktop: Settings shows the configuration to add to your agent.
- Container: make a token in Settings and point the agent at `https://<server>:8443/mcp` with it as
  a bearer token. The agent has to trust the server's certificate; to use your own, set
  `LANP_TLS_CERT` and `LANP_TLS_KEY`.

## Free and licensed

The free edition holds 30 top-level devices. Virtual machines and containers under them do not
count.

**[Buy a personal license](https://buy.polar.sh/polar_cl_iQOhbYRrTi40VS42hKdaKVgCTwXLGgcoVHoOh4GybFy)** to
remove the limit: one purchase, no expiry. It is for one person, for home or work use, on up to five
computers; it is not an organization license. Paste the key into Settings in the app. Find your key
and manage activations in the [customer portal](https://polar.sh/devpossible/portal).

Only scan networks you own or are authorized to scan.

## Support

The [user guide](https://github.com/DevPossible/LanPossible/wiki) covers every feature; the **?**
button in the app's title bar opens it. For anything else, email support@devpossible.com. Never send
or post your license key, passwords or keys.

LanPossible is proprietary software; see [LICENSE](LICENSE).
