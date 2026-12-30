# Traefik as the front door

[Back to Swarm](README.md)

One reverse proxy takes all requests on 80 and 443, does TLS, and sends them to the services. It finds new services by itself, from their labels.

```text
Internet -> DNS or load balancer -> Traefik on each edge node (host mode) -> services by overlay network
                                       |
                                       +-> socket proxy on a manager (read only) -> Docker
```

## Prepare

```bash
docker node update --label-add edge=true NODE           # on two or three nodes with a public address
docker network create -d overlay --opt encrypted edge   # shared by Traefik and all public services
docker secret create tls_crt_v1 fullchain.pem
docker secret create tls_key_v1 privkey.pem
```

## The stack

`traefik.yml`:

```yaml
services:
  socket-proxy:
    image: tecnativa/docker-socket-proxy:v0.4.2
    environment:
      SERVICES: 1
      TASKS: 1
      NETWORKS: 1
      NODES: 1
      POST: 0
      DISABLE_IPV6: 1
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    networks: [socket]
    deploy:
      placement:
        constraints: [node.role == manager]
      resources:
        limits: { cpus: "0.25", memory: 64M, pids: 100 }

  traefik:
    image: traefik:v3.8.3
    command:
      - --providers.swarm.endpoint=tcp://socket-proxy:2375
      - --providers.swarm.exposedbydefault=false
      - --providers.swarm.network=edge
      - --providers.file.filename=/etc/traefik/dynamic.yml
      - --entrypoints.web.address=:80
      - --entrypoints.web.http.redirections.entrypoint.to=websecure
      - --entrypoints.websecure.address=:443
      - --entrypoints.websecure.http.tls=true
      - --entrypoints.websecure.http.middlewares=secure@file
      - --entrypoints.ping.address=:8082
      - --ping.entrypoint=ping
      - --accesslog=true
      - --global.checknewversion=false
    ports:
      - { target: 80, published: 80, mode: host }
      - { target: 443, published: 443, mode: host }
    read_only: true
    cap_drop: [ALL]
    cap_add: [NET_BIND_SERVICE]
    networks: [socket, edge]
    configs:
      - source: dynamic
        target: /etc/traefik/dynamic.yml
    secrets:
      - { source: tls_crt, target: tls.crt }
      - { source: tls_key, target: tls.key }
    healthcheck:
      test: ["CMD", "traefik", "healthcheck", "--ping", "--ping.entrypoint=ping", "--entrypoints.ping.address=:8082"]
      interval: 10s
      retries: 3
      start_period: 10s
    deploy:
      mode: global
      placement:
        constraints: [node.labels.edge == true]
      update_config:
        order: stop-first
        parallelism: 1
        delay: 15s
        failure_action: rollback
      resources:
        limits: { cpus: "1.00", memory: 256M, pids: 200 }

networks:
  socket:
    driver: overlay
    internal: true
    driver_opts:
      encrypted: ""
  edge:
    external: true

configs:
  dynamic:
    file: ./dynamic.yml
    name: traefik_dynamic_${DYNAMIC_VERSION:?not set}

secrets:
  tls_crt:
    external: true
    name: tls_crt_v1
  tls_key:
    external: true
    name: tls_key_v1
```

`dynamic.yml`:

```yaml
tls:
  options:
    default:
      minVersion: VersionTLS12
      sniStrict: false
  certificates:
    - certFile: /run/secrets/tls.crt
      keyFile: /run/secrets/tls.key
http:
  middlewares:
    secure:
      chain:
        middlewares: [headers, limit]
    headers:
      headers:
        stsSeconds: 31536000
        contentTypeNosniff: true
        frameDeny: true
    limit:
      rateLimit:
        average: 100
        burst: 200
```

```bash
DYNAMIC_VERSION=$(sha256sum dynamic.yml | cut -c1-12)
export DYNAMIC_VERSION
docker stack deploy -c traefik.yml --prune --detach=false edge
```

| Choice | Why |
|---|---|
| `mode: host` | Traefik sees the **real address** of the visitor. Needed for the rate limit and for logs |
| `stop-first` | The old one must free the port first. So have two edge nodes, or there is a short gap |
| Socket proxy | Traefik faces the internet. With the real socket, a hole in it would give away the whole Swarm |
| `socket` is `internal` | Only Traefik can reach the socket proxy. Never put other services there: it still shows the variables of all services |
| Middlewares on the entry point | Each service gets them. Nobody can forget them |

## Publish a service

```yaml
services:
  api:
    image: traefik/whoami:v1.11
    networks: [edge]
    deploy:
      replicas: 3
      labels:
        traefik.enable: "true"
        traefik.http.routers.shop-api.rule: Host(`shop.example.com`) && PathPrefix(`/api`)
        traefik.http.routers.shop-api.entrypoints: websecure
        traefik.http.services.shop-api.loadbalancer.server.port: "80"
        traefik.http.services.shop-api.loadbalancer.healthcheck.path: /health
networks:
  edge:
    external: true
```

- No `ports:`. Only Traefik is open.
- Labels go under **`deploy`**.
- The port is a must, because Swarm does not tell it.
- Names of routers must be different in the whole Swarm.
- Traefik sends to the **tasks** directly, not to the virtual address. So long connections are spread well, and sticky sessions work: `...loadbalancer.sticky.cookie.name: srv`.

## Try it

```bash
curl -sk --resolve shop.example.com:443:NODE_IP https://shop.example.com/api
curl -sI http://NODE_IP/ -H 'Host: shop.example.com'            # 301 or 308 to https
docker service logs --tail 50 edge_traefik
```

## Certificates

| Way | When |
|---|---|
| Certificate as a secret, as above | Several edge nodes. Something else renews it, and makes a new secret |
| Let's Encrypt in Traefik | **One** edge node only. The free version does not share the certificates between several, so each one asks for its own, and you run into limits |
| TLS at the load balancer in front | Cloud. Then Traefik must trust its address: `--entrypoints.websecure.forwardedheaders.trustedips=10.0.0.0/8` |

For Let's Encrypt add to `command`, and give it a volume on `/acme`:

```text
--certificatesresolvers.le.acme.email=ops@example.com
--certificatesresolvers.le.acme.storage=/acme/acme.json
--certificatesresolvers.le.acme.httpchallenge.entrypoint=web
--entrypoints.websecure.http.tls.certresolver=le
```

## Problems

| Problem | Look at |
|---|---|
| `404 page not found` | No router fits. Labels under `deploy`? `traefik.enable`? Host name right? |
| `502 Bad Gateway` | Wrong port in the label, or the app listens on `127.0.0.1` |
| `504 Gateway Timeout` | Service is not in the network `edge`, or the ports between the nodes are closed |
| `503`, `no available server` | All tasks fail the health check |
| Traefik finds nothing at all | Socket proxy: `docker service logs edge_socket-proxy`. `403` means that a permission is missing. `Address family not supported` means that the host has no IPv6: `DISABLE_IPV6: 1` |
| Visitors all have the address `10.0.0.x` | Port mode is `ingress`, not `host` |
| Browser shows `TRAEFIK DEFAULT CERT` | The certificate does not fit the host name |

Never open the dashboard (`--api.insecure`) to the internet.
