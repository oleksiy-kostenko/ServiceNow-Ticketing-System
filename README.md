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
