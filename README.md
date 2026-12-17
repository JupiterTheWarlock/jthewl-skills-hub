# jthewl-skills-hub

Public web hub for browsing [JupiterTheWarlock/jthewl-skills](https://github.com/JupiterTheWarlock/jthewl-skills), a Claude Code skills marketplace.

> **Status: paused (2026-09-21).** The Vercel deployment is paused and this repository is frozen; `skills.jthewl.cc` is no longer served. Skills are still installed from [jthewl-skills](https://github.com/JupiterTheWarlock/jthewl-skills).

Related repositories:

- [jthewl-skills-hub](https://github.com/JupiterTheWarlock/jthewl-skills-hub): this static web UI.
- [jthewl-skills](https://github.com/JupiterTheWarlock/jthewl-skills): the Claude Code skills marketplace and plugin source.

## Design

See [docs/product-design.md](docs/product-design.md) for the product, data, command, and plugin preview design.

## Development

Install dependencies, refresh the local catalog, and start the Vite dev server:

```bash
npm install
npm run catalog
npm run dev
```

## Build

```bash
npm run build
```

The production app reads the generated static catalog from:

```text
public/data/catalog.json
```

`npm run catalog` builds it from the sibling `../jthewl-skills` checkout by merging the marketplace manifest, `.jthewl-hub` metadata, plugin manifests, file trees, preview text, and consensus profile color tokens. Production can deploy the generated catalog without requiring a sibling checkout at runtime.

When the sibling checkout is missing (for example in cloud builds), catalog generation automatically clones `JupiterTheWarlock/jthewl-skills` and builds from that source.

## Deployment

The site used to be deployed by Vercel from the `main` branch of this repository; that deployment is paused.
Any pushed commit can trigger a fresh deployment, while the build remains self-contained through the catalog fallback described above.
