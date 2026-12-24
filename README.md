<h1 align="center">Ali AlMousa</h1>

<p align="center">
  <b>Security researcher.</b><br>
  I find vulnerabilities in the software other software is built on,<br>
  and report them to the people who can fix them.
</p>

<p align="center">
  <a href="mailto:contact@alialmousa.sa">contact@alialmousa.sa</a>
</p>

---

### Confirmed vulnerabilities

**Nineteen vulnerabilities confirmed by the vendors and maintainers who own the code**, among them
the Salt Project, Docker, Node.js and IBM.

<p>
  <b>5</b> Critical, none requiring authentication &nbsp;·&nbsp;
  <b>6</b> High &nbsp;·&nbsp;
  <b>5</b> CVEs &nbsp;·&nbsp;
  <b>Finder</b> credit on <b>14</b> advisories, <b>Reporter</b> credit on <b>4</b>
</p>

| # | Vendor | What it was | Severity | Advisory | CVE |
|:-:|---|---|---|---|---|
| 1 | [LMCache](https://github.com/LMCache/LMCache) | Unauthenticated remote code execution: a proxy that reaches any local UNIX socket | **Critical 9.8** | [GHSA-hhqh-8jpj-27rf](https://github.com/LMCache/LMCache/security/advisories/GHSA-hhqh-8jpj-27rf#:~:text=AliAAlMousa) |  |
| 2 | [Paste](https://github.com/pasteorg/paste) | Unauthenticated remote code execution: the session cookie chooses a file to unpickle | **Critical 9.8** | [GHSA-vf89-fq68-57cx](https://github.com/pasteorg/paste/security/advisories/GHSA-vf89-fq68-57cx#:~:text=AliAAlMousa) |  |
| 3 | [mcp-server-aws-sso](https://github.com/aashari/mcp-server-aws-sso) | The HTTP transport listens on every interface and asks for no authentication, so anyone who can reach the port uses its tools with the operator's AWS SSO session | **Critical 9.8** | [GHSA-368f-93mw-fv5q](https://github.com/aashari/mcp-server-aws-sso/security/advisories/GHSA-368f-93mw-fv5q#:~:text=AliAAlMousa) |  |
| 4 | [mcp-server-atlassian-confluence](https://github.com/aashari/mcp-server-atlassian-confluence) | The HTTP transport listens on every interface and asks for no authentication, so anyone who can reach the port reads, creates, changes and deletes Confluence data with the operator's API token | **Critical 9.8** | [GHSA-2px3-q85f-44hc](https://github.com/aashari/mcp-server-atlassian-confluence/security/advisories/GHSA-2px3-q85f-44hc#:~:text=AliAAlMousa) |  |
| 5 | [mcp-server-atlassian-jira](https://github.com/aashari/mcp-server-atlassian-jira) | The HTTP transport listens on every interface and asks for no authentication, so anyone who can reach the port reads, creates, changes and deletes Jira data with the operator's API token | **Critical 9.8** | [GHSA-453g-9xgr-xr8v](https://github.com/aashari/mcp-server-atlassian-jira/security/advisories/GHSA-453g-9xgr-xr8v#:~:text=AliAAlMousa) |  |
| 6 | [Salt Project](https://saltproject.io/blog/advisory-3006-31-3007-18-3008-6/) | Zip Slip: symlink entries in a ZIP archive escape the extraction directory in `archive.unzip` | **High 8.8** | [Salt advisory, 2026-DEC-01](https://saltproject.io/blog/advisory-3006-31-3007-18-3008-6/#cve-2026-41866) | [CVE-2026-41866](https://www.cve.org/CVERecord?id=CVE-2026-41866) |
| 7 | [mcp-server-aws-sso](https://github.com/aashari/mcp-server-aws-sso) | The `aws_sso_exec_command` tool passes its command text to a shell, so whoever controls that text runs any program as the user running the server | **High 8.8** | [GHSA-ccmr-m92g-rjj7](https://github.com/aashari/mcp-server-aws-sso/security/advisories/GHSA-ccmr-m92g-rjj7#:~:text=AliAAlMousa) |  |
| 8 | [Mercury](https://github.com/mljar/mercury) | Unauthenticated disclosure of notebook source and saved outputs on protected servers | **High 7.5** | [GHSA-w823-3v59-v22p](https://github.com/mljar/mercury/security/advisories/GHSA-w823-3v59-v22p#:~:text=AliAAlMousa) |  |
| 9 | [koa-static-resolver](https://github.com/cenfun/koa-static-resolver) | File disclosure outside the served directory | **High** | [GHSA-2g9m-gh52-f39v](https://github.com/cenfun/koa-static-resolver/security/advisories/GHSA-2g9m-gh52-f39v#:~:text=AliAAlMousa) |  |
| 10 | [BuildKit](https://github.com/moby/buildkit) (Docker) | Build client can write outside the state directory via a symlink at a predictable temp name | **High 7.3** | [GHSA-43mw-2ggh-m759](https://github.com/moby/buildkit/security/advisories/GHSA-43mw-2ggh-m759#:~:text=AliAAlMousa) | [CVE-2026-147367](https://www.cve.org/CVERecord?id=CVE-2026-147367) |
| 11 | [rope](https://github.com/python-rope/rope) | Code execution through an HMAC key exposed in world-readable process arguments | **High 7.3** | [GHSA-64m2-4gp9-7cqx](https://github.com/python-rope/rope/security/advisories/GHSA-64m2-4gp9-7cqx#:~:text=AliAAlMousa) |  |
| 12 | [undici](https://github.com/nodejs/undici) (Node.js) | One user's cached response served to another after a same-origin redirect | **Medium 6.5** | [GHSA-7xg3-fphp-28hg](https://github.com/nodejs/undici/security/advisories/GHSA-7xg3-fphp-28hg#:~:text=AliAAlMousa) | [CVE-2026-120474](https://www.cve.org/CVERecord?id=CVE-2026-120474) |
| 13 | [Hono](https://github.com/honojs/hono) | CSRF protection bypass through hyperlink-auditing requests | **Medium 5.3** | [GHSA-46wx-v44x-9hh2](https://github.com/honojs/hono/security/advisories/GHSA-46wx-v44x-9hh2#:~:text=AliAAlMousa) | [CVE-2026-126355](https://www.cve.org/CVERecord?id=CVE-2026-126355) |
| 14 | [Qwik](https://github.com/QwikDev/qwik) | CSRF protection bypass through hyperlink-auditing requests | **Medium 5.3** | [GHSA-x842-j9mj-fffq](https://github.com/QwikDev/qwik/security/advisories/GHSA-x842-j9mj-fffq#:~:text=AliAAlMousa) |  |
| 15 | [docling](https://github.com/docling-project/docling) (IBM) | A picture embedded in a document runs Ghostscript | **Medium 5.3** | [GHSA-5246-gwx6-qh49](https://github.com/docling-project/docling/security/advisories/GHSA-5246-gwx6-qh49#:~:text=AliAAlMousa) |  |
| 16 | [bernstein](https://github.com/sipyourdrink-ltd/bernstein) | The WebSocket endpoint sits outside the authentication stack, so it answers an unauthenticated caller | **Medium 5.3** | [GHSA-jv2j-2qj5-7c4x](https://github.com/sipyourdrink-ltd/bernstein/security/advisories/GHSA-jv2j-2qj5-7c4x#:~:text=AliAAlMousa) |  |
| 17 | [seroval](https://github.com/lxsmnsyc/seroval) | Code injection through the serialiser | **Medium** | [GHSA-fhf2-733r-f6f7](https://github.com/lxsmnsyc/seroval/security/advisories/GHSA-fhf2-733r-f6f7#:~:text=AliAAlMousa) |  |
| 18 | [hapi](https://github.com/hapijs/hapi) | An unvalidated Host header makes the request URL disagree with the routed path | **Medium 4.8** | [GHSA-x4hp-qv36-q775](https://github.com/hapijs/hapi/security/advisories/GHSA-x4hp-qv36-q775#:~:text=AliAAlMousa) |  |
| 19 | [Tornado](https://github.com/tornadoweb/tornado) | Open redirect that survived the earlier fix | **Low 3.1** | [GHSA-5cjw-f85j-cv6r](https://github.com/tornadoweb/tornado/security/advisories/GHSA-5cjw-f85j-cv6r#:~:text=AliAAlMousa) | [CVE-2026-126347](https://www.cve.org/CVERecord?id=CVE-2026-126347) |
| 20 | AMD | Detail withheld, pending disclosure | **High 7.3** (my grade) | Accepted, remediation in progress | CVE-2026-131642 (reserved, not yet public) |
| 21 | Oracle | Detail withheld, pending disclosure | **High 7.8** (my grade) | Accepted, fix due in future releases | None assigned |
| 22 | Posit | Detail withheld, pending disclosure | **Medium 5.9** (vendor's grade) | Confirmed, credited as Finder | Reserved, no number issued |
| 23 | Microsoft | Detail withheld, pending disclosure | **High 7.3** (my grade) | Reported, awaiting triage | None assigned |
| 24 | Red Hat | Detail withheld, pending disclosure | **High 7.0** (my grade) | Acknowledged, another party reported it first | Assignment pending, no number issued |
| 25 | NVIDIA | Detail withheld, pending disclosure | **High 8.0** (my grade) | Validated, remediation in progress | None assigned yet |
| 26 | NVIDIA | Detail withheld, pending disclosure | **Critical 9.1** (my grade) | Acknowledged, awaiting validation | None assigned |
| 27 | NVIDIA | Detail withheld, pending disclosure | **Critical 9.6** (my grade) | Private draft, credit accepted | None assigned |

Rows 20 to 27 are not yet public. I have withheld the detail at each vendor's request, and each row
gains its links when the vendor publishes.

### Where I look

The places a security check trusts a value the caller controls.

- Origin and CSRF gates
- Session and cache keys
- Path resolution and symlinks
- File permissions set at install time
- Parsers that let the input choose its own decoder

### Working with me

Everything here was reported privately first and published by the people who own the code.
If you maintain a project and want something looked at, or you are answering a report of mine,
write to [contact@alialmousa.sa](mailto:contact@alialmousa.sa). I am glad to test a patch before it ships.
