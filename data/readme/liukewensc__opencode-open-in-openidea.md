# Open in OpenIDEA for OpenCode Desktop

`@liukewen/opencode-open-in-openidea` is a small GUI-only plugin for OpenCode Desktop. It adds **在 OpenIDEA 中打开** / **Open in OpenIDEA** to the project menu's path submenu — the same submenu that has *Copy path*, *Show in File Explorer*, and *Open in Sublime Text*.

The menu entry opens the project through OpenIDEA's own recent-project route, which follows **Settings › Appearance & Behavior › System Settings › Project › Open project in** in OpenIDEA:

- `ask` — OpenIDEA shows its own dialog (New Window / This Window / New Tab);
- `tab` — opens a project tab in the current window;
- `new` — opens a new window;
- `same` — replaces the current window's project.

With the default `ask`, pick **New Tab** and tick *Don't ask again* once; after that this menu entry opens tabs directly. To make it a tab immediately, set **Open project in** to **New Tab** in OpenIDEA.

## Install

```sh
opencode plugin add @liukewen/opencode-open-in-openidea
```

Or add it to the `plugins` array in your global `~/.config/opencode/opencode.jsonc`:

```jsonc
{
  "plugins": ["@liukewen/opencode-open-in-openidea"]
}
```

Configure it in the **global** `opencode.json(c)` so the desktop app picks up its GUI part in every window.

## Requirements

- Windows
- OpenCode Desktop
- OpenIDEA with its shell command installed (`openidea` on `PATH`, usually `%LOCALAPPDATA%\OpenIDEA\bin\openidea.cmd`). If it is not on `PATH`, install it from OpenIDEA's menu: **Tools › Install 'openidea' Command**.

## How it works

The window menu calls a small IPC method provided by the plugin's main process. Main resolves the `openidea.cmd` shim to `openidea.exe` and spawns:

```text
openidea.exe --open-recent <directory>
```

`--open-recent` is OpenIDEA's recent-project route (the same entry its Windows Jump List uses). It applies the IDE's "Open project in" setting, including the project-tab choice.

The bundle (`gui-experimental.cjs`) is a single prebuilt CommonJS file and has no runtime dependencies: `solid-js/web`, `@opencode/plugin/gui`, `effect` and the Node built-ins are provided by the OpenCode Desktop host at runtime.

## Development

```sh
npm test
npm run pack:check
```

`npm test` syntax-checks the bundle and runs a fake-host test that exercises the menu item, the IPC method, the `where openidea` shim resolution, and the error toast.

While developing against a local checkout:

- UI-only changes (`setup`, menu labels): use **Settings → Extensions → Plugins → Reload** for this plugin.
- Changes to `main(ctx)`, `Ipc.define`, or the IPC input schema: fully quit OpenCode Desktop (tray → Quit) and start it again. The plugin's Main part is loaded once at app startup; a window reload keeps the old Main and can fail with schema errors.

## Remove

```sh
opencode plugin remove @liukewen/opencode-open-in-openidea
```

Or delete its entry from `~/.config/opencode/opencode.jsonc`.

## Files

- `gui-experimental.cjs` — the GUI bundle run by OpenCode Desktop
- `package.json` — names the plugin and points at the GUI bundle
- `test/bundle.test.cjs` — fake-host test (not shipped in the npm package)

## License

MIT
