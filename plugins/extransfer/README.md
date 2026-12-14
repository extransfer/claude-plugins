# extransfer

Work on files and send them to people from Claude Code. The plugin adds the [extransfer](https://extransfer.com) tools: merge, split and compress PDFs, convert images, clean and convert spreadsheets, run statistics on a CSV, convert Office documents, and turn files into a share link. You do not need an account.

## Install

Type this in Claude Code:

```text
/plugin install extransfer --marketplace extransfer/claude-plugins
```

It needs Claude Code 2.1.275 or later. With an older version, run `/plugin marketplace add extransfer/claude-plugins` first, then `/plugin install extransfer@extransfer`.

## Try it

- "Merge these two PDFs and send me a link."
- "Compress report.pdf and tell me how much smaller it got."
- "Turn this CSV into an Excel file."

## What the plugin contains

- A local MCP server, the npm package [`@extransfer/mcp`](https://www.npmjs.com/package/@extransfer/mcp) at exactly version 0.3.0. Claude Code starts it with `npx`, which downloads it from the public npm registry the first time. It needs Node 20.3 or later.
- One skill that tells Claude when the tools fit and how to use them.

There are no hooks, no commands and no agents.

## What it sends, stores and reads

- The server reads only the files that are named in a tool call. It uploads them over HTTPS to `api.extransfer.com`, where the work is done. Files that you send as a link go straight to our storage at `r2.cloudflarestorage.com`.
- Files you process with this plugin, and their results, are deleted from the server within 10 minutes of processing. Files you send as a link are kept for 7 days, or longer if you choose a paid transfer, and are then deleted.
- Results are written to a temporary folder on your computer. They stay there until you delete them.
- For each call the API keeps a short record: the tool, the cost, the duration, the result, and the number and size of the files. It keeps no file names and no file content in that record.
- Two tools, Summarize PDF and Translate PDF, pass the text of the document to an AI provider for that one request. It is not used for training.
- If you log in, the login is saved in your user folder, readable only by you.
- The plugin sends nothing to any other service.

Anyone who has a share link can download the files, so set a password for anything private. Read the [privacy policy](https://extransfer.com/privacy/) and the [terms](https://extransfer.com/terms/).

## What it costs

- Sending files is free for up to 20 files and 5 GB per transfer. A larger transfer, or a link that works longer, costs credits: Claude tells you the price first, and nothing is sent until you agree.
- The other tools use credits. You get 20 free credits a day without an account. Most tools cost 1 credit, Office and PDF/A converters 3, and an AI summary or translation 5 for each 20 pages or 60,000 characters. A call that fails costs nothing.

## Log in, if you want your own credits

Run this once in a terminal. It opens your browser, where you start with a free key or choose one you have.

```sh
npx -y @extransfer/mcp@0.3.0 login
```

To end the login, run the same command with `logout` in place of `login`.

## If something does not work

- The tools do not appear: run `/reload-plugins`, then `/mcp`, and look at the line for extransfer. Check that `node --version` shows 20.3 or later.
- A tool says that the free credits are used up: they come back at midnight UTC.
- Anything else: write to support@extransfer.com.
