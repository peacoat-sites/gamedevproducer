---
title: "Work for Hire vs. Original IP: Which Model Works for Studios"
date: 2026-12-13T00:19:51.119560+00:00
draft: false
description: "Understand the financial, legal, and creative differences between work-for-hire contracts and original IP ownership for production studios."
image: "/img/heroes/8089249.jpg"
categories: ["strategy"]
tags: ["contracts", "revenue models"]
author: "Stephen Brenish"
author_slug: "stephen-brenish"
author_title: "Lead Game Producer"
author_bio: "Stephen Brenish is a Lead Game Producer and the founder of GameDevProducer, with 14+ years shipping and running live games at scale, previously as a Senior Program Manager at Blizzard Entertainment. Certified ScrumMaster."
slug: "work-for-hire-vs-original-ip-for-studios"
affiliate_disclosure: true
faqs:
  - q: "Does the client always own the IP in work for hire?"
    a: "No. Under U.S. law, 'work made for hire' has a specific statutory definition, and for commissioned works from independent contractors it only applies to listed categories with a written agreement. In practice, contracts usually assign ownership outright anyway, so read the assignment language."
  - q: "Can I show work-for-hire projects in my portfolio?"
    a: "Only if the contract allows it. Many clients impose NDAs or credit restrictions, so negotiate portfolio rights up front, even if limited to screenshots after release."
  - q: "How much original IP investment is reasonable for a service studio?"
    a: "There's no standard figure. Set a hard cap you can lose without cutting payroll, and tie it to milestones so you can stop cleanly."
  - q: "Should I license my engine or tools to the client instead of assigning them?"
    a: "Generally yes. List them as pre-existing IP and grant a license to use them within the delivered product, rather than transferring ownership."
  - q: "Is a publisher deal safer than self-funding?"
    a: "It lowers cash risk but can cost you control and revenue. Check recoupment terms, IP reversion, and sequel rights before signing."
---

Work for hire keeps a studio alive. Original IP is the only thing that can make it worth something. Most studios that last end up doing both on purpose, and most studios that die did one of them by accident.

The core difference is simple. On work for hire, a client pays you to build something, and the client (usually) owns the result. On original IP, you fund or co-fund the game, you own it, and you take the market risk. Everything else, cash flow, valuation, team morale, follows from that split.

<div class="kt" style="margin:26px 0;padding:18px 22px;border:1px solid var(--border,#e7e5e4);border-left:4px solid var(--accent,#4338ca);border-radius:12px;background:var(--surface2,#f8fafc)"><div style="font-size:.72rem;font-weight:700;letter-spacing:.09em;text-transform:uppercase;color:var(--accent,#4338ca);margin-bottom:8px">Key takeaways</div><ul style="margin:0;padding-left:1.15em"><li style="margin:5px 0">Work for hire pays reliably but usually transfers IP; original IP pays late and rarely, but you keep the asset.</li><li style="margin:5px 0">Contracts, not intent, decide ownership: check assignment language, tools, and reused code before signing.</li><li style="margin:5px 0">Keep a bench of reusable tech and carve it out in writing as pre-existing IP.</li><li style="margin:5px 0">Fund original projects from WFH margin, and cap that investment before you start.</li><li style="margin:5px 0">Publisher deals sit between the two: read the recoupment and IP reversion clauses closely.</li></ul></div>

## What you're really trading

Work for hire converts risk into a fee. You quote a price, bill on milestones, and the client eats the risk that the game flops. In return you give up upside and, usually, the rights.

Original IP does the opposite. You carry the cost of development with no guaranteed buyer, and you keep everything if it works. Steam sees thousands of new releases every year, and most titles earn modest revenue. Treat a self-funded original game as a bet with a long tail of outcomes, not a plan.

A studio with only original IP lives or dies on hit rate. A studio with only work for hire owns nothing when the contracts stop. Neither is a safe place to be.

## Comparing the models

| | Work for hire | Co-dev / publisher-funded | Self-funded original IP |
| --- | --- | --- | --- |
| Who funds development | Client | Publisher, often recoupable | You |
| Who owns the IP | Usually client | Varies, often publisher until recoup | You |
| Revenue timing | Milestone payments during dev | Advances, then royalties after recoup | Only after launch |
| Typical margin | Modest, predictable | Depends on deal | Zero or negative until it ships and sells |
| Main risk | Client cancels or delays payment | Bad recoup terms, lost IP | Game doesn't sell |
| Portfolio value | Often can't be shown (NDA) | Shared | Fully yours |

Margins vary a lot by client and scope, so don't trust anyone's quoted number. Build your own from rate cards and utilization.

