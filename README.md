# Itqan Al-Aydi (إتقان الأيادي) — n8n Order & Inventory Automation Agent

An automated ordering, inventory verification, batch tracking, and human-in-the-loop approval system built with **n8n**, **Google Gemini**, **Google Sheets**, and **Telegram** for the **RoboCraft V2.0.0** competition.

## 1. System Architecture & Workflow
The system runs as an automated **n8n** workflow triggered by incoming customer messages via **Telegram**:
1. Receives customer messages through `Telegram Trigger`.
2. Reads live operational data from four **Google Sheets** tables (`Products_Catalog`, `Batches`, `Raw_Materials`, `Orders_Ledger`) and aggregates the context with the incoming message and chat details inside a JavaScript node.
3. Passes the aggregated context to an **AI Agent** paired with a **Structured Output Parser** to evaluate availability, batches, and raw materials, calculate pricing estimates, and route requests (`Immediate`, `Batch_Prep`, `Out_Of_Stock`, or `Needs_Human_Approval`).
4. Routes cases requiring human review to `Request Human Approval` (`sendAndWait` on Telegram), and otherwise proceeds through the standard branch (`If`) to log orders in `Orders_Ledger` and send replies or apologies back to the customer on Telegram.

## 2. External Tools & Their Roles
* **Telegram Bot API (`Telegram Trigger` & `Send` nodes):** Receives customer messages, sends human approval prompts to the reviewer, and delivers order confirmations, apologies, or inquiry responses.
* **Google Sheets:** Acts as the operational data store and order log across `Products_Catalog`, `Batches`, `Raw_Materials`, and `Orders_Ledger`.
* **Google Gemini (`Chat Model`) & n8n `AI Agent`:** Analyzes customer requests against stock, batches, and raw materials, determines execution routing, and estimates order costs.
* **Structured Output Parser:** Enforces a consistent JSON output schema so downstream routing and logging nodes receive reliable structured fields.

## 3. Language Model Selection
A **Google Gemini** chat model is connected to the n8n `AI Agent` to handle natural Arabic messages and local phrasing, apply multi-step stock and approval rules from the aggregated sheet context, and produce structured outputs that integrate cleanly with `Structured Output Parser`.

## 4. Human-in-the-Loop Approval (`sendAndWait`)
The `sendAndWait` approval step (`Request Human Approval`) is placed in the `Needs_Human_Approval` branch when a request requires human review—such as quantities exceeding 5 units, insufficient or conflicting ready stock, or custom/non-standard requests. The reviewer is presented with key order details (order reference, review reason, estimated amount, and fulfillment plan) to choose `Approve` or `Disapprove` before logging and replying to the customer.

## 5. What Is Completed vs. What Remains
* **Completed:** Building the full n8n workflow, reading the four Google Sheets tables (`Products_Catalog`, `Batches`, `Raw_Materials`, `Orders_Ledger`) and aggregating context via JavaScript, enabling `AI Agent` with Gemini and `Structured Output Parser`, and implementing the human approval path (`sendAndWait`) that catches cases needing review (such as stock shortages/conflicts with prior requests, large quantities, or customization) and displays order details for approval or rejection, alongside logging orders and sending replies or apologies on Telegram using collected and anonymized data.
* **Remaining:** Automatic updates/deductions of stock, raw material, and batch cells in Google Sheets after order confirmation (no automated cell-update node is configured), direct integration with payment gateways or shipping carriers, and load/concurrent-user testing at scale.

## 6. Setup, Testing & Operational Notes
* **Estimated Monthly Operating Cost & Data Statement:** Estimated roughly between **$0 and $25/month** depending on deployment environment and usage volume ($0 when running on free tiers/local quotas within limits, and up to ~$25/month with higher usage or paid hosting/API tiers). All project data consists of collected and anonymized data with no real personal or sensitive identifying information or live secret keys included.
* **Setup Steps:**
  1. Import the sanitized workflow `.json` file into **n8n** (**Menu `...` -> Import from File**).
  2. Attach **Telegram Bot API**, **Google Sheets OAuth2**, and **Google Gemini** credentials to the corresponding nodes, and set `"YOUR_ADMIN_CHAT_ID"` in `Request Human Approval` to the reviewer's numeric Telegram `chatId`.
  3. Ensure the four Google Sheets tabs exist (`Products_Catalog`, `Batches`, `Raw_Materials`, `Orders_Ledger`), then save and activate/publish the workflow.
* **Sample Test Cases:**
  * *Human Approval (`sendAndWait`):* Send a Telegram order for more than 5 units or an item with insufficient/conflicting ready stock, verify the approval prompt on Telegram, and test both `Approve` and `Disapprove`.
  * *Standard Order / Inquiry:* Send a small valid order (`<= 5` units) or a product inquiry and verify the ledger entry and Telegram response.
