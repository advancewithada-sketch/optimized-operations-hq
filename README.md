# The Optimized Operations HQ

A dashboard template from [The Optimized CEO](https://www.theoptimized.ceo/guides). The board brings your operations into one place: Tasks, SOPs, meeting decisions and actions, team capacity, client hours, tool renewals, KPIs and Syncs. This is the starter version, not a live client account.

## Start here

1. Select **Code → Download ZIP**, unzip it, and open `dashboard.html` in your browser. It opens in Setup mode. Sample data is fictional, read-only and separate from your own entries. The public/downloaded preview saves your setup locally when storage is available; this is not a finished shared system.
2. Select **Build this with AI**, copy the starter prompt, then open ChatGPT, Claude, or another compatible AI assistant and paste it. Follow the built-in four-step setup. Add your business context and tools, configure the sections you actually need, and set up one agent that reports to Syncs.
3. For a finished shared dashboard, use a Google Sheet you own as the source of truth. Ask your AI to map the columns and explain how the private deployment, authorized Sheets connection and sync verification will work. Only connect the specific sources you approve; the downloadable template has no configured OAuth connection. Confirm real reads/writes with a dummy record before relying on it.
4. Tell each scheduled agent where the private dashboard/artifact is, which source it is authorized to read, which collection to update and what to report to Syncs. Use the template's copyable prompts and edit their placeholders yourself.
5. Test one harmless read-only or dummy run first. Check that the actual scheduled runner can write the intended dummy record into the right private section and Syncs and that it survives a reload; if the runner lacks access, keep the workflow read-only until fixed.

### A prompt to get started

> Help me create my own Operations HQ from https://github.com/advancewithada-sketch/optimized-operations-hq. Clone or download the template; ask about my brand, team, workflows, tools and KPIs. Use synthetic examples first and my own Google Sheet as the finished system's source of truth. Show me proposed changes and wait for explicit approval before any authorized connection, publication, schedule or action. Never ask for keys in chat or publish private metrics. Test data freshness, isolation, desktop/mobile layout and failure handling before deployment.

This is an empty starter template, not an active integration. Database access, connectors and scheduled-agent availability depend on your chosen AI workspace and account; verify each capability before relying on it. Keep client data, credentials and artifacts private. Do not connect more tools or pay for an upgrade just to try the layout.

Made by Ada, Fractional COO, at [The Optimized CEO](https://www.theoptimized.ceo).
The rotating black wireframe octahedron offers practical setup guidance in speech bubbles. Use the green **Done** control to hide setup markers and **Show setup** to bring the guides back; hiding them never verifies a connection or changes your data.


## Explore the fictional studio

Select Sample data to open Tasks first. Twelve fictional tasks include routine admin, invoicing, payroll, month-end close, meeting-derived actions and monthly SOP reviews. Search or filter by owner, status, type and due range; select a task to view its details, and follow related SOP links. SOP Watch illustrates a weekly evidence review: drift, recurring questions that need a new SOP, and monthly reviews due. The sample also shows five team members, four client hour recaps, six tools and five KPIs. All sample records and Syncs are illustrative; no reminders, scheduled agents, account connections or source updates are running. Setup data stays separate and local until you explicitly configure an authorized shared source.


Fresh visits open in fictional Sample data. The octahedron guide’s **Set up my dashboard** starts the real setup quiz. Your own local setup is separate and resumes after returning; sample records are never copied into your setup. Tasks show a recurring cadence chip and next due date, with a recurring/one-time filter.

### Tasks and workload views

Tasks support List and status Board views, priority, dependencies, recurring cadence, owner, due date, time estimate and reminder lead time. Quick attention cards filter the work; click a task to inspect its dependency or related SOP. Edit your own local task; sample tasks remain read-only. Capacity cards compare booked hours against availability; client cards compare used hours against package caps and open weekly recaps. The top-right Sync Feed opens the same canonical Syncs section. Samples do not run agents or send reminders.
