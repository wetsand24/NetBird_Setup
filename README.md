# Run your own NetBird server

These are the commands from my NetBird video, in the same order. NetBird is a private network for your own devices, and here the server that manages them is yours. I set all of this up on December 27, 2026 on a small VPS with Debian 13.

Change `YOUR-NAME` to your own address everywhere, for example `netbird.yourdomain.com`.

▶️ Video: https://youtu.be/4BW2UOPakEM

## What you need

- A Linux server with one CPU and 2 GB of memory. I recommend a VPS, because your devices have to reach it from anywhere.
- A name that points to it. Add an A record at your domain provider with the server's public IP address. If you don't have a domain, [DuckDNS](https://www.duckdns.org) gives you a name for free.

You can also host it at home. Then forward TCP 443 and UDP 3478 on your router to the server. This doesn't work if your provider shares one public address between customers (CGNAT), so use a VPS in that case.

Check that the name answers with your server's address before you go on:

```bash
nslookup YOUR-NAME
```

## 1. Install the server

Log in and install Docker:

```bash
ssh root@YOUR-SERVER-IP
curl -fsSL https://get.docker.com | sh
```

If the firewall isn't installed yet, run `apt install -y ufw` first. SSH comes first here so you don't lock yourself out:

```bash
ufw allow 22/tcp
ufw allow 443/tcp
ufw allow 3478/udp
```

If it wasn't on yet, run `ufw enable` after those three lines. If your provider has its own firewall on their website, open the same ports there.

Then NetBird itself:

```bash
apt install -y jq curl
mkdir netbird && cd netbird
curl -fsSL https://github.com/netbirdio/netbird/releases/latest/download/getting-started.sh | bash
```

| It asks for | What I entered |
|---|---|
| Domain | the name you made |
| Reverse proxy | Enter, for the first option (Traefik) |
| Email | your email address |
| NetBird Proxy | no |

## 2. Make your admin account

Open `https://YOUR-NAME` right away. The page that makes the first admin account is open to anyone who finds it until you have used it. If the browser shows a warning, wait a few seconds and reload, because the certificate is still on its way.

## 3. Connect your home server

In the dashboard, go to Settings, Setup Keys, and create a key. You only see it once. Then, on the home server:

```bash
curl -fsSL https://pkgs.netbird.io/install.sh | sh
sudo netbird up --management-url https://YOUR-NAME --setup-key YOUR-KEY
```

If you leave out `--management-url`, it connects to NetBird's cloud instead of your server.

## 4. Connect your laptop

Install the [NetBird app](https://docs.netbird.io/get-started/install). In its settings, change Management Server from Cloud to Self-hosted, put in `https://YOUR-NAME` and save. Then turn on the switch and sign in.

To see if two devices talk directly to each other (P2P) or through your server (Relayed):

```bash
netbird status -d | grep "Connection type"
```

On Windows, run `netbird status -d` and look for the same line. I took that one from NetBird's documentation and did not test it on Windows.

## 5. The rules from the video

| Name | From | To | Protocol and port |
|---|---|---|---|
| Laptop to photos | Laptops | Home server | TCP 2283 |
| Laptop to NAS | Laptops | NAS (under Resources) | TCP 80 |
| Family to photos | Family | Home server | TCP 2283 |

Make your own rules first, and then disable the one called Default. It lets every device reach every other device.

The exit node needs a policy too. When it is on, the laptop could also reach other things at home in my test, like the router. Only set it up on your own devices, and switch it off when you're done.

## 6. Update it

In the `netbird` folder on the server:

```bash
docker compose pull
docker compose up -d
```

Don't run the installer again to update.

## If something doesn't work

- The name doesn't answer: wait a bit after adding the A record, then try `nslookup` again.
- Devices can't connect: check that TCP 443 and UDP 3478 are open, also in your provider's firewall.
- The home server doesn't show up under Peers: run the `netbird up` command again with your own address in it.
- The NAS doesn't open: it needs a policy, and the port has to be the one the NAS page uses.

## Documentation

- [NetBird documentation](https://docs.netbird.io/)
- [Exit nodes](https://docs.netbird.io/manage/exit-nodes)
