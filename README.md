# Ridge AI plugin for Claude

The Ridge AI plugin for Claude: the Ridge AI connector plus skills for getting started and for preparing data. The plugin itself lives in [`ridge-ai/`](ridge-ai/); see its [README](ridge-ai/README.md).

## Install

- **claude.ai, Claude Desktop and Cowork:** add Ridge AI from the plugin directory.
- **Claude Code:**

  ```sh
  claude plugin marketplace add ridge-ai/claude-plugin
  claude plugin install ridge-ai@ridge
  ```

## Release

Raise `version` in `ridge-ai/.claude-plugin/plugin.json` with every release, or installed copies won't update. Check the plugin before pushing:

```sh
claude plugin validate --strict ridge-ai
claude plugin validate --strict .claude-plugin/marketplace.json
```
