# ServiceNow ITSM Lab: a simulated MSP (NorteTech IT Services)

> 🚧 **Work in progress.** Done so far: foundation, SLAs, and **Active Directory → ServiceNow sync (LDAPS + MID Server)**. Next: real break/fix tickets. Hands-on lab on a free ServiceNow Personal Developer Instance. All companies, people and tickets are fictional.

I'm moving from hospitality into IT support (CompTIA A+ done, studying Network+ N10-009). I built this lab to learn **what ServiceNow is, how it's used and how to actually use it**, by running a fictional Managed Service Provider (MSP) from the admin side and from the help desk side.

Everything in ServiceNow is connected, like a chain:

**Companies → Users → Groups → Tickets → SLAs → Reports**

And users don't have to be typed in by hand: they come from **Active Directory** on my own Windows Server lab (DC01).

---

## What's in the lab so far

| Area | What I built |
|---|---|
| **MSP + clients** | NorteTech IT Services (Porto) + 3 client companies |
| **Users** | 9 client users, an L1 technician account (me) and an L2 escalation user |
| **Groups + roles** | `MSP Service Desk L1` and `MSP Network L2`, with the `itil` role given through the group (least privilege) |
| **Tickets** | Portal ticket, phone ticket, full troubleshooting case (INC0010002), a deliberate SLA breach test (INC0010003) |
| **Schedules** | 3 business-hour schedules (24/7, Mon–Sat, Mon–Fri) |
| **SLAs** | 12 SLA definitions: P1 + P3 × Response + Resolution for each client |
| **Testing** | SLA timers tested on a real P1. Testing found 4 config mistakes, which I fixed |
| **AD integration** | Users synced from **Active Directory** (DC01) through a **MID Server** over **LDAPS (636)**, matched on email, with manager, title and company |

**Skills practised:** incident lifecycle (ITIL 4), CompTIA troubleshooting method, priority (impact × urgency), work notes vs comments, role-based access control, SLA design (start/pause/stop conditions, schedules, time zones), testing and fixing configuration, **Active Directory (OUs, UPN suffixes, service accounts, PowerShell), MID Server, LDAP/LDAPS and certificates, import sets and transform maps**.

