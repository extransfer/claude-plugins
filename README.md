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

- Sending files is free: up to 20 files and 5 GB per transfer, kept for 7 days. Add a password if you want one. A larger transfer, or a link that works longer, costs credits: Claude tells you the price first.
- The other tools use credits. Without a key or a login you get 20 free credits per network per day. Most tools cost 1 credit, Office and PDF/A converters 3, an AI summary or translation 5 for each 20 pages or 60,000 characters. Failed calls cost nothing.
- Credit packs: 1,000 credits for 9 USD or 10,000 for 49 USD at [extransfer.com/api](https://extransfer.com/api/), bought once, no account.

## Use your own credits

Log in once in a terminal. It opens the browser, where you start with a free key or pick one you have:

```sh
npx -y @extransfer/mcp@0.4.0 login
```

All your sessions on this computer use the login from their next call, with no key to copy and no restart. `npx -y @extransfer/mcp@0.4.0 logout` ends it.

## What happens to your files

The tools run on the extransfer API, so the files you pass to them are uploaded for processing. Files you send are stored until the transfer expires, then deleted. Anyone with the link can open it, so set a password for anything private. See the [privacy policy](https://extransfer.com/privacy/).

Questions or problems: support@extransfer.com
