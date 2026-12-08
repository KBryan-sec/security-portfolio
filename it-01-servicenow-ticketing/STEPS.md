# IT Support Lab 1: Step by Step

This is the exact walkthrough I followed, so anyone can rebuild this lab. For what happened and what I learned, see the [writeup](README.md).

**Time:** about 1 to 1.5 hours
**Cost:** free
**You need:** a browser and a free ServiceNow developer account

Tip: everything in ServiceNow is reachable from the **All** menu at the top left. Start typing a module name (like "Incident") and it filters.

---

## Part 1: Get a free instance

1. Go to `developer.servicenow.com` and sign in, or create a free account.
2. Click **Request Instance** and pick the latest release.
3. Wait a few minutes until it says **Ready to use**.
4. Click **Start building**. It signs you into the instance as admin.

Heads up: a developer instance goes to sleep when you're not using it, and ServiceNow takes it back if you don't log in for about 10 days. Log in once a week.

📸 `01-instance-ready.png`

---

## Part 2: Users, groups, and roles

### Step 1. Create the users

**All > User Administration > Users > New.** Fill in User ID, First name, Last name, Title, and Email, then click **Submit**. Do this four times:

| User ID | First | Last | Title | Email |
|---------|-------|------|-------|-------|
| kbryan | Karon | Bryan | Help Desk Technician | kbryan@cedarridge.local |
| mreyes | Maria | Reyes | RN, Clinical | mreyes@cedarridge.local |
| tbecker | Tom | Becker | Billing Manager | tbecker@cedarridge.local |
| lpark | Lena | Park | Front Desk | lpark@cedarridge.local |

After you submit, ServiceNow jumps to a notification settings page. That's normal for new users. Just go back to the menu.

### Step 2. Create the Help Desk group

**All > User Administration > Groups > New.**

- Name: `Cedar Ridge Help Desk`
- Manager: `Karon Bryan` (start typing and pick it from the list)
- Description: `Tier 1 help desk for Cedar Ridge Clinic`

Click **Submit**, then open the group again.

### Step 3. Add the members

In the group, go to the **Group Members** tab and click **Edit...** (not New; New creates a brand new user).

1. In the search box on the left, type `Karon`, click **Karon Bryan**, and click the **>** arrow.
2. Do the same for `System Administrator` (that's you while you're logged in as admin).
3. Click **Save**.

### Step 4. Give the group the itil role

Still in the group, go to the **Roles** tab and click **Edit...**. Search `itil`, move **itil** to the right side, and click **Save**.

Why: ServiceNow only lets you assign tickets to people who have the itil role. Putting it on the group means everyone on the team gets it.

📸 `02-help-desk-group.png` (Group Members tab showing both members)

### Step 5. Create the Network Team

Make one more group the same way:

- Name: `Cedar Ridge Network Team`
- Description: `Network and infrastructure team for Cedar Ridge Clinic`
- Members: `System Administrator`

---

## Part 3: The tickets

**All > Incident > Create New** for each one.

You don't set Priority yourself. Set **Impact** and **Urgency**, and Priority fills itself in.

### Ticket 1: Locked account

| Field | Value |
|-------|-------|
| Caller | Maria Reyes |
| Category | Access & Password |
| Channel | Phone |
| Impact | 2 - Medium |
| Urgency | 1 - High |
| Assignment group | Cedar Ridge Help Desk |
| Assigned to | Karon Bryan |
| Short description | `Account locked out, unable to chart` |
| Description | `Caller reports Windows says her account is locked. She can't log in to chart patients.` |

Priority should show **2 - High**. Click **Submit**, then open the ticket again.

1. **State:** In Progress
2. **Work notes:** `Verified caller identity by callback. Account showed locked in ADUC. Event 4740 on DC01 shows the bad passwords came from CLIENT01. Unlocked the account.`
3. Click **Update**.

