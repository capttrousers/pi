# Refactor: Move Provider SDKs to Optional Peer Dependencies

## What changed

Provider SDKs previously in `@earendil-works/pi-ai`'s `dependencies` are moved to `peerDependencies` (all `optional: true`) and `devDependencies`. They are added as pinned `dependencies` in `@earendil-works/pi-coding-agent`.

**Packages moved:** `openai`, `@anthropic-ai/sdk`, `@google/genai`, `@mistralai/mistralai`, `@aws-sdk/client-bedrock-runtime`, `@smithy/node-http-handler`

## Why

`pi-ai` is a library. Its provider modules are lazy-loaded at runtime — a consumer using only Anthropic never executes the OpenAI, Google, Mistral, or Bedrock code paths. But under the previous setup, installing `pi-ai` forced all five SDKs on every consumer unconditionally.

`pi-coding-agent` is the CLI distributor. It intentionally ships all providers and now owns those dependencies explicitly, which accurately reflects where the requirement lives.

## Three-way split

| Location | Purpose |
|---|---|
| `pi-ai` `peerDependencies` (optional) | Documents which SDKs are available; npm warns if a used one is missing |
| `pi-ai` `devDependencies` | Satisfies type checking (`tsgo`) and isolated package tests in the monorepo |
| `pi-coding-agent` `dependencies` (exact pins) | Guarantees all providers ship with the CLI; subject to existing shrinkwrap hardening |

## SDK weight — what consumers no longer pay for by default

| SDK | Own size | Notable transitives | Total |
|---|---|---|---|
| `openai` | 13MB, 2046 files | none | ~13MB |
| `@anthropic-ai/sdk` | 6.5MB, 941 files | `json-schema-to-ts` (lightweight) | ~7MB |
| `@google/genai` | 14MB, 25 files | `protobufjs` +3.1MB, `google-auth-library` +776KB | ~18MB |
| `@mistralai/mistralai` | 20MB, 4665 files | `zod` +5.1MB, `zod-to-json-schema` +620KB | ~26MB |
| `@aws-sdk/client-bedrock-runtime` + `@smithy/node-http-handler` | ~1.3MB | 38 packages across `@aws-sdk/*`, `@smithy/*`, `@aws-crypto/*` | ~12MB |

A consumer using only OpenAI-compatible providers installs one SDK (`openai`, 13MB, zero extra deps) and skips ~63MB of Google, Mistral, and AWS weight. A consumer using only Anthropic skips ~56MB.

## Runtime correctness

The lazy-load pattern in `register-builtins.ts` already handles missing SDKs gracefully — if a provider's SDK is not installed and that provider is invoked, the stream terminates with `stopReason: "error"` and a clear `errorMessage` rather than a hard crash. No new error handling was required.

## Supply chain hardening

No change to the existing hardening posture. The SDKs remain exact-pinned in `pi-coding-agent`'s `dependencies` and are captured in the regenerated `npm-shrinkwrap.json`.