## Where work for hire goes wrong

Three problems show up repeatedly.

**Scope drift.** Fixed-price contracts with vague specs turn into unpaid work. Tie payments to approved deliverables and write a change-request process into the contract. If the client can add features without a price change, they will.

**Payment concentration.** One client at 60% or more of revenue isn't a customer, it's a boss. If they pause the project, you're laying people off. A common rule of thumb is to keep any single client well under half of income, and to know how many months of payroll you hold in cash if they vanish.

**Accidental IP transfer.** Assignment clauses are often broader than people expect. Language like "all work product, tools, and derivative works" can sweep in your internal tech if you built it during the engagement. Ask for a pre-existing IP carve-out: a schedule listing your engine, libraries, and pipelines, licensed to the client rather than assigned.

None of this replaces a lawyer. Have one read any contract with IP assignment, especially anything involving a publisher or a platform holder.

## Protecting what you reuse

This is the part that decides whether work for hire builds you up or just burns you out. Every project should leave behind something you own: a tools pipeline, a networking layer, a UI framework, an art style guide you created before the engagement.

The practical steps:

{{< ib "steps" >}}
1. Before signing, list your pre-existing code and assets in a contract schedule.
2. Keep that code in a separate repository from client work, with its own license header.
3. Contribute client-specific changes in the client's repo, not yours.
4. Log which developers touched what, so you can prove provenance later.
5. At handover, deliver builds and source for the work product only.
{{< /ib >}}

Step 2 is where most studios slip. Once client code and your tech get tangled in one repo, separating them later is expensive and legally murky.

## Funding original IP from service work

The usual path is to use work-for-hire margin to pay for a small internal team. The danger is that the original project quietly eats the people billing on client work.

**Example:** Assume a 20-person studio, 16 of them billable at an average of $9,000 per month in revenue each, with total monthly costs of $165,000. Billable revenue is $144,000, so the studio loses $21,000 monthly before you pay for any original project. That's an illustration of why you can't just "squeeze in" prototyping: utilization has to be planned. Reset the model with a ring-fenced budget, say a 3-person team for 6 months at a fully loaded $7,500 each per month, which costs $135,000. Then check that your cash reserve and WFH profit can absorb that number without touching payroll.

Set a cap, a milestone to evaluate (a vertical slice, a wishlist target), and a kill rule before you begin. Grants can offset some cost, and the [Game Dev Grants Database](/game-development-grants/) lists verified options by region and stage. For sizing the whole project, the [Indie Game Budget Calculator](/indie-game-budget-calculator/) is a reasonable sanity check.

## Publisher deals are a third option

Publisher funding looks like a middle path, and it can be. But recoupable advances mean the publisher takes most revenue until the advance is repaid, and some deals include rights to sequels, ports, or the IP itself. Look for reversion clauses (IP returns to you if the publisher doesn't ship or support the game), clear definitions of recoupable costs, and audit rights.

## Who should pick which

If you have under six months of cash and no product traction, take work for hire and protect your tech. If you have a proven prototype and 12 or more months of runway, push original IP harder. If one client dominates revenue, fix that before anything else.

{{< ib "decide" />}}

## Tools and reading worth your time

- **Project management:** Jira, Perforce Helix Plan (formerly Hansoft), or Notion and Linear for smaller teams. Pick one that tracks milestone-based billing against delivery.
- **Books:** *Game Production Handbook* by Heather Maxwell Chandler covers contracts and production basics. *Agile Game Development* by Clinton Keith is the standard reference for iterative production.
- **Contracts and rights:** *Business and Legal Primer for Game Development* by Brian Hooper and Scott Johnson (Charles River Media) is dated in places but still a decent orientation.
- **Courses:** The Game Developers Conference vault hosts production and business talks; some are free.
- **Time tracking:** Harvest or Toggl, so you know actual utilization instead of guessing.

## Sources

- [U.S. Copyright Office, Circular 30 "Works Made for Hire"](https://www.copyright.gov/circs/circ30.pdf): explains when a work legally counts as made for hire.
- [U.S. Copyright Act, 17 U.S.C. § 101 and § 201](https://www.copyright.gov/title17/): statutory definitions and ownership rules.
- [World Intellectual Property Organization (WIPO), Copyright and Contracts resources](https://www.wipo.int/copyright/en/): international framing of assignment and licensing.
- [Game Developers Conference Vault](https://www.gdcvault.com/): recorded talks on studio business and production.


*Photo: [Ron Lach](https://www.pexels.com/@ron-lach) via Pexels*