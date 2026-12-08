# IT Support Lab 1: Ticketing with ServiceNow

## Objective

Every help desk runs on tickets. At Spectrum I lived in a queue, and at Novant I was the person nurses called when something broke. But I was always on the receiving end of somebody else's setup. This lab is me setting up and running the queue myself in ServiceNow, the ticketing tool that shows up in more IT job postings than any other.

I built a help desk for the same fictional clinic from my IAM labs, Cedar Ridge, then worked four tickets from first call to closed: a locked account, a broken printer, an outage I had to escalate, and a ticket I had to put on hold while I waited on the caller. Then I wrote a knowledge article so the next tech can fix the most common call without me.

**Want to do it yourself?** The full walkthrough is in [STEPS.md](STEPS.md).

## Tools Used

- ServiceNow Personal Developer Instance (free at developer.servicenow.com)
- Incident Management
- Knowledge Management, with the article approval workflow
- User Administration (users, groups, roles)

## Lab Environment

A free ServiceNow Personal Developer Instance running the latest release. No VMs this time; it's all in the browser. The users and the ticket scenarios match the Cedar Ridge Clinic domain from [IAM Lab 1](../iam-01-active-directory-build/) and [IAM Lab 2](../iam-02-help-desk-operations/), so the tickets line up with work I actually did in Active Directory.

![ServiceNow instance](screenshots/01-instance-ready.png)

## Setup

### Users

I created four users: me (Help Desk Technician) and three callers, Maria Reyes (RN, Clinical), Tom Becker (Billing Manager), and Lena Park (Front Desk). Every caller needs a user record, because that's how a ticket knows who called.

### Assignment groups and the itil role

Tickets get assigned to a team first, then a person. I built two groups:

- **Cedar Ridge Help Desk**: Tier 1, with me as the manager
- **Cedar Ridge Network Team**: where network problems get escalated

I also gave the Help Desk group the **itil** role, so everyone in it can work tickets. More on why in Challenges.

![Cedar Ridge Help Desk group](screenshots/02-help-desk-group.png)

## The Tickets

One thing worth knowing up front: in ServiceNow you don't pick a ticket's Priority yourself. You set **Impact** (how many people it hits) and **Urgency** (how fast it needs fixing), and ServiceNow calculates the Priority from those. That keeps every caller from saying their issue is "urgent."

### INC0010005: Locked account

> Maria Reyes (RN, Clinical) called. Windows says her account is locked and she can't chart patients.

| Category | Impact | Urgency | Priority |
|----------|--------|---------|----------|
| Access & Password | 2 - Medium | 1 - High | 2 - High |

It only affects one person, but she's a nurse who can't chart, so urgency is high. ServiceNow made it a 2 - High.

**Work.** I assigned it to myself, set it In Progress, and wrote the work note: verified her identity by callback, confirmed the lock in ADUC, and found the source with Event ID 4740 on DC01 (CLIENT01). That's the exact process from [IAM Lab 2](../iam-02-help-desk-operations/).

**Resolve.** Resolution code "Permanent Fix Applied." In the notes I said I unlocked her, confirmed she could log in while she was still on the phone, and told her to update the saved password on her phone so it doesn't happen again.

The screenshot also shows the **SLA timers**. The Priority 2 "respond within 1 hour" SLA was met, and the resolution clock stopped as soon as the ticket was resolved.

![Locked account resolved](screenshots/03-inc-locked-account-resolved.png)

### INC0010006: Printer not printing

> Lena Park (Front Desk): print jobs sit in the queue and never print. Everyone at the front desk has the same problem.

| Category | Impact | Urgency | Priority |
|----------|--------|---------|----------|
| Hardware | 3 - Low | 2 - Medium | 4 - Low |

Annoying, but nobody's patient care is stopped, so it came out much lower than the lockout. I cleared the stuck job, restarted the Print Spooler service, and confirmed a test page with her before resolving it.

### INC0010007: Escalated to the Network Team

> Tom Becker (Billing): the whole billing team gets "network path not found" on the S: drive.

