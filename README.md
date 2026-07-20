# Puppeteer Chrome SDK for Workshop

This SDK provisions a self-contained, headless browser stack for coding agents
and tools that drive Chrome through [Puppeteer](https://pptr.dev/). It ships a
pinned [Chrome for Testing](https://developer.chrome.com/blog/chrome-for-testing)
build, a private Node.js runtime, and the full `puppeteer` package vendored
against that exact Chrome build. Puppeteer is the source of truth — the Chrome
version is derived from the puppeteer release, so the two never drift.
`PUPPETEER_EXECUTABLE_PATH` is exported workshop-wide and the vendored puppeteer
is resolvable from any project, so a bare workshop with no Node.js installed can
drive Chrome out of the box.

---

## Reference workshop

A minimal workshop:

```yaml
# workshop.yaml
name: example-browser
base: ubuntu@24.04
sdks:
  - name: puppeteer-chrome
    channel: latest/stable
```

Launch this workshop and drive Chrome immediately, with no Node.js or npm
install of your own:

```bash
workshop shell
pptr-node -e "(async()=>{const p=require('puppeteer');const b=await p.launch({headless:true,args:['--no-sandbox']});const pg=await b.newPage();await pg.goto('https://example.com');console.log(await pg.title());await b.close();})()"
```

---

## Using with coding agents

Tested with [Oh My Pi](https://omp.sh) and
[Claude Code](https://docs.anthropic.com/en/docs/claude-code).

### Oh My Pi

Nothing extra is needed. With this SDK in the workshop, Oh My Pi's built-in
browser tool works out of the box — `PUPPETEER_EXECUTABLE_PATH` and the vendored
puppeteer are already wired up, so the agent drives the seeded Chrome directly.

### Claude Code

Claude Code has no built-in puppeteer integration, so tell it to drive Chrome
through this SDK's `pptr-node` binary rather than a bare `node`. `pptr-node`
resolves the vendored puppeteer and the seeded Chrome without any project-local
install. For example, instruct it:

> Use the `pptr-node` binary to run Puppeteer scripts; import `puppeteer` and
> call `puppeteer.launch({ headless: true, args: ['--no-sandbox'] })` with no
> `executablePath`.

---

## Plugs (resources this SDK consumes)

This SDK doesn't define any plugs. The browser stack is shipped inside the SDK
and needs no persisted state — the pinned Chrome, Node.js, and puppeteer are
replaced wholesale on each workshop update.

## Slots (resources this SDK provides)

This SDK doesn't define any slots.

---

## Documentation and guidance

- [Puppeteer documentation](https://pptr.dev/)
- [Chrome for Testing](https://developer.chrome.com/blog/chrome-for-testing)
- [Workshop documentation](https://ubuntu.com/workshop/docs/)

---

## Using the SDK

### Prerequisites, project layout

1. No prerequisite SDKs are required. The SDK bundles its own Node.js runtime,
   so it drives Chrome even in a workshop with no Node.js installed. Works on
   `ubuntu@24.04` and `ubuntu@26.04` bases. Only amd64, since there are no
   chrome-for-testing binaries for linux arm64.
2. No specific project layout is needed.
3. On launch the SDK installs Chrome's runtime shared libraries, stages Chrome
   at `$SDK/chrome/chrome`, exports `PUPPETEER_EXECUTABLE_PATH` and puts the
   `pptr-node` wrapper on `PATH`, and links the vendored puppeteer into
   `/node_modules` so `import`/`require` resolve it from any directory.

### Driving Chrome — bundled runtime

`pptr-node` is the SDK's private Node.js with puppeteer resolvable and Chrome
wired up. Use it anywhere you would use `node`:

```bash
workshop shell
pptr-node my-script.mjs        # ESM, import puppeteer from 'puppeteer'
pptr-node my-script.js         # CommonJS, require('puppeteer')
```

`puppeteer.launch()` needs no `executablePath` — it reads
`PUPPETEER_EXECUTABLE_PATH` and launches the seeded Chrome. Use the full
`puppeteer` package, not `puppeteer-core`; only the former honors that
variable.

### Driving Chrome — your own Node.js

If the [node SDK](https://ubuntu.com/workshop) (or any other Node.js) is also in
the workshop, its `node` stays on the global `PATH`; this SDK's private runtime
never shadows it. The vendored puppeteer is still resolvable, because
`/node_modules/puppeteer` is on Node's module resolution path from any
directory:

```bash
workshop shell
node my-script.mjs             # global node, resolves the vendored puppeteer
```

To use a different puppeteer version, `npm install puppeteer` in your project —
a project-local `node_modules` shadows the SDK's copy. Point it at the SDK's
Chrome by leaving `PUPPETEER_EXECUTABLE_PATH` set, or override it explicitly.

### Verify from the command line

```bash
workshop shell
echo "$PUPPETEER_EXECUTABLE_PATH"
"$PUPPETEER_EXECUTABLE_PATH" --version
pptr-node -e "(async()=>{const b=await require('puppeteer').launch({headless:true,args:['--no-sandbox']});console.log(await b.version());await b.close();})()"
```

Workshop health also drives Chrome through puppeteer and reports the result:

```bash
workshop info
```

Chrome runs headless; the SDK installs no X or Wayland server. Pass
`--no-sandbox` in your launch args if your workload runs without user
namespaces.

---

## Community and support

- Puppeteer community:
  [GitHub](https://github.com/puppeteer/puppeteer)
- Workshop forum:
  [Discourse](https://discourse.ubuntu.com/)
- Please review our
  [Code of Conduct](https://ubuntu.com/community/ethos/code-of-conduct) before
  participating.

---

## Contributions

All contributions, including code, documentation updates, and issue reports,
are welcome!

- See `CONTRIBUTING.md` for guidelines.
- Open issues or pull requests on the official repository.

---

## License and copyright

Copyright 2026 Canonical Ltd.

This SDK is licensed under the BSD-3-Clause license.

Puppeteer is licensed under the
[Apache-2.0 license](https://github.com/puppeteer/puppeteer/blob/main/LICENSE).
Chrome for Testing is distributed by Google under the
[Google Chrome Terms of Service](https://www.google.com/chrome/terms/).
