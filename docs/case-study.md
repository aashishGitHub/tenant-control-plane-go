Interview Question: Design a Multi-Tenant SaaS Platform

Title image: a small plumbing firm with 40 jobs a day and a national installer with 60,000 jobs a day sharing one software platform.
Title image: a small plumbing firm with 40 jobs a day and a national installer with 60,000 jobs a day sharing one software platform.

A plumbing firm with 12 employees schedules 40 jobs a day. A national telecom installer with 9,000 technicians schedules 60,000 jobs a day. Both use the same scheduling software, on the same platform, and both expect it to answer in under a second.

The installer's month-end report once slowed the platform for every other customer for 25 minutes. The plumbing firm uses under 1 US dollar of database cost a month, while the installer uses over 1,000 US dollars. Two other large customers ask for their own database and their own encryption key.

This case study designs one platform that serves both customers well, and it shows how the cost of each customer is measured.
The Question

The interviewer says:

    "A company sells job-scheduling software to field-service businesses, which send technicians to customer sites. It has 3,000 customers, from 5-person firms to companies with 10,000 technicians. Design the platform so that it can grow, keep customers apart, and satisfy its largest customers."

The software is software as a service (SaaS): the vendor runs one copy for all its customers, who use it through a browser or a mobile app. Each customer organization is a tenant, and a platform that serves many tenants from shared infrastructure is multi-tenant.
Questions to Ask First

    "How are tenants distributed by size?" About 2,950 tenants have under 100 users, and 45 have between 100 and 5,000. Five enterprise tenants have over 5,000 users each. Together, all tenants create 1.2 million jobs a day.
    "What runs today?" One application cluster and one shared database. Last month, one enterprise tenant's report raised p95 response time for all tenants from 300 milliseconds to 4 seconds for 25 minutes.
    "What do the largest tenants ask for?" Two of the five require a dedicated database with their own encryption key. One of those two requires its data to stay in the European Union.
    "How are tenants priced?" Basic, Pro, and Enterprise tiers. The Enterprise tier can include dedicated infrastructure at a higher price.
    "How fast must onboarding, the setup of a new tenant, be?" About 60 new tenants join each month. Setup now takes 2 days of manual work, and the goal is under 10 minutes for Basic and Pro.
    "Who runs the platform?" A platform team of 6 engineers inside a company of 40 engineers.

Requirements and Estimates

    Load. Each job causes about 30 API requests, so 1,200,000 x 30 = 36,000,000 requests a day. Divided by 86,400 seconds, that is about 417 requests a second on average. The morning dispatch hour runs at 3 times the average, about 1,250 requests a second.
    Data growth. Each job with its history takes about 20 KB, so 1,200,000 x 20 KB = 24 GB a day, or 24 x 365 = 8,760 GB, about 8.8 TB a year.
    Isolation. One tenant's load must not raise another tenant's p95 above 1 second.
    Dedicated option. Tenants who pay for it get their own database, their own key, and a chosen region.
    Onboarding of a Basic or Pro tenant in under 10 minutes, with no manual step.
    Cost per tenant measured every month, so that prices cover costs.

The Design

The platform uses a bridge model: most tenants share infrastructure, and tenants who pay for it get dedicated parts. The AWS SaaS Lens, the AWS guidance for designing SaaS products, names three tenant isolation models:
Model	What tenants share	Strength	Weakness
Silo	Nothing; each tenant has its own stack	Strongest isolation, simple per-tenant cost	Highest cost; every release deploys many times
Pool	Compute and database, with a tenant ID on every row	Lowest cost, fastest onboarding	One tenant can slow others; isolation depends on code
Bridge	Some layers pooled, some siloed	Matches each tier to its needs	Two operating models to run

A heavy tenant that slows the service for the tenants sharing its resources is called a noisy neighbor. The pool model is the one where noisy neighbors appear.

The parts of the design are:

    Tenant identity. Users sign in through an identity service that issues a signed token with two values (claims), tenant_id and tier. Every service reads the tenant from the token, never from a value the client sends.
    A tenant router. The API gateway, the managed entry point for all API requests, checks the token, applies the tier's rate limit (the most requests allowed per second), and routes the request. It sends pooled tenants to their cell, and siloed tenants to their own stack.
    Pool cells. A cell is a complete copy of the pooled stack that serves a fixed group of tenants. The pooled tenants are spread across 4 cells of about 750 tenants each, so a failure in one cell affects a quarter of them.
    Pooled data. Every row carries tenant_id, and the database enforces row-level security, a rule that returns only rows matching the session's tenant. A query that forgets the tenant filter therefore still returns only the current tenant's rows. The application connects as a database role that cannot bypass the rule.
    Silo stacks for the two tenants who require them, each with its own database and encryption key, one of them in a European Union region.
    Reports separated from transactions. Reports run from a read replica through a queue, with a limit of 2 report jobs per tenant at a time.

A tenant token goes to the tenant router, which sends pooled tenants to one of four shared cells or the installer's own cell, and two enterprise tenants to their own silo stacks, with reports moved to a queue and a read replica.
A tenant token goes to the tenant router, which sends pooled tenants to one of four shared cells or the installer's own cell, and two enterprise tenants to their own silo stacks, with reports moved to a queue and a read replica.

Noisy neighbors. Three controls address last month's incident. Per-tenant rate limits stop one tenant from using all the capacity. The report queue keeps long queries away from the transaction database. A tenant that grows past 15 percent of its cell's load moves to a cell of its own. The installer's 60,000 jobs are about 24 percent of a shared cell's 250,000, which is above 15 percent. Therefore the installer receives a fifth cell at pool prices.

