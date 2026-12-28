# Custom form renderers — Vue, React, and plain JavaScript

> **Escape hatch, not the default.** JSON Schema + JSON Forms + `x-inflow-ui`
> should carry most plugin dialogs. Use a code renderer only when the UI must
> measure, draw, or host a widget vocabulary JSON Forms does not have.

Today the **only production host** that runs code renderers is
[FloMorphic](https://github.com/FloMorphic/flomorphic-wapp) (`PluginForm.vue` +
[`@inflowenger/plugin-sandbox`](https://github.com/Inflowenger/inflow-js/tree/master/packages/plugin-sandbox)).
Any other product that implements `inflowv1` can add the same packages; until it
does, custom renderers simply fall back to the declarative form.

**Compile guest bundles (plugin authors):** public npm CLI
[`@inflowenger/ui-compile`](https://www.npmjs.com/package/@inflowenger/ui-compile) —
`npx @inflowenger/ui-compile ./ui`. [`ipd form init`](plugin-dev-cli.md#form-ui)
scaffolds `ui/<action>/` and `ipd form build` runs that compiler. Worked sample
with two actions and two form kinds (Vue `echo`, JSON Forms `ping`):
[`plugv1`](https://github.com/FloMorphic/plugin-dev-cli/tree/main/plugv1) ·
[plugin-dev-cli.md § Worked sample](plugin-dev-cli.md#worked-sample-plugv1).
Decision tree:
[inflow-js — creating-plugin-forms.md](https://github.com/Inflowenger/inflow-js/blob/master/docs/creating-plugin-forms.md).

---

## How it fits the protocol

A plugin still answers `inflow.v1.<PLUGIN_ID>.<ACTION>.@form` with a
`FormBuilder`. The wire shape gains one optional field:

```jsonc
{
  "jsonschema": "{...}",   // unchanged — data contract + fallback UI
  "jsonui":     "{...}",   // unchanged — only the JSON Forms path reads this
  "submit_to":  "",        // optional live validation meta
  "renderer": {
    "type": "remote",      // "remote" (Worker) | "iframe" | omit ⇒ jsonforms
    "code": "export default …",  // OR "module": "https://…/ui.js"
    "framework": "vue",
    "integrity": "sha384-…",     // required for URL modules in catalog plugins
    "exposeSettings": false
  }
}
```

**Always ship `jsonschema` and `jsonui` with a code renderer.** The host draws
them when the bundle fails (CDN, Worker blocked, bug). A renderer without schema
behind it is a node that can become unconfigurable.

The descriptor survives **extension sync** in FloMorphic (`flomorphic-api` stores
`renderer` on stamped node forms). Cached/offline forms must keep the field — not
only the live browser fetch path.

---

## SDK support (all three languages)

**Go:** custom renderers require **`go-plugin-sdk` v0.2.9** or newer (`sdkv1.Renderer`,
`formkit.MustRendererFS`, `RendererURL`, …). Install with
`go get github.com/Inflowenger/go-plugin-sdk@v0.2.9`.

| Capability | Go (`formkit`) | Node (`formkit`) | Python (`formkit`) |
|------------|----------------|------------------|-------------------|
| `FormBuilder.renderer` on the wire | yes | yes | yes |
| Inline bundle (`code` on wire) | `MustRendererFS` / `RendererFile` | `mustRendererFile` | `must_renderer_file` |
| URL module + SRI | `RendererURL` + `IntegrityOf` | `rendererURL` + `integrityOf` | `renderer_url` + `integrity_of` |
| Iframe mode | `Frame()` | `frame()` | `frame()` |
| Options (`framework`, `height`, `timeout`, …) | yes | yes | yes |
| Reference docs | [form-builder.md](https://github.com/Inflowenger/go-plugin-sdk/blob/main/docs/form-builder.md) | [form-builder.md](https://github.com/Inflowenger/node-plugin-sdk/blob/main/docs/form-builder.md) | [form-builder.md](https://github.com/Inflowenger/py-plugin-sdk/blob/main/docs/form-builder.md) |

Go remains the **richest** packaging story (`go:embed` + `MustRendererFS`). Node
and Python read the built `.js` from disk at start-up or serve it over HTTP and
use `rendererURL` / `renderer_url` with an integrity hash.

---

## End-to-end: Vue SFC → embedded in a Go plugin

This is the workflow most teams want spelled out step by step.

### 1. Author the guest (Vue)

Keep a normal SFC. The runnable reference is
[`inflow-js/lab/guests/vue/App.vue`](https://github.com/Inflowenger/inflow-js/blob/master/lab/guests/vue/App.vue)
and `main.ts` that does `createApp(App, { ctx }).mount(ctx.root)`.

The guest receives a **`ctx`** from `@inflowenger/plugin-sandbox/guest`:

- `ctx.root` — mount target (a host element)
- `ctx.data` / `ctx.updateData` — form values (same contract as JSON Forms)
- `ctx.call(fn, body)` — reach plugin meta methods; **host attaches credentials**
- `ctx.document.createElement` — allowed DOM subset (Worker path mirrors into host DOM)

### 2. Compile to one ES module

**Preferred — npm in your plugin repo** (no inflow-js clone):

```sh
npm install -D @inflowenger/ui-compile
npx @inflowenger/ui-compile ./ui
# → ui/renderer-vue.js
```

Or from a full `inflow-js` checkout:

```sh
pnpm --filter @inflowenger/lab build:guests
# → lab/public/guests/vue.js  (self-contained; no bare imports)
```

Vite library settings that matter (see
[plugin-sandbox README](https://github.com/Inflowenger/inflow-js/tree/master/packages/plugin-sandbox#building-the-bundle)):

- `rollupOptions.external: []` — bundle **everything**
- `define: { 'process.env.NODE_ENV': '"production"', 'process.env': '({})' }` for Vue/React
- **One entry per bundle** — a shared chunk breaks both sandboxes

Copy `vue.js` into your plugin repo, e.g. `ui/renderer-vue.js`.

Or from your plugin root (with `inflow-js` on disk):

```sh
export INFLOW_JS=/path/to/inflow-js
"$INFLOW_JS/scripts/compile-guest-bundle.sh"
```

With an **inflow-js** checkout you can instead run
[`scripts/compile-guest-bundle.sh`](https://github.com/Inflowenger/inflow-js/blob/master/scripts/compile-guest-bundle.sh)
from your plugin root (same outcome).

### 3. Attach to the action form (Go)

```go
//go:embed ui/renderer-vue.js
var rendererBundle embed.FS

form := formkit.New("My action").Add(
    formkit.Text("message", "Message").Required(),
).Renderer(
    formkit.MustRendererFS(rendererBundle, "ui/renderer-vue.js",
        formkit.Framework("vue"),
    ),
).Build()

p.AddAction(sdkv1.Action{
    Method: "my.action",
    Form:   form,
    // ...
})
```

Node equivalent:

```ts
formkit.form("My action").add(formkit.text("message", "Message").required())
  .renderer(formkit.mustRendererFile("ui/renderer-vue.js", formkit.framework("vue")))
  .build();
```

Python equivalent:

```python
formkit.form("My action").add(formkit.text("message", "Message").required()) \
    .renderer(formkit.must_renderer_file("ui/renderer-vue.js", formkit.framework("vue"))) \
    .build()
```

### 4. Verify in FloMorphic

Use the **[plugin-ui-renderer-sample](https://github.com/Inflowenger/plugin-ui-renderer-sample)**
repository or your own plugin:

1. Sync the extension and open the node drawer — custom UI, not JSON Forms fallback.
2. Edit fields, save, reopen — values persist.
3. Call a meta button from the guest — `ctx.call` round-trip works.
4. Stop the plugin or break the bundle — **declarative fallback** still renders.

---

## React and Preact

Same compile pattern: framework source in `lab/guests/react.ts` /
`preact.tsx`, output in `lab/public/guests/`. Set `framework: "react"` or
`"preact"` on the renderer descriptor (or let `guessFramework` read the filename).

---

## Security defaults (non-negotiable)

| Rule | Why |
|------|-----|
| Do **not** set `exposeSettings` unless the UI must *display* profile fields | Credentials stay on the host; `ctx.call` already attaches them |
| Ship **SRI** (`integrity`) with every **URL** module you publish | Sandbox limits capability, not supply-chain integrity |
| Keep meta handlers **fast** and bounded | The user is staring at your spinner ([dependent-fields.md](dependent-fields.md)) |
| Prefer `remote` (Worker) over `iframe` | Inherits host theme; smaller attack surface |

---

## Declarative vs code — when to choose

| JSON Forms + `x-inflow-ui` | Code renderer |
|----------------------------|---------------|
| Fields, buttons, lookups, cascades (meta returns next schema) | Canvas, maps, drag-drop query builders, third-party widgets that measure DOM |
| Diffable JSON in review | Bundle reviewed as build artifact + optional SRI |
| Works on any host that implements JSON Forms | Requires host with `plugin-sandbox` (FloMorphic today) |

---

## See also

- [dependent-fields.md](dependent-fields.md) — buttons, patches, picker flows
- [form-builder.md (Go SDK)](https://github.com/Inflowenger/go-plugin-sdk/blob/main/docs/form-builder.md)
- [plugin-form-builder (wiki)](https://github.com/Inflowenger/inflow-wiki/blob/main/book/04-frontend/plugin-form-builder.md) — declarative renderer
- [plugin-sandbox (wiki)](https://github.com/Inflowenger/inflow-wiki/blob/main/book/04-frontend/plugin-sandbox.md) — host integration
- [plugin-sandbox package](https://github.com/Inflowenger/inflow-js/tree/master/packages/plugin-sandbox) — guest API, allow-list, lab
- [inflow-js lab — Sandboxed renderers page](https://github.com/Inflowenger/inflow-js/tree/master/lab) — compare `jsonforms` / `remote` / `iframe` side by side
- [@inflowenger/ui-compile](https://github.com/Inflowenger/inflow-js/tree/master/packages/ui-compile) — npm CLI (`npx @inflowenger/ui-compile ./ui`)
- [inflow-js — creating-plugin-forms.md](https://github.com/Inflowenger/inflow-js/blob/master/docs/creating-plugin-forms.md) — full decision tree (declarative vs code renderer)
- [plugin-ui-renderer-sample](https://github.com/Inflowenger/plugin-ui-renderer-sample) — runnable Go plugin with all renderer modes