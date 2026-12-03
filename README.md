# ServiceNow-Ticketing-System

- goals for this lab / progress:
- Lean what service now and whats and HOW it is used.
- Learn how to actually use it.
- Create simulated tickets, and how the whole proccess goes.

- everything in service now is connected,like a chain.
- => Companies => Users => tickets => SLA => Reports.

creating our first 3 clients. The clients are part of the ficticious MSP's "clients" that we are providing services too.
In this lab i'll create the MSP's clients, the MSP itself and ourselves.

these are the companies listed in the Developer version of ServiceNow, for our study case, we'll create 4 companies.
<img width="1920" height="1073" alt="{C3482D43-C138-49B7-A6FC-719F247F9123}" src="https://github.com/user-attachments/assets/f91031af-9120-4414-a17d-9c6325d5180c" />

Setting up the MSP.
Just one small note on the "Notes" part: Usually Admins would check this for any important information. like let's say their server room key is at the reception, or if something happens call person "x", just notes regarding the company in general. Good practice to always keep ourselves up to dates to become more efficient.

<img width="1893" height="412" alt="{E0DFC17E-85A6-4676-8D4D-2FEA1C8E3342}" src="https://github.com/user-attachments/assets/5842cfa9-7425-484d-b059-6eafd1239e4a" />

setting up the clients;

=> Client 1 : **Hotel Douro Vista**

<img width="1907" height="436" alt="{9CC3A2AF-950C-481D-A115-1E2D03E82EFD}" src="https://github.com/user-attachments/assets/7f58ba29-6276-421c-8e4e-22c5153aa343" />

**end result** Since by default, it doesn't show us WHO this user is, weather its a client or partner, or such, i've went into Form layout => added country and Costumer boxes.
Note: Any sort of changes should always follow a plan thats though out, with its own risk assessment, scope, end use, a roll back plan, time of execution, and approval, all pre-determined and approved before actually going for. Let's assume i've gotten through all of that and we did it successefully.
<img width="1894" height="420" alt="{F4F32E32-ECAB-4860-91FA-6608FE37DB73}" src="https://github.com/user-attachments/assets/97cb8c18-54e6-4929-a4e0-17f16e70d8ff" />


Creating the other clients...
<img width="1907" height="444" alt="{2F88A041-1E7C-48C1-8D27-DDDB354B2235}" src="https://github.com/user-attachments/assets/5759396e-a201-4bb3-89a9-749ad2609c5a" />

<img width="1917" height="466" alt="{0BF93F11-9219-4726-A989-AEABEDA06645}" src="https://github.com/user-attachments/assets/5bf346ea-c1cf-4cbf-99a8-d7f446941ce1" />

Searching for the companies that we created...

<img width="1916" height="842" alt="{AF789EA4-3A4F-4BF6-9732-B3C8431524DC}" src="https://github.com/user-attachments/assets/c73ce0d5-f6d9-43bc-b608-08dd1f965979" />

Now as we can see, we have several companies that are here. this tell us something: In the real world data is messy. And one condition is not enough for an accurate result. So lets use one more. "Created today"

<img width="1905" height="570" alt="image" src="https://github.com/user-attachments/assets/4ac96517-a4b0-49b3-8001-f3a4163d50b7" />



this is the list of users provided by default by the dev build. In the real world, lets assume a hybrid set-up, an active directory on premises from a comapny would be associated with the Entra ID, for, as implyed on the name, identity management. This is done via synchronization from ad to entra id, so when we're adding or removing users, since ServiceNow would also be synch, they would appear here automatically. This is why it's also important "revoking users access" in entra id, to make sure they are logged out of everything. This is also known as provisioning.
But how does this work? on the more technical level, this would be done via LDAP port 636 (Encrypted with TLS) (light weight directory access protocol) which it's a way for an APP to ask the Active Directoy  questions, for example, give me a list of users and what's changed. From then the synch would occur.
These synchs, are usually done via ServiceNow side, they are scheduled for a specific time each day for it to happens, servicenow asks and pulls the data. This is common for Joiner/Mover/Leaver tickets, when we get tickets to create a new users, or that they created but they don't show up. This is usually because the synch hasn't happened yet.
<img width="1915" height="865" alt="{9DCB4E46-FFC8-4CAA-A80A-0F3D21BFC267}" src="https://github.com/user-attachments/assets/8a0ed710-4833-4a73-90bd-3636ccb7a2bd" />

