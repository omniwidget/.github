# omniwidget

**Write a widget once as semantic HTML. Show it natively everywhere.**

omniwidget turns one widget source — semantic HTML plus declarative `<ow-data>` loaders — into native widgets across macOS & iOS WidgetKit, a floating macOS companion app, Raycast, Adaptive Cards (Windows Widgets, Teams, Outlook), and live streaming previews inside agent chats over MCP Apps.

## Quick start

```sh
# macOS: install standalone CLI + companion app, then configure all your agents
brew install omniwidget/tap/omniwidget && omniwidget setup

# Any platform (via npm / bunx)
npx omniwidget@latest setup

# Build macOS & iOS WidgetKit apps from source
git clone https://github.com/omniwidget/omniwidget.git && cd omniwidget && ./scripts/install.sh
```

`omniwidget setup` installs the `omniwidget` skill and registers the MCP server across Claude Desktop, Claude Code, Codex, Cursor, OpenCode, Pi, and Antigravity without touching unrelated settings.

## Surfaces

| Surface | Status |
|---|---|
| **MCP Apps (chat previews)** | Live streaming preview + `create_widget` / `update_widget` / `screenshot_widget` |
| **macOS WidgetKit & Companion** | Native SwiftUI widgets, background XPC agent, floating panels |
| **iOS WidgetKit** | Home & Lock Screen widgets, on-device JSC engine, Mac LAN sync |
| **Raycast** | Extension generator mapping IR onto Raycast widget templates |
| **Adaptive Cards** | Bidirectional (Windows Widgets, PWA widgets, Teams, Outlook) |
| **A2UI** | Input adapter for Google's agent-to-UI JSON format |

## Links

- **Live demo & documentation**: [omniwidget.github.io/omniwidget](https://omniwidget.github.io/omniwidget/)
- **Source & issues**: [omniwidget/omniwidget](https://github.com/omniwidget/omniwidget)
- **Homebrew tap**: [omniwidget/homebrew-tap](https://github.com/omniwidget/homebrew-tap)
