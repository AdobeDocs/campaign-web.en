---
title: Work with AI
description: Use Adobe Coworker in Campaign Web to explore, build and monitor your Adobe Campaign v8 instance with natural language
feature: Overview
role: User
level: Beginner
mini-toc-levels: 2
exl-id: e2a28ef3-b673-40db-b554-386f112d2d01
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
subfeature_v2:
  - id: b2044d1a-3b9b-4bf9-af40-0a221e7e1e53
    internal-label: AI Assistant
  - id: fdac7813-bd56-47ae-9f6d-fa94ad1c5dee
    internal-label: Overview
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
---
# Work with AI {#ai-features}

>[!BEGINSHADEBOX]

**On this page:** Learn how to open Adobe Coworker from Campaign Web, what you can ask it to do on your Adobe Campaign v8 instance, which prompts to start with, and which guardrails keep you in control.

>[!ENDSHADEBOX]

Adobe Coworker is Adobe's conversational experience for customer experience work. In Campaign Web, you describe what you need in everyday language, and Coworker finds, builds, checks and reports on real Campaign objects, such as workflows, deliveries, reports and your data model. It asks for your approval before it changes anything.

Coworker connects to your Campaign v8 instance through the Campaign MCP server and always works with your own Adobe sign-in and Campaign permissions.

>[!AVAILABILITY]
>
>Coworker skills are available for **Adobe Campaign v8** only. Campaign Classic v7 and Campaign Standard are not supported.

## Quick navigation {#quick-navigation}

Use these grouped links to jump to the topic you need:

