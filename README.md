# Lodestone Community Plugins

The community plugin registry for [Lodestone](https://github.com/pikzelperfekt), the
Mac-native Minecraft launcher. The app's **Plugins → Browse** page reads
[`community-plugins.json`](./community-plugins.json) and installs each plugin from its
GitHub release.

## Submit a plugin

1. Publish your plugin to a public GitHub repo with a **Release** whose assets include
   `manifest.json` and `main.js` (plus any themes/assets).
2. Open a PR adding an entry to `community-plugins.json`:

```json
{
  "id": "your-plugin-id",
  "name": "Your Plugin",
  "author": "you",
  "description": "What it does.",
  "repo": "you/your-plugin"
}
```

See the in-app **Plugin API docs** for how to build one. Plugins declare permissions
(`network`, `instances`, `launch`, `storage`, `ui`) which users see before enabling.