## Contents
1. [The scenario](#the-scenario)
2. [Steps 1–2: MSP and clients](#steps-12-the-msp-and-its-clients)
3. [Step 3: Time zone](#step-3-time-zone-why-it-matters-for-slas)
4. [Step 4: Users](#step-4-users)
5. [Step 5: Groups and roles](#step-5-groups-and-roles)
6. [Step 6: First tickets](#step-6-first-tickets)
7. [Steps 7–9: SLAs](#phase-2-slas)
8. [Steps 10–17: Active Directory → ServiceNow (LDAPS + MID Server)](#phase-3-active-directory--servicenow-ldaps-through-a-mid-server)
9. [Lessons learned](#lessons-learned)
10. [What's next](#whats-next)

---

## The scenario

**NorteTech IT Services** is a small MSP in Porto. It supports 3 clients, each with different opening hours, so each one needs different SLAs:

| Client | Type | Hours (SLA schedule) | Users |
|---|---|---|---|
| **Hotel Douro Vista** (Gaia) | Hotel | 24/7 | Ana Costa, Rui Almeida, Marta Sousa |
| **Clínica Dentária Sorriso** | Dental clinic | Mon–Sat 09:00–19:00 | Inês Ferreira, Tiago Martins, Pedro Lopes |
| **Contabilidade Ribeiro & Filhos** | Accounting firm | Mon–Fri 09:00–18:00 | João Pinto, Sofia Ribeiro, Carlos Ribeiro |

---

## Steps 1–2: The MSP and its clients

These are the companies that come with the developer instance. For this lab I created 4 of my own: the MSP and its 3 clients.

<img width="1920" height="1073" alt="Default companies in the developer instance" src="https://github.com/user-attachments/assets/f91031af-9120-4414-a17d-9c6325d5180c" />

**Setting up the MSP.** A note on the **Notes** field: admins check it for important information about a company. For example, "the server room key is at reception", or "if something happens, call person X". It's good practice to keep it up to date, because it makes the whole team more efficient.

<img width="1893" height="412" alt="Creating NorteTech IT Services" src="https://github.com/user-attachments/assets/5842cfa9-7425-484d-b059-6eafd1239e4a" />

**Client 1: Hotel Douro Vista**

<img width="1907" height="436" alt="Creating Hotel Douro Vista" src="https://github.com/user-attachments/assets/7f58ba29-6276-421c-8e4e-22c5153aa343" />

**End result.** By default the company form doesn't show *what* this company is to us (a client, a partner, a vendor). So I went into **Form Layout** and added the **Customer** and **Country** fields.

> **Note:** in a real company, any change like this should follow a thought-out plan: risk assessment, scope, end users, a rollback plan, time of execution and approval, all decided and approved *before* the change. For this lab, let's assume I went through all of that and the change was approved.

<img width="1894" height="420" alt="Company form with Customer and Country fields" src="https://github.com/user-attachments/assets/97cb8c18-54e6-4929-a4e0-17f16e70d8ff" />

Creating the other clients:

<img width="1907" height="444" alt="Creating the clinic" src="https://github.com/user-attachments/assets/5759396e-a201-4bb3-89a9-749ad2609c5a" />

<img width="1917" height="466" alt="Creating the accounting firm" src="https://github.com/user-attachments/assets/5bf346ea-c1cf-4cbf-99a8-d7f446941ce1" />

Searching for the companies I created:

<img width="1916" height="842" alt="Company list search" src="https://github.com/user-attachments/assets/c73ce0d5-f6d9-43bc-b608-08dd1f965979" />

The search returns lots of companies. This tells us something: **in the real world, data is messy**, and one condition isn't enough for an accurate result. So I added a second condition, **"Created today"**, and saved it as a filter.

<img width="1905" height="570" alt="Filter with two conditions" src="https://github.com/user-attachments/assets/4ac96517-a4b0-49b3-8001-f3a4163d50b7" />

---

## Step 3: Time zone (why it matters for SLAs)

Why even bother changing the time zone? Simple: **SLAs**.

In ServiceNow, every user has their own time zone. This might sound obvious, but as the admin or help desk, our obligation is the SLAs (Service Level Agreements): we have to make sure we meet what we agreed with each client. With the wrong time zone, tickets would show the wrong times, and reports could show SLA breaches that didn't really happen (or hide real ones).

The system default was **America/Los_Angeles**. I set it to **Europe/London**, which runs on the same clock as Lisbon/Porto (Europe/Lisbon wasn't in the list).

<img width="1916" height="524" alt="Setting the time zone" src="https://github.com/user-attachments/assets/08c7dabe-f1b6-4f5e-829e-497256cb10f5" />

---

## Step 4: Users

This is the list of users that comes with the developer instance.

<img width="1915" height="865" alt="Default user list" src="https://github.com/user-attachments/assets/8a0ed710-4833-4a73-90bd-3636ccb7a2bd" />

**How users get here in the real world.** In a hybrid setup, a company's on-premises **Active Directory** is synced to **Entra ID** for identity management. ServiceNow is connected too, so when users are added or removed they show up here automatically. This is called **provisioning**. It's also why revoking a user's access in Entra ID matters: it logs them out of everything.

Two common ways this works:
- **ServiceNow pulls from AD** over **LDAP** (Lightweight Directory Access Protocol), ideally **LDAPS on port 636, encrypted with TLS**, through a MID Server. LDAP is a way for an app to ask Active Directory questions, like "give me the list of users and what's changed". These imports are usually **scheduled** (for example, once a day). *I built exactly this later in the lab, see [Phase 3](#phase-3-active-directory--servicenow-ldaps-through-a-mid-server).*
- **Entra ID pushes users to ServiceNow** using SCIM provisioning.

This matters for **Joiner/Mover/Leaver** tickets. A common one is "we created a new user but they don't show up": usually the sync just hasn't run yet.

**How MSP clients create tickets.** Before creating users, it helps to know how they'll contact us:
- **Self-service forms/portal:** they create a ticket automatically, with more consistent information.
- **Microsoft Teams chat:** becoming popular with Microsoft 365 clients.
- **Phone calls:** mostly small businesses, or urgent issues. General rule: **urgent = call, not urgent = submit a ticket.**
- **Email:** users email the support address, and the email becomes a ticket automatically.
- **Automation:** monitoring tools (RMM) watch client devices and create tickets automatically when something goes wrong, like a full disk or a failed backup, often before the user even notices.

While creating the first user, I had to edit the form layout again to add the **Company** field to the user form. (I created 9 users; I'm only showing one here because the rest is the same.)

<img width="1914" height="614" alt="Adding Company to the user form" src="https://github.com/user-attachments/assets/abded3de-0860-4ade-b5c6-76951bdf313b" />

**End result.** Looking back, I got curious whether proper capitals and accents really matter. They do, and here's why: **attention to detail**. If a name is wrong, missing accents or not capitalised, every automatic email looks like *"Dear joao costa…"*, which is unprofessional.

<img width="1917" height="720" alt="Client users with correct names" src="https://github.com/user-attachments/assets/ba8d9cd5-8375-441e-a80f-b4c588e7552e" />

---

## Step 5: Groups and roles

**What is a group in ServiceNow?** A group is a team. Tickets are assigned to a **group** first (the *Assignment group*) and land in that team's queue. Then a free member assigns the ticket to themselves. A group can also give permissions to its members (like an AD security group) and has a group email for notifications (like a distribution list).

I created two groups: **MSP Service Desk L1** (first line) and **MSP Network L2** (escalations).

<img width="1912" height="292" alt="The two groups" src="https://github.com/user-attachments/assets/6750fb47-9790-4c86-a733-45fc4887c640" />

**What are roles?** Roles decide what you're allowed to do. `itil` users work with tickets: like housekeeping in a hotel, they do the day-to-day work. Both groups got the `itil` role, **not** `itil_admin`, because that gives more permissions than needed. **Least privilege, everywhere. Always.**

<img width="1914" height="744" alt="Assigning the itil role to the groups" src="https://github.com/user-attachments/assets/3125b06d-aae9-4573-ace9-8c3d1e881d2d" />

Adding the IT technician (me) to the L1 group. Because the group has the `itil` role, every member **inherits** it.

<img width="1903" height="625" alt="Adding my user to the L1 group" src="https://github.com/user-attachments/assets/5e466d93-cdbd-4e79-8a33-dbbd1af2c84c" />

Checking that the role was inherited:

<img width="1771" height="820" alt="Inherited itil role" src="https://github.com/user-attachments/assets/daa19e2c-a597-49ef-8249-771880c87709" />

Adding an L2 support user:

<img width="1833" height="692" alt="Adding an L2 user" src="https://github.com/user-attachments/assets/ee3e9bbf-2244-4750-b968-cdf8de31fb52" />

> **Note:** the blue banner about a *queued* process shows that changes take time to apply. This is relevant when creating or deleting users: platforms don't always sync instantly.

---

## Step 6: First tickets

This is where everything so far comes alive.

### Checking the accounts work

When I created my user (`oleksiy.kostenko`), I generated a password and forced a password change on first login. It works:

<img width="443" height="609" alt="Forced password change at first login" src="https://github.com/user-attachments/assets/f458613d-98f3-4d33-9df6-70dc23800ca5" />

What the IT support team sees (`itil`):

<img width="1920" height="1020" alt="Agent view" src="https://github.com/user-attachments/assets/4ea48266-2fc0-461a-88ac-93a8489982a7" />

What a normal user sees:

<img width="1911" height="1001" alt="End-user portal view" src="https://github.com/user-attachments/assets/d77cdcb4-fe68-4c43-8455-c493aa1a9420" />

Both views come from **role-based access control (RBAC)**. My L1 user inherits `itil` through the L1 group, so I land in the agent view and can work all tickets. Ana has no role, so she gets default end-user access: the portal and only her own tickets. Following least privilege, everyone gets the minimum access they need for their job. This protects sensitive ticket data, like the clinic's patient information. Entra ID works the same way: an L1 tech gets the *Helpdesk Administrator* role, not *Global Administrator*.

### INC0010001: first ticket (portal) and a lesson learned

Ana (Hotel Douro Vista) reports her issue through the self-service catalog (**Service Catalog → Can We Help You? → Create Incident**): her new headset isn't working. I set urgency to **Low**, because her speakers still work, so she has a workaround.

As she types, ServiceNow suggests matching knowledge articles, so users can often fix simple problems themselves before submitting (**ticket deflection**). Fewer simple tickets means techs have more time for complex ones. The articles shown there are written by the support team.

<img width="1920" height="578" alt="Ana submitting a ticket from the portal" src="https://github.com/user-attachments/assets/93b4ed7e-61f0-415c-826d-a7b23869949d" />

Ticket created:

<img width="1922" height="908" alt="Ticket created" src="https://github.com/user-attachments/assets/55a406a4-d80c-4908-9daf-28a8547fd13b" />

Here is Ana's ticket, next to the demo tickets the instance comes with.

**How the queue is worked.** ServiceNow calculates **priority** itself from **impact × urgency**, so it's consistent. Impact and urgency have 3 levels each (High, Medium, Low). Priority has 5 (1 Critical to 5 Planning). The queue is worked by priority first. Within the same priority, I pick the ticket **closest to breaching its SLA**. In an MSP that isn't always the oldest ticket, because each client has different SLA times.

<img width="1910" height="976" alt="Incident queue" src="https://github.com/user-attachments/assets/1ddf6120-0c21-4954-bc56-0358a16a471a" />

While assigning the ticket to myself, I hit this error. It turned out provisioning had put me in **2 groups at once**. Removing me from the extra group fixed it, and I could assign the ticket to myself.

<img width="843" height="114" alt="Assignment error" src="https://github.com/user-attachments/assets/370a97ee-9397-423c-8aca-5923cfe10565" />

Ticket assigned:

<img width="1920" height="789" alt="Ticket assigned to me" src="https://github.com/user-attachments/assets/cd5749e0-787a-470e-9c0b-56d4e37a10c0" />

Opening the ticket. From here I follow ITIL practice and document my troubleshooting as I go.

<img width="1921" height="915" alt="Ticket form" src="https://github.com/user-attachments/assets/5c3b6724-39b6-4d75-8fb9-966f7aa23f77" />

> **Work notes vs comments.** Compose → **Work notes** (yellow box, 🔒 "Only internal users can see work notes") is for the team: what I checked, what I found and what I think. **Comments** are visible to the customer.

**Lesson learned.** My technician reply was recorded under the **caller's** name (Ana).
- **Cause:** I was impersonating Ana in a tab that shared the same browser session (login cookies) as my technician session, so ServiceNow correctly logged the comment as her.
- **Fix:** I closed this ticket as a test and repeated the scenario with **separate browser sessions**: admin/impersonation in normal Chrome, my L1 account in an Incognito window.
- **Real-world practice:** MSP technicians keep sessions separate with different browser profiles, often one per client tenant, and use separate admin accounts for privileged tasks. This avoids acting as the wrong user or in the wrong client's environment.

<img width="453" height="653" alt="Reply logged under the caller's name" src="https://github.com/user-attachments/assets/45683831-c84b-4e67-9259-7c1bab30d863" />

### INC0010002: full troubleshooting case

**João Pinto** (Contabilidade Ribeiro) can't open the **Z: drive** (`\\FS01\Clientes`). The error: *"The user name or password is incorrect."* *(The caller's replies were role-played.)*

I followed the **ITIL incident lifecycle**:
1. **Logged:** portal ticket.
2. **Assigned:** to L1 (me).
3. **Triaged:** scope + priority.
4. **Investigated:** questions, error, theory.
5. **Fixed:** remote session, with the user's permission.
6. **Verified:** with the user's feedback.
7. **Resolved:** resolution code + notes on what happened.

| CompTIA step | What I did |
|---|---|
| 1. Identify the problem | Asked for the exact error and a screenshot, and what changed. His colleagues can access Z: fine, so the issue is with **his account**, not the server. He had **recently changed his password**. |
| 2. Theory | Windows was still sending the **old password** saved in Credential Manager. |
| 3. Test | Asked permission and arranged a time for a remote session. The **FS01** entry in Credential Manager still had the old credentials. |
| 4–5. Plan + fix | **Removed** the saved credential instead of just editing it, so no stale password is left behind (root cause, not symptom). Then remapped the drive. |
| 6. Verify | The user confirmed Z: works again. |
| 7. Document | State **Resolved** (not Closed, because the customer has the last word), resolution code *Solution provided*, resolution notes. |

```cmd
net use Z: /delete
net use Z: \\FS01\Clientes /persistent:yes
```

**Priority:** portal tickets default to Impact 3. Impact 3 × Urgency 1 = **P3 Moderate**. Only one user was affected, so I confirmed the impact rather than raising it.

**What I'd do differently:** the ticket waited from 11:17 to 18:03 between steps. With real SLAs, that gap would be a breach. That's exactly what Phase 2 is about.

My troubleshooting method (CompTIA Network+ 7 steps + ITIL + ServiceNow), which I made as a reference to use on every ticket:

<img width="700" alt="L1 troubleshooting flow: CompTIA 7 steps + ITIL + ServiceNow" src="https://github.com/user-attachments/assets/20501a12-8b01-45c1-8d89-a922e20e7352" />

*Simulated screen, made for this lab scenario (not a real capture):*

<img width="760" height="370" alt="SIMULATED Credential Manager showing the FS01 entry" src="https://github.com/user-attachments/assets/83e4a490-2d11-41b3-9389-4ef527409b0c" />

<details>
<summary>📋 <b>INC0010002: full ticket activity (click to expand)</b></summary>

<img width="556" alt="INC0010002 activity stream, newest at top" src="https://github.com/user-attachments/assets/09865667-16d1-4e32-aa7a-5781eb7aaca0" />

</details>

---

## Phase 2: SLAs

**SLAs (Service Level Agreements) are what MSPs are built on.** An SLA is an agreement between the provider and the client that the provider must uphold. It usually sets two targets, depending on priority:
- **Response:** how fast we pick up the ticket.
- **Resolution:** how fast we fix it.

### Step 7: Schedules

SLAs use **schedules**, which define *when* the SLA clock is allowed to run:
- **The hotel runs 24/7.** If a P1 ticket is opened at 2 AM with a 4h resolution target, the timer starts right away.
- **The dental clinic is open Mon–Sat 09:00–19:00.** If they open a ticket at 18:30, only 30 minutes count today. The clock pauses at closing time and resumes at 09:00 the next working day.
- If time runs out, the SLA is **breached**. The clock keeps counting, so you can see by how much.

Creating the schedule for the accounting firm (**System Scheduler → Schedules → Schedules**):

<img width="1901" height="846" alt="Accounting firm schedule" src="https://github.com/user-attachments/assets/afdf8887-54bd-4bed-8f65-b1c8631fe1eb" />

Checking the record was applied:

<img width="1907" height="732" alt="Schedule entry: every weekday 09:00-18:00" src="https://github.com/user-attachments/assets/2561329e-b1f9-43ef-9f32-140d2f0d56e1" />

The clinic also works on Saturdays, so instead of "Every weekday" I used **Repeats: Specific** and ticked Monday to Saturday.

<img width="1886" height="610" alt="Clinic schedule Mon-Sat" src="https://github.com/user-attachments/assets/03440cde-d390-482d-8200-53869a2483ef" />

The hotel is open 24/7, so its entry is **All day, Daily**.

<img width="1913" height="792" alt="Hotel 24/7 schedule" src="https://github.com/user-attachments/assets/cc8a3e01-cedb-492c-a424-08589d0d7cf0" />

### Step 8: SLA definitions

**All → Service Level Management → SLA → SLA Definitions.** 12 SLAs: P1 and P3, Response and Resolution, for each client.

| Client | P1 Response | P1 Resolution | P3 Response | P3 Resolution |
|---|---|---|---|---|
| Hotel Douro Vista (24/7) | 15 min | 4 h | 1 h | 24 h |
| Clínica Dentária Sorriso (Mon–Sat) | 30 min | 4 h | 2 h | 16 h |
| Contabilidade Ribeiro (Mon–Fri) | 30 min | 8 h | 2 h | 16 h |

How each SLA is built:

| Setting | Value | Why |
|---|---|---|
| **Start** | `Caller → Company` is *client* **AND** `Priority` is *P1/P3* | Uses the caller's company from their user record (dot-walking), which is always filled in. The ticket's own Company field can be empty. |
| **Pause** | `State` is *On Hold* | The clock shouldn't run while we wait for the customer. |
| **Stop (Response)** | `Assigned to` is not empty **OR** Resolved **OR** Closed | The response promise is met when a tech takes ownership. |
| **Stop (Resolution)** | Resolved **OR** Closed | Only stops when the issue is actually fixed. |
| **Schedule / time zone** | Client schedule, Europe/London | Clients have no time zone of their own, so it's set on the SLA. |

First draft of the hotel P1 Resolution SLA. This version used the ticket's **Company** field; I later changed every SLA to **Caller → Company**:

<img width="1897" height="844" alt="First draft of Hotel P1 Resolution SLA" src="https://github.com/user-attachments/assets/fba49ff3-28af-447e-b8d2-c9cae0f53fc1" />

Pause and stop conditions:

<img width="1630" height="355" alt="Pause condition: State is On Hold" src="https://github.com/user-attachments/assets/b596ae53-e7aa-4183-ac87-cc09a0843297" />

<img width="1902" height="790" alt="Resolution SLA: pause on On Hold" src="https://github.com/user-attachments/assets/a5f5c129-b711-4092-9255-935bc98e30d7" />

<img width="1791" height="424" alt="Resolution stop: Closed OR Resolved" src="https://github.com/user-attachments/assets/af508ffa-ed6e-4732-9080-ebb3d7dad16e" />

<img width="1477" height="510" alt="Response stop: Assigned to is not empty OR Resolved OR Closed" src="https://github.com/user-attachments/assets/b29a7787-9c96-44a1-be17-bd12a9bd99bd" />

I built the first hotel SLAs by hand, then cloned them for the other priorities and clients with **Insert and Stay** (≡ menu, top left).

<img width="1914" height="271" alt="First hotel SLAs" src="https://github.com/user-attachments/assets/ef9dc7c0-a7f7-4193-b5f3-979f0b351fa3" />

All 12:

<img width="1917" height="964" alt="All 12 SLA definitions" src="https://github.com/user-attachments/assets/61bd72bb-5c92-434c-a95c-5ecae4237840" />

### Step 9: Testing the SLAs (and finding my own mistakes)

**Prep:** I deactivated ServiceNow's built-in demo SLAs (like *"Priority 1 resolution (8 hour)"*). They also start on P1 tickets, so they would have attached extra timers. I **deactivated rather than deleted** them, so the change can be reversed.

**Test (INC0010003):** as my L1 user, I logged a **P1** by phone for Hotel Douro Vista: *"Hotel-wide Wi-Fi and front desk PCs offline"* (Impact 1 × Urgency 1 = P1 Critical). I left it **unassigned on purpose**, to watch the 15-minute response target run out.

The response SLA **breached** after 15 minutes (128% elapsed), while the 4h resolution SLA kept running:

<img width="1328" height="146" alt="Response SLA breached" src="https://github.com/user-attachments/assets/d558087b-e4f0-4697-bb8f-33a0a43e1a67" />

The same ticket from the L1 perspective:

<img width="1913" height="334" alt="SLA timers from the L1 view" src="https://github.com/user-attachments/assets/81635863-5a83-49f7-8792-1452185b807a" />

**What the test found.** Two things didn't behave as designed:
1. **4 timers attached instead of 2.** The hotel **P3** SLAs also attached to a **P1** ticket.
2. **Assigning the ticket didn't stop the response timer.**

So I audited all 12 SLAs one by one (start, pause and stop conditions + Active) and found **4 kinds of mistake**:

| Problem | Cause | Fix |
|---|---|---|
| P3 SLAs starting on P1 tickets | Cloned from the P1 SLA; the priority was never changed | Changed the start condition to *Priority is 3 - Moderate* |
| Response timers not stopping on assignment | *Assigned to is not empty* missing from the stop condition | Added it to every Response SLA |
| A Resolution SLA stopping on assignment | *Assigned to* added to the wrong SLA type | Removed it: Resolution stops only on Resolved/Closed |
| Hotel P1 Response switched off | Deactivated by accident with the demo SLAs | Ticked *Active* again |

**Lesson:** cloning copies **everything**, mistakes included. One small error in the first SLA became the same error in several SLAs. **Test before going live**, and when you find a bug, check everything that was copied from the same source.

*Next: re-test with a new ticket, including the On Hold pause.*

---

## Phase 3: Active Directory → ServiceNow (LDAPS through a MID Server)

**Goal:** stop typing users into ServiceNow by hand. In a real company, people are created **once** in Active Directory, and ServiceNow picks them up automatically. I connected my own Windows Server lab (DC01) to ServiceNow so the NorteTech users come straight from AD.

**How it works (the big picture):**

```mermaid
flowchart LR
    AD["Active Directory<br/>DC01 · OU=NorteTech"] -- "LDAPS · TCP 636<br/>(encrypted, read-only account)" --> MID["MID Server<br/>(Windows service on DC01)"]
    MID -- "HTTPS · TCP 443<br/>outbound only" --> SN["ServiceNow instance<br/>(cloud)"]
    SN --> IS["Import set<br/>(staging table)"] --> TM["Transform map<br/>(match on email)"] --> USERS["sys_user<br/>(users)"]
```

**Why a MID Server?** ServiceNow lives in the cloud and my domain controller sits on a private network (10.0.2.x) that the internet can't reach. The **MID Server** is a small Java program installed *inside* the network. It only makes **outbound** HTTPS connections to ServiceNow and asks "any work for me?". So I didn't have to open any inbound firewall ports. This is the same pattern MSPs use to reach client networks.

> **Plan before change:** before touching DC01, I took a **VirtualBox snapshot** (*Pre-ServiceNow-LDAP*). That's my rollback plan: if anything breaks the domain, I can go back in a minute.

| Step | What | Where |
|---|---|---|
| 10 | Prepare Active Directory | DC01 (PowerShell) |
| 11 | ServiceNow account for the MID Server | ServiceNow |
| 12 | Install + validate the MID Server | DC01 + ServiceNow |
| 13 | LDAP server record + first connection test (**failed: error code 8**) | ServiceNow |
| 14 | Fix: switch to **LDAPS (636)** with a certificate | DC01 |
| 15 | Choose *what* to import (OU definition + filter) | ServiceNow |
| 16 | Data source → import set → transform map | ServiceNow |
| 17 | Run the import and check the result | ServiceNow |

---

### Step 10: Prepare Active Directory

My DC01 lab already had a "corporate" structure with about **300 users** (OU=Europe and OU=USA). ServiceNow must **not** import those, so everything for this lab goes into its **own OU**. Later I point ServiceNow (and Entra ID) at that OU only.

```
OleksiyKostenko.local
└── NorteTech                      ← ServiceNow only looks here
    ├── Clients
    │   ├── Hotel Douro Vista          (3 users)
    │   ├── Clinica Dentaria Sorriso   (3 users)
    │   └── Contabilidade Ribeiro e Filhos (3 users)
    ├── Staff                      (me + the L2 engineer)
    ├── Groups                     (mirror the ServiceNow groups)
    └── Service Accounts           (accounts used by integrations)
```

I wrote one PowerShell script ([`scripts/ad-setup-nortetech.ps1`](scripts/ad-setup-nortetech.ps1)) instead of clicking through ADUC 11 times. It's **safe to re-run**: it checks whether each item exists before creating it.

**What it does, and why:**

| What | Why |
|---|---|
| Adds **UPN suffixes** (`hoteldourovista.example`, `clinicasorriso.example`, `ribeirofilhos.example`, `nortetech.example`) | So each user's sign-in name is the **same as their email** in ServiceNow (`ana.costa@hoteldourovista.example`). One identity everywhere. Entra ID will need this too. |
| Creates the **OUs** above | Clean scope for the sync, and each client separated, like an MSP would. |
| Creates **11 users** with first/last name, display name, **title**, **company**, department and **manager** | ServiceNow can copy all of this, so I don't have to type it twice. Company names are spelled **exactly** like the ServiceNow companies (accents included), because that's how they get matched. |
| Creates groups `MSP Service Desk L1`, `MSP Network L2` and one per client | Same names as the ServiceNow assignment groups, ready for a group sync later. |
| Creates **`svc-snow-ldap`** in *Service Accounts* | The account ServiceNow uses to **read** AD. It's a plain Domain User (read-only by default), so **least privilege**, not a Domain Admin. |
| Checks the **KDS root key** | Needed later by the Entra Cloud Sync agent. It already existed. |

**Problem I hit: name clash.** The corporate part of my AD already had an `ana.costa` (HR) and a `joao.pinto` (IT). Logon names (*sAMAccountName*) must be unique in the whole domain. So the client accounts get a **client code** in front: `hdv.ana.costa`, `cds.ines.ferreira`, `crf.joao.pinto`, `nt.oleksiy.kostenko`. The **email/UPN** stays `ana.costa@hoteldourovista.example`, and that's what ServiceNow matches on. (In real life each client would usually have its own domain, so this wouldn't happen.)

**Passwords:** the script creates every account **disabled with no password**. I then ran a second small script ([`scripts/ad-enable-nortetech.ps1`](scripts/ad-enable-nortetech.ps1)) that **asks me** for the passwords (`Read-Host -AsSecureString`) and enables the accounts. **No password is ever written in a script or a file.**

<!-- 📸 SCREENSHOT: PowerShell result list (12 accounts Enabled = True) or ADUC showing the NorteTech OU -->

---

### Step 11: A ServiceNow account for the MID Server

The MID Server logs in to ServiceNow with its **own** account, never mine or admin's.

**All → User Administration → Users → New:**
- **User ID:** `svc.mid`
- **Identity type:** *Machine*, and **Internal Integration User** ticked. This is the new name for *"Web service access only"*: the account **can't log in to the website**, only connect from a program.
- **Role:** `mid_server`. It brings the SOAP/REST roles it needs with it (they show as *inherited*).

**Problem I hit: "User cannot be authenticated or is missing the proper roles."** The roles were fine, so the password was the issue. Two reasons:
1. On a **Machine** account, ServiceNow only lets you **Generate** a password; the box doesn't accept typing.
2. The VM can use a **different keyboard layout** from my PC, so symbols come out differently.

**Fix:** generated the password, saved it in my password manager, and **pasted** it (not typed) into the installer. Connection OK.

---

### Step 12: Install and validate the MID Server

**Download:** inside DC01, **All → MID Server → Downloads → Windows (MSI) 64-bit** (457 MB).

**Installer choices:**

| Screen | Value | Why |
|---|---|---|
| Instance URL / user | `https://<my-instance>.service-now.com` / `svc.mid` | The account from Step 11 |
| MID Server name | `NorteTech-MID-DC01` | Says *who* and *where* |
| Windows service account | `OLEKSIYKOSTENKO\svc-mid` (created with the installer's **+** button) | The MID runs as a Windows service; it needs an account with *Log on as a service* |

**Problems I hit:**
- **"Invalid Service Account"** when I typed just `svc-mid`. On a domain controller there are no local accounts, so it needs the **domain prefix**: `OLEKSIYKOSTENKO\svc-mid`.
- **Warning: can't reach install.service-now.com.** Only means no auto-upgrade. Fine for a lab.
- **Warning: low disk space** (26.6 GB free, 36 GB recommended). The MID actually uses about 2 GB. Shows up later as an open *DiskSpaceCheck* issue. Accepted for the lab.

**Validate it in ServiceNow:** **All → MID Server → Servers → NorteTech-MID-DC01 → Validate**. A new MID Server isn't trusted until an admin validates it. During validation it restarts, so for about a minute it shows **Down / Validating**, then **Up / Yes**.

<!-- 📸 SCREENSHOT: MID Servers list showing NorteTech-MID-DC01  Status = Up, Validated = Yes -->

> **Lab compromise:** the MID Server runs **on the domain controller** to save RAM (16 GB host). In production it would be on its own member server, because a DC should run as little extra software as possible.

---

### Step 13: The LDAP server record (and the first failure)

**All → System LDAP → Create New Server:**

| Field | Value | Why |
|---|---|---|
| Server URL | `ldap://10.0.2.10:389` *(changed in Step 14)* | Where AD is |
| Starting search directory | `OU=NorteTech,DC=OleksiyKostenko,DC=local` | ServiceNow only looks **inside NorteTech**, so the ~300 corporate users are never touched |
| Login distinguished name | `svc-snow-ldap@nortetech.example` | The read-only account from Step 10 |
| MID Server | `NorteTech-MID-DC01` | ServiceNow can't reach 10.0.2.10 directly |
| Attributes | `cn, sAMAccountName, userPrincipalName, givenName, sn, displayName, mail, title, company, department, manager, telephoneNumber, mobile, userAccountControl, distinguishedName, objectGUID, source, member, description` | Only what I need. Importing *every* attribute can hit the row size limit |
| Listener | **Off** | A listener (live change notifications) doesn't work through a MID Server |

**Two small catches:**
- Chrome **autofilled a saved password** (most likely my admin one) into the *Login password* box. If I hadn't noticed, ServiceNow would have tried to log in to AD with the wrong password. I deleted it and typed the service account's password. **Always check autofill on credential fields.**
- Clicking **Update** saves *and leaves* the page, and one of my edits didn't stick. **≡ → Save** keeps you on the form so you can check what saved.

**Test Connection → failed:**

```
LDAP: error code 8 - 00002028: LdapErr: DSID-0C09035C, comment: The server requires
binds to turn on integrity checking if SSL\TLS are not already active on the connection
```

**What it means:** error code 8 is *strongerAuthRequired*. DC01 is hardened to **refuse plain, unencrypted LDAP logins** on port 389, because a simple bind there sends the password across the network in clear text. That's a good thing. The right fix isn't to weaken the DC; it's to **encrypt the connection**.

<!-- 📸 SCREENSHOT: the red "error code 8" banner on the LDAP server record -->

---

### Step 14: Fix: LDAPS on port 636

**LDAPS = LDAP inside TLS** (like HTTP → HTTPS). For that, the DC needs a **certificate**, and the MID Server needs to **trust** it. Script: [`scripts/ad-ldaps-for-mid.ps1`](scripts/ad-ldaps-for-mid.ps1).

1. **Create a certificate for the DC**, issued to its full name, `dc01.oleksiykostenko.local`, with the *Server Authentication* purpose:
   ```powershell
   New-SelfSignedCertificate -DnsName dc01.oleksiykostenko.local, dc01 `
     -CertStoreLocation Cert:\LocalMachine\My `
     -TextExtension '2.5.29.37={text}1.3.6.1.5.5.7.3.1'
   ```
   AD DS automatically uses a valid server certificate for LDAPS. The script then **connects to port 636 and checks the certificate it gets back**, as proof.
2. **Make the MID Server trust it.** The MID Server is Java, and Java has its **own** list of trusted certificates (`cacerts`), separate from Windows. So I exported the cert and imported it with `keytool`:
   ```powershell
   keytool -importcert -alias dc01-ldaps -file C:\Temp\dc01-ldaps.cer `
     -keystore "C:\ServiceNow MID Server NorteTech-MID-DC01\agent\jre\lib\security\cacerts"
   ```
3. **Restart the MID service** so Java reloads its trust list.
4. In ServiceNow, change the server URL to:
   ```
   ldaps://dc01.oleksiykostenko.local:636
   ```
   It must be the **name**, not the IP: the certificate was issued to the name, and TLS checks that they match.

**Test Connection → Connected successfully.** ✅

<!-- 📸 SCREENSHOT: LDAP server "Connected successfully" with the ldaps:// URL visible -->

> **Lab vs production:** I used a **self-signed** certificate. In a real company the DC gets its certificate from an internal **Certificate Authority (AD CS)**, which every machine already trusts.

---

### Step 15: Choose *what* to import

**LDAP OU Definitions → New** (on the LDAP server record):

| Field | Value | Why |
|---|---|---|
| Name | `NorteTech Users` | |
| RDN | *(empty)* | Search the whole NorteTech OU (Clients + Staff) |
| Table | `User [sys_user]` | Where users end up |
| Filter | `(&(objectClass=user)(objectCategory=person)(mail=*))` | Only **people with an email**. The service account has no email, so it's skipped automatically |

**Browse** showed exactly **11 people**: 9 client users plus 2 staff, no service account, and the accents (Inês, João) came through correctly.

<!-- 📸 SCREENSHOT: LDAP Browse showing the 11 CN=... entries -->

---

### Step 16: Data source → import set → transform map

ServiceNow never writes AD data straight into the user table. It goes through a **staging area** first:

**AD → Data source → Import set table (staging) → Transform map (rules) → sys_user**

That way, a bad import can be checked before it touches real users.

1. **Data source** `NorteTech AD Users` (Type *LDAP*, target *NorteTech Users*). **Test Load 20 Records** → *Processed 11, errors 0.* These are rows in the staging table only, not real users yet.
2. **Transform map** `NorteTech AD Users -> sys_user` (staging table → *User [sys_user]*).

**The most important setting: Coalesce.** I created one **field map**, **`mail` → `Email`**, with **Coalesce** ticked. *Coalesce* means "use this field to find the existing record". Without it, ServiceNow would **create a second Ana Costa** instead of updating the one already linked to her tickets. I match on **email** because the logon names are different (`hdv.ana.costa` in AD vs `ana.costa` in ServiceNow), but the email is the same in both.

**Run script** (on the transform map). It does what simple field maps can't:

```javascript
// User ID = the part of the UPN before "@"  (ana.costa@hoteldourovista.example -> ana.costa)
var upn = source.u_userprincipalname.toString();
if (upn.indexOf('@') > -1) target.user_name = upn.split('@')[0];

target.first_name = source.u_givenname;
target.last_name  = source.u_sn;
target.title      = source.u_title;
target.source     = source.u_source;          // links the user to its AD object

// Company: AD "company" text -> the matching ServiceNow company record
var co = new GlideRecord('core_company');
if (co.get('name', source.u_company.toString())) target.company = co.getUniqueValue();

// Disabled in AD (userAccountControl bit 2) -> inactive in ServiceNow  (a "Leaver")
var uac = parseInt(source.u_useraccountcontrol.toString(), 10) || 0;
target.active = ((uac & 2) == 0);
```

That last part matters for **Joiner/Mover/Leaver**: when someone leaves and IT **disables** them in AD, the next import makes them **inactive** in ServiceNow too.

**onComplete script** (*Transform Scripts → When: onComplete*): sets each user's **manager**. AD stores the manager as a path (`CN=Marta Sousa,OU=Hotel Douro Vista,...`), so the script finds the ServiceNow user whose *source* is that path. It runs **after** all users exist, so a manager is always found, even if they're imported after their staff. Both scripts are in [`scripts/servicenow-transform-scripts.txt`](scripts/servicenow-transform-scripts.txt).

---

### Step 17: Run it and check

**Data source → Load All Records → Run Transform → Transform.**

| Total | Updates | Inserts | Errors |
|---|---|---|---|
| 11 | **10** | **1** | 0 |

- **10 updated:** existing users matched by email and enriched from AD (title, manager, company, link to AD). No duplicates.
- **1 inserted:** one person's email in ServiceNow **didn't match** AD, so ServiceNow created a new user instead. Coalesce did its job; the **data** was wrong. This is the most common real-world sync problem: *"there are two of the same user"*. **Fix to do:** find the row with State *Inserted* in the import set, correct the email on the original user, and deactivate the duplicate.

<!-- 📸 SCREENSHOT: Import set run row — Total 11, Inserts 1, Updates 10, Errors 0 -->

**Side effect to know about:** imported users now have a `source` that points to AD. For users like that, ServiceNow checks the password **against AD** at login, so my technician account should now use my **AD password** (not tested yet). One password, managed in one place: that's the point.

### Problems I hit in Phase 3 (summary)

| Problem | Cause | Fix |
|---|---|---|
| `ana.costa` / `joao.pinto` already existed in AD | Logon names must be unique in the domain | Client code prefix (`hdv.`, `cds.`, `crf.`, `nt.`); email/UPN unchanged |
| MID: *"User cannot be authenticated"* | Machine accounts only take **generated** passwords + VM keyboard layout | Generate, store in password manager, paste |
| MID: *"Invalid Service Account"* | No domain prefix on a domain controller | `OLEKSIYKOSTENKO\svc-mid` |
| Saved password autofilled into the LDAP bind field | Browser autofill | Deleted it, typed the service account password |
| **LDAP error code 8** | DC requires signed/encrypted binds | **LDAPS on 636** + certificate trusted by the MID's Java |
| 1 duplicate user after import | Email in ServiceNow didn't match AD | Coalesce on email showed it; clean up the data |

---

## Lessons learned

- **Data is messy.** Use more than one filter condition.
- **Attention to detail:** names and accents show up in every customer email.
- **Least privilege:** `itil` through a group, not admin rights.
- **Keep sessions separate** (admin/impersonation vs technician), or you act as the wrong person.
- **Work notes are internal, comments go to the customer.** Check the author before posting.
- **Resolve, don't close:** the customer has the last word.
- **Clones copy mistakes. Test your configuration** before real tickets depend on it.
- **Snapshot before you change a server.** A rollback plan takes one minute to make.
- **An error code is a clue, not a wall.** *LDAP error code 8* told me exactly what the DC wanted: an encrypted connection. Fix the cause (LDAPS), don't weaken the security setting.
- **Service accounts get least privilege**, their own names, and passwords nobody types into a script.
- **Match records on something that's the same in both systems** (email), or a sync creates duplicates.

## What's next

- [ ] Re-test the fixed SLAs (assignment stop, On Hold pause, resolve)
- [x] **Connect Active Directory to ServiceNow** (LDAPS + MID Server) so users sync from my DC01 lab
- [ ] Clean up the 1 duplicate user from the first import
- [ ] Import AD **groups** into ServiceNow, and schedule the import to run nightly
- [ ] **Entra ID:** sync the same NorteTech OU to Entra ID (Cloud Sync), so it becomes one identity chain: AD → Entra ID → ServiceNow
- [ ] **Real break/fix tickets:** break things in my Windows 11 client VM and DC01 (locked accounts, wrong DNS, missing share permissions, DHCP/APIPA), raise tickets, fix them, document them
- [ ] Knowledge articles, a Problem record, a Change request, a Catalog request (new starter)
- [ ] Reports + dashboard (SLA breaches, tickets per client)

---

*Hands-on lab on a free ServiceNow Personal Developer Instance. NorteTech IT Services, its clients and all people and tickets are fictional. Not professional experience.*


Alright now Onto the Tickets themselves! this where i'll pratice tickets, for sla, incidents, scaling, and most of all TROUBLESHOOTING! =)
For this, i've previously create an ENTRA ID and AD lab on my home labs, i'll use these for trouble shooting, simulation of tickets.
My goals for these tickets are mostly to demonstrate my knowledge with a ticketing system, SLA complience, network issues, vpn issues, hardware issues, log-ins, and so. Obviously as my skills level up i'll keep adding to this. So if a recruiter is reading this: I know by the time you're reading this i might have no experience, but i promise you that i'm working on the skills needed to evolve.  I just need one shot. 
Anywho , back to the tickets!
# 🎫 NorteTech IT Services: Break/Fix Ticket Backlog

These are **15 real tickets** I'm working in my lab as an **L1 Service Desk technician**. Each fault is **actually broken** in my environment (Windows Server 2022 DC + a domain-joined Windows 11 client in VirtualBox) and then logged, worked and resolved in **ServiceNow**.

| Lab piece | Role in the scenario |
|---|---|
| **DC01** (Windows Server 2022, AD DS, DNS) | The MSP's server and my technician workstation |
| **VM01** (Windows 11 Enterprise, domain-joined) | The client user's PC |
| **ServiceNow** (Personal Developer Instance) | Ticketing: incidents, SLAs, assignment groups |
| **Clients** | 🏨 Hotel Douro Vista · 🦷 Clínica Dentária Sorriso · 📊 Contabilidade Ribeiro & Filhos |

> All companies, people and emails are fictional (`.example` domains).

---

## 📋 Overview

| # | Priority | Client | Caller | Short description | Area | Status |
|---|---|---|---|---|---|---|
| 01 | 🟢 P5 Planning | Clínica Dentária Sorriso | Tiago Martins | PC clock shows the wrong time | Windows settings | ⏳ Planned |
| 02 | 🟢 P5 Planning | Clínica Dentária Sorriso | Inês Ferreira | USB pen drive not working | Group Policy | ⏳ Planned |
| 03 | 🔵 P4 Low | Contabilidade Ribeiro & Filhos | Sofia Ribeiro | Access denied on shared folder "Faturas" | Permissions | ⏳ Planned |
| 04 | 🔵 P4 Low | Clínica Dentária Sorriso | Pedro Lopes | New starter can't log in | Active Directory | ⏳ Planned |
| 05 | 🟡 P3 Moderate | Hotel Douro Vista | Rui Almeida | Account locked out | Active Directory | ⏳ Planned |
| 06 | 🟡 P3 Moderate | Clínica Dentária Sorriso | Tiago Martins | "Trust relationship" error at sign-in | Domain membership | ⏳ Planned |
| 07 | 🟡 P3 Moderate | Hotel Douro Vista | Ana Costa | No network, PC shows "No internet" | Networking (DHCP) | ⏳ Planned |
| 08 | 🟠 P2 High | Contabilidade Ribeiro & Filhos | Carlos Ribeiro | Ex-employee's account still active | Security / Offboarding | ⏳ Planned |
| 09 | 🟠 P2 High | Hotel Douro Vista | Marta Sousa | Reception can't open websites | Networking (DNS) | ⏳ Planned |
| 10 | 🔴 P1 Critical | Clínica Dentária Sorriso | Pedro Lopes | Nobody at the clinic can log in | Server / Escalation | ⏳ Planned |
| 11 | 🟡 P3 Moderate | Contabilidade Ribeiro & Filhos | Sofia Ribeiro | PC asks for a BitLocker recovery key | BitLocker / AD | ⏳ Planned |
| 12 | 🔵 P4 Low | Clínica Dentária Sorriso | Inês Ferreira | Can't install a program, asks for admin | Windows LAPS / UAC | ⏳ Planned |
| 13 | 🔵 P4 Low | Hotel Douro Vista | Ana Costa | PC very slow, "disk almost full" warning | Windows performance | ⏳ Planned |
| 14 | 🟡 P3 Moderate | Contabilidade Ribeiro & Filhos | Carlos Ribeiro | Nobody can print, jobs stuck in the queue | Printing / Print Spooler | ⏳ Planned |
| 15 | 📦 Request | Clínica Dentária Sorriso | Pedro Lopes | New PC for a new starter | PC onboarding | ⏳ Planned |

**Priority** is never chosen by hand. ServiceNow calculates it from **Impact** (how many people are affected) × **Urgency** (how fast it hurts the business):

|  | Urgency 1 | Urgency 2 | Urgency 3 |
|---|---|---|---|
| **Impact 1** | P1 | P2 | P3 |
| **Impact 2** | P2 | P3 | P4 |
| **Impact 3** | P3 | P4 | P5 |

---

## 🟢 Ticket 01: PC clock shows the wrong time
| Field | Value |
|---|---|
| **Priority** | P5 Planning (Impact 3 · Urgency 3) |
| **Client** | Clínica Dentária Sorriso |
| **Caller** | Tiago Martins |
| **Contact type** | Self-service (portal) |
| **Category** | Inquiry / Help |
| **Area** | Windows settings |
| **ServiceNow ref** | _INC to be added_ |

> "The clock on my computer is one hour behind. It's not urgent, I just keep checking my phone for the time."

---

## 🟢 Ticket 02: USB pen drive not working
| Field | Value |
|---|---|
| **Priority** | P5 Planning (Impact 3 · Urgency 3) |
| **Client** | Clínica Dentária Sorriso |
| **Caller** | Inês Ferreira |
| **Contact type** | Self-service (portal) |
| **Category** | Hardware |
| **Area** | Group Policy |
| **ServiceNow ref** | _INC to be added_ |

> "I plugged in my USB pen to copy some photos from the clinic event and nothing happens. It works on my laptop at home. No rush."

---

## 🔵 Ticket 03: Access denied on shared folder "Faturas"
| Field | Value |
|---|---|
| **Priority** | P4 Low (Impact 3 · Urgency 2) |
| **Client** | Contabilidade Ribeiro & Filhos |
| **Caller** | Sofia Ribeiro |
| **Contact type** | Email |
| **Category** | Software |
| **Area** | Share & NTFS permissions |
| **ServiceNow ref** | _INC to be added_ |

> "Hi, I need the Faturas folder on the server for the month-end close, but it says access denied. I need it by Friday. Thanks, Sofia"

---

## 🔵 Ticket 04: New starter can't log in
| Field | Value |
|---|---|
| **Priority** | P4 Low (Impact 3 · Urgency 2) |
| **Client** | Clínica Dentária Sorriso |
| **Caller** | Pedro Lopes (clinic manager) |
| **Contact type** | Email |
| **Category** | Inquiry / Help |
| **Area** | Active Directory: user accounts |
| **ServiceNow ref** | _INC to be added_ |

> "Our new assistant, Nuno Teixeira, starts tomorrow. We tried his login today with the details you sent and it doesn't work. Can you check before he arrives?"

---

## 🟡 Ticket 05: Account locked out
| Field | Value |
|---|---|
| **Priority** | P3 Moderate (Impact 3 · Urgency 1) |
| **Client** | Hotel Douro Vista |
| **Caller** | Rui Almeida |
| **Contact type** | Phone |
| **Category** | Inquiry / Help |
| **Area** | Active Directory: account lockout |
| **SLA** | Hotel P3: Response 1 h · Resolution 24 h |
| **ServiceNow ref** | _INC to be added_ |

> "Hi, it's Rui from reception. I came back from my break and I can't get into my PC. I think I typed my password wrong a few times and now it says my account is locked. Guests start checking in at 3!"

---

## 🟡 Ticket 06: "Trust relationship" error at sign-in
| Field | Value |
|---|---|
| **Priority** | P3 Moderate (Impact 3 · Urgency 1) |
| **Client** | Clínica Dentária Sorriso |
| **Caller** | Tiago Martins |
| **Contact type** | Phone |
| **Category** | Software |
| **Area** | Domain membership |
| **SLA** | Clínica P3: Response 2 h · Resolution 16 h |
| **ServiceNow ref** | _INC to be added_ |

> "When I try to log in, it says 'The trust relationship between this workstation and the primary domain failed'. My password is right, I used it yesterday. I can't do anything."

---

## 🟡 Ticket 07: No network, PC shows "No internet"
| Field | Value |
|---|---|
| **Priority** | P3 Moderate (Impact 3 · Urgency 1) |
| **Client** | Hotel Douro Vista |
| **Caller** | Ana Costa |
| **Contact type** | Phone |
| **Category** | Network |
| **Area** | Networking: IP addressing / DHCP |
| **SLA** | Hotel P3: Response 1 h · Resolution 24 h |
| **ServiceNow ref** | _INC to be added_ |

> "My computer has a little globe with 'No internet' in the corner. I can't open anything, not even the booking system. The others at the desk are working fine."

---

## 🟠 Ticket 08: Ex-employee's account still active
| Field | Value |
|---|---|
| **Priority** | P2 High (Impact 2 · Urgency 1) |
| **Client** | Contabilidade Ribeiro & Filhos |
| **Caller** | Carlos Ribeiro (director) |
| **Contact type** | Phone |
| **Category** | Inquiry / Help |
| **Area** | Security: offboarding (leaver) |
| **ServiceNow ref** | _INC to be added_ |

> "João Pinto left the company last Friday. Someone told me his login still works. He had access to all our client files. I need this closed today."

---

## 🟠 Ticket 09: Reception can't open websites
| Field | Value |
|---|---|
| **Priority** | P2 High (Impact 2 · Urgency 1) |
| **Client** | Hotel Douro Vista |
| **Caller** | Marta Sousa (manager) |
| **Contact type** | Phone |
| **Category** | Network |
| **Area** | Networking: DNS |
| **ServiceNow ref** | _INC to be added_ |

> "None of the reception computers can open the booking website. The network icon looks normal. We have a queue of guests waiting to check in!"

---

## 🔴 Ticket 10: Nobody at the clinic can log in
| Field | Value |
|---|---|
| **Priority** | P1 Critical (Impact 1 · Urgency 1) |
| **Client** | Clínica Dentária Sorriso |
| **Caller** | Pedro Lopes (clinic manager) |
| **Contact type** | Phone |
| **Category** | Network |
| **Area** | Server / escalation to L2 |
| **SLA** | Clínica P1: Response 30 min · Resolution 4 h |
| **ServiceNow ref** | _INC to be added_ |

> "Nobody here can log in or open anything on the server. We have patients in the chairs. This is urgent."

---

## 🟡 Ticket 11: PC asks for a BitLocker recovery key
| Field | Value |
|---|---|
| **Priority** | P3 Moderate (Impact 3 · Urgency 1) |
| **Client** | Contabilidade Ribeiro & Filhos |
| **Caller** | Sofia Ribeiro |
| **Contact type** | Phone |
| **Category** | Hardware |
| **Area** | BitLocker (recovery key stored in Active Directory) |
| **SLA** | Contabilidade P3: Response 2 h · Resolution 16 h |
| **ServiceNow ref** | _INC to be added_ |

> "My computer restarted for an update and now there's a blue screen asking for a 'BitLocker recovery key'. I've never seen this before and I can't get past it."

---

## 🔵 Ticket 12: Can't install a program, asks for admin
| Field | Value |
|---|---|
| **Priority** | P4 Low (Impact 3 · Urgency 2) |
| **Client** | Clínica Dentária Sorriso |
| **Caller** | Inês Ferreira |
| **Contact type** | Self-service (portal) |
| **Category** | Software |
| **Area** | Least privilege · UAC · Windows LAPS |
| **ServiceNow ref** | _INC to be added_ |

> "I need to install a video call program for patient consultations, but when I try, Windows asks for an administrator password. Can someone install it for me this week?"

---

## 🔵 Ticket 13: PC very slow, "disk almost full" warning
| Field | Value |
|---|---|
| **Priority** | P4 Low (Impact 3 · Urgency 2) |
| **Client** | Hotel Douro Vista |
| **Caller** | Ana Costa |
| **Contact type** | Email |
| **Category** | Hardware |
| **Area** | Windows performance & maintenance |
| **ServiceNow ref** | _INC to be added_ |

> "Hi, my computer has been really slow all week. Programs take ages to open, and today a message said the disk is almost full. I can still work, but it's painful. Thanks, Ana"

---

## 🟡 Ticket 14: Nobody can print, jobs stuck in the queue
| Field | Value |
|---|---|
| **Priority** | P3 Moderate (Impact 2 · Urgency 2) |
| **Client** | Contabilidade Ribeiro & Filhos |
| **Caller** | Carlos Ribeiro (director) |
| **Contact type** | Phone |
| **Category** | Hardware |
| **Area** | Printing · Print Spooler · printer deployed by GPO |
| **SLA** | Contabilidade P3: Response 2 h · Resolution 16 h |
| **ServiceNow ref** | _INC to be added_ |

> "None of us can print. The documents just sit in the queue saying 'printing' and nothing comes out. We need to send invoices to clients today."

---

## 📦 Ticket 15: New PC for a new starter (Service Request)
| Field | Value |
|---|---|
| **Type** | Service Request (not an incident: nothing is broken) |
| **Client** | Clínica Dentária Sorriso |
| **Caller** | Pedro Lopes (clinic manager) |
| **Contact type** | Self-service (portal) |
| **Category** | Hardware |
| **Area** | PC onboarding: Windows install, domain join, apps, user setup |
| **ServiceNow ref** | _RITM to be added_ |

> "Nuno Teixeira joins us next week as an assistant. He needs a computer ready on his first day, with the same programs as the rest of the team and access to the clinic's shared folders."

---

### How each ticket is worked
1. Logged in ServiceNow with the correct **contact type**, **impact** and **urgency**
2. Assigned to **MSP Service Desk L1**, moved to **In Progress**
3. **Work notes** (internal) for every check, **comments** (customer-visible) for updates
4. **On Hold** when waiting on the customer or an approval
5. **Escalated** to **MSP Network L2** when it's beyond L1
6. Resolved with a **resolution code** and close notes the user can understand
7. Linked to the affected PC as a **Configuration Item (CI)** in the CMDB
8. Repeat issues turned into **Knowledge Base articles** so the next technician can fix them faster
9. Write-up (cause → fix → lesson) added below each ticket as it's completed
