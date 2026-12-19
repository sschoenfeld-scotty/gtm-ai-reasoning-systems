# From AI Reasoning Architecture to Frontline GTM Execution

*An applied case in opportunity planning | December 2026*

If every action item on an opportunity plan has the rep’s name next to it, what’s the rest of the team doing to help win the deal?

A rep can do everything the customer asked and still have a pretty big hole in the deal strategy. I wanted the team to identify that gap and decide who was in the best position to do something about it.

I also wanted reps to get the benefit of AI in that discussion without having to learn how to write prompts.

## Why I changed the plan first

If I ask a rep to enter the same information in two places and the rep pushes back, what have I learned about their ability to plan a deal?

Very little.

I used [Full Stack v5.1](../architecture/full-stack-v5.1-public-architecture.md) to challenge whether we needed a separate workbook at all. If the CRM supports the same decisions with less work, the workbook has to earn its keep.

The [GTM Diagnostic Framework v9](./gtm-diagnostic-reasoning.md) helped me decide what belonged in the plan. What changed on the customer’s end? What could still cost us the deal?

The revised workbook puts the biggest gap alongside the next move and its owner. Deal details carry over to call prep. The team can use it without AI. A separate workbook holds the plan we’re prepared to share with the customer, subject to human review.

## One file for the rep

The first pass gave me the workbooks and separate prompts. Why leave it to the rep to put the pieces together?

I proposed what I call a transfer package. One file carries the instructions and both blank Excel templates. AI helped me redesign the workbooks and assemble the package. To begin, the rep uploads that file to an approved AI tool and types **Start**.

**Now the AI is prompting the rep.** It asks for the evidence it needs to review the deal.

For an **Update**, the starting point is the last plan the rep accepted. Without it, the instructions call for the update to stop. With it, the AI proposes changes and shows the dated evidence behind each one. The rep decides which edits to accept before the tool creates a new copy. Updating the CRM is a separate human step.

I built two versions around the same review. One uses material the rep supplies. The other is designed for approved read-only access to company records. I wanted to change how we collect the evidence without asking the field to relearn the process.

## Who owns the next move?

*Fictional illustration created for this article.*

A prospect needs to replace its billing system without interrupting invoicing.

| New evidence | What changes in the plan |
| --- | --- |
| The rep sends two possible weekends for the switch. | Close the rep’s task. We have no confirmation from the buyer. Leave the forecast alone. |
| Operations says either weekend works, but wants proof that invoices can be recovered if the switch fails. | Our implementation lead should work out with Operations what proof they’ll accept. |
| Operations accepts the recovery test results and reserves a weekend, subject to contract signature. | Record the operational approval. The signature date is still open. |

If I’m coaching the rep after that second update, the question is no longer which weekend works. It’s who from Operations needs to see the test and what they have to see to sign off.

## What I know so far

Offline checks recovered both templates from each package. In separate simulations with fictional deal records, both versions proposed closing a seller task while leaving the buyer’s milestone and forecast unchanged. A scripted walkthrough showed fewer repeated entries in the revised workbook. Nobody timed the work.

To deliver the workbooks, the AI tool needs to read the full file and return Excel files. Live connections and the transition between versions remain untested. I don’t have field adoption data or measured sales results yet.

The first thing I want to hear in a one-on-one is what the team did differently because of something the review exposed. Then I want to see what the rep does on the next deal without the manager having to ask.
