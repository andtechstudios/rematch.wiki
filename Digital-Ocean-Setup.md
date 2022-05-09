# Prerequisites
* Domain name (required for HTTPS traffic with the relay server API)

## VPS Setup
1. Create a new [Digital Ocean droplet with Docker](https://marketplace.digitalocean.com/apps/docker) preinstalled.
2. **Recommended:** Assign a [floating IP](https://docs.digitalocean.com/products/networking/floating-ips/) to the newly created droplet.
3. Visit your domain name registrar (e.g. GoDaddy, Google Domains), and add a new `A` record which resolves to the IP address of the droplet.

## Relay Setup
2. Clone this repository.
3. Obtain a PFX certificate ([instructions](https://mirror-networking.gitbook.io/docs/transports/websockets-transport#setting-up-ssl)).
4. Move `cert.json` and `cert.pfx` to the same directory as `docker-compose.yml`.
5. Start the server with `docker-compose up`.