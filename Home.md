<p align="center"><img src="https://raw.githubusercontent.com/terrylinooo/shieldon/3.x/docs/images/logo.svg" alt="Shieldon" width="120"></p>

> **This wiki described Shieldon 2.x and is no longer maintained.** The documentation for Shieldon 3.x is at **[terrylinooo.github.io/shieldon](https://terrylinooo.github.io/shieldon/)**, in 15 languages. Moving a 2.x setup to 3.x: [UPGRADE.md](https://github.com/terrylinooo/shieldon/blob/3.x/UPGRADE.md).

Shieldon 3.x is a web application firewall for PHP with first-class Laravel integration. Its core,
`Shieldon\Core`, needs only PHP and PSR interfaces, so it also runs in any other PHP application.

## Documentation

- **Index:** [All documents](https://terrylinooo.github.io/shieldon/3.x/)
- **Languages:** [English](https://terrylinooo.github.io/shieldon/) · [繁體中文](https://terrylinooo.github.io/shieldon/zh-tw/) · [简体中文](https://terrylinooo.github.io/shieldon/zh-cn/) · [日本語](https://terrylinooo.github.io/shieldon/ja/) · [한국어](https://terrylinooo.github.io/shieldon/ko/) · [Français](https://terrylinooo.github.io/shieldon/fr/) · [Deutsch](https://terrylinooo.github.io/shieldon/de/) · [Español](https://terrylinooo.github.io/shieldon/es/) · [Português](https://terrylinooo.github.io/shieldon/pt/) · [Italiano](https://terrylinooo.github.io/shieldon/it/) · [Русский](https://terrylinooo.github.io/shieldon/ru/) · [Türkçe](https://terrylinooo.github.io/shieldon/tr/) · [Tiếng Việt](https://terrylinooo.github.io/shieldon/vi/) · [Bahasa Indonesia](https://terrylinooo.github.io/shieldon/id/) · [العربية](https://terrylinooo.github.io/shieldon/ar/)

### Getting started

- [Installation](https://terrylinooo.github.io/shieldon/3.x/installation.html)
- [How it works](https://terrylinooo.github.io/shieldon/3.x/how-it-works.html)
- [Configuration](https://terrylinooo.github.io/shieldon/3.x/configuration.html)
- [Without Laravel](https://terrylinooo.github.io/shieldon/3.x/without-laravel.html) (plain PHP, WordPress and other frameworks)

### Protection

- [Rule components](https://terrylinooo.github.io/shieldon/3.x/rule-components.html) · [Honeypot](https://terrylinooo.github.io/shieldon/3.x/honeypot.html) · [Scanner probes](https://terrylinooo.github.io/shieldon/3.x/scanner-probes.html)
- [Ban requests made for other sites](https://terrylinooo.github.io/shieldon/3.x/cross-site-bans.html) · [The JavaScript cookie](https://terrylinooo.github.io/shieldon/3.x/javascript-cookie.html) · [CAPTCHA drivers](https://terrylinooo.github.io/shieldon/3.x/captcha.html)

### Operations

- [Alerts](https://terrylinooo.github.io/shieldon/3.x/alerts.html) · [Edge firewalls](https://terrylinooo.github.io/shieldon/3.x/edge-firewalls.html) · [Blocking on the server with fail2ban](https://terrylinooo.github.io/shieldon/3.x/fail2ban.html)
- [Running on several servers](https://terrylinooo.github.io/shieldon/3.x/several-servers.html) · [Known limitations](https://terrylinooo.github.io/shieldon/3.x/known-limitations.html)

### Admin panel and automation

- [Admin panel](https://terrylinooo.github.io/shieldon/3.x/admin-panel.html) · [Panel accounts](https://terrylinooo.github.io/shieldon/3.x/panel-accounts.html)
- [REST API](https://terrylinooo.github.io/shieldon/3.x/api.html) · [AI agents and MCP](https://terrylinooo.github.io/shieldon/3.x/mcp.html) · [Artisan commands and the facade](https://terrylinooo.github.io/shieldon/3.x/artisan.html)
- [Extending](https://terrylinooo.github.io/shieldon/3.x/extending.html)

## Also available for

Shieldon's core is also ported to three other languages, each with its own package, generic middleware, a preview of the same admin panel and documentation in 15 languages:

- **Python**: [shieldon.py](https://github.com/terrylinooo/shieldon.py) · [documentation](https://terrylinooo.github.io/shieldon.py/) (ASGI and WSGI)
- **JavaScript / TypeScript**: [shieldon.js](https://github.com/terrylinooo/shieldon.js) · [documentation](https://terrylinooo.github.io/shieldon.js/) (Node.js, Express and connect)
- **Go**: [shieldon.go](https://github.com/terrylinooo/shieldon.go) · [documentation](https://terrylinooo.github.io/shieldon.go/) (net/http)

## Releases

- [CHANGELOG.md](https://github.com/terrylinooo/shieldon/blob/3.x/CHANGELOG.md): the changes in each release
- [UPGRADE.md](https://github.com/terrylinooo/shieldon/blob/3.x/UPGRADE.md): moving from 2.x to 3.x, starting with `php artisan shieldon:migrate-config`
