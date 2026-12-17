# Going live: your capstone on a public HTTPS address, free

In week 9 (CP2, task 8) you put your capstone on the internet for an hour or two. It costs nothing: **no payment card, no account and no server**. Your laptop runs the production Compose stack, and a Cloudflare **quick tunnel** gives it a public `https://` address. Then you estimate what a small server would cost, take everything down, and prove that the address no longer answers.

| Part | What you do | Where |
|---|---|---|
| 1 | Start the production stack: only `web` has a port | Git Bash |
| 2 | Install `cloudflared` and open the tunnel | Git Bash, two windows |
| 3 | The checks: DNS, HTTPS and your phone | Git Bash and your phone |
| 4 | The cost estimate: `capstone/deploy/COST.md` | A public price page |
| 5 | The commands and the request's path: `capstone/deploy/DEPLOY.md` | Your task folder |
| 6 | Take it down, and prove it | Git Bash |

Before you start, your capstone runs on your laptop with `docker compose up -d --build` (CP2 task 5): `compose.yml` with `db`, `api` and `web`, and `web/Caddyfile` copied from [`Caddyfile.example`](Caddyfile.example).

**Want to try a real server too?** [`AWS-OPTIONAL.md`](AWS-OPTIONAL.md) is an optional extra. AWS may ask for a payment card, and you never need it to pass.

**Facts checked on 17 December 2026** in Cloudflare's documentation ([Quick Tunnels](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/)): a quick tunnel needs no Cloudflare account and no domain name. It is for testing only: Cloudflare gives no promise that it stays up, it allows 200 requests at the same time, and the address is new every time you start it.

## The `db` service for compose.yml

CP2 task 5 runs MongoDB inside your capstone's own Compose stack, as the service `db`. It is the same one-node replica set as the cloud lab (transactions need one), with one difference: inside Compose, the set's only member is called **`db:27017`**, the name the `api` container uses to reach it.

```yaml
services:
  db:
    image: mongo:8.0
    command: ["--replSet", "rs0", "--bind_ip_all"]
    volumes:
      - db-data:/data/db
    # The health check also starts the replica set the first time, as the cloud lab's does.
    healthcheck:
      test: ["CMD", "mongosh", "--quiet", "--eval", "try { rs.status() } catch (e) { rs.initiate({ _id: 'rs0', members: [{ _id: 0, host: 'db:27017' }] }) }; quit(db.hello().isWritablePrimary ? 0 : 1)"]
      interval: 5s
      timeout: 10s
      retries: 20
      start_period: 20s

  api:
    environment:
      MONGODB_URI: mongodb://db:27017/capstone?replicaSet=rs0
    depends_on:
      db:
        condition: service_healthy

volumes:
  db-data:
```

- `rs.status()` fails until the set exists; then `rs.initiate()` makes it with the member `db:27017`. The check passes once `db` is the primary, so `docker compose ps` shows `db` as `(healthy)` about 15 seconds after the first start, and the `api` waits for that before it starts.
- `db` publishes **no port**. Only the `api` container reaches it, on Compose's private network. To look inside, use `docker compose exec db mongosh capstone`.
- The `api`'s `MONGODB_URI` names `db`, never `localhost`: inside the `api` container, `localhost` is the `api` container itself.
- The image includes `mongosh`, which the health check runs. This recipe was run on 24 November 2026 with `mongo:8.0.38`, a Node 26 API image and Caddy: `db` healthy in about 15 seconds, a transaction from the API worked, and `/api/health` answered through Caddy.

### Why MongoDB has no password

A database without a password is safe here only because nothing outside the Compose network can reach it: `db` publishes no port, and `compose.prod.yml` removes any port it might have (`ports: !reset []`). The tunnel reaches only `web`. On an optional AWS server, the security group opens only 22, 80 and 443 too. Never publish 27017 to the internet.
Turning on MongoDB's users and passwords for a replica set also needs a shared key file for the members (`--keyFile`). That is a good next step after the course, not part of it.

## How it works

```text
phone -> DNS -> Cloudflare (HTTPS) -> tunnel -> web (Caddy) on 127.0.0.1:8080 -> api:3000 -> db
```

