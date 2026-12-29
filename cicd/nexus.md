# Nexus Repository

[Back to CI/CD](README.md)

Stores what you build, and keeps a copy of what you download.

| Why | Gain |
|---|---|
| Copy of public packages | Builds work when the public registry is down or a package is deleted |
| One way in | You can see, scan and block what enters |
| Private packages | A place for your own libraries and images |
| Speed | Downloads come from your own network |

## Repository types

| Type | Is | Pipelines |
|---|---|---|
| **Hosted** | Your own packages | Publish here |
| **Proxy** | A cached copy of a public registry | |
| **Group** | One address in front of several | Read from here |

```text
        read                          publish
CI  --> maven-public (group)    CI --> maven-releases  (hosted)
          |- maven-releases            maven-snapshots (hosted)
          |- maven-snapshots
          '- maven-central (proxy)
```

| | Release | Snapshot |
|---|---|---|
| Version | `1.4.2` | `1.4.3-SNAPSHOT` |
| Can be replaced | **never** | yes, many times |
| Deployment policy | Disable redeploy | Allow redeploy |
| Use in production | yes | never |

## Connect the clients

| Tool | Read from | Setup |
|---|---|---|
| Maven | `/repository/maven-public/` | [settings.xml](../build-tools/maven.md#use-nexus-settingsxml) |
| npm | `/repository/npm-group/` | [.npmrc](../build-tools/npm.md#registry-and-tokens-npmrc) |
| pip | `/repository/pypi-group/simple` | [PIP_INDEX_URL](../build-tools/python.md#use-nexus) |
| NuGet | `/repository/nuget-group/index.json` | [NuGet.config](../build-tools/dotnet.md#nugetconfig) |

For npm and Docker logins, activate **npm Bearer Token Realm** and **Docker Bearer Token Realm** under Security, Realms.

## Docker

The Docker client needs a host name, not a path. Give the repository its own port (HTTP connector), and put a reverse proxy with TLS in front.

```nginx
server {
  listen 443 ssl;
  server_name docker.example.com;
  ssl_certificate     /etc/nginx/tls/fullchain.pem;
  ssl_certificate_key /etc/nginx/tls/privkey.pem;
  client_max_body_size 0;
  location / {
    proxy_pass http://nexus:8082;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto https;
    proxy_read_timeout 900;
  }
}
```

```bash
printf '%s' "$NEXUS_PASSWORD" | docker login docker.example.com -u ci --password-stdin
docker push docker.example.com/shop-api:1.4.2
```

`client_max_body_size 0` avoids `413 Request Entity Too Large` on big layers.

To get around the Docker Hub limits, add a proxy repository for `https://registry-1.docker.io` with a login, and use it as a mirror.

## Dependency confusion

An attacker publishes a public package with the **same name** as your private one and a higher version. A tool that looks in both places takes the attacker's.

| Protect | How |
|---|---|
| Scope your names | `@acme/utils`, `com.acme:utils` |
| Block your names on the proxy | Routing rule: block `^/@acme/.*` or `^/com/acme/.*` on the public proxy |
| Hosted first in the group | Order matters |
| One address in the client | No `--extra-index-url`, no second registry |

## Access

| Who | Rights |
|---|---|
| Developers | Read the groups |
| CI | Read the groups, write to the hosted repositories it needs. A service account for each team |
| Administrators | Few, with single sign-on |
| Anonymous | Off. At most read, and only on an internal network |

- Change the first `admin` password. The first one is in the file `admin.password` in the data folder.
- Use user tokens where your edition has them. CI passwords come from the CI secret store.

## What the error code means

| Code | Means | Check |
|---|---|---|
| **401** | It does not know who you are | Wrong or missing password, Maven server `<id>`, realm not active |
| **403** | It knows you, and you may not | Role lacks add or edit on that repository |
| **400** | It refuses the content | Release exists already, or a snapshot sent to a release repository |
| **404** | Not there | Wrong path, proxy cannot reach the public registry, a remembered "not found" |
| **405** | Wrong place | You are publishing to a **group** |
| **413** | Too large | `client_max_body_size` in the proxy |
| **502, 503** | Nexus is down or starting | Logs, memory, disk |

```bash
curl -sS -o /dev/null -w '%{http_code}\n' -u "$NEXUS_USER" https://nexus.example.com/repository/maven-releases/
curl -sSf -u "$NEXUS_USER" 'https://nexus.example.com/service/rest/v1/search?repository=maven-releases&name=shop-api' \
  | jq -r '.items[].version'
curl -sS -o /dev/null -w '%{http_code}\n' https://nexus.example.com/service/rest/v1/status/writable
```

`-u USER` without a password asks for it, so it stays out of your shell history.

## Clean up

Two steps. The first alone frees **no** disk space:

1. A **cleanup policy** on the repository marks old items as deleted. For example: snapshots older than 30 days, images not downloaded for 90 days.
2. The task **Admin - Compact blob store** removes them from the disk.

For Docker, also run **Docker - Delete unused manifests and tags** between the two. Preview each policy first. Never delete a release that is still running somewhere, or that you may need for a rollback.

## Runbook: disk full

1. Nexus stops writing, and the database can be damaged. Act before it reaches 100%.

   ```bash
   df -h /nexus-data
   du -xsh /nexus-data/* | sort -h | tail
   ```

2. Make room outside the blobs first: old logs in `/nexus-data/log`, old database backups.
3. Run the cleanup, then the compact task.
4. Still full? Grow the disk.
5. **Never delete files in `blobs/` by hand.** The database still points to them.
6. Set a quota on the blob store, and an alert at 80%.

## Back up and restore

You need **both** parts, from about the same time:

| Part | How |
|---|---|
| Database | PostgreSQL: `pg_dump`. H2: the task "Admin - Backup H2 Database" |
| Blob stores | Copy the folder, or use versioning and replication on the S3 bucket |

Also keep the `etc/` settings and the encryption key. Back up the database **before** the blobs. Then every file the database knows about is in the backup.

Try a restore twice a year, on another machine.

## Run it

- Use PostgreSQL for production. H2 is for small setups. OrientDB is no longer supported, and old servers must migrate before they upgrade.
- Community Edition has limits on the number of components and requests per day. Above them, **new uploads are blocked**. Check the current numbers in the Sonatype documentation, and watch the usage page. A proxy for npm fills up quickly.
- Put the blob store on its own disk, or on S3.

| | Nexus | Artifactory | Amazon ECR |
|---|---|---|---|
| Formats | many | many | images and OCI files |
| Run by | you | you, or as a service | AWS |
| Login on EKS | password or token | password or token | IAM role, no password |

Many teams use Nexus for packages and ECR for images.
