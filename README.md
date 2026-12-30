# The Optimized Operations HQ

A dashboard template from [The Optimized CEO](https://www.theoptimized.ceo/guides). The board brings your operations into one place: SOPs, team and client work, hours, tools, KPIs, actions and Syncs. This is the starter version, not a live client account.

## Start here

1. Select **Code → Download ZIP**, unzip it, and open `dashboard.html` in your browser. It starts blank so you can make it yours. The browser saves your own entries locally when storage is available.
2. Follow the built-in four-step setup. Add your business context and tools, configure the sections you actually need, and set up one agent that reports to Syncs.
3. For a Claude-based shared dashboard, upload `dashboard.html` to your own Claude project and ask Claude to create a private artifact with the database capability if your account supports it. Confirm it actually saves and reads your records; a downloaded standalone file is not a shared database.
4. Tell each scheduled agent where the private dashboard/artifact is, which source it is authorized to read, which collection to update and what to report to Syncs. Use the template's copyable prompts and edit their placeholders yourself.
5. Test one harmless read-only or dummy run first. Check that the actual scheduled runner can write the intended dummy record into the right private section and Syncs and that it survives a reload; if the runner lacks access, keep the workflow read-only until fixed.

### A prompt to get started

> I downloaded The Optimized Operations HQ from https://github.com/advancewithada-sketch/optimized-operations-hq. I will attach dashboard.html from the extracted folder to my own private Claude project, or select that file through its GitHub integration if available. Read the authorized file and help me set up my own private copy. Ask which sections and tools I use; don't enable any integrations until I authorize the specific source and destination. Use the existing setup steps, collection names and Syncs. Start blank, test with dummy records, and tell me which parts work locally, which require a database, and which still need an agent or connection. Never put API keys or real client data in a public repository.

This is an empty starter template, not an active integration. Claude/database and scheduling availability depend on your account and environment. Keep client data, credentials and artifacts private. Do not connect more tools or pay for an upgrade just to try the layout.

Made by Ada, Fractional COO, at [The Optimized CEO](https://www.theoptimized.ceo).