- **DNS** turns the name `<words>.trycloudflare.com` into an address. It is Cloudflare's address, not your laptop's.
- **Cloudflare** answers the HTTPS request. It holds the certificate for the name, so you do not need one.
- **The tunnel** is a connection that `cloudflared`, a small program on your laptop, opens **out** to Cloudflare. Cloudflare sends each request back through it. No port on your laptop or your router is open to the internet.
- **Caddy**, in the `web` container, serves your built app and sends `/api/*` to `api:3000`, without the `/api` part. Then your Express API asks MongoDB at `db:27017`.

On a real server there is no tunnel: DNS gives the server's own address, port 443 is open, and Caddy gets a certificate from Let's Encrypt by itself. You met both ways in CP2 task 2.

## Part 1: the production stack

In your task folder (the one that holds `capstone/`):

```bash
cp ~/mern-ess-kit/deploy/compose.prod.example.yml capstone/compose.prod.yml
cd capstone
docker compose down
docker compose -f compose.yml -f compose.prod.yml up -d --build
docker compose -f compose.yml -f compose.prod.yml ps
```

`compose.prod.yml` is an **override**: Compose reads `compose.yml` first and puts these settings on top. Read its comments. It removes the ports of `db` and `api`, and publishes `web` only on `127.0.0.1:8080`, which only your own laptop can open.

Paste `ps` under `## Production` in `evidence.md`. It must show:

- `db` as `(healthy)`;
- `127.0.0.1:8080->80/tcp` on `web`;
- no `->` on `db` and `api`: their ports are not published.

`docker compose down` keeps your data. If the database is empty, load the seed data again: If your seed script has another name, run that file instead.

```bash
docker compose -f compose.yml -f compose.prod.yml exec -T api node seed/seed.ts
```

Check it on your laptop: `curl http://localhost:8080/api/health` answers.

**Use made-up data only.** While the tunnel runs, anyone who has the address can open your app.

## Part 2: the tunnel

Install `cloudflared`, Cloudflare's tunnel program:

```bash
winget install --id Cloudflare.cloudflared
```

Close the terminal, open a new one, and paste the output of this under `## Tunnel`:

```bash
cloudflared --version
```

Now open the tunnel, and **leave this window open**:

```bash
cloudflared tunnel --url http://localhost:8080
```

After a few seconds it prints a box with your address, such as `https://four-random-words-here.trycloudflare.com`. Copy the address under `## Tunnel`. Use a second terminal for everything else.

**Windows blocks the install?** Run the same program in a container instead. It prints the same box:

```bash
docker run --rm cloudflare/cloudflared:latest tunnel --no-autoupdate --url http://host.docker.internal:8080
```

## Part 3: the checks

Put your own words in place of `<words>`. Paste the first output under `## DNS`:

```bash
nslookup <words>.trycloudflare.com
```

It can take one or two minutes before a new name is found. Write one sentence: why are these Cloudflare's addresses, and not your laptop's?

Paste these under `## HTTPS`:

```bash
curl -I http://<words>.trycloudflare.com
curl -I https://<words>.trycloudflare.com
curl https://<words>.trycloudflare.com/api/health
```

- `http://` answers `301 Moved Permanently`: Cloudflare sends plain HTTP to HTTPS.
- `https://` answers `200`: your web app, over HTTPS.
- `/api/health` gives your API's answer, through Cloudflare, the tunnel and Caddy.

Want to see the certificate? Run `echo | openssl s_client -connect <words>.trycloudflare.com:443 -servername <words>.trycloudflare.com 2>/dev/null | openssl x509 -noout -subject -issuer -enddate`.

**On your phone:** switch Wi-Fi off, so the phone uses mobile data, and open the address. Do your main flow. Then try to break the hard rule, for example with the laptop and the phone at the same time. Under `## From my phone`, write what you saw and the time.

## Part 4: the cost estimate

You buy nothing. You work out what the same app **would** cost on a small server.

A server has three prices: the machine, its public IPv4 address, and its disk. Use any cloud's public price page that needs no sign-in. On AWS these are https://aws.amazon.com/ec2/pricing/on-demand/ (choose the region Mumbai, then find `t3.small`), https://aws.amazon.com/vpc/pricing/ (public IPv4 address) and https://aws.amazon.com/ebs/pricing/ (a `gp3` disk).

This is an example, with AWS prices for Mumbai read on 24 November 2026. Prices change: read the page yourself and write your own date.

