<p align="center">
  <a href="https://tabletist.com/"><img src="https://raw.githubusercontent.com/tabletist/tabletist/main/assets/icon/tabletist-256.png" width="88" height="88" alt=""></a>
</p>

<h1 align="center">Tabletist</h1>

<p align="center">
  <strong>A database client for you and your agents.</strong><br>
  A native desktop app for you. A CLI for your coding agents.<br>
  Shared database connections, permissions you control and changes you approve.
</p>

<p align="center">
  <strong><a href="https://tabletist.com/download/">Download Tabletist</a></strong> ·
  <a href="https://tabletist.com/getting-started/">Getting started</a> ·
  <a href="https://tabletist.com/command-line/">CLI guide</a> ·
  <a href="https://github.com/tabletist/tabletist">Source code</a> ·
  <a href="https://github.com/tabletist/tabletist/releases">Releases</a>
</p>

Tabletist is a free, open-source database client for macOS, Windows and Linux. It's built in Rust with egui and released under the [MIT license](https://github.com/tabletist/tabletist/blob/main/LICENSE).

**In the desktop app**, join a spreadsheet to a live PostgreSQL table, find the slowest step in a query or [review the SQL](https://tabletist.com/editing-data/) before you save. If someone else changed a row, compare the original, their change and your edit side by side.

**On the command line**, your [coding agent](https://tabletist.com/agents/) uses a saved connection without needing the database password. You choose which tables and values it can read. If you let it [propose a change](https://tabletist.com/proposed-changes/), you review the rows and approve or reject it in the app.

> In 0.11.2, agents have read-only access over MCP. To try CLI queries and proposed changes, [build from source](https://tabletist.com/build-from-source/) on `main`.

[![Tabletist on macOS showing the Bookshop database, a price edit, the proposed SQL and a conflicting change.](https://raw.githubusercontent.com/tabletist/tabletist/main/assets/screenshots/macos-core-loop.webp)](https://tabletist.com/)

**Try it without a database.** After installing Tabletist, run `tabletist --demo`. Open the `big` table to sort and filter 100,000 rows in a temporary SQLite database. Your saved connections stay untouched.

## Get involved

- [Ask a question or share how you use Tabletist](https://github.com/tabletist/tabletist/discussions)
- [Report a bug or request a feature](https://github.com/tabletist/tabletist/issues)
- [Build Tabletist from source](https://tabletist.com/build-from-source/)
