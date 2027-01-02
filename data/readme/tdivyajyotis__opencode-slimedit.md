# @tdivyajyotis/opencode-slimedit

An [OpenCode](https://opencode.ai) V2 plugin that trims the fixed per-call token overhead of the built-in tools, and lets the model edit by line range instead of pasting exact text.

## What it does

1. **Shorter tool descriptions** — replaces the verbose built-in descriptions for `read`, `edit`, `write`, `shell`, `glob`, `grep`, `webfetch`, `apply_patch`, `list`, `compress`, `execute`, `subagent`, `question`, `skill` and `websearch` with shorter versions. Two presets:
   - `moderate` (default): keeps the critical semantics (read offset/limit, edit uniqueness + `replaceAll`, shell `workdir`/`timeout`/`background`, the compress placeholder/boundary-ID rules, execute's no-imports/no-timers rule, subagent's background/sessionID/no-polling rules).
   - `aggressive`: the original openslimedit 3–6 word descriptions.
2. **Strips parameter descriptions** — parameter-level `description` text is removed from the tool schemas (names, types and required fields are untouched). Works for plain JSON schemas and for Effect codec schemas (OpenCode 2.7+ built-ins), whose AST is rebuilt without annotation descriptions; validation behavior is unchanged. Disable with `"stripParamDescriptions": false`.
3. **Compact read output** — read results show project-relative paths instead of absolute ones, and legacy read footers/type tags are stripped. Directory reads are left alone.
4. **Line-range edits** — `oldString` may be a line range like `"55-64"` (or a single line, `"187"`). The plugin expands it to the actual lines before the edit runs. Safety guards:
   - Expansion is refused unless the file was read through the read tool earlier in the **same OpenCode session** **and** its content hash is unchanged since (stale-file guard; one session's read — e.g. a subagent's — never vouches for another's line numbers).
   - Out-of-range or reversed ranges are left unchanged.
   - Under the `moderate` preset, spans over 30 lines are refused (reproducing many intervening lines in `newString` rarely saves anything).
   - CRLF/LF line endings are preserved.
5. **Terse edit confirmations** — successful edit results collapse to `OK`.

## Measured savings

From `scripts/measure.mjs`, which runs this plugin's transform against a snapshot of the current built-in tool schemas (`opencode api get` context-usage endpoint, `includeText=true`) and counts description + input-schema characters for the tools it modifies. Tokens are approximated as chars / 3.5.

| Preset | Before | After | Saved chars | ≈ tokens saved per model call |
|---|---|---|---|---|
| moderate | 13,747 | 5,195 | 8,552 | ~2,443 |
| aggressive | 13,747 | 3,090 | 10,657 | ~3,045 |

(Totals cover the tools the plugin modifies, on an OpenCode 2.7.0 snapshot captured under the previous version — so savings for its original six tools count only remaining parameter-description stripping there; true savings vs. stock descriptions are larger. The three largest wins are `compress`, `subagent` and `execute` — note `execute`'s share is hypothetical on 2.7.0 since that tool is synthesized at prompt-assembly and cannot be transformed there; see Limitations.)

These are fixed-overhead savings resent on every model call; the percentage of total tokens depends on session length and how much is prompt-cached. Reproduce anytime:

```sh
npm run measure
```

## Install

From npm:

```jsonc
// opencode.json(c)
{
  "plugins": ["@tdivyajyotis/opencode-slimedit"]
}
```

From a local checkout:

```jsonc
{
  "plugins": ["/absolute/path/to/opencode-slimedit"]
}
```

## Options

```jsonc
{
  "plugins": [
    ["@tdivyajyotis/opencode-slimedit", {
      "preset": "moderate",               // or "aggressive"
      "stripParamDescriptions": true      // default true
    }]
  ]
}
```

## Limitations

- Line-range expansion only works for files previously read with the read tool in the same OpenCode session (per-session hash guard) — exact-text edits always work as normal.
- Parameter-description stripping supports plain JSON schemas and Effect codec schemas. Any other/unrebuildable schema shape is left untouched (the plugin falls back to the original schema rather than failing tool registration).
- Unknown/absent tools are skipped; nothing is invented.
- In OpenCode 2.7.0 the `execute` (Code Mode) tool is synthesized by the server at prompt-assembly time rather than registered in the tool registry, so per the plugin API spec it cannot be transformed (verified: it appears in neither `editor.list()` inside a transform nor `ctx.tool.list()` outside one, and updates to missing names are ignored). Its preset entry is retained for environments where it is a normally registered tool; in 2.7.0 it is a harmless no-op.

## Development

```sh
npm install
npm run typecheck
npm test        # mock-context tests incl. a real Effect codec schema
npm run measure # schema-size snapshot for both presets
```

## Credits

- Original concept and aggressive descriptions: [ASidorenkoCode/openslimedit](https://github.com/ASidorenkoCode/openslimedit).
- V2 read-envelope handling inspired by [AndreasYNY/openslimedit-v2](https://github.com/AndreasYNY/openslimedit-v2).
- This is an independent rewrite for OpenCode V2 (`@opencode/plugin` 2.7.x), not affiliated with either project.

## License

MIT — see `LICENSE` (upstream copyright retained).
