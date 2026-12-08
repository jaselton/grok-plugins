# grok-plugins

Open-source plugins for Grok Build and Grok Bot, packaged as a multi-plugin repository (`.cursor-plugin/marketplace.json`).

## Plugins

| Plugin | What it does |
|---|---|
| [boards-and-commissions](plugins/boards-and-commissions) | Find, track and apply for seats on city, county, school and special-district boards and commissions anywhere in the US: openings, vacancy watch, meeting agendas, roster and rules research, applications, and outreach. Skills only; no server, no API keys. |

## Layout

```
.cursor-plugin/marketplace.json     lists the plugins in this repo
plugins/<plugin-name>/              one folder per plugin
  .cursor-plugin/plugin.json        Grok Build manifest
  plugin.json                       Agent Plugins (open standard) manifest
  skills/<skill>/SKILL.md           Agent Skills
  assets/logo.svg                   square logo
  README.md
```

## License

[MIT](LICENSE), copyright 2026 John Aselton. Plugins in this repo are free to use.


















