[中文](README.md) · **English**

![Agent Workbench Template · Host-agnostic side-panel starter kit](assets/readme/hero-en.webp)

# Agent Workbench Template

Filter documents, read Markdown, and take notes in an agent side panel. Open an item and the reader takes over the full width. Your notes appear above the source and live in a separate JSON file.

**Web** runs on Node.js 18+ with no package installation or build step. The repo includes an **OpenChamber** extension. **DSH / OpenCode** integrations require your own host adapter.

<details>
<summary>View 1000px library &amp; 420px note-editing screenshots (fictional Chinese demo data)</summary>

[![A 1000px library on the left and a 420px panel editing notes on the second item on the right](assets/readme/workbench.png)](assets/readme/workbench.png)

*Click to enlarge. Both screenshots show the web app with its Chinese UI and fictional Chinese demo data. The panel on the right shows the second item in the list.*

</details>

| View | What you can do |
| --- | --- |
| [Today](examples/screenshots/today-1000.png) | Check recent additions, pending reviews, and upcoming deadlines. The demo uses the latest publication date in the index as its reference date. |
| [Library](examples/screenshots/library-420.png) | Combine jurisdiction and document type, then narrow by status or date. Open a result to take notes alongside the source. |
| Reports | Read weekly reports and topic briefs, or copy the full text. |
| Settings | Check file paths, keyboard shortcuts, and host support for chat and clipboard access. |

## Five-minute quick start

Run this from the repository root and leave the terminal open.

```bash
node server/server.mjs
```

Open <http://127.0.0.1:8787> and try these four steps with the sample data.

1. Check **Today** (今日). You should see 4 new items in the last 14 days, 2 pending reviews, and 1 deadline within 7 days.
2. Open **Library** (资料库). Select **示例市** (Example City) in the first row and **申报** (applications) in the second. You should see one result, a call for smart manufacturing pilot projects.
3. Open the notice and click **编辑** (Edit). Under **判断** (Assessment), write “Check the self-funding requirement before applying.” Press `Ctrl+S` or `⌘S` to save.
4. Narrow the window to 420px and press `Esc` to return to the list. Reload the page and reopen the notice to check that your note is still there.

Compare `items["ex-002"]` in [annotations.json](workbench/annotations.json) with the [original notice](workbench/items/ex-002/content.md). The source stays unchanged.

## Architecture and host contract

![The UI calls adapters through window.workbenchHost. Adapters read content.md and store editable notes by item ID in annotations.json.](assets/readme/architecture.en.svg)

[core/app.js](core/app.js) renders the UI. To connect a host, set `window.workbenchHost` before the app runs. [core/host.js](core/host.js) checks for all 11 methods in the [host contract](docs/host-api.md). If the object or any method is missing, the app falls back to the built-in web adapter.

| Integration | Files and chat |
| --- | --- |
| Web | The [local server](server/server.mjs) reads sources via `GET /api/item/:id` and atomically replaces the full annotation file via `PUT /api/annotations`. Chat actions copy text to the clipboard for you to paste into a conversation. |
| [OpenChamber](adapters/openchamber/README.md) | Follow the extension guide to build and load it from its local folder. Use the repo root as the project root. The [standalone panel](examples/screenshots/openchamber-420.png) uses host APIs to access files and draft or send messages. Saving also writes a Markdown copy to `workbench/_notes/<id>.md`. |
| [DSH / OpenCode / custom hosts](adapters/README.md) | Reuse the local server with `window.WorkbenchHost.createWebHost()` and override just `sendToAgent`, or implement the full contract to use host files directly. |

## Use your own data

For a research library, keep the four views and change the two filters to topic and publication type.

1. In [workbench/config.json](workbench/config.json), update the title, labels, and `dimensions`. Set `types` to papers, posts, and reports. Set `statuses` to unread, reading, and finished. Update `today.pendingStatuses` to match.
2. Give each entry in [workbench/index.json](workbench/index.json) a stable `id`, values for both filter fields, and a status. Set `content_path` to the relative path `items/<id>/content.md`.
3. Put the Markdown source at that path and add literature reviews to [workbench/reports.json](workbench/reports.json). Keep IDs stable when refreshing the index so notes stay attached to the right papers.

**For policy monitoring**, use the [policy-monitor-workflow](https://github.com/Fanghj256/policy-monitor-workflow) [export script](https://github.com/Fanghj256/policy-monitor-workflow/blob/main/scripts/export_workbench.py). Export to a separate directory first, then refresh the index, sources, and reports. Keep your local config and merge notes by ID. The export includes its own `annotations.json`, so copying the whole directory over yours can erase local edits.

## Fit and limits

This template suits one person tracking policies, reviewing leads, or keeping reading notes on a local machine. It uses JSON and Markdown files and has no database or full-text search engine.

- The server binds to `127.0.0.1` by default and has no authentication. Keep it local.
- Each save replaces the entire annotation file. There is no editing lock, so a second window can overwrite changes from the first.

## Documentation

The linked guides and prompts are in Chinese.

| Task | References |
| --- | --- |
| Run and troubleshoot | [Setup](SETUP.md) · [Security](SECURITY.md) |
| Connect a host | [Adapter examples](adapters/README.md) · [API and error handling](docs/host-api.md) |
| Replace the sample data | [Fields and validation](docs/data-contract.md) · [Six customization examples](docs/customization.md) |
| Change the UI | [Design decisions](docs/design-principles.md) · [Lessons learned](docs/lessons.md) |
| Build and review with an agent | [Build prompt](prompts/build-workbench.md) · [Review checklist](prompts/review-workbench.md) · [Redaction prompt](prompts/desensitize.md) |

## Licenses

Code uses [MIT](LICENSE), documentation, diagrams, and prompts use [CC BY 4.0](LICENSE-docs), and sample data uses [CC0](LICENSE-data). The bundled markdown-it library retains its [MIT license](core/vendor/markdown-it.LICENSE).
