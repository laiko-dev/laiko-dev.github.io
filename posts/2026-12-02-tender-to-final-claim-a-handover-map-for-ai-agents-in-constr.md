---
layout: default
title: "Tender to Final Claim: A Handover Map for AI Agents in Construction Admin"
---

# Tender to Final Claim: A Handover Map for AI Agents in Construction Admin

Most explanations of AI in construction describe what a tool can do. This page describes something more useful for anyone running or building the admin side of a contracting or consulting business: how work moves between agents, and where it stops for a person.

The model is simple. Each agent has a trigger, one job, and a handover. The handovers are what let a job be entered once and flow from tender to final claim.

## The map

```text
[tender email arrives]
        |
     TENDER ----(approve submission)----> sent
        |
     (job won: job + scope)
        v
     CLAIMS <-----------------------------+
        |                                 |
  (approve claim) -> sent                 |
                                          |
[site note / RFI response arrives]        |
        |                                 |
       RFI ----(approve RFI)----> sent    |
        |                                 |
   (scope change spotted)                 |
        v                                 |
   VARIATIONS --(approve notice)--> sent  |
        |                                 |
   (approved variation) ------------------+

[insurance / SWMS / licence expiring]
        |
   COMPLIANCE --(flag)--> person, before site start

[quote sent, no reply]
        |
   QUOTE FOLLOW-UP --(approve)--> sent
```

Two kinds of arrow appear here. Arrows between agents are internal and can run automatically. Arrows ending in "sent" leave the business, so each one passes through an approval step first.

## Trigger and output reference

| Agent | Starts when | Produces | Stops for approval? |
|---|---|---|---|
| Tender | Tender email with documents arrives | Draft submission; on win, job and scope for Claims | Yes, before submission |
| Claims | Won job arrives, approved variation arrives, or claim period comes up | Draft progress claim | Yes, before sending |
| RFI | Site note or RFI response arrives | Draft RFI or reply; scope changes for Variations | Yes, before sending |
| Variations | Scope change arrives from RFI | Draft variation notice | Yes, before sending |
| Compliance | Subcontractor insurance, SWMS or licence expiring or missing | Flag to the person managing the subcontractor | No, internal flag only |
| Quote follow-up | Quote sent, no reply | Draft follow-up message | Yes, before sending |

## Three handovers worth tracing

**Tender to Claims.** When a tender is won, the tender agent already holds the scope. Passing it to the claims agent means the progress claim is drafted against the same scope that was priced, rather than someone re-entering line items into the job system weeks later.

**RFI to Variations.** Scope changes often hide inside routine correspondence. A site note that says "relocate as discussed" is a variation in waiting. The RFI agent's job includes spotting that change and passing it on; the variations agent drafts the notice; a person approves it. The approved variation then flows to Claims.

**Compliance to a person.** This one deliberately does not hand to another agent. A subcontractor with lapsed insurance, an out-of-date SWMS or an expired licence needs a human decision before they start on site. The agent's value is getting that flag in front of someone early enough to act.

## Why the agents stay small

It is tempting to build one assistant that handles the whole chain. The map shows why that is harder to live with:

- When a claim comes out wrong, a single-purpose chain lets you check one agent's inputs: did Claims receive the right scope from Tender, and the approved variations from Variations?
- You can switch on one box at a time. Start with whichever admin job costs you the most hours, trust it, then add the box it connects to.
- Approval points stay meaningful. Reviewing one draft notice is a real check; reviewing a bundle of mixed actions is a rubber stamp.

## What keeps the map working

Every box depends on things outside your control:

| Change | Agents affected |
|---|---|
| New contract form or special conditions on a job | Claims, Variations |
| Claim or variation template revised | Claims, Variations |
| Subcontractor portal login changes | Compliance, and any agent that reads from that portal |
| Tender portal or inbox setup changes | Tender |
| Job system fields renamed | Every agent that writes to it |

This is why agents need looking after. Someone has to build each one and maintain it when the inputs shift. Decide who that is before go-live.

## Further reading

The handover pattern above matches how [laikodev describes AI agents for construction](https://laiko.dev/ai-agents-for-construction): agents that run inside ServiceM8, Tradify, simPRO or Procore and stop for approval before anything goes out. If you are mapping your own chain, draw the boxes for your current admin jobs first, then mark every arrow that leaves the business. Each of those needs an approval step.

Source page: https://laiko.dev/ai-agents-for-construction