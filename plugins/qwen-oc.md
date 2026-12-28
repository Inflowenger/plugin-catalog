# Qwen (OpenConnector)

> Read text from images, analyze documents, and translate text and images with
> Qwen (Tongyi), as a Qwen connection configured centrally in FloMorphic →
> Connect.

| | |
|---|---|
| **Repository** | https://github.com/FloMorphic/qwen-oc |
| **Node name** | `Qwen (OpenConnector)` |
| **Author** | [@FloMorphic](https://github.com/FloMorphic) |
| **SDK** | Node.js — [`@inflowenger/node-plugin-sdk`](https://www.npmjs.com/package/@inflowenger/node-plugin-sdk) (`inflowv1`) |
| **Version** | v0.1.0 |
| **Categories** | `ai` |
| **Runs on** | **FloMorphic only ★** — needs FloMorphic's Connect / OpenConnector proxy (`flomorphic.svc.oc.*`); not portable to a bare `inflowv1` host. |
| **License** | Apache-2.0, see repository |
| **Status** | Active — all four actions driven from a live FloMorphic flow (OCR, document analysis, text and image translation) |

## What it does

Puts Qwen's document and image models on the canvas as four actions — **Extract
text (OCR)** with Qwen3.5-OCR (plain text, key-information extraction, table /
document / formula parsing, multi-language), **Analyze document** with
Qwen-Doc-Turbo over documents or plain text, **Translate text** with Qwen-MT,
and **Translate image**, which returns a rendered translated image — without
ever holding a Qwen / DashScope credential or making an Alibaba API call. It is
a *request builder*: a Qwen connection (its API key) is connected **once,
centrally**, in **FloMorphic → Connect** (via OpenConnector / oomol), and this
node just picks which connection to act as and asks the FloMorphic backend to
run each action for it.

The backend is a generic proxy: it stores the OpenConnector token and forwards
requests over one NATS subject (`flomorphic.svc.oc.proxy`), injecting the auth
header. All Qwen knowledge — which connections exist, what an action needs,
which OpenConnector endpoint to call — lives in the plugin. Required scopes and
the image-translation poll interval are read **live from oomol**
(`GET /v1/actions/qwen.<action>`), so the gateway's own catalog stays the
authoritative gate. Free-text inputs accept `{{$.path}}` tokens resolved
against the flow scope.

Image inputs (OCR, image translation) accept a public URL, a **file path on the
plugin's host**, a `data:` URL, or raw base64 — the plugin normalizes the last
three into a reference Qwen accepts, so an upstream node that produced a file
can feed straight in. **Analyze document** takes up to 10 document URLs, or
local files (text-like files are read straight into the Text field; binaries
are inlined), or plain Text instead.

## Actions

| Method | Title |
|--------|-------|
| `qwen.ocr` | Extract text (OCR) |
| `qwen.analyze_document` | Analyze document |
| `qwen.translate_text` | Translate text |
| `qwen.translate_image` | Translate image |

Meta RPCs: `qwen.meta.account.list` (populates the connection drop-down in the
settings form), `qwen.meta.account.test` (validates the chosen connection).

The image-translation action is asynchronous on Qwen: the node submits the
task, then polls the status action at the interval the gateway's catalog
advertises (`asyncLifecycle.wait.intervalSeconds`) until it leaves the
`processing` state.

## Connection

The plugin stores **no** Qwen / DashScope credentials and reads no Alibaba
environment variables — there is no API key to paste. In the node's **settings**
form, press **List connections** to populate the drop-down live from Connect,
**pick** your connected Qwen account (or leave the default), **Test
connection**, and **Save**; the platform stores this as a reusable **settings
profile** supplied on every call as `body.settings`. The optional **Gateway**
field pins to one Connect connection when several are configured (hosted oomol
vs self-hosted); leave it empty to span all. One connected account can be
shared by many nodes, and rotating the key happens in the Connect page with no
plugin redeploy.

**Runtime credential:** this plugin publishes on `flomorphic.svc.oc.*`, and
that takes an **OPEN (multi)** runtime credential — a strict, plugin-scoped
credential cannot publish there (unlike the other `-oc` plugins, whose scoped
subjects a plugin-scoped token reaches).

## Install

```bash
git clone https://github.com/FloMorphic/qwen-oc
cd qwen-oc
cp .env.inflow.example .env.inflow   # PLUGIN_ID / INFRA_CRED / INFRA_URL
npm install && npm run build && npm start
```

The plugin must already be provisioned in a space — that is where `PLUGIN_ID`,
`INFRA_CRED` and `INFRA_URL` come from. See
[docs/build-a-plugin.md § Provision](../docs/build-a-plugin.md#1-provision-the-plugin).

**From FloMorphic:** define the plugin under **Extensions**, then either
download the filled-in `.env.inflow` and run the commands above, or run the
generated one-liner — it clones, starts, and injects `./plugin.sh` for
`start / stop / restart / status / logs / update`. See
[docs/run-a-plugin.md § Start from FloMorphic](../docs/run-a-plugin.md#start-from-flomorphic).

## Notes

- **Host files.** Local file paths are read by the plugin process and inlined
  into the NATS request (default limit 700 KB — the NATS `max_payload`
  budget). Set `QWEN_FILE_ROOTS` to the directories a flow may read (e.g. a
  scanner drop folder) on any shared host, and raise `QWEN_MAX_FILE_KB` only
  together with the NATS `max_payload`. Prefer a public URL for large scans.
- **Per-call deadline.** `REQ_TIMEOUT` (default 35s) bounds one proxy
  round-trip; OCR and document analysis on large inputs can be slower, so
  raise it for a slow gateway. Image translation polls, so only each poll is
  bounded by it.
- **Translation targets.** Qwen-MT rejects unsupported target languages with a
  gateway 400 — check the language is in the model's supported set before
  wiring a flow to it.
- **The `-oc` suffix** marks this as the OpenConnector-backed Qwen node — a
  future `qwen` plugin could talk to DashScope directly with its own key; the
  suffix keeps that door open.
