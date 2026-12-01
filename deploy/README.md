# Deploying the live demo

The public demo runs on one small Linux server: **Oracle Cloud Always Free** (ARM) with a free **DuckDNS** address and
an automatic **Let's Encrypt** certificate. Everything in this folder:

| File | What it is |
|---|---|
| `docker-compose.yaml` | The whole stack with the `demo` profile, pulling the images CI publishes to GHCR |
| `Caddyfile` | Caddy in front: HTTPS for `DOMAIN`, everything passed to the frontend's nginx |
| `.env.example` | The settings and secrets; copied to `.env` on the server (never committed) |

```
Internet ──443/80──► caddy ──► frontend (nginx) ─┬─ /api/notifications ─► notification-service ─┐
                                                 ├─ /api/**, Swagger    ─► app ─────────────────┼─► postgres, kafka
                                                 └─ /                   ─► the React app        ┘
```

Only Caddy is reachable from the internet. The demo seeds itself on the first start and resets every night at
04:00 Malaysia time (see "Live demo" in the root README).

## Try it on your own computer first

Same files, with your own images and `DOMAIN=localhost` (Caddy then makes its own local certificate instead of asking
Let's Encrypt). In Git Bash, from the repository root:

```bash
docker compose --profile app build      # builds banking-app:local, notification-service:local, banking-frontend:local
docker compose --profile app down       # the normal stack isn't needed (and frees memory)
cd deploy
cp .env.example .env
```

In `deploy/.env`: set `DOMAIN=localhost`, put a value from `openssl rand -base64 48` into `JWT_SECRET` and one from
`openssl rand -base64 24` into `POSTGRES_PASSWORD`, and remove the `#` in front of the three `*_IMAGE` lines. Then:

```bash
docker compose up -d
docker compose logs -f app              # wait for "Started Application" (Ctrl+C stops following, not the app)
```

Open **https://localhost**. The browser warns once about the certificate (Caddy's local one): continue. You see the
login page with the demo logins. CI runs this same check on every pull request (job `docker`).

To throw it away (containers and their data): `docker compose down -v`.

## The server: Oracle Cloud Always Free

### 1. Account

Sign up at [oracle.com/cloud/free](https://www.oracle.com/cloud/free/).

- A real credit card, or a debit card that works like one, is needed for identity checks. Debit cards with a PIN,
  virtual and prepaid cards are refused. Nothing is charged on Always Free.
- **Choose the home region carefully:** Always Free machines can only be created there, and it can't be changed.
  Free ARM capacity is often short (Singapore especially); for a demo any region is fine.

### 2. The instance

Compute → Instances → **Create instance**:

| Setting | Value |
|---|---|
| Name | `banking-demo` |
| Image | **Canonical Ubuntu 24.04** (the aarch64 build is chosen automatically with the ARM shape) |
| Shape | Ampere → **VM.Standard.A1.Flex**, **2 OCPUs, 6 GB memory** |
| Networking | Create a new virtual cloud network and public subnet; **Assign a public IPv4 address** |
| SSH keys | "Generate a key pair for me" and **download the private key** (or paste your own public key) |
| Boot volume | Default (50 GB) |

Why 6 GB and not the free maximum of 12 GB: Oracle may reclaim an Always Free instance that looks idle for 7 days,
which for ARM means CPU **and** network **and** memory all under 20 %. The stack uses about 2 GB, which stays above
20 % of 6 GB (but not of 12 GB). It also leaves room for a second free instance, and smaller shapes are easier to get.

**"Out of capacity"?** Try another availability domain (if the region has several), a smaller shape (1 OCPU / 6 GB is
enough for the demo), or try again later; capacity comes and goes.

Note the instance's **public IP address** once it's running.

### 3. Open ports 80 and 443

Two firewalls, both needed:

1. **Oracle's network:** Networking → Virtual cloud networks → your VCN → the public subnet → its security list →
   **Add ingress rules**: source `0.0.0.0/0`, IP protocol TCP, destination port `80`; the same for `443`.
   (Optional: UDP `443` for HTTP/3.)
2. **The instance itself:** Oracle's Ubuntu images come with iptables rules that reject everything except SSH.
   Connect (the user is `ubuntu`) and allow the two ports:

```bash
ssh -i ~/Downloads/ssh-key-*.key ubuntu@<public-ip>      # on Windows: Git Bash, or PowerShell's ssh
sudo iptables -I INPUT -p tcp -m multiport --dports 80,443 -m conntrack --ctstate NEW -j ACCEPT
sudo netfilter-persistent save                            # keeps the rule after a reboot
```

### 4. Docker

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker ubuntu
exit                                                      # log out and in again, so the group applies
```

After logging in again, `docker run --rm hello-world` should work without `sudo`.

## The address: DuckDNS

1. Sign in at [duckdns.org](https://www.duckdns.org) (GitHub or Google) and add a subdomain, e.g. `haubank` →
   `haubank.duckdns.org`.
2. Set its **current ip** to the instance's public IP and press *update ip*.
3. Check from your computer: `nslookup haubank.duckdns.org` shows that IP.

The public IP stays the same as long as the instance exists, so this is a one-time step.

## First start

On the server:

```bash
git clone https://github.com/HauShen/Banking-app.git
cd Banking-app/deploy
cp .env.example .env && chmod 600 .env
nano .env
```

In `.env`: `DOMAIN=haubank.duckdns.org` (yours, without `https://`), `JWT_SECRET=` a value from
`openssl rand -base64 48`, `POSTGRES_PASSWORD=` a value from `openssl rand -base64 24`. Leave the `*_IMAGE` lines
commented out: the server uses the images CI published.

The images must be **public** on GitHub (new GHCR packages start private): on github.com → your profile → Packages →
each of `banking-app`, `banking-app-notification-service`, `banking-app-frontend` → Package settings → Change
visibility → Public.

```bash
docker compose pull
docker compose up -d
docker compose logs -f caddy app      # Caddy: "certificate obtained successfully"; app: "Started Application"
```

Open **https://haubank.duckdns.org**: the login page with the demo logins. Then:

- `free -m` and `docker stats --no-stream`: total use well above 20 % of the memory (see "Why 6 GB").
- The two-minute tour from the root README (bell, LARGE_TRANSFER alert).
- Swagger: **https://haubank.duckdns.org/swagger-ui/index.html**.

## Updating

After a merge to `master`, CI publishes new images (`latest`). On the server:

```bash
cd ~/Banking-app && git pull          # only needed when files in deploy/ changed
cd deploy
docker compose pull
docker compose up -d                  # recreates only the containers whose image changed
docker image prune -f                 # removes the old images
```

The demo data needs no backup: it's recreated every night anyway.

## When something doesn't work

| Symptom | Look at |
|---|---|
| The browser can't connect at all | Ports 80/443: the security list **and** the iptables rule (step 3). `sudo iptables -L INPUT -n --line-numbers` |
| Certificate error / Caddy logs "challenge failed" | DuckDNS must point at this server (`nslookup`) and port 80 must be open: Let's Encrypt checks over port 80 |
| `502` from Caddy | The app is still starting (about a minute after `up`): `docker compose logs app` |
| A container keeps restarting | `docker compose ps`, then `docker compose logs <service>`; a missing `.env` value is named in the error |
| `denied` when pulling images | The GHCR packages are still private (see "First start") |
| The demo looks wrong after a visitors' day | It resets at 04:00. To start over at once: `docker compose down -v && docker compose up -d` (deletes all data; the demo is seeded again) |

Too many Let's Encrypt attempts in a short time get rate-limited: fix the cause (usually DNS or port 80) before
restarting Caddy again and again.
