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

**Eighteen vulnerabilities confirmed by the vendors and maintainers who own the code**, among them
AMD, Oracle, Node.js, IBM and Posit.

<p>
  <b>2</b> Critical, both unauthenticated remote code execution &nbsp;·&nbsp;
  <b>3</b> High &nbsp;·&nbsp;
  <b>3</b> CVEs &nbsp;·&nbsp;
  credited as <b>Finder</b> on <b>11</b> advisories
</p>

| # | Vendor | What it was | Severity | Advisory | CVE | Credit |
|:-:|---|---|---|---|---|---|
| 1 | [LMCache](https://github.com/LMCache/LMCache) | Unauthenticated remote code execution: a proxy that reaches any local UNIX socket | **Critical 9.8** | [GHSA-hhqh-8jpj-27rf](https://github.com/LMCache/LMCache/security/advisories/GHSA-hhqh-8jpj-27rf) |  | Finder |
| 2 | [Paste](https://github.com/pasteorg/paste) | Unauthenticated remote code execution: the session cookie chooses a file to unpickle | **Critical 9.8** | [GHSA-vf89-fq68-57cx](https://github.com/pasteorg/paste/security/advisories/GHSA-vf89-fq68-57cx) |  | Finder |
| 3 | [Mercury](https://github.com/mljar/mercury) | Unauthenticated disclosure of notebook source and saved outputs on protected servers | **High 7.5** | [GHSA-w823-3v59-v22p](https://github.com/mljar/mercury/security/advisories/GHSA-w823-3v59-v22p) |  | Finder |
| 4 | [koa-static-resolver](https://github.com/cenfun/koa-static-resolver) | File disclosure outside the served directory | **High** | [GHSA-2g9m-gh52-f39v](https://github.com/cenfun/koa-static-resolver/security/advisories/GHSA-2g9m-gh52-f39v) |  | Finder |
| 5 | [rope](https://github.com/python-rope/rope) | Code execution through an HMAC key exposed in world-readable process arguments | **High 7.3** | [GHSA-64m2-4gp9-7cqx](https://github.com/python-rope/rope/security/advisories/GHSA-64m2-4gp9-7cqx) |  | Finder |
| 6 | [undici](https://github.com/nodejs/undici) (Node.js) | One user's cached response served to another after a same-origin redirect | **Medium 6.5** | [GHSA-7xg3-fphp-28hg](https://github.com/nodejs/undici/security/advisories/GHSA-7xg3-fphp-28hg) | [CVE-2026-120474](https://www.cve.org/CVERecord?id=CVE-2026-120474) | Finder |
| 7 | [Hono](https://github.com/honojs/hono) | CSRF protection bypass through hyperlink-auditing requests | **Medium 5.3** | [GHSA-46wx-v44x-9hh2](https://github.com/honojs/hono/security/advisories/GHSA-46wx-v44x-9hh2) | [CVE-2026-126355](https://www.cve.org/CVERecord?id=CVE-2026-126355) | Finder |
| 8 | [Qwik](https://github.com/QwikDev/qwik) | CSRF protection bypass through hyperlink-auditing requests | **Medium 5.3** | [GHSA-x842-j9mj-fffq](https://github.com/QwikDev/qwik/security/advisories/GHSA-x842-j9mj-fffq) |  | Finder |
| 9 | [docling](https://github.com/docling-project/docling) (IBM) | A picture embedded in a document runs Ghostscript | **Medium 5.3** | [GHSA-5246-gwx6-qh49](https://github.com/docling-project/docling/security/advisories/GHSA-5246-gwx6-qh49) |  | Finder |
| 10 | [seroval](https://github.com/lxsmnsyc/seroval) | Code injection through the serialiser | **Medium** | [GHSA-fhf2-733r-f6f7](https://github.com/lxsmnsyc/seroval/security/advisories/GHSA-fhf2-733r-f6f7) |  | Finder |
| 11 | [hapi](https://github.com/hapijs/hapi) | An unvalidated Host header makes the request URL disagree with the routed path | **Medium 4.8** | [GHSA-x4hp-qv36-q775](https://github.com/hapijs/hapi/security/advisories/GHSA-x4hp-qv36-q775) |  | Finder |
| 12 | [Tornado](https://github.com/tornadoweb/tornado) | Open redirect that survived the earlier fix | **Low 3.1** | [GHSA-5cjw-f85j-cv6r](https://github.com/tornadoweb/tornado/security/advisories/GHSA-5cjw-f85j-cv6r) | [CVE-2026-126347](https://www.cve.org/CVERecord?id=CVE-2026-126347) | Reporter |
| 13 | AMD | | | | | |
| 14 | Oracle | | | | | |
| 15 | Posit | | | | | |
| 16 | exchangelib | | | | | |
| 17 | fpdf2 | | | | | |
| 18 | Bernstein | | | | | |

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
