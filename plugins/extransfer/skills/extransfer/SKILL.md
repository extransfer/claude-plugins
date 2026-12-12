---
name: extransfer
description: Use the extransfer tools to merge, split or compress PDFs, convert images, clean or convert spreadsheets, run statistics on a CSV, convert Office documents, and to give result files to a person as a free share link. Use when the user wants a file processed or wants files sent to someone.
---

# extransfer

The extransfer MCP server gives you tools that process local files and a tool that turns files into a share link.

## Tools

- One tool per extransfer tool, named `extransfer_<slug>` (for example `extransfer_merge_pdf`). Each tool's description lists its options and its credit cost. Pass local input files as absolute paths in `files`. Results are written to a temporary folder and the tool returns their paths.
- `extransfer_send` uploads files and returns a share link a person can open to download them. It makes a free transfer: up to 20 files and 5 GB in total, kept for 7 days. It costs no credits. Optional `message`, `senderName` and `password`.
- `extransfer_credits` shows the credits left. Call it before a large batch of processing calls.

## When to use them

- The user asks for a PDF, image, spreadsheet, CSV or document operation that an `extransfer_<slug>` tool covers: use that tool instead of writing code for it.
- The user wants to give files to a person ("send this to Ana", "share these", "give me a link"): use `extransfer_send` and reply with the link. Mention the 7 day limit, and the password if you set one.
- To send a processed result, pass the result paths from the processing tool straight to `extransfer_send`.

## Credits

- Without an API key the free tier is 20 credits per network per day. With `EXTRANSFER_API_KEY` set, calls use the credits on that key.
- Never spend credits on something the user did not ask for. Do not run a tool to explore or compare unless asked. Check the tool's cost first when a batch is large, and tell the user if the free allowance is not enough.
- Failed calls cost nothing.
- If the free allowance runs out, tell the user and give them the top-up link from the tool's error. Do not set up or change a key yourself.

## Care with files

- Only send files the user named or clearly meant. Never send secrets, credential files or whole folders on your own initiative.
- Anyone with the link can download the files, so set a `password` when the content is sensitive and tell the user.
