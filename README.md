# extransfer for Claude Code

Give Claude Code the [extransfer](https://extransfer.com) tools: merge, split and compress PDFs, convert images, clean and convert spreadsheets, run statistics on a CSV, convert Office documents, and send files to a person as a share link. No account is needed.

## Install

```sh
claude plugin marketplace add extransfer/claude-plugins
claude plugin install extransfer@extransfer
```

Inside a session, use `/plugin marketplace add extransfer/claude-plugins` and `/plugin install extransfer@extransfer`.

The plugin starts the [`@extransfer/mcp`](https://www.npmjs.com/package/@extransfer/mcp) server with `npx`, so Node 20.3 or later is needed.

## Try it

- "Merge these two PDFs and send me a link."
- "Compress report.pdf and tell me how much smaller it got."
- "Turn this CSV into an Excel file."

## What it costs

- Sending files is free: up to 20 files and 5 GB per transfer, kept for 7 days. Add a password if you want one.
- The other tools use credits. Without a key or a login you get 20 free credits per network per day. Light tools cost 1 credit, Office and PDF/A converters 3, AI document summary or translation 5 per document unit. Failed calls cost nothing.
- Credit packs open soon at [extransfer.com/api](https://extransfer.com/api/).

## Use your own credits

Log in once in a terminal. It opens the browser, where you start with a free key or pick one you have:

```sh
npx -y @extransfer/mcp@latest login
```

All your sessions on this computer use the login from their next call, with no key to copy and no restart. `npx -y @extransfer/mcp@latest logout` ends it. This needs `@extransfer/mcp` 0.2.0 or later.

If you would rather use a key directly, export it before starting Claude Code. It is used instead of the login:

```sh
export EXTRANSFER_API_KEY=exk_your_key
```

## What happens to your files

The tools run on the extransfer API, so the files you pass to them are uploaded for processing. Files you send are stored until the transfer expires, then deleted. Anyone with the link can open it, so set a password for anything private. See the [privacy policy](https://extransfer.com/privacy/).

Questions or problems: support@extransfer.com
