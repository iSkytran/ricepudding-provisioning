# Ricepudding Provisioning

Run one router per Docker host. Traefik watches Docker for opted-in apps and serves each one at `https://<app>.<DEV_DOMAIN>`. Starting or stopping an app updates its route without restarting the router.

Docker publishes Traefik directly on TCP 443 at the host's existing Tailscale IPv4 address. Use the VM's existing firewall policy or the included host rule to restrict remote ingress to Tailscale. Traefik gets and renews a Let's Encrypt wildcard certificate using your domain's DNS API and stores it in a Docker volume. [Docker port publishing](https://docs.docker.com/engine/network/port-publishing/) · [Let's Encrypt DNS validation](https://letsencrypt.org/docs/challenge-types/#dns-01-challenge)

## Start the router

Use the same Docker Engine for the router and your apps. You need an active `tailscale0` interface, the Docker Compose plugin, and a domain with an API-capable DNS provider. Run the following commands from this directory.

```sh
test -e .env || install -m 600 .env.example .env
install -d -m 700 secrets
tailscale ip -4
```

Set `TAILSCALE_IP` to the address printed by `tailscale ip -4`. Set `DEV_DOMAIN` to a dedicated subdomain you control, such as `dev.yourdomain.com`, and set `ACME_EMAIL` in `.env`. The wildcard covers one label below `DEV_DOMAIN`. If using rootless Docker, set `DOCKER_SOCKET` to the path printed by `docker context inspect --format '{{.Endpoints.docker.Host}}'`, with the `unix://` prefix removed.

For Cloudflare, create a token with **Zone / DNS / Edit** and **Zone / Zone / Read** scoped to your domain's zone. Create `secrets/cloudflare-token` with mode `600` and save the token there. The `CF_DNS_API_TOKEN_FILE` setting in `.env` tells Traefik where to read it. For another DNS provider, set `ACME_DNS_PROVIDER` to its provider code and put that provider's variables in `.env`. Use `_FILE` variables referencing files under `/run/dns-secrets` where supported. Compose mounts the local `secrets/` directory there. [Supported DNS providers](https://go-acme.github.io/lego/dns/)

If you used the previous setup, move your DNS provider settings from `.dns.env` into `.env`.

On rootless Docker hosts that restrict ports below 1024, grant RootlessKit permission to bind TCP 443. Restarting the daemon interrupts its running containers. [Docker rootless port requirements](https://docs.docker.com/engine/security/rootless/tips/#exposing-privileged-ports)

```sh
sudo setcap cap_net_bind_service=ep "$(command -v rootlesskit)"
systemctl --user restart docker
```

### Check the VM firewall

Skip `firewall.nft` if the existing firewall already blocks direct inbound TCP 443 to the published Tailscale address on every non-Tailscale path, including traffic from the LAN or from neighboring VMs. Tailnet clients reach the service inside the Tailscale tunnel, so you can keep inbound TCP 443 closed on the VM's regular network. [Tailscale firewall ports](https://tailscale.com/docs/reference/faq/firewall-ports)

If the current policy leaves another ingress path open, apply the included rule on the Docker host before starting the router. It loads or refreshes the `inet dev_router` table and drops incoming TCP 443 traffic destined for the Tailscale IP if it arrived on an interface other than `tailscale0`. [nftables prerouting hook](https://wiki.nftables.org/wiki-nftables/index.php/Configuring_chains#Base_chain_hooks)

```sh
sudo nft -D "dev_router_ip=$(tailscale ip -4)" -f firewall.nft
sudo nft list chain inet dev_router prerouting
```

If you use the included rule, persist it through your host's firewall configuration so it loads before Docker on reboot. If you include `firewall.nft` from a ruleset file, define `dev_router_ip` to the same Tailscale IP before the include.

### Start Compose

With the firewall policy in place, create the shared network once and start the router.

```sh
docker network create --internal dev-router
docker compose up -d
```

Add a wildcard `A` record such as `*.dev.yourdomain.com` pointing to that `100.x.y.z` address. For public DNS, use a **DNS-only** record so clients connect to the tailnet IP directly. If you want private DNS names or your resolver filters the address, configure a split DNS zone for `DEV_DOMAIN` and put the record on its private resolver. Let's Encrypt still validates the challenge TXT record through your public authoritative DNS provider. [Tailscale split DNS](https://tailscale.com/docs/reference/dns-in-tailscale)

Allow the intended users or devices to reach this Tailscale node on `tcp:443` in your tailnet policy. The single listener serves every enrolled app to clients allowed by that policy. Use app authentication when individual apps need different access rules.

## Enroll an app

Add these settings to the app's own Compose file. A unique, lowercase `dev-router.name` opts the app in and becomes its subdomain. The app should listen on `0.0.0.0` inside its container. Omit host `ports` for apps that should be reachable exclusively through the router.

```yaml
services:
  app:
    # Keep the project's existing image or build configuration.
    networks:
      - default
      - dev-router
    labels:
      dev-router.name: myapp

networks:
  dev-router:
    external: true
```

If the image declares one port with `EXPOSE`, Traefik uses it automatically. For images without exposed ports, add `expose: ["3000"]` to the service using its internal HTTP port. If an image declares several ports and the lowest is the wrong one, set `traefik.http.services.myapp.loadbalancer.server.port: "3000"` under `labels` to select the HTTP port. [Traefik port detection](https://doc.traefik.io/traefik/reference/install-configuration/providers/docker/#port-detection)

Keep the app's existing project networks for database connections and outbound traffic. The shared `dev-router` network lets enrolled containers reach one another's listening ports. Connect only trusted app frontends to it and keep data services on their project networks.

Recreate the app with `docker compose up -d`. The first eligible app route triggers certificate issuance. You can check progress with `docker compose logs traefik`.

## Try Dosebook

Dosebook includes a Compose override in its own repository. It enrolls the app on `https://dosebook.<DEV_DOMAIN>`, removes its host port mapping, and uses the same data volume as standalone mode.

```sh
docker compose -f ../dosebook/compose.yaml -f ../dosebook/compose.tailnet.yaml up -d --build
```

From a device on your tailnet, verify DNS, trusted HTTPS, and routing together. Substitute your configured domain in the URL.

```sh
curl --fail --show-error https://dosebook.dev.example.com/api/health
```

If DNS is pending, add `--resolve dosebook.dev.example.com:443:100.x.y.z` using the node's tailnet IP. From a device outside the tailnet, the same request should fail to connect. If routing returns `502`, check that the app joined `dev-router` and that its configured port is the one listening inside the container.
