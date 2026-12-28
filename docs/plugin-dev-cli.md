# Plugin Dev CLI (`ipd`)

`ipd` — **Inflow Plugin Dev** — is the local CLI for writing a plugin against
FloMorphic. It registers the plugin, writes `.env.inflow`, scaffolds a sample in
Go / Node / Python, and runs the process while you iterate.

Repository: [`FloMorphic/plugin-dev-cli`](https://github.com/FloMorphic/plugin-dev-cli).
The rest of this catalog still teaches the protocol by hand
([build-a-plugin.md](build-a-plugin.md)); `ipd` is the loop that does the
provisioning and start-up for you.

A listed plugin still starts with its language's **standard command**
([run-a-plugin.md](run-a-plugin.md)). `ipd` is for development: register, scaffold,
run, sync the palette.

---

## Install

Linux / macOS — downloads the matching binary from the latest GitHub Release
(currently **v0.1.2**):

```bash
curl -fsSL https://raw.githubusercontent.com/FloMorphic/plugin-dev-cli/main/scripts/install.sh | bash
```

Pin a version, or choose the install directory:

```bash
curl -fsSL https://raw.githubusercontent.com/FloMorphic/plugin-dev-cli/main/scripts/install.sh \
  | VERSION=v0.1.2 INSTALL_DIR=$HOME/bin bash
```

Direct download (no script):

```bash
# linux amd64 example — see Releases for all platforms
curl -fsSL -o ipd \
  https://github.com/FloMorphic/plugin-dev-cli/releases/latest/download/ipd-linux-amd64
chmod +x ipd && sudo mv ipd /usr/local/bin/
```

From source, in a checkout of the CLI repo: `make build` → `bin/ipd`.

---

## Point it at FloMorphic

```bash
export FLOMORPHIC_API_URL=http://localhost:8025
# when AUTH_ENABLED on the API:
export FLOMORPHIC_API_TOKEN=your-bearer-token
```

| Variable | Default | Meaning |
|----------|---------|---------|
| `FLOMORPHIC_API_URL` | `http://localhost:8025` | FloMorphic API base |
| `FLOMORPHIC_API_TOKEN` | _(empty)_ | Bearer token when API auth is on |

Global flags: `--api-url`, `--token`, `--dir`.

---

## Quick start

### CLI mode (the default)

The `ipd` binary itself becomes the live plugin. You type the JSON response when
a flow calls an action — useful for learning `inflowv1` before you pick an SDK.

```bash
ipd init
# name / version / author / actions → registers → writes .env.inflow

ipd run
# wait for a flow to call your action, then type a JSON response
```

When a job arrives:

```
─── Incoming job ───
  action : echo
  jobId  : …
  request: { … }
> {"ok":true,"hello":"world"}
✓ done
```

Other replies: `error <msg>`, `progress <n> <title>`, empty line = echo payload.

### Scaffold an SDK project

```bash
ipd scaffold --sdk go --name my-echo
cd my-echo
ipd register
ipd run

# or in one step:
ipd init --sdk node --name my-node -y
```

Supported `--sdk` values: `cli` (default), `go`, `xgo`, `node`, `python`.
`xgo` is an `ipd` scaffold target; the catalog SDKs remain Go, Node, and Python
([sdks.md](sdks.md)).

After the plugin is live:

```bash
ipd sync   # rebuild FloMorphic palette rows from @actions
```

---

## Form UI

**Kind is per action.** `echo` can be Vue while `ping` is plain JSON Forms —
each lives under `ui/<action>/` and is recorded in `.ipd.yaml`.

Always ship **JSON Schema** + **UI Schema** (UI Schema may be `{}`). Add a
Vue / React / vanilla **renderer** only when JSON Forms cannot express the UI —
then compile with [`@inflowenger/ui-compile`](https://www.npmjs.com/package/@inflowenger/ui-compile).
See [custom-form-renderers.md](custom-form-renderers.md).

```bash
# Action echo → Vue guest
ipd form init --kind vue --action echo -y
npm install
ipd form build                    # → ui/echo/renderer-vue.js

# Action ping → declarative JSON Forms (no build)
ipd form init --kind jsonforms --action ping -y
# → ui/ping/schema.json + ui-schema.json

ipd form list                     # action → kind → path
```

Each action’s `ui/<action>/WIRE.md` shows how to attach that form in Go / Node /
Python.

---

## Worked sample: `plugv1`

[`plugv1`](https://github.com/FloMorphic/plugin-dev-cli/tree/main/plugv1) is the
checked-in sample in the CLI repo: one Go plugin, two actions, two drawer UIs.

| Action | Form kind | Files | How the action serves it |
|--------|-----------|-------|--------------------------|
| `echo` | Vue guest | `ui/schema.json`, `ui/ui-schema.json`, `ui/vue/`, `ui/renderer-vue.js` | `formkit` + `MustRendererFS`; schema pair stays as fallback |
| `ping` | JSON Forms | `ui/ping/schema.json`, `ui/ping/ui-schema.json` | `FormBuilder{Jsonschema, Jsonui}` — no renderer |

`echo` lives at `ui/` because it was the first form on that tree; `ipd form build`
still compiles that layout. A new project writes `ui/<action>/` (`ui/echo/`,
`ui/ping/`). `ipd form list` prints action → kind → path from `.ipd.yaml`.

### Commands that make it

```bash
export FLOMORPHIC_API_URL=http://localhost:8025

ipd init --sdk go --name plugv1 --author inflow-dev \
  --action echo --action ping -y
cd plugv1
go mod tidy

# echo → Vue guest (schema + App.vue + main.ts)
ipd form init --kind vue --action echo -y
npm install
ipd form build                    # → ui/renderer-vue.js  (or ui/echo/renderer-vue.js)

# ping → declarative JSON Forms (no npm build)
ipd form init --kind jsonforms --action ping -y
# → ui/ping/schema.json + ui/ping/ui-schema.json

ipd form list
ipd run
ipd sync
```

`init` scaffolds the Go sample, registers the extension, and writes `.env.inflow`.
`form init` writes the UI files and a `WIRE.md` for that action. `form build`
runs `@inflowenger/ui-compile` on every Vue / React / vanilla guest.

### UI side

**`echo` (Vue).** `ipd form init --kind vue` writes:

- `schema.json` + `ui-schema.json` — the data contract and JSON Forms fallback
- `vue/App.vue` + `vue/main.ts` — the guest; `main.ts` mounts `App` with the
  sandbox `ctx` (`ctx.data`, `ctx.patchData`, `ctx.onData`)
- `package.json` with `@inflowenger/ui-compile`

`ipd form build` compiles `vue/main.ts` to one ES module (`renderer-vue.js`).
Edit `App.vue`, rebuild, restart the plugin.

**`ping` (JSON Forms).** `ipd form init --kind jsonforms --action ping` writes
only the schema pair under `ui/ping/`. The host draws it with JSON Forms. No
bundle.

### Wire each form on its action

`form.go` embeds the files. `main.go` attaches them per action:

```go
//go:embed ui/schema.json
var schemaJSON []byte
//go:embed ui/ui-schema.json
var uiJSON []byte
//go:embed ui/renderer-vue.js
var rendererBundle embed.FS

//go:embed ui/ping/schema.json
var pingSchemaJSON []byte
//go:embed ui/ping/ui-schema.json
var pingUIJSON []byte
```

```go
// ping — JSON Forms only
p.AddAction(sdkv1.Action{
    Method: "ping",
    Title:  "ping",
    Form: sdkv1.FormBuilder{
        Jsonschema: string(pingSchemaJSON),
        Jsonui:     string(pingUIJSON),
    },
    RequestHandler: handlePing,
})

// echo — Vue guest, schema pair kept as fallback
form := formkit.New("echo").Add(
    formkit.Text("message", "Message").Required(),
).Renderer(
    formkit.MustRendererFS(rendererBundle, "ui/renderer-vue.js",
        formkit.Framework("vue"),
    ),
).Build()

p.AddAction(sdkv1.Action{
    Method:         "echo",
    Title:          "echo",
    Form:           form,
    RequestHandler: handleEcho,
})
```

On startup the SDK logs both form subjects:

```
Form Builder Service : inflow.v1.<PLUGIN_ID>.ping.@form
Form Builder Service : inflow.v1.<PLUGIN_ID>.echo.@form
```

The same split works in Node and Python: each action’s `WIRE.md` shows the
`jsonschema` / `jsonui` / `renderer` fields in that SDK’s names. Full renderer
rules: [custom-form-renderers.md](custom-form-renderers.md).

---

## Commands

| Command | Purpose |
|---------|---------|
| `init` | Wizard: scaffold + register + `.env.inflow` |
| `register` | Register / update + write `.env.inflow` |
| `scaffold` | Generate project files only |
| `form init` | Scaffold `ui/<action>/` — kind is per-action |
| `form build` | Compile every action’s Vue / React / vanilla guest |
| `form list` | Show action → kind → path |
| `run` | Foreground CLI mode or SDK process (`--detach`, `--sync`) |
| `stop` | Stop a detached process |
| `sync` | `POST /extension/id/:id/sync` |
| `env` | Re-mint credentials into `.env.inflow` |

Local project state lives in `.ipd.yaml`. The plugin process still reads
`.env.inflow`:

```
PLUGIN_ID=…
INFRA_URL=host:port
INFRA_CRED=…   # base64 NATS creds
```

**Commit `.env.inflow.example`, never `.env.inflow`.** `INFRA_CRED` is a live
credential.

---

## How registration works

1. `POST /extension` — creates an extension row; server assigns `pluginId`
2. `GET /extension/id/:id/env` — mints a scoped credential and returns the dotenv
3. You run the plugin against Infra with that env
4. `POST /extension/id/:id/sync` — copies live `@actions` into the palette

This is the same Extensions path as **Extensions → New extension** in the
FloMorphic UI, driven from the terminal. See FloMorphic API docs under
`/extension` for the full surface.

---

## Where to go next

| Question | Doc |
|----------|-----|
| What a plugin node is | [concepts.md](concepts.md) |
| The same work, done by hand | [build-a-plugin.md](build-a-plugin.md) |
| How a listed plugin is started | [run-a-plugin.md](run-a-plugin.md) |
| Vue / React drawer UI | [custom-form-renderers.md](custom-form-renderers.md) |
| Two actions, two form kinds | [`plugv1`](https://github.com/FloMorphic/plugin-dev-cli/tree/main/plugv1) · [worked sample](#worked-sample-plugv1) |
| Full CLI reference | [plugin-dev-cli README](https://github.com/FloMorphic/plugin-dev-cli) |
