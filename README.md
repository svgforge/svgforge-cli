# @svgforge/svgforge-cli

[![npm version][npm-image]][npm-url] [![Build Status][ci-image]][ci-url] [![Coverage Status][coveralls-image]][coveralls-url] [![npm downloads][npm-downloads]][npm-url] [![Socket][socket-image]][socket-url]

> **This package is deprecated.** The CLI is now part of [`@svgforge/svgforge`](https://www.npmjs.com/package/@svgforge/svgforge) itself and ships the same `svgforge` binary. Switch with:
>
> ```bash
> npm uninstall --global @svgforge/svgforge-cli
> npm install --global @svgforge/svgforge
> ```
>
> That's all — the command stays `svgforge`. Existing installs keep working, but this package gets no further updates. For new projects, consider [`svgforge-ng`](https://github.com/svgforge/svgforge-ng), a complete rewrite that needs only small changes to CLI and API usage.

[Command line interface](https://github.com/svgforge/svgforge-cli) for [svgforge](https://github.com/svgforge/svgforge) — create optimized **SVG sprites** of several types along with accompanying stylesheet resources and example documents.

The configuration options are [documented in the svgforge](https://github.com/svgforge/svgforge/blob/main/docs/configuration.md) library.

There is a Github page with [some tutorials](https://svgforge.github.io).

## Installation

Install globally to use `svgforge` anywhere:

```bash
npm install --global @svgforge/svgforge-cli
```

Or as a project dependency (e.g. for usage in npm scripts):

```bash
npm install --save-dev @svgforge/svgforge-cli
```

## Usage

```
svgforge [options] files
```

Run `svgforge --help` to get a full list of all available options, or consult the [command line reference](docs/command-line.md).

After each run the CLI prints a compact summary to `stderr`: processed shapes, active modes,
written files and elapsed time. It also reports whether the
[`@resvg/resvg-js`](https://www.npmjs.com/package/@resvg/resvg-js) dimension fallback — only
used for the unusual case of SVGs without a `viewBox` or `width`/`height` — is installed:

```text
shapes    42 processed
modes     view (example: yes)
resvg     available
output    3 files → out
elapsed   0.51s (concurrency 4)
```

Skipped shapes — files that could not be processed, e.g. invalid SVG/XML, or SVGs without
a determinable size when the fallback is missing — never end up in the sprite. Every skip is
printed immediately as `Skipping "<file>" (<reason>)` and counted on an extra summary line:

```text
shapes    3 processed
skipped   1 (1 failed)
modes     symbol (inline: no, example: no)
```

When the `@resvg/resvg-js` package is missing and the fallback is needed for an SVG without a
`viewBox` or `width`/`height`, such a shape is skipped as well: the summary shows
`resvg     not installed`, the skip is counted as `without dimensions`, no invalid `NaN`
viewBox values are produced, and the summary ends with the recommendation
`npm install @resvg/resvg-js` to enable the fallback.

### Examples

Create a `view` sprite of all SVG files in `assets/` and write the result — along with an example HTML document — to the `out/` directory:

```bash
svgforge --view --view-example --view-bust=false --dest=out assets/*.svg
```

Create a `symbol` sprite with an accompanying CSS stylesheet and example document:

```bash
svgforge --symbol --symbol-render-css --symbol-example --dest=out assets/*.svg
```

Add a 10px padding around all shapes of a `stack` sprite:

```bash
svgforge --stack -p 10 assets/*.svg
```

Instead of passing options on the command line you can also use an external JSON config file:

```bash
svgforge --config config.json assets/*.svg
```

> **Tip:** A config file can be generated with AI DeepWiki [online configurator](https://deepwiki.com/svgforge/svgforge-cli).

### Sprite modes

The CLI supports all four sprite modes of svgforge. Activate them individually or combine them in a single run (e.g. `--view --symbol`):

| Mode | Flag | Description |
| ---- | ---- | ----------- |
| `view` | `--view` / `-v` | SVG view-based sprite |
| `symbol` | `--symbol` / `-s` | Sprite of `<symbol>` elements for inline embedding |
| `stack` | `--stack` / `-S` | Stacked sprite with `:target` CSS |
| `defs` | `--defs` / `-d` | Sprite of `<defs>` elements (legacy) |

### Advanced globbing

Some shells don't support the double-star character `**`. Wrap your glob expression in single quotes so that Node.js handles the matching instead:

```bash
svgforge --config config.json 'assets/**/*.svg'
```

The CLI typically derives shape IDs from the file basename. To start ID traversal from a base directory, add a symbolic link to that directory (`./`) to your pattern:

```bash
svgforge --config config.json 'assets/./**/*.svg'
```

This results in shape IDs like `path--to--source` (assuming the default shape ID generator is used).

## Development

Requirements: Node.js >= 24, [pnpm](https://pnpm.io).

```bash
pnpm install
pnpm lint     # Run XO linter
pnpm test     # Run the test suite (node --test)
```

The test suite spawns the CLI as a child process against fixtures in `test/fixtures/` and asserts the generated sprite files and their contents.

## Related

- [svgforge](https://github.com/svgforge/svgforge) — the underlying sprite creation library
- [svgforge docs](https://github.com/svgforge/svgforge/tree/main/docs) — detailed documentation of all sprite modes

## License

[MIT](LICENSE) © svgforge

[npm-url]: https://www.npmjs.com/package/@svgforge/svgforge-cli

[npm-image]: https://img.shields.io/npm/v/@svgforge/svgforge-cli?logo=npm&logoColor=fff

[npm-downloads]: https://img.shields.io/npm/dm/@svgforge/svgforge-cli
[ci-url]: https://github.com/svgforge/svgforge-cli/actions/workflows/test.yml?query=branch%3Amain
[ci-image]: https://img.shields.io/github/actions/workflow/status/svgforge/svgforge-cli/test.yml?branch=main&label=CI&logo=github

[coveralls-url]: https://coveralls.io/github/svgforge/svgforge-cli?branch=main
[coveralls-image]: https://img.shields.io/coveralls/github/svgforge/svgforge-cli/main?logo=coveralls

[socket-url]: https://socket.dev/npm/package/@svgforge/svgforge-cli
[socket-image]: https://badge.socket.dev/npm/package/@svgforge/svgforge-cli