* **Conversational AI and Coworker:** [About Coworker](#about-cx-coworker), [Access Coworker](#access-coworker), [How it works](#how-it-works), [Get started](#get-started)
* **Skills:** [What you can do](#what-you-can-do), [Suggested prompts](#suggested-prompts), [Example: from idea to offer email](#example)
* **Control and safety:** [Built-in guardrails](#guardrails), [Current scope](#scope)
* **Help:** [FAQ](#faq)

## About Coworker {#about-cx-coworker}

Coworker is Adobe's conversational experience that integrates with your business applications to help you work more efficiently, automating customer experience and marketing workflows across your Adobe applications. Instead of executing manual configuration steps one at a time, you describe a business goal in natural language, and Coworker plans, executes, and validates the work.

Learn more in the Coworker documentation:

* [Get started with Coworker Chat](https://experienceleague.adobe.com/en/docs/coworker/content/chat/ui-guide){target="_blank"} — how to access and navigate Coworker Chat, and where each experience is available.
* [Coworker Chat use cases](https://experienceleague.adobe.com/en/docs/coworker/content/chat/use-cases/workflows#campaign-v8){target="_blank"} — all Campaign v8 skills, the tools behind them and sample prompts.

## Access Coworker {#access-coworker}

You can use Coworker with Adobe Campaign v8 in two ways:

* **In Campaign Web:** Open Coworker directly from the Campaign Web interface, in the right-hand panel.
* **In the Coworker application:** Open Coworker as a standalone, full-page experience.

For both options, you work with the Campaign v8 instance you are connected to.

+++**Open Coworker from Campaign Web**

1. In Campaign Web, click the **[!UICONTROL Ask Coworker]** icon in the top bar.

   ![](assets/do-not-localize/coworker-ask-icon.png){width="100%"}

1. The **[!UICONTROL Ask Coworker]** panel opens on the right side of your screen. Select one of the suggested prompts, or enter your own request in the **[!UICONTROL Ask Coworker anything]** field.

   ![](assets/do-not-localize/coworker-side-panel.png){width="100%"}

The suggested prompts depend on the page you are on. See [Suggested prompts](#suggested-prompts).

+++

+++**Open the Coworker application**

1. Sign in to Adobe CX Enterprise with your Adobe ID.

1. In the **[!UICONTROL Quick access]** section, click **[!UICONTROL Coworker]**.

   ![](assets/do-not-localize/coworker-quick-access.png){width="100%"}

1. Select one of the suggested prompts, or enter your own request in the **[!UICONTROL Ask Coworker anything]** field.

   ![](assets/do-not-localize/coworker-app.png){width="100%"}

+++

### Compare the two options {#compare-access}

| | Directly in Campaign Web | In the Coworker application |
|---|---|---|
| **Where it opens** | In a panel on the right side of Campaign Web, with the **[!UICONTROL Ask Coworker]** icon | As a full-page experience from the CX Enterprise **[!UICONTROL Quick access]** section |
| **Starting point** | The Campaign Web page you are on | The Coworker home page, with the **[!UICONTROL Discover]** suggested prompts |
| **Suggested prompts** | Related to the Campaign Web page you are on | General suggested prompts |
| **Navigation** | Panel controls to start a new chat, expand the panel and close it | Navigation rail with **[!UICONTROL New chat]**, **[!UICONTROL Home]**, **[!UICONTROL Chats]**, **[!UICONTROL Artifacts]** and **[!UICONTROL Customizations]**, and your recent conversations |
| **Campaign v8 skills** | Same skills | Same skills |

For more information on the access options and on their availability, see [Get started with Coworker Chat](https://experienceleague.adobe.com/en/docs/coworker/content/chat/ui-guide){target="_blank"}.

## How it works {#how-it-works}

The Campaign MCP server connects AI assistants, such as Coworker, directly to your Adobe Campaign v8 instance.

1. You ask a question or describe a task in everyday language.
1. Coworker sends the request to the Campaign MCP server, which turns it into safe Campaign actions.
1. The Campaign MCP server runs these actions on your Campaign v8 instance (workflows, deliveries, reports, data model) and returns the result to Coworker.

Everything runs on your own instance. Every action is performed with your Adobe sign-in and your own Campaign permissions, so you can only see and do what you are already allowed to see and do in Campaign.

## Get started {#get-started}

1. **Connect:** Coworker shows the Campaign v8 instances you can access.
1. **Explore:** Start with questions: what is running, what failed, how did it perform?
1. **Build:** Draft workflows and deliveries, and approve each change.

## What you can do {#what-you-can-do}

In Adobe Campaign v8, Coworker provides skills across these capabilities:

* **Discover:** Find campaigns, workflows, deliveries and templates, and get full detail on one object.
* **Build workflows:** Describe a workflow and get a validated draft to review.
* **Run and monitor:** Control workflows and understand why runs fail.
* **Deliveries and content:** Create and update email, SMS, iOS push and Android push deliveries.
* **Assets:** Upload, publish and attach images and files.
* **Performance reporting:** Pull Campaign's 18 built-in delivery reports as data.
* **Data model:** Explore schemas and extend the data model with custom tables.

Each capability is described below, with examples of prompts you can use.

### Discover {#discover}

Search with business terms instead of building queries in the console.

* Find campaigns, workflows and deliveries by name, folder, status, owner or date.
* Browse delivery and content templates ready to reuse for new sends.
* Find workflows by what they contain, for example every workflow that sends SMS.
* Get exact counts, such as how many workflows are running now.
* Get full detail on one object: its activities, flow and linked deliveries.

+++**Sample prompts**

* "Show workflows modified in the last week."
* "Which workflows send email and are paused?"
* "List the deliveries in the Spring Sale campaign."

+++

### Build workflows {#build-workflows}

Describe the workflow you need and get a draft to review. Nothing is written to Campaign until you approve the draft.

1. **Describe:** Say what the workflow should do, in your own words.
1. **Draft:** A draft is built for you, usually in a few minutes.
1. **Review:** See each step and its conditions in plain English.
1. **Refine:** Ask for changes. The draft updates and is checked again.
1. **Save:** Pick a name and a folder. You get a link to open the workflow.

You can also edit existing workflows the same way (a backup is kept), check any workflow for errors before it runs, and repoint its delivery activities to another delivery or template. Saving a workflow never starts it.

+++**Sample prompts**

* "Draft an audience workflow for recipients with an email address."
* "Show which order fields could enrich an audience, flagging one-to-many relationships."
* "Find workflows that target recipients with missing email addresses."

+++

### Run and monitor workflows {#run-monitor}

Keep workflows running, and know why they stop.

**Control**

* Start, pause, resume and stop a workflow.
* Restart a workflow, or run it as a simulation (dry run).
* Wake up a workflow that is waiting.
* Clean up old logs and finished tasks.

**Monitor and troubleshoot**

* Get a health summary for up to 10 workflows at once.
* Read the error log to see why a run failed.
* See when a workflow really last ran, and how it was launched.
* Find failed, stalled or forgotten workflows.

+++**Sample prompts**

* "Which workflows are currently in error?"
* "Explain the latest workflow failures in plain language and suggest what to check first."
* "Which scheduled workflows appear overdue based on their configured schedule?"
* "Which workflows are waiting for approval or an external event?"

+++

### Deliveries and content {#deliveries}

Create and tune email, SMS, iOS push and Android push deliveries from your templates.

* Create deliveries from a delivery template, or create new templates.
* Set the content: subject, HTML, text, sender and reply-to.
* Reuse saved email designs as the body of a new email.
* Update drafts without losing the rest of the content.
* Set email options: bounce and error addresses, encoding and one-click unsubscribe.
* Add web analytics tags to email deliveries.
* Connect a delivery to a workflow's delivery activity.
* Prepare a delivery to check targeting and personalization. You send it from Campaign.

+++**Sample prompts**

* "Show deliveries sent over the last seven days with their status and send volume."
* "Which draft email deliveries have empty subject lines or missing message content?"
* "Which draft email deliveries contain personalization fields that cannot be resolved from their target data?"
* "Which prepared deliveries still have warnings that need review?"

+++

### Assets {#assets}

Get images and files into your messages.

1. **Upload:** Bring in a file from a public link, up to 10 MB.
1. **Choose storage:** Use public storage for images shown in an email, or private storage for attachments.
1. **Publish:** Make a private file public later, if you need to.
1. **Attach or link:** Attach a file to a delivery, or get its public link.

+++**Sample prompt**

* "Upload this banner image and give me its public link."

+++

### Performance reporting {#reporting}

Get Campaign's 18 built-in delivery reports as data, for one delivery, a list of deliveries or a whole campaign. Rates are recalculated from the real totals, so combined reports stay accurate.

* **Reach:** Delivery summary, statistics per delivery, exclusions and send throughput.
* **Deliverability:** Bounce causes, bounces by domain and results by email provider.
* **Engagement:** Opens and clicks over time, time of day and weekday, top clicked links, and devices, systems and browsers.
* **Sharing:** Shares by social network, and monthly opens, visitors and shares.

+++**Sample prompts**

* "Summarize email delivery performance over the last seven days."
* "Which email deliveries had the highest bounce rates over the last seven days?"
* "Which links received the most clicks in email deliveries over the last seven days?"
* "Compare email deliveries sent in the last seven days with those sent in the previous seven days."

+++

### Data model {#data-model}

Understand and extend your data model.

**Explore**

* See every schema on the instance.
* View a table's fields, links, value lists and keys.
* Read the rows of any table.
* See how tables connect, for example recipients to orders.

**Extend**

* Create a custom table from a simple description.
* Every definition is checked before anything is saved.
* Preview the database change first, then apply it.

+++**Sample prompts**

* "Which custom schemas are available in this instance?"
* "Which custom schemas extend the recipient schema?"
* "Are there broken references between schemas?"
* "Which schemas and fields are referenced by workflows?"

+++

## Suggested prompts {#suggested-prompts}

When you open Coworker from a page of the Campaign interface, it suggests prompts related to that page. You can use them as they are, or as a starting point for your own questions.

+++**Home**

* "Give me a health overview of this Campaign instance."
* "What operational issues need my attention right now?"
* "Summarize workflow activity over the last seven days."
* "What workflows and schemas were recently modified?"
* "Which deliveries had the highest failure rates over the last seven days?"
* "Why were recipients excluded from deliveries over the last seven days?"
* "Which objects have no recorded activity in the last 90 days?"
* "Propose a cleanup review with supporting evidence, without deleting anything."

+++

+++**Workflows**

* "Which workflows are currently in error?"
* "Which workflows have logged the most errors over the last seven days?"
* "Which workflows are paused?"
* "Which workflows ran today, and how many times did each run?"
* "Which workflows are taking longer than their recent runs?"
* "Which workflows write to the same list or output destination?"
* "Which workflows were edited since their last execution?"
* "Draft an audience workflow for recipients with an email address."

+++

+++**Schemas**

* "Which custom schemas are available in this instance?"
* "Which schemas were modified in the last seven days?"
* "Which recipient fields are custom, and what are they used for?"
* "Which schemas are missing descriptions?"
* "How many duplicate email values exist in recipient data?"
* "Which custom schemas have no detected workflow references?"
* "Propose data-model improvements and explain their impact without applying changes."

+++

+++**Deliveries**

* "Which deliveries are scheduled to send in the next seven days?"
* "Which deliveries have recorded failures over the last seven days?"
* "Which deliveries excluded the largest share of their target audience?"
* "Which delivery failures recur most often, grouped by failure reason?"
* "Which email domains account for the most failed messages in the last seven days?"
* "Which deliveries generated the most unsubscribes over the last 30 days?"
* "Suggest improvements to future deliveries based on the last 30 days of results."

+++

+++**Campaigns**

* "Show campaigns scheduled for the next 30 days with their current status."
* "Which campaigns are affected by failed or paused workflows?"
* "Which campaigns have deliveries awaiting approval?"
* "Summarize campaign results for the last 30 days, grouped by channel."
* "Which campaigns overlap in their configured dates during the next 30 days?"
* "Which campaigns had the highest unsubscribe rates over the last 30 days?"
* "Draft a brief for a follow-up campaign using recent engagement results, without saving anything."

+++

## Example: from idea to offer email {#example}

In a single conversation, you can go from an idea to an offer email. For example, ask Coworker: "Target California recipients with a new offer email."

1. **Find:** Coworker looks up the recipient fields, such as the state code.
1. **Draft:** It builds the targeting workflow and shows you a preview to review.
1. **Create:** It creates the email from your template and saved design.
1. **Check:** It validates the workflow and prepares the delivery.
1. **Report:** After you send the delivery, it pulls the opens, clicks and bounces.

You approve each step that changes something, and you send the delivery from Campaign.

## Built-in guardrails {#guardrails}

Coworker is powerful, and you stay in control.

* **You approve every change:** Anything that writes to Campaign asks for your approval first.
* **Preview first:** Drafts, simulations and database previews are shown before anything is real.
* **Your permissions apply:** Your Adobe sign-in and your Campaign rights decide what is allowed.
* **Protected objects:** Built-in templates and workflows, and running workflows, cannot be edited. Only draft deliveries and stopped workflows can be edited.
* **No accidental sends:** Coworker can prepare a delivery, but it cannot send or schedule it. Sending stays in Campaign.
* **Safe edits:** Backups are kept when you overwrite an object, and edits are refused if someone else changed the object in the meantime.
* **Validation before writing:** Links, references, channels and schema definitions are checked before they are saved.
* **Data minimization:** Log samples are off by default, because log text can quote customer data.

## Current scope {#scope}

**Supported today**

* Email, SMS, iOS push and Android push deliveries.
* Marketing deliveries and templates.
* Any Campaign v8 instance you can access.

**Not yet supported, or by design**

* Sending and scheduling stay in Campaign.
* Direct mail and social channels are not supported yet.
* Transactional (Message Center) messages will come soon.
* Review the drafts generated by AI: complex filters may need a final adjustment in Campaign.

## FAQ {#faq}

+++**Which Campaign versions does Coworker support?**

Coworker skills work with Adobe Campaign v8. Campaign Classic v7 and Campaign Standard are not supported.

+++

+++**Can Coworker send a delivery?**

No. Coworker can create and prepare a delivery, which checks targeting and personalization, but sending and scheduling stay in Campaign.

+++

+++**Can Coworker change my data without my approval?**

No. Anything that writes to Campaign asks for your approval first, and your Campaign permissions apply to every action.

+++

+++**Where can I find the full list of Campaign v8 skills and tools?**

See [Coworker Chat use cases: Campaign v8](https://experienceleague.adobe.com/en/docs/coworker/content/chat/use-cases/workflows#campaign-v8){target="_blank"}.

+++
