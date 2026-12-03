# Ridge AI

Ridge turns tabular data into interactive data apps and dashboards that stay fast on millions of rows. This plugin connects Claude to Ridge and adds skills for getting started and for preparing data.

## What's included

- **Ridge AI connector**: the hosted Ridge MCP server. Build a data app from a dataset, open it as an interactive view in the chat, ask for changes, publish it, and create embed links. You can also upload files, connect a warehouse or object store, and set refresh schedules.
- **`get-started` skill**: helps new users take a first step, depending on whether they already have data apps, a dataset, or no data yet.
- **`data-prep` skill**: guides you through turning raw or event-level data into a "gold" table that fits in the browser and serves the analysis you want. You build it in your own warehouse (BigQuery, Snowflake, Databricks and others) or as a Parquet file on your machine.

## Getting started

1. Install the plugin: add Ridge AI from the plugin directory in claude.ai, or in Claude Code run:

   ```
   /plugin install ridge-ai --marketplace ridge-ai/claude-plugin
   ```

2. Connect the Ridge AI connector and sign in with your Ridge account. You choose what access to grant at sign-in.
3. Ask Claude, for example: "Show me my Ridge dashboards", or "Help me prepare our orders table for a Ridge dashboard."

You need a Ridge account. Learn more at [ridgedata.ai](https://ridgedata.ai).

## Data and privacy

- The connector talks only to `https://app.ridgedata.ai/api/v1/mcp`, and only after you sign in.
- Build and edit requests, together with the dataset's profile, are processed by third-party AI model providers acting as Ridge's subprocessors.
- Data apps load their data into your browser, so exploring stays on your device.
- Ridge never deletes a data app or dataset from the chat.
- The data prep skill runs no code of its own. Claude uses your own tools to work on your data, in your warehouse or on your machine.

See the [privacy policy](https://www.ridgedata.ai/privacy) and the [terms](https://app.ridgedata.ai/eula). For help, visit [support.ridgedata.ai](https://support.ridgedata.ai).
