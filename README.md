[site]: https://mcsr.tools/villages
[mc]: https://www.minecraft.net
[mc_wiki]: https://minecraft.fandom.com
[ms]: https://www.microsoft.com
[nodejs]: https://nodejs.org
[vite]: https://vite.dev
[alpinejs]: https://alpinejs.dev
[beercss]: https://www.beercss.com
[cf_workers]: https://workers.cloudflare.com
[cf_workers_static_assets]: https://developers.cloudflare.com/workers/static-assets
[cf_workers_vite_plugin]: https://www.npmjs.com/package/@cloudflare/vite-plugin
[cf_workers_proxying]: https://developers.cloudflare.com/workers/static-assets/redirects/#proxying

<p align="center">
  <a href="https://mcsr.tools/villages">
    <img src="public/highlights/plains_weaponsmith_1.webp" height="100">
    <h1 align="center"><b>Minecraft Villages</b></h1>
  </a>
</p>

![GitHub](https://img.shields.io/github/license/mcsr-tools/villages?style=flat-square)
![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/mcsr-tools/villages?style=flat-square)
![GitHub Repo stars](https://img.shields.io/github/stars/mcsr-tools/villages?style=social)

---

_**[mcsr.tools/villages][site] is not affiliated with [Minecraft][mc] or
[Microsoft][ms]. All Trademarks referred to are the property of their respective
owners.**_

---

See an overview of Minecraft village structures, indicating useful information
for speedrunners such as loot tables and the availability of specific blocks
(e.g., beds), which are essential throughout a speedrun.

# Features

- Overview of structures grouped by village type e.g. plains, desert, etc.
- Indicator if structure includes bed(s) or crafting table
- Indicator if structure has loot table e.g. is special type like weapon smith
- Loot table accessible by clicking on chest or barrel indicator

# Development

This project only requires that you have [NodeJS][nodejs] installed on your system.

First install the dependencies by running the following command at the root of the project:

```
npm install
```

To run the dev server run the following command at the root of the project:

```
npm start
```

Click on the URL outputted in your terminal to view the app locally in your browser.

---

The entrypoint of the app is located in [`/src/index.js`](./src/index.js) and
uses [Alpine.js][alpinejs] as lightweight JS templating framework. [Beer
CSS][beercss] is used as a CSS framework, custom styling is located in
[`/src/index.css`](./src/index.css) Since it's a single page website all
templating is located in [`/index.html`](./index.html). Static files reside in
[`/public`](./public).

The wiki used for gathering all the necessary village info used can be viewed
[here](mc_wiki). The scraping logic is located in in [`/bin/gen`](./bin/gen).
MediaWiki API is used for finding info about villages e.g. all structure types &
loot tables and to generate JSON files.

> [!NOTE]
> Do not actually generate the JSON files anymore for now. The pre-generated
> JSON files located in the [`/src`](./src) directory have been manually edited
> after generation. The gen code hasn't been reflected yet to include these
> changes.

# Deployment

Deployed with [Cloudflare Workers](cf_workers) only using [static
assets][cf_workers_static_assets]. The [Cloudflare Vite
plugin][cf_workers_vite_plugin] merges our [config file](./wrangler.toml) and
generates all the necessary files at build time to deploy correctly.

To make this project visitable under a pathname of a domain a wildcard pattern
route e.g. `mcsr.tools/villages*` is added. Cloudflare will automatically use
our worker for URLs that match that pattern. Lastly to resolve requests under
the pathname [`_redirects` proxies][cf_workers_proxying] is used. This is
automatically generated with [Vite][vite] at build time, only requirement is
that the `VITE_BASE_PUBLIC_PATH` environment variable is set.

This repo is automatically _Continuously Deployed_ when commits are pushed to main.

# Contributing

Bug reports and fixes are appreciated as well as ideas or discussions!

# License

MIT
