---
name: get-started
description: Start with Ridge, which builds interactive data apps (dashboards, also called ridges) from the user's datasets and shows them in the chat. Use when the user is new to Ridge or asks what it can do.
---

# Get started with Ridge

Ridge builds interactive data apps, also called dashboards or ridges, from the user's datasets. A data app opens as an interactive view in the chat, where the user can filter it and click its charts.

A good first step depends on what the user has:

- **Existing data apps:** show them with `pick_ridge`. It opens a visual picker, so don't repeat its list in text. To open one data app, use `show_ridge`.
- **A dataset but no data app yet:** find the dataset with `list_datasets`, then build with `build_new_ridge`, passing the user's own words about what they want to learn. The build agent may ask questions; relay them to the user and send the answers with `continue_ridge_turn`. When the build finishes, show the draft with `show_ridge`.
- **No data yet:** add a file with `upload_dataset`, or connect a warehouse or object store with `connect_data`. The user enters the connection's secrets in a card; never ask for a secret in the chat.

Which of these tools are available depends on the user's Ridge role and the access they granted when connecting Ridge.

Changes to a data app are saved as a draft that viewers don't see until it is published with `publish_ridge`.