| Item | Price | Per hour |
|---|---|---|
| `t3.small`, 2 GiB of memory | $0.0224 an hour | $0.0224 |
| Public IPv4 address | $0.005 an hour | $0.0050 |
| Disk, 20 GB | $0.0912 for a GB for a month: 20 × 0.0912 ÷ 730 | $0.0025 |
| **Total** | | **$0.0299** |

Write `capstone/deploy/COST.md`:

```markdown
# Cost estimate: my capstone on a small server

This is an estimate. I bought nothing.
Prices read on <date> from <link to the price page>, region <region>.

| Item | Price per hour |
|---|---|
| Server, <type> | |
| Public IPv4 address | |
| Disk, 20 GB | |
| **Total per hour** | |

- 1 hour: 1 x <total> = 
- 24 hours: 24 x <total> = 
- 30 days: 720 x <total> = 

If I forgot the server for a month, it would cost <sum>. A budget alarm would send an email, but it would not stop the server.
```

With the example prices, a day costs about $0.72 and 30 days about $21.53. An idle server costs the same as a busy one: you pay for the hours, not for the visitors.

## Part 5: the deploy notes

`capstone/deploy/DEPLOY.md` lets somebody else repeat your deploy. Write:

1. Every command, in order, from Part 1 to Part 6, with one line on what each does.
2. The names of the settings in `.env`, never their values.
3. The path of one request from a phone to the database and back: every hop in "How it works", in your own words.

## Part 6: take it down, and prove it

1. In the tunnel's window, press Ctrl+C.
2. In `capstone/`, run `docker compose -f compose.yml -f compose.prod.yml down`.
3. Check the address again, and paste the output under `## Teardown` with the time:

```bash
curl -I https://<words>.trycloudflare.com
```

It shows `530` (or no answer at all). The name may still be found in DNS: Cloudflare answers, but there is no tunnel behind it any more. So the proof is the `530`, not `nslookup`.

The address is gone for good. A new tunnel gets a new one. For your README and your portfolio, use your demo video, not this address.

## Secrets: what never goes into Git

Your `.env` file, and any password, token or key. The `trycloudflare.com` address is not a secret, and it stops working anyway.

## If something goes wrong

| What you see | What to do |
|---|---|
| `nslookup` says `Non-existent domain` | The name is new. Wait one or two minutes and try again. |
| `cloudflared: command not found` | Open a new terminal. Still there? Use the container command in Part 2. |
| `cloudflared` prints `failed to dial` again and again | The network blocks outgoing port 7844. Try `cloudflared tunnel --protocol http2 --url http://localhost:8080`, or use your phone's hotspot. |
| The public page shows `502` | The tunnel works, but nothing answers on port 8080. Check `ps` and `curl http://localhost:8080/api/health`. |
| `502` only on `/api/...` | The API is not running. Read `docker compose -f compose.yml -f compose.prod.yml logs api --tail 30`. |
| `530` while you still need the address | The tunnel stopped. Start it again; you get a **new** address, so do the checks again. |
| `port is already allocated` for 8080 | Another stack uses the port. Run `docker compose down` in its folder. |
| The page loads but every API call fails | The web app was built without `/api`. `web/.env.production` must hold `VITE_API_URL=/api`. Fix it, then run `up -d --build` again. |
| The `api` log says `ERR_MODULE_NOT_FOUND` | A relative import has no file ending. Node's type stripping needs the full name: `import { connect } from './db.ts'`, not `'./db'`. Fix it, then `up -d --build` again. |
| The `api` log says `MongoServerSelectionError` or `ECONNREFUSED 127.0.0.1:27017` | `MONGODB_URI` says `localhost`. Inside Compose it must say `db`: `mongodb://db:27017/capstone?replicaSet=rs0`. |
| `db` stays `(health: starting)` or `unhealthy` | Read `docker compose -f compose.yml -f compose.prod.yml logs db --tail 30`. Check the health check names `db:27017` and `command` has `--replSet rs0`. A set made earlier with another member name stays in the `db-data` volume: run `down -v` and `up` again (this deletes the data, so seed again). |
| The `api` log says `Transaction numbers are only allowed on a replica set member` | `MONGODB_URI` has no `replicaSet=rs0`, or `db` runs without `--replSet rs0`. |
| A page gives 404 after a reload | Check the `try_files {path} /index.html` line in `web/Caddyfile`. |
