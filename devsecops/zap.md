# ZAP

[Back to DevSecOps](README.md)

Tests the **running** application from the outside, over HTTP. It finds what code scanners cannot: missing headers, unsafe cookies, open error pages, injection that really works.

> Only scan systems you own or have written permission to test. A full scan sends real attacks.

## Three kinds of scan

| Scan | Does | Time | Where | When |
|---|---|---|---|---|
| **Baseline** | Crawls the site and looks. No attacks | minutes | Staging. Safe for production | After every deploy |
| **Full** | Crawls, then attacks | hours | Test only. **Never production** | At night or weekly |
| **API** | Reads the OpenAPI file, then attacks each endpoint | in between | Test only | At night |

A full scan submits forms, creates records and may delete data. Use an environment you can reset.

## Commands

```bash
mkdir -p zap && chmod 777 zap      # the container user must be able to write reports here

# Baseline
docker run --rm -v "$PWD/zap:/zap/wrk:rw" ghcr.io/zaproxy/zaproxy:stable \
  zap-baseline.py -t https://staging.example.com -r report.html -J report.json

# Full
docker run --rm -v "$PWD/zap:/zap/wrk:rw" ghcr.io/zaproxy/zaproxy:stable \
  zap-full-scan.py -t https://test.example.com -r full.html

# API
docker run --rm -v "$PWD/zap:/zap/wrk:rw" ghcr.io/zaproxy/zaproxy:stable \
  zap-api-scan.py -t https://test.example.com/openapi.json -f openapi -r api.html
```

| Flag | Does |
|---|---|
| `-m 5` | Crawl for 5 minutes |
| `-j` | Also use the browser crawler, for JavaScript apps |
| `-c rules.tsv` | Your rules file |
| `-g rules.tsv` | Create a rules file with the defaults |
| `-I` | Warnings do not fail the job |
| `-r`, `-J`, `-w` | Report as HTML, JSON, Markdown |
| `-z "..."` | Extra ZAP options |

| Exit code | Means |
|---|---|
| 0 | No problems |
| 1 | At least one FAIL |
| 2 | Warnings, no FAIL |
| 3 | ZAP itself failed, for example the site was not reachable |

By default everything is a **warning**. To block on something, set it to `FAIL` in the rules file.

## Rules file

Columns are separated by **tabs**:

```text
10038	FAIL	(Content Security Policy header not set)
10035	FAIL	(Strict-Transport-Security header not set)
10010	FAIL	(Cookie without HttpOnly flag)
10096	IGNORE	(Timestamp disclosure, build number only, SEC-160)
```

## In a pipeline

Run it after the deploy to staging, when the health check passes:

```yaml
zap-baseline:
  needs: deploy-staging
  runs-on: ubuntu-24.04
  permissions:
    contents: read
  steps:
    - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      with:
        persist-credentials: false
    - run: |
        mkdir -p zap && cp .zap/rules.tsv zap/ && chmod -R 777 zap
        docker run --rm -v "$PWD/zap:/zap/wrk:rw" ghcr.io/zaproxy/zaproxy:stable \
          zap-baseline.py -t https://staging.example.com -c rules.tsv -r report.html -I
    - uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
      if: always()
      with:
        name: zap-report
        path: zap/report.html
```

`-I` keeps warnings from failing the job. A rule set to `FAIL` still does.

## Behind a login

Without a login ZAP sees only the login page, and the report looks clean.

| Way | When |
|---|---|
| Send a token with every request | APIs. The simplest |
| Automation Framework file with a login script | Web apps with a form |
| A browser-based login in ZAP | Single sign-on |

```bash
docker run --rm -v "$PWD/zap:/zap/wrk:rw" -e ZAP_AUTH_HEADER_VALUE="Bearer $TOKEN" \
  ghcr.io/zaproxy/zaproxy:stable zap-api-scan.py -t https://test.example.com/openapi.json -f openapi
```

Use a test account with normal user rights. Then **check the coverage**: does the report list pages that need a login?

## Common findings and fixes

| Finding | Fix |
|---|---|
| Content-Security-Policy missing | Start with `Content-Security-Policy-Report-Only`, then enforce |
| HSTS missing | `Strict-Transport-Security: max-age=31536000; includeSubDomains` |
| X-Content-Type-Options missing | `X-Content-Type-Options: nosniff` |
| Can be put in a frame | `Content-Security-Policy: frame-ancestors 'none'` |
| Cookie flags | `Secure; HttpOnly; SameSite=Lax` |
| Server version shown | `server_tokens off;` in Nginx |
| Error page shows a stack trace | Turn off debug mode |
| Open CORS (`*`) | List the allowed origins |
| SQL injection, XSS | Fix it in the code: parameters and escaping. A firewall rule only buys time |

Set the headers once, at the Ingress or reverse proxy.

Check them by hand:

```bash
curl -sI https://staging.example.com | grep -iE 'strict-transport|content-security|x-content-type|set-cookie|server'
```

## Common mistakes

| Mistake | Result |
|---|---|
| Full scan on production | Junk data, load, real damage |
| No login | Only the public pages are tested |
| A WAF blocks the scanner | A clean report that means nothing. Allow the scanner's address on staging |
| Blocking every pull request with a full scan | Hours of waiting. Use baseline there |
| Nobody reads the nightly report | Create a ticket for each new high finding |