Give it a minute (like you're waiting on the user to log in), then open it again:

1. **State:** Resolved
2. **Resolution Information** tab:
   - Resolution code: the **Permanent Fix Applied** option
   - Resolution notes: `Unlocked account in Active Directory. Caller logged in successfully while on the phone. Advised her to update the saved password on her phone.`
3. Click **Update**.

📸 `03-inc-locked-account-resolved.png` (open the ticket on the Resolution Information tab; the SLA list shows at the bottom)

### Ticket 2: Printer

| Field | Value |
|-------|-------|
| Caller | Lena Park |
| Category | Hardware |
| Impact | 3 - Low |
| Urgency | 2 - Medium |
| Assignment group | Cedar Ridge Help Desk |
| Assigned to | Karon Bryan |
| Short description | `Front desk printer not printing` |
| Description | `Jobs sit in the queue and never print. Other users at the front desk have the same problem.` |

Priority should show **4 - Low**. Submit. It goes to In Progress on its own because it's already assigned.

- Work note: `Cleared the stuck print queue and restarted the Print Spooler service. Test page printed.`
- Then Resolved, with resolution notes: `Stuck job blocking the queue. Cleared queue, restarted spooler, confirmed test print with caller.`

### Ticket 3: Escalation

| Field | Value |
|-------|-------|
| Caller | Tom Becker |
| Category | Network |
| Impact | 2 - Medium |
| Urgency | 2 - Medium |
| Assignment group | Cedar Ridge Help Desk |
| Assigned to | Karon Bryan |
| Short description | `Billing department can't reach the shared drive` |
| Description | `Whole billing team gets "network path not found" on the S: drive.` |

Priority should show **3 - Moderate**. Submit, then open it and escalate:

1. **Work notes:** `Confirmed it affects the whole billing team, not one PC. Ping to the file server fails from billing PCs but works from front desk. Looks like a network or switch issue. Escalating to the network team.`
2. Change **Assignment group** to `Cedar Ridge Network Team`. Watch **Assigned to** clear itself.
3. Click **Update**.

📸 `04-inc-escalated.png` (Notes tab showing the escalation note and the new group)

Leave this one for now. You'll resolve it at the end.

### Ticket 4: On Hold

| Field | Value |
|-------|-------|
| Caller | Maria Reyes |
| Category | Software |
| Impact | 3 - Low |
| Urgency | 3 - Low |
| Assignment group | Cedar Ridge Help Desk |
| Assigned to | Karon Bryan |
| Short description | `Outlook crashes when opening attachments` |
| Description | `Caller says Outlook closes without warning when she opens some email attachments. Started this week.` |

Submit, then open it:

1. Check the box **Comments (Customer visible)**. The text box switches from Work notes to Comments, which **the caller can see**.
2. Type: `Hi Maria, can you tell me which attachment type this happens with and send a screenshot of the error?`
3. **State:** On Hold. An **On hold reason** field appears. Set it to **Awaiting Caller**.
4. Click **Update**.

📸 `05-inc-on-hold.png`

Now pretend she replied:

1. **State:** In Progress
2. Check **Work notes** so you're back to internal notes, and type: `Caller says it only happens with PDF attachments. Repaired Office from Control Panel and reset the default PDF app. Tested with a PDF and it opened fine.`
3. Update. Then Resolved, with resolution notes: `Outlook crashed on PDF attachments. Repaired Office and reset the default PDF app. Caller confirmed PDFs open normally.`

### Finish Ticket 3

Open the escalated ticket and resolve it: `Network team replaced a failed switch port for the billing area. Billing confirmed the S: drive is back.`

---

## Part 4: Knowledge article

**All > Knowledge > Articles > Create New.**

- Knowledge base: `IT`
- Short description: `How to unlock a locked Active Directory account`
- Article body:

```
Symptoms: User sees "The referenced account is currently locked out" or can't sign in after several attempts.

Before you start: Verify the caller's identity (callback to the number on file). Never unlock or reset for someone you haven't verified.

Steps:
1. Open Active Directory Users and Computers on the domain controller.
2. Find the user, open Properties, go to the Account tab.
3. Check "Unlock account" and click Apply.
4. Have the user sign in while you're on the phone.

Find the cause: On the domain controller, check the Security log for Event ID 4740. "Caller Computer Name" shows which device sent the bad passwords, usually a phone or laptop with an old saved password. Have the user update it, or they'll get locked out again.

Lockout policy: 5 bad attempts locks the account for 30 minutes.
```

Click **Submit**, open the article, and click **Publish**. It goes to **Review** because the IT knowledge base needs approval. To approve it as admin: **All > Approvals** (or open the approval from the article), find the one for your article, and click **Approve**. It switches to Published.

📸 `06-knowledge-article.png` (view the article the way a tech reads it)

---

## Part 5: Close everything

Open each of the 4 resolved tickets and click **Close** at the top.

Then **All > Incident > All**, and filter to your four ticket numbers.

📸 `07-ticket-queue.png`

---

## Quick reference

| Term | What it means |
|------|---------------|
| Impact + Urgency | Together they set the Priority |
| Work notes | Internal, techs only |
| Additional comments | The caller can see these |
| On Hold | Waiting on the caller, a vendor, or a change. Pauses the SLA. |
| Escalation | Reassign to the team that owns the fix, with notes on what you already checked |
| itil role | What a user needs to be assigned tickets |
| Resolved vs. Closed | "I think it's fixed" vs. "confirmed and done" |
| Knowledge article | Write the fix once so every tech can repeat it |
