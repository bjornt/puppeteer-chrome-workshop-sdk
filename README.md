# Puppeteer Chrome SDK for Workshop

This SDK provisions a pinned [Chrome for Testing](https://developer.chrome.com/blog/chrome-for-testing)
build for coding agents and tools that drive a browser through
[Puppeteer](https://pptr.dev/). The Chrome binary is placed where Workshop
expects it, `PUPPETEER_EXECUTABLE_PATH` is exported workshop-wide, and
Puppeteer's own Chromium download is disabled — so any Puppeteer client
launches this exact headless binary instead of fetching its own.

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

Launch this workshop and any Puppeteer-based tool inside it drives the seeded
headless Chrome with no additional configuration.

---

## Using the SDK

### Prerequisites, project layout

1. No prerequisite SDKs are required.
2. No specific project layout is needed.
3. On launch the SDK installs Chrome's runtime shared libraries, exports
   `PUPPETEER_EXECUTABLE_PATH` and `PUPPETEER_SKIP_DOWNLOAD` through
   `/etc/profile.d`, and stages the Chrome binary at `$SDK/chrome/chrome`.

### Driving Chrome with Puppeteer

Puppeteer reads `PUPPETEER_EXECUTABLE_PATH` from the environment, so no launch
options are needed:

```bash
workshop shell
node -e "const p=require('puppeteer-core');(async()=>{const b=await p.launch({headless:true});const pg=await b.newPage();await pg.goto('https://example.com');console.log(await pg.title());await b.close();})()"
```

Chrome runs headless; the SDK does not install an X or Wayland server. Pass
`--no-sandbox` in your launch args if your workload runs without user
namespaces.

### Verify from the command line

```bash
workshop shell
echo "$PUPPETEER_EXECUTABLE_PATH"
"$PUPPETEER_EXECUTABLE_PATH" --version
```

Workshop health also reports the resolved binary and Chrome version:

```bash
workshop info
```

---

## Plugs (resources this SDK consumes)

This SDK doesn't define any plugs. The Chrome binary is shipped inside the SDK
and does not require persisted state — the pinned build is replaced wholesale
on each workshop update.

## Slots (resources this SDK provides)

This SDK doesn't define any slots.

---

## Documentation and guidance

- [Chrome for Testing](https://developer.chrome.com/blog/chrome-for-testing)
- [Puppeteer documentation](https://pptr.dev/)
- [Workshop documentation](https://ubuntu.com/workshop/docs/)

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

Chrome for Testing is distributed by Google under the
[Google Chrome Terms of Service](https://www.google.com/chrome/terms/).