Onboarding. A sign-up starts an automated workflow: create the tenant record, create the identity settings, assign the cell with the most spare capacity, and load default data. For a siloed tenant, the same workflow deploys a new stack from infrastructure code, which takes about 25 minutes. The 10-minute target applies only to Basic and Pro.
Failure and Recovery

    One pool cell fails: about 750 tenants are affected, not 3,000. Each cell's database keeps a standby copy in a second availability zone.
    A tenant's data is damaged by its own mistake: restore that tenant only. In a pooled database, this means restoring a backup to a temporary copy and copying back the tenant's rows, so the team scripts and tests that process before it is needed.
    A bad release: releases go to one cell first and wait a day before the others. Silo stacks receive the same release last.

Security and Compliance

The main risk in a pool is one tenant seeing another tenant's data. Row-level security, tenant claims from the token, and tests that try to read across tenants on every release address that risk.

Large tenants make the same few demands. Answer them with a published tier offering, not a custom design for each tenant.

    Dedicated database and customer-managed key: the silo option, where the tenant controls a key in the cloud key service and can revoke it.
    Data residency: a silo stack in the required region, with backups kept in that region.
    Audit evidence: an independent audit report on the vendor's security controls over several months, such as a SOC 2 Type II report, plus summaries of penetration tests (authorized attacks that look for weaknesses).
    Deletion at contract end: a documented deletion process with a written confirmation.

Cost

Prices are illustrative round numbers. Metering means recording each tenant's use, such as jobs, API calls, and storage, as events that are added up each day.

Pooled costs are shared by usage. Suppose the pooled databases cost 18,000 US dollars a month, and the pool handles 1,000,000 of the 1,200,000 daily jobs. The two silo tenants create the other 200,000.
Tenant	Jobs a day	Share of pool jobs	Database cost a month
Plumbing firm	40	40 / 1,000,000 = 0.004 percent	18,000 x 0.00004 = 0.72 US dollars
Telecom installer	60,000	60,000 / 1,000,000 = 6 percent	18,000 x 0.06 = 1,080 US dollars

A silo tenant's cost is direct: the sum of every resource labeled (tagged) with its tenant ID. If one silo stack costs 9,000 US dollars a month, its Enterprise price must cover that amount plus support. The rejected option, a silo for every tenant, would need 3,000 stacks. Most tenants have a pooled share under 1 US dollar a month, so their prices could never cover a stack that costs thousands of US dollars a month.
Rollout

    Add tenant_id checks and row-level security to the current database, and run cross-tenant read tests.
    Move reports to the queue and the read replica. This step alone addresses last month's incident.
    Split the pool into 4 shared cells plus the installer's cell, and move tenants in batches of 50 during low-traffic hours.
    Build the silo stack once as infrastructure code, then onboard the two enterprise tenants.
    Turn on metering and review cost per tenant every month.

A Mid-Level Answer and a Senior Answer
Mid-level answer	Senior answer adds
Names silo and pool and chooses pool	Chooses a bridge model by tier and explains the price that pays for each silo
Adds a tenant ID column	Adds row-level security, token-based tenant context, and cross-tenant tests
Adds more servers for the noisy neighbor	Adds per-tenant limits, a report queue, and cells that limit how many tenants a failure reaches
Says onboarding is automated	Gives the onboarding steps, the 10-minute target, and per-tenant cost with arithmetic

The table is this course's teaching guide, not a published standard.
Follow-Up Questions

    "A pooled tenant reaches 40 percent of its cell's load within one month. What do you do?" Move it to its own cell or offer the dedicated tier. The move should have started at 15 percent, so also check why it did not, and add an alert on fast growth. One tenant at 40 percent makes the cell's health depend on that tenant.
    "How do you restore one tenant in a pooled database?" Restore the backup to a temporary database and copy back only that tenant's rows. Test the script before an incident needs it.
    "Why not give every tenant its own database?" Three thousand databases cost more to run, patch, and migrate, while most tenants generate under 1 US dollar of pooled database cost a month.

Key Takeaways

    Silo, pool, and bridge differ in what tenants share, and a bridge model matches isolation to the price tier.
    Noisy neighbors need per-tenant limits, separated heavy work, and cells, not only more capacity.
    Tenant context comes from the token, and the database enforces it with row-level security.
    Meter usage per tenant so that each tier's price covers its cost.

The next lesson, Interview Question: Design a Serverless Order Processing System, designs a system whose cost grows with the number of events instead of the number of tenants.
Practice Questions

1. Why should a service read the tenant ID from the token rather than from a request parameter?
Show answer

Because a client can change a request parameter, but it cannot change a signed token. A user who edits the parameter could otherwise read another tenant's data. The identity service signs the token, so services can trust its claims.

2. The pooled database cost rises to 24,000 US dollars a month with the same jobs. What does the telecom installer's share become?
Show answer

1,440 US dollars a month. Its share is still 60,000 / 1,000,000 = 6 percent, and 24,000 x 0.06 = 1,440.

3. A Pro tenant asks for its data to stay in one country. What do you offer?
Show answer

The dedicated tier in a region in that country, at the Enterprise price. Residency needs its own stack and in-region backups, which the pool cannot provide for one tenant. If many tenants ask for the same country, a regional pool cell becomes worth building.