| Category | Impact | Urgency | Priority |
|----------|--------|---------|----------|
| Network | 2 - Medium | 2 - Medium | 3 - Moderate |

This is the one Tier 1 can't fix, and the point is how you hand it off. Before I escalated, I wrote down what I'd already checked: it hits the whole team, not one PC, and the file server pings from the front desk but not from billing. That points to a switch or network problem, not a user problem.

Then I changed the Assignment group to the Network Team. ServiceNow cleared the Assigned to field by itself, because I'm not on that team. That's correct: the ticket goes into their queue for one of them to pick up. Once they replaced a bad switch port, it was resolved.

A good escalation means the next team doesn't have to call the user and ask the same questions over again.

![Ticket escalated to the Network Team](screenshots/04-inc-escalated.png)

### INC0010008: On Hold, waiting on the caller

> Maria Reyes: Outlook crashes when she opens some attachments.

| Category | Impact | Urgency | Priority |
|----------|--------|---------|----------|
| Software | 3 - Low | 3 - Low | 4 - Low |

I couldn't fix this without more info, so I sent her a message using **Additional comments** (customer visible) asking which attachment type causes it and for a screenshot of the error. Then I set the ticket to **On Hold** with the reason **Awaiting Caller**, which pauses the SLA clock while the ball is in her court.

![Ticket on hold, awaiting caller](screenshots/05-inc-on-hold.png)

She said it only happens with PDFs. I took it back to In Progress, repaired Office, reset the default PDF app, tested a PDF with her, and resolved it.

## Knowledge Article

The lockout call is going to come in over and over, so I wrote it up once: **KB0010002, How to unlock a locked Active Directory account.** It covers the symptoms, verifying the caller before touching anything, the unlock steps, how to find the cause with Event 4740, and the lockout policy.

When I clicked Publish, it didn't go live. It went to **Review**, because the IT knowledge base needs a manager to approve articles first. After it was approved, it published.

![Published knowledge article](screenshots/06-knowledge-article.png)

## Closing It Out

Resolved and Closed aren't the same thing. Resolved means I think it's fixed. Closed means it's confirmed and done. In a real shop the caller confirms or it auto-closes after a few days. Here I closed all four myself.

![All four tickets closed](screenshots/07-ticket-queue.png)

## Challenges and Fixes

**I couldn't assign a ticket to myself.** On the first ticket, the Assigned to field said "No results found" for Karon Bryan, even though my user existed. ServiceNow only lets you assign tickets to people with the **itil** role, and a brand new user has no roles. Instead of giving the role to just me, I added itil to the Cedar Ridge Help Desk group, so anyone added to the team gets it automatically. That's the same idea as granting access through groups in Active Directory. I submitted the ticket unassigned, fixed the role, then came back and assigned it.

**"New" in the Group Members list made a new user.** I clicked New on the group's member list expecting to add someone, and it opened a blank New User form. The right button is **Edit...**, which lets you pick existing users and move them into the group.

**The categories weren't what I expected.** I planned to use "Inquiry / Help" for the lockout, but this release has a proper **Access & Password** category, so I used that. Picking the right category matters, because that's how reports and routing work later.

**Publishing went to Review first.** I thought Publish meant live, but the IT knowledge base has an approval step. Makes sense: you don't want anyone publishing instructions to the whole IT team without a second set of eyes.

## What I Learned

- Priority comes from Impact and Urgency together. You don't just pick it.
- Work notes are internal. Additional comments go to the caller. Mixing them up is how you accidentally tell a user something meant only for the techs.
- A good escalation includes everything you already checked, so the next team doesn't start from zero.
- On Hold with a reason pauses the SLA. It's not a place to hide tickets.
- Resolved and Closed mean different things.
- Roles go on groups, not individual people. Same lesson as AD.
- Write the knowledge article for any call you know will come back.

## Next Steps

IT Support Lab 2: Group Policy and Mapped Drives. Back on DC01, building a GPO that maps each department's drive, then working a "my drive is missing" ticket with `gpupdate /force` and `gpresult /r`.
