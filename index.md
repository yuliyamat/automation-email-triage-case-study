# AI-Powered Email Triage & Follow-Up Prioritisation

A Gmail workflow that turns incoming email into a clear next step: act by a deadline, review missing context, or keep the information for future use.

## The problem

An inbox can be the entry point for a customer request, a supplier deadline, and a project update. Each requires a different response. When the next action depends on someone reading every message, time-sensitive work can be buried among routine updates.

The workflow identifies what an email is asking for, even when the sender is unfamiliar, and routes it to the appropriate queue.

## Project design

The design includes a process map, a Gmail label hierarchy, and decision rules for action, review, and reference. Each business process defines what counts as actionable, what information is needed to proceed, and when a request needs review. A quote request calls for the scope and response deadline. A delivery change calls for the proposed date and the separate confirmation deadline. These distinctions inform the routing rules whether one person handles the inbox or several people share it. Test scenarios cover ambiguous requests, duplicate processing, and failed label updates.

## How the workflow works

1. **Check the message.** Look up the message ID in the processing record and read the content needed for the decision.
2. **Identify the purpose and deadline.** Determine what the sender is asking for and record any explicit deadline. Flag missing context.
3. **Choose the next step.** Use **Action Required** for a clear obligation, **To Review** when a person needs to assess the message, and a reference label for reusable information.
4. **Verify and record.** Apply the appropriate Gmail labels, confirm the change, and log the outcome. The processing record supports duplicate checks and safe retries.

## What changes in practice

Without triage, the person checking the inbox has to open and sort incoming messages to find out what needs attention. With the workflow, **Action Required** is a starting point for requests with clear next steps and deadlines. **To Review** groups messages that need more information or human judgment. The reference label makes reusable material easier to find later.

A revised quote due Thursday, for example, appears under **Action Required** with the original email available for context. Whoever handles the inbox can open the request and decide how to respond. The intended benefit is less time spent sorting email and a lower chance of discovering a deadline too late.

## Demo decisions

These fictional emails illustrate how the workflow uses the requested action, deadline, and available context to choose a Gmail label.

| Fictional incoming email | Gmail routing | What determines the decision |
| --- | --- | --- |
| **B2B sales:** A prospective client asks for a revised quote by Thursday at 2 p.m. and includes the requested changes. | **Action Required** | The email identifies the deliverable, deadline, and information needed to act. |
| **Procurement:** A supplier proposes moving a delivery to Monday and asks for confirmation by Friday. | **Action Required** | Friday is the response deadline. Monday is the proposed delivery date. |
| **Customer service:** A customer reports a repeat billing issue and references an earlier exchange without providing an account or invoice number. | **To Review** | The issue calls for follow-up, and the missing identifiers prevent a clear next step. |
| **Project coordination:** A partner shares an updated handover checklist for future rollouts. | **Reference** | The checklist has ongoing value for the project team. The email contains no request for action. |

## Worked example — A revised quote with a deadline

**Fictional email · Revised quote for 25 licences**

> Thanks for the quote. Could you update it from 20 to 25 licences, keep the 12-month term, and send the revised quote by Thursday at 2 p.m. CET? Procurement is reviewing the proposal that afternoon.

1. **Arrival.** Gmail receives the email. The workflow checks the message ID against the processing record.
2. **Interpretation.** The requested action is to revise and send a quote. The scope changes to 25 licences, the 12-month term stays in place, and the response is due Thursday at 2 p.m. CET.
3. **Gmail routing.** The workflow applies **Action Required** because the email specifies a deliverable and a response deadline. It verifies the label and records the outcome.
4. **Human follow-up.** The person handling the inbox opens the original thread from **Action Required**, checks how the change affects pricing, and sends the revised quote.

## Worked example — B2B tech vendor review

**Fictional email · Security questionnaire request**

> We’ve received your proposal. Could you send your standard security questionnaire before our vendor review on Tuesday?

1. **Interpretation.** The buyer needs a security questionnaire for an upcoming vendor review. Tuesday is the review date. The message gives no exact submission time.
2. **Gmail routing.** Apply **Action Required** because the requested document and the review it supports are clear.
3. **Human follow-up.** Confirm which questionnaire the buyer expects, coordinate with the security contact, and share the approved document before the review.

## Worked example — SaaS customer onboarding blocker

**Fictional email · New users can’t access the workspace**

> Our new users accepted their invites, but they still can’t access the workspace.

1. **Interpretation.** A customer is trying to onboard new users. The message describes an access problem and omits the workspace name and affected accounts.
2. **Gmail routing.** Apply **To Review** because the blocker needs attention and the affected workspace and accounts still need to be identified.
3. **Human follow-up.** Check the original thread or account record for the missing details. If needed, ask the customer to confirm them before routing the issue to support.

## Worked example — Medical B2B procurement

**Fictional email · Replacement device compatibility**

> Please confirm whether the proposed replacement device is compatible with the accessories listed in our purchase order.

1. **Interpretation.** The buyer needs a compatibility confirmation before proceeding. The message references the purchase order and omits the replacement model number.
2. **Gmail routing.** Apply **To Review** because compatibility depends on identifying the exact device and accessories.
3. **Human follow-up.** Retrieve the purchase order, confirm the model and accessory identifiers, and refer the question to the supplier or product specialist for verification.

## Worked example — E-commerce address correction

**Fictional email · Order #4821 dispatch**

> Order #4821 is going to the wrong address. Can you change it before dispatch today?

1. **Interpretation.** The customer has identified the order and requested an address correction before dispatch. The exact cutoff and corrected address are still unknown.
2. **Gmail routing.** Apply **Action Required** because dispatch today creates a time-sensitive follow-up and the order number gives fulfilment a starting point.
3. **Human follow-up.** Check the shipment status, verify the request and corrected address through the store’s usual process, and confirm what can still be changed.

## Business applications

| Ideal use case | How the workflow supports it |
| --- | --- |
| **B2B sales and partnerships** | Surface quote requests, partner referrals and replies with a decision deadline so follow-up can be prioritised. |
| **Customer service and success** | Flag billing issues or onboarding blockers that require account details or other context before action. |
| **Procurement and internal operations** | Highlight supplier confirmations, approval requests and response deadlines when delivery dates change. |
| **Project coordination** | Make handover checklists and other reusable documents easy to find for later rollouts. |

## Validation and results

The demonstration showed that the agent could classify incoming messages by purpose and apply the corresponding Gmail labels. The labels distinguish requests with deadlines, messages that need human judgment, and information worth retaining.

The validation plan for unattended runs covers three checks: confirm that the intended labels appear in Gmail, skip messages already recorded as processed, and retry failed label updates without losing track of pending work.

A pilot could measure time from receipt to assignment, missed or overdue requests, and how often labels need correction.
