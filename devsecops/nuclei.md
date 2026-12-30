# Nuclei

[Back to DevSecOps](README.md)

Checks running systems for **known** problems, with thousands of templates: a certain CVE, an open admin page, a `.git` folder on the web server. Very fast, few false alarms.

> Only scan what you own, or what you have written permission for. Tell the people on call.

| | Nuclei | [ZAP](zap.md) |
|---|---|---|
| Asks | Do you have this known hole? | What is wrong with **this** app? |
| Good for | Many hosts, a new CVE | One web app in depth |

## Commands

| Command | Use |
|---|---|
| `nuclei -update-templates` | New templates |
| `nuclei -u https://staging.example.com` | One target |
| `nuclei -l hosts.txt -severity critical,high` | Many targets |
| `nuclei -u URL -id CVE-2021-44228` | One CVE |
| `nuclei -u URL -tags exposure,misconfig` | One subject |
| `nuclei -u URL -exclude-tags dos,intrusive,fuzz` | Leave out what may do harm. **Do this in production** |
| `nuclei -l hosts.txt -rate-limit 20 -concurrency 10` | Gentle |
| `nuclei -u URL -jsonl -output result.jsonl` | For other tools |
| `nuclei -u URL -H "Authorization: Bearer $TOKEN"` | With a login |
| `nuclei -validate -t my/` | Check your own template |

Exit code is 0 also when it finds something. In a pipeline, look at the output:

```bash
nuclei -l hosts.txt -severity critical,high -silent -o found.txt
[ ! -s found.txt ] || { cat found.txt; exit 1; }
```

## Your own template

```yaml
id: acme-debug-endpoint

info:
  name: ACME debug page is public
  author: security-team
  severity: high
  tags: acme,exposure

http:
  - method: GET
    path:
      - "{{BaseURL}}/debug/vars"
      - "{{BaseURL}}/actuator/env"
    stop-at-first-match: true
    matchers-condition: and
    matchers:
      - type: status
        status: [200]
      - type: word
        part: body
        words: ["cmdline", "propertySources"]
        condition: or
```

Write one after each incident. It then checks all your systems for ever.

## Every night

1. List of your own hosts from DNS, load balancers and Terraform. **Forgotten systems are the weak ones.**
2. New templates, then a scan with `critical,high`.
3. Compare with yesterday. Send only what is new.

Templates come from the internet and can run code (`code` and `headless` types). Unsigned code templates do not run by default. Leave it like that.

## Other tools for a view from outside

| Tool | Shows |
|---|---|
| `nmap -sV -p- HOST` | Open ports |
| `subfinder -d example.com` | Names that belong to you |
| `testssl.sh HOST` | TLS settings |
| `httpx -l hosts.txt -title -tech-detect` | What answers? |
| `amass` | More names |