Admins and SLAs. 
Now why even bother changing the time zone? Simple. SLAs.
In servicenow, each user that logs-in in the app, has their own specific time zone. This might sounds "obvious" but as part of the admin/IT help desk, our obligation are SLAs, (service level agreements) and to ensure we can addehere to their agreements and levels.
This is the whole point of me changing the time zone to the correct one. With the wrong time zone, users could get tickets to early, or to late, and later on reports, it could show as breach of SLAs (untimely response of tickets like "we had an agrreement for this type of issue you need to respond within 1 hour and and so.
<img width="1916" height="524" alt="{E02ABFC2-AA85-4705-A9BB-7D79A699D046}" src="https://github.com/user-attachments/assets/08c7dabe-f1b6-4f5e-829e-497256cb10f5" />

Next step! Creating the users. The actual Users that will write the tickets, but before that
Usually MSPs, use several channels of communication for the creation of tickets, and to a degree, automation to prevent issues popping up. What do i mean by this?
-MSPs encourage the users to fill out forms and that will automatically create a ticket, providing more consist easier information.
-The use of team chats, becoming popular for 365 users.
-Calls, this is msotly done by small business and/or when issues are urgent. General rule : urgent = call not urgent= submit a ticket. 
-emails : users will mail a IT department support mail, and that mail is automatically created as a ticket.
-automation: Monitoring tools (RMM) watch client devices and create tickets automatically when something goes wrong, like a full disk or a failed backup, often before the user even notices.

whislt creating the first user, (note: i'll create several users but i'll only use this one as proof of work since the rest is the same) i had to manually configure again the form layout, by adding company form into the form. 
<img width="1914" height="614" alt="{5367145D-4066-4D5D-9F8D-90A547A3727E}" src="https://github.com/user-attachments/assets/abded3de-0860-4ade-b5c6-76951bdf313b" />


**end result**
I was looking back and got curious if it made a difference wheter properly capitalizing and adding propper accents would be necessary tahts when i learn that it is important. and why?=>
One note i've learnt from this: It is important, when filling the information for the users, that we do it properly. What i mean by this is ATTENTION TO DETAIL. If we had the wrong or incorrect name or even missing accents or proper capitals on their names so if we were to sent an automatic email it would look like "Dear joao costa..." which just looks unprofessional.
<img width="1917" height="720" alt="{CE6FD241-E7D6-43FC-AABE-0454D5746CF0}" src="https://github.com/user-attachments/assets/ba8d9cd5-8375-441e-a80f-b4c588e7552e" />

step 5 : creatin groups
but what are groups in ServiceNow?
A group in ServiceNow is a team. Tickets are assigned to a group first (the Assignment group), land in that team's queue, and a free member assigns the ticket to themselves. The group can also hand out permissions to its members (like an AD security group) and has a group email for notifications (like a DL). I created two groups: MSP Service Desk L1 (first line) and MSP Network L2 (escalations).

<img width="1912" height="292" alt="{72753BEB-5A1F-4E12-A013-1E8581A1FBFE}" src="https://github.com/user-attachments/assets/6750fb47-9790-4c86-a733-45fc4887c640" />

Now we assign the roles to each groups.








What are roles you ask?
=> Roles in ServiceNow, dictate what you're allowed to do. ITIL users, are users that work with tickets and users, it's like the house keeping on a hotel. they do the basic grunt work.
Both groups were assigned ITIL roles, not ITIL_ADMIN since that gives more permissions and we always work with the Least Privilege concepet everywhere. Always.
<img width="1914" height="744" alt="{1C4055CA-16BC-4F82-B249-54E34F41ED10}" src="https://github.com/user-attachments/assets/3125b06d-aae9-4573-ace9-8c3d1e881d2d" />

adding our IT tecninican (me) into the group. Since the Group already has ITIL role, the users inside of this will inherit the ITIL role by default.
<img width="1903" height="625" alt="{265634F8-2F9B-499D-8271-AA1FAE9A71A7}" src="https://github.com/user-attachments/assets/5e466d93-cdbd-4e79-8a33-dbbd1af2c84c" />

Checking if we inherited it.
<img width="1771" height="820" alt="{056EA427-F626-4F30-B169-DE33A9107B53}" src="https://github.com/user-attachments/assets/daa19e2c-a597-49ef-8249-771880c87709" />


adding a l2 support user
<img width="1833" height="692" alt="{05860382-56DF-4E67-840A-343D2F93E367}" src="https://github.com/user-attachments/assets/ee3e9bbf-2244-4750-b968-cdf8de31fb52" />

note: the blue banner regarding the queued process shows us that proccess take time. The request was put-in for the change and hasnt happen yet. this is relevant when creating/deleting users, sometimes it takes time for the platforms to synch up.


alright now we're moving onto step 6:  This is where the process of everything we've done so far, comes alive. 

checking if our IT accounts work; and first ticket! 

when creating my user, oleksiy.kostenko, i've generated a password, then forced a password change upon log-in, as we can see it works.
<img width="443" height="609" alt="{38961A19-B0D9-4E5B-A13F-12449DBDF4AD}" src="https://github.com/user-attachments/assets/f458613d-98f3-4d33-9df6-70dc23800ca5" />




the difference between what the IT support team sees(ITIL)
<img width="1920" height="1020" alt="{8A429C69-A923-4DDD-AA1C-C1E3F5E37F1A}" src="https://github.com/user-attachments/assets/4ea48266-2fc0-461a-88ac-93a8489982a7" />

what a normal users sees
<img width="1911" height="1001" alt="{D538C77E-3CF5-4275-86EF-53476358E80D}" src="https://github.com/user-attachments/assets/d77cdcb4-fe68-4c43-8455-c493aa1a9420" />

Both views come from role-based access control (RBAC). My L1 user inherits itil through the L1 group, so I land in the agent workspace and can work all tickets. Ana has no role, so she gets default end-user access: the portal and only her own tickets. Following least privilege, everyone gets the minimum access needed for their job. This protects sensitive ticket data, like the clinic's patient information. Entra ID works the same way: an L1 tech gets the Helpdesk Administrator role, not Global Admin.

Ana(our user) submiting her ticket.

Ana reports her issue through the self-service catalog (Service Catalog → Can We Help You? → Create Incident). I set urgency to Low, because her speakers still work, so she has a workaround. As she types, ServiceNow suggests matching knowledge articles, so users can often fix simple problems themselves before submitting (ticket deflection). Fewer simple tickets means techs have more time for complex ones. The articles shown there are written by the support team.
<img width="1920" height="578" alt="{B7654F05-D0E7-4E23-8724-2A3E69BE6870}" src="https://github.com/user-attachments/assets/93b4ed7e-61f0-415c-826d-a7b23869949d" />


Ticket created!
<img width="1922" height="908" alt="{5B879D56-4454-4849-8734-69CD1A2355BE}" src="https://github.com/user-attachments/assets/55a406a4-d80c-4908-9daf-28a8547fd13b" />

here we have the ticket we created (ana) and the other 15 demos ones that servicedesk gives us.
Things to note: servicenow, creates calculates the risk but itself, so its consistent.
There are 5 levels of urgency.
we always work by level urgency, then oldest ones.
The queue is worked by priority (1–5, where 1 is critical), which ServiceNow calculates from impact × urgency. Within the same priority, I pick the ticket closest to breaching its SLA. In an MSP that isn't always the oldest, because each client has different SLA times. SLAs usually have two targets: response time and resolution time.
<img width="1910" height="976" alt="{5224208A-9FF0-4FE2-80CF-A1C7C4497CEE}" src="https://github.com/user-attachments/assets/1ddf6120-0c21-4954-bc56-0358a16a471a" />

while asigning to me i ran into this issue which turned out to be service's desk provisioning had put me in 2 groups at once causing this error.
Removing me from said group fixed that error and allowed me to assign the ticket to myself.
<img width="843" height="114" alt="image" src="https://github.com/user-attachments/assets/370a97ee-9397-423c-8aca-5923cfe10565" />

ticket assgined.
<img width="1920" height="789" alt="{F59BBE6A-F921-476C-86B6-32D9854DD255}" src="https://github.com/user-attachments/assets/cd5749e0-787a-470e-9c0b-56d4e37a10c0" />

when opening the ticket this what we see, and i'll explain in detail, trying to follow ITIL standarts and proccedures, while documenting my process on how to trouble shoot this issue.

<img width="1921" height="915" alt="{38DD39BD-ACC1-4F06-B6B4-1DEBE5D9E2F6}" src="https://github.com/user-attachments/assets/5c3b6724-39b6-4d75-8fb9-966f7aa23f77" />
note: Compose → Work notes (yellow box): 🔒 "Only internal users can see work notes." This is for our team to tell what we/I checked, what i found, my thinking thinking


First run, lesson learned: my technician reply was recorded under the caller's name (Ana). Cause: I was impersonating Ana in a tab that shared the same browser session (login cookies) as my technician session, so ServiceNow correctly logged the comment as her.

Fix: I closed this ticket as a test and repeated the scenario using separate browsers: admin/impersonation in one, my L1 account in the other.



Real-world practice: MSP technicians keep sessions separate with different browser profiles, typically one per client tenant, and often use separate admin accounts for privileged tasks. This avoids acting as the wrong user or in the wrong client's environment
<img width="453" height="653" alt="{90465B5D-2A48-48B2-9E1A-2F3EF5251058}" src="https://github.com/user-attachments/assets/45683831-c84b-4e67-9259-7c1bab30d863" />


setting ups the SLAs.
<img width="1897" height="844" alt="{E9CA1F61-0AB6-4B80-A8B3-7D39D4E5DE62}" src="https://github.com/user-attachments/assets/7f5e5531-6f3d-4a69-81d6-10e58622c289" />

 this was the user error. So far we're setting up our lab, getting familiar with ServiceNow and such. Later in this lab, we'll make actual simulated tickets, this was just a simulation, and getting acostumed to the ITIL incident life cyctle.
 1-logged (portal) 2-assigned (to an L1,this case me) 3- triaged (scope + priority) 4-investigation (questions, error, theory) 5- fixed (remote session with end user permission) 6-verefied (with user feedback) 7- resolved (code+ notes of what happaned)  
According to CompITA and ITIL troubleshooting standarts my trouble shooting methodology will follow this guide: 

<img width="3720" height="5900" alt="image" src="https://github.com/user-attachments/assets/20501a12-8b01-45c1-8d89-a922e20e7352" />

<img width="760" height="370" alt="image" src="https://github.com/user-attachments/assets/83e4a490-2d11-41b3-9389-4ef527409b0c" />

<img width="556" height="3805" alt="image" src="https://github.com/user-attachments/assets/09865667-16d1-4e32-aa7a-5781eb7aaca0" />



Next step: SLAs, Service Level Agreements. This is what MSPs are built on.

An SLA is an agreement between a service provider and a customer (the client company) that the provider must uphold. It usually sets two targets: a response time (how fast we pick up the ticket) and a resolution time (how fast we fix it), depending on the priority. For example, a critical issue must get a response within X minutes.

SLAs use schedules, which define when the SLA clock is allowed to run. We have 3 clients with different hours:

The hotel runs 24/7, so if a ticket is opened at 2 AM and the SLA is 8h to resolve, the timer starts right away.
The dental clinic is open Mon–Sat 09:00–19:00. If they open a ticket at 18:30, only 30 minutes count. The clock pauses at closing time and resumes at 09:00 the next day, until the ticket is resolved. If time runs out, the SLA is breached, and it keeps counting so you can see by how much.


creating schedules so SLA agreements can be properly displayed.
In this case we are creating the schedule for accounting firm we created previously. 
<img width="1901" height="846" alt="{6D1E62ED-0F92-48E6-BF7B-41FB6FBF6AB1}" src="https://github.com/user-attachments/assets/afdf8887-54bd-4bed-8f65-b1c8631fe1eb" />
checking if record has succefully been applied:

<img width="1907" height="732" alt="{C704C9DF-7D36-4CB7-8CB9-3F4D387F3B94}" src="https://github.com/user-attachments/assets/2561329e-b1f9-43ef-9f32-140d2f0d56e1" />

now i'll repeat this same process for the other companies we've created.

setting it up for the clinic, since it works saturdays as well, i had to be more specific and correctly specify the working days.
<img width="1886" height="610" alt="{D2EE4ED0-7197-427F-A2A4-AA951E240059}" src="https://github.com/user-attachments/assets/03440cde-d390-482d-8200-53869a2483ef" />

setting up for the hotel, this is slightly different since it's open 24/7 their SLA agreement ticket
<img width="1913" height="792" alt="{D51B6C3F-7462-4EC3-987A-9256A9AEA48C}" src="https://github.com/user-attachments/assets/cc8a3e01-cedb-492c-a424-08589d0d7cf0" />



setting up the SLA for the hotel (24/7)
<img width="1897" height="844" alt="{E9CA1F61-0AB6-4B80-A8B3-7D39D4E5DE62}" src="https://github.com/user-attachments/assets/fba49ff3-28af-447e-b8d2-c9cae0f53fc1" />


⏭️ Next: Step 8, SLA definitions Now to actual SLA set up.

<img width="1630" height="355" alt="{DB600A2A-E06F-46C1-818D-60AE9E4E9117}" src="https://github.com/user-attachments/assets/b596ae53-e7aa-4183-ac87-cc09a0843297" />
<img width="1477" height="510" alt="{C69DB43A-08D1-4903-BAE6-8B17AF4FCAE3}" src="https://github.com/user-attachments/assets/b29a7787-9c96-44a1-be17-bd12a9bd99bd" />

<img width="1902" height="790" alt="{F938179F-A3C8-41C3-BA2F-79D305F20602}" src="https://github.com/user-attachments/assets/a5f5c129-b711-4092-9255-935bc98e30d7" />

<img width="1791" height="424" alt="{A2063707-DFE5-41FC-BBC5-8BBA94DF106D}" src="https://github.com/user-attachments/assets/af508ffa-ed6e-4732-9080-ebb3d7dad16e" />

<img width="1914" height="271" alt="{A8099F3E-424B-49A4-B41A-C099B8DAD399}" src="https://github.com/user-attachments/assets/ef9dc7c0-a7f7-4193-b5f3-979f0b351fa3" />


final result 

<img width="1917" height="964" alt="{817456F1-1527-42BA-89CC-724E0FB0B22B}" src="https://github.com/user-attachments/assets/61bd72bb-5c92-434c-a95c-5ecae4237840" />




testing my SLA's 
as we can see here the SLA time has passed so now it is breached.
 <img width="1328" height="146" alt="{C565B708-B0E0-4E7B-9C0E-82166DD3D9CB}" src="https://github.com/user-attachments/assets/d558087b-e4f0-4697-bb8f-33a0a43e1a67" />
again one more time from the L1 perspective.
 <img width="1913" height="334" alt="{C20EA21B-2371-4200-9559-8040C190FD80}" src="https://github.com/user-attachments/assets/81635863-5a83-49f7-8792-1452185b807a" />


