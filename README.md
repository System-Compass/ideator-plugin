# ideator-plugin, skill-only version

This branch holds the version of the Ideator plugin that is submitted to Claude's plugin directory. It has one skill, `report`, and no connector, so you connect Claude to [Ideator](https://system-compass.com) from the app itself. [The plugin's README](plugins/ideator/README.md) says how.

The full plugin, which brings its own connector and also works in Codex, is on the [`main` branch](https://github.com/System-Compass/ideator-plugin/tree/main). To install the plugin from this repository, follow the steps there.

## Repository layout

| Path | What it is |
| --- | --- |
| `.claude-plugin/marketplace.json` | The Claude Code marketplace, which lists the plugin. |
| `plugins/ideator/.claude-plugin/plugin.json` | The plugin manifest. |
| `plugins/ideator/skills/report/SKILL.md` | The `report` skill. |
| `plugins/ideator/.claude-plugin/icon.png` | Ideator's icon. |

Keep this branch's version lower than the version on `main`, so that moving the directory listing to `main` is an update. To check the files, run `claude plugin validate .` and `claude plugin validate plugins/ideator --profile directory --strict`.

## License

The plugin is under the MIT license. See [LICENSE](LICENSE).
