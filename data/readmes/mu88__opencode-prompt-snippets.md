# Prompt Snippets for OpenCode Desktop

Reuse your configured prompt templates in OpenCode Desktop. Insert several snippets into one draft and send them as a single message. The full text stays visible in the conversation.

## Install

Add the package to `plugins` in `~/.config/opencode/opencode.json` (or your existing `opencode.jsonc`). Keep any existing entries:

```jsonc
{
  "plugins": ["@mu88/opencode-prompt-snippets"]
}
```

In OpenCode Desktop, enable **Prompt Snippets** under **Settings → Extensions → Plugins**. Requires GUI plugin contract `1.22`.

## Use

Type `@` followed by part of a command name, for example `@dele` for `team-delegate`. Use `@prompt:` to browse snippets or `@prompt:dele` for a targeted search. Select a suggestion to insert the template text at the cursor.

If a suggestion is missing, check that its template is defined under `commands` in `opencode.json(c)`. File references such as `{file:./prompts/review.md}` work; templates with argument placeholders or shell substitutions only work as slash commands.

## Development

Run `npm test`. To try a local checkout, run `opencode-desktop --plugin-dir ./gui` from the repository root.

[Do No Harm License](LICENSE.md)
