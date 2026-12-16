---
name: extransfer
description: Use the extransfer tools to merge, split or compress PDFs, convert images, clean or convert spreadsheets, run statistics on a CSV, convert Office documents, and to give files to a person as a share link. Use when the user wants a file processed or wants files sent to someone.
---

# extransfer

The extransfer MCP server gives you tools that process local files and a tool that turns files into a share link.

## Tools

- Find, then run. `extransfer_find_tools` searches the catalog: give it `query` (what the user wants, for example "pdf to word") and it returns the matching tools with their slug, credit cost and options. `extransfer_run` runs one by `tool` (the slug), with `files` and `options`. Pass local input files as absolute paths in `files`. Results are written to a temporary folder and the tool returns their paths. If you do not know the slug, find first; never guess options, read them from the answer of `extransfer_find_tools`.
- The old names `extransfer_<slug>` (for example `extransfer_merge_pdf`) still run when you call them, with the same options and cost, although they are not in the list. With `EXTRANSFER_TOOLS=all` set for the server, they are listed.
- `extransfer_send` uploads files and returns a share link a person can open to download them. By default the transfer is free: up to 20 files and 5 GB in total, kept for 7 days, no credits. Optional `message`, `senderName` and `password`. Larger or longer transfers cost credits: see "Paid transfers".
- `extransfer_result` returns the result of a job that another tool said is still running.
- `extransfer_credits` shows the credits left, the free ones of today apart from purchased ones. Call it before a large batch of processing calls.
- `extransfer_cancel` stops a conversion or AI document job that is waiting or running, by its job id, and gives its credits back. Use it only when the user asks to stop a job. It cannot be undone.
- `extransfer_transfers` lists the transfers the user's key made in the last 30 days (`action: "list"`), shows one with its files (`status`), or deletes one (`delete`). Delete only after the user has said which transfer, and never in bulk on your own.
- `extransfer_request` makes a request link: a person opens it and sends files to the user, with no account. The files are private to the user: read them with `extransfer_transfers` (`status`).

## When to use them

- The user asks for a PDF, image, spreadsheet, CSV or document operation that an `extransfer_<slug>` tool covers: that tool can do it.
- The user wants to give files to a person ("send this to Ana", "share these", "give me a link"): use `extransfer_send` and reply with the link. Mention how long the link works, and the password if you set one.
- To send a processed result, pass the result paths from the processing tool straight to `extransfer_send`.
- The user needs files from a person ("ask Ana for her contract", "get the scans from the client"): use `extransfer_request` and give the user the link to pass on. Do not ask the other person to make a share link first. Tell the user how long the link works. A free request is 5 GB, 20 files and 7 days; a larger or longer one is paid, so ask first (see "Paid transfers": the same quote and consent steps apply to a `plan` of `extransfer_request`). To look at what arrived, use `extransfer_transfers` with `status`.

## Paid transfers

- When the files do not fit a free transfer, or the user wants the link to work longer than 7 days, `extransfer_send` sends nothing and answers with a price in credits and a `quoteId`.
- Tell the user the price, the credits they have and how long the link will work, and wait for a clear yes. Then call again with the same files, the `plan` and the `quoteId`. Never choose a paid plan on your own, and never take an earlier yes for a new price.
- If the credits are too few, give the user the link from the answer. The credits they buy there arrive by themselves.
- If the answer names missing files, make the same call again with the same options: it sends only those and costs nothing more.

## Credits

- Without a login the free tier is 20 credits per network per day. With a login on this computer, calls use the credits of its key.
- The user logs in with `npx -y @extransfer/mcp@0.4.0 login` in a terminal: it opens the browser and waits for them. Running sessions use the login from the next call, no restart needed. `npx -y @extransfer/mcp@0.4.0 logout` ends it. Suggest it when a tool says that the login has ended, or when the user wants to use credits of their own. Let the user run it, and never ask for a key in the chat.
- Never spend credits on something the user did not ask for. Do not run a tool to explore or compare unless asked. Check the tool's cost first when a batch is large, and tell the user if the free allowance is not enough.
- Failed calls cost nothing.
- If the free allowance runs out, tell the user and give them the link from the tool's error. Do not log in, log out, or set up or change a key yourself.

## Care with files

- Only send files the user named or clearly meant. Never send secrets, credential files or whole folders on your own initiative.
- Anyone with the link can download the files, so set a `password` when the content is sensitive and tell the user.
