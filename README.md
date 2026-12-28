# lunaspec V2.1

Client-side Luau obfuscator, round-trip deobfuscator, and live file explorer built with React, TypeScript, Vite, and Express. Processing runs locally in browser memory.

## Features

- **Luau Obfuscator** — lexical scope identifier mangling, shuffled nibble-pool string encryption, algebraic/`bit32` constant splitting, statement-split dynamic state machines, anti-tamper sealing, and lean 1-line compact output.
- **Deobfuscator** — round-trip inspection and structure recovery for protected Luau builds.
- **Workspace/files Explorer** — hierarchical explorer wired directly to live Studio input/output, editable `options.config.json`, saved build history, app source inspection, and one-tap `.zip` export.
- **History & Presets** — local build history and ready-to-use Luau script templates.

## Project Structure

- `src/lib/` — obfuscator (`luauObfuscator.ts`) and deobfuscator (`luauDeobfuscator.ts`) engines
- `src/components/` — UI platforms, editors, and the Workspace/files explorer
- `src/data/` — built-in Luau presets
- `Workspace/` — live Studio source script and custom user files
- `ProtectedStorage/` — latest obfuscated output and exported build history
- `config/` — live `options.config.json` snapshot
- `server.ts` — Express backend server
- `security_spec.md` — threat model and protection spec

## Getting Started

```bash
npm install
npm run dev
