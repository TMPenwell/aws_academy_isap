# Guided Notes: Amazon EBS

Answer every question using the official Amazon EBS User Guide. You can complete these notes on your own or in class.

## Context: Why learn EBS?

When a business rents a virtual server in the cloud (Amazon EC2), that server needs a hard drive to run its software and store its working data, such as a checkout database or an accounting system. Amazon EBS is that hard drive. Choosing the right kind affects how fast a company’s apps run, how much it pays every month, and whether it can recover after a mistake.

**A skill you’ll use in almost any job:** Knowing how to use documentation to figure out how software works and fix problems is valued in nearly every industry. Being good at documentation doesn’t mean you’ve read all of it. It means you know how to *find* the answer when a question comes up. These notes help you practice exactly that.

These notes follow the CIPP model: **Context** (why this matters), **Input** (the resources you’ll use), **Process** (three passes through the documentation), and **Product** (what you can do at the end).

**Learning objectives.** By the end, you should be able to:

| # | Objective |
| --- | --- |
| LO1 | Explain what Amazon EBS is and how it differs from Amazon S3, in business terms. |
| LO2 | Describe how EBS volumes connect to EC2 servers and why location (Availability Zone) matters. |
| LO3 | Match EBS volume types to business needs, balancing speed and cost. |
| LO4 | Explain how snapshots, encryption, and automated backups protect business data. |

**Exam connection (CLF-C02):** Domain 3, Task 3.6 (block storage) and Domain 2 (encryption).

## Input: What you’ll use

**Your main resource:** the [Amazon EBS User Guide (PDF)](https://docs.aws.amazon.com/pdfs/ebs/latest/userguide/ebs-ug.pdf).

The guide is long and written for IT professionals. You do **not** need to understand every technical number in it. Each question tells you which section to look in; focus on the plain-language explanations.

**Sections you’ll use most**

| Section in the guide | What it covers |
| --- | --- |
| What is Amazon Elastic Block Store? | What EBS is, its main features, and pricing |
| Amazon EBS volumes → Features and benefits | Why businesses use EBS volumes |
| Amazon EBS volumes → Amazon EBS volume types | The different kinds of volumes and what each is for |
| EBS snapshots | Backups of volumes |
| EBS encryption | Protecting data with encryption |
| Amazon Data Lifecycle Manager | Automating backups |
| Recycle Bin | Recovering accidentally deleted backups |

**Navigation tips**

- Open the PDF’s **bookmarks** or **table of contents** panel to jump to a section.
- Press **Ctrl+F** (Windows) or **Cmd+F** (Mac) to search for a term.
- Write down the page number where you found each answer. You’ll come back to these pages in Phases 2 and 3.
- Skip tables full of technical numbers unless a question sends you there.

**Time:** about 20 minutes per phase.

## Process: Three passes through the guide

You will go through the same sections of the guide three times. Each pass builds on the one before, so the document gets easier to navigate every time.

| Phase | Your focus | What you’ll write |
| --- | --- | --- |
| **Phase 1: Learn the words** | Skim the sections and find each key term. Don’t try to understand everything yet. | A short definition, in your own words, for each term |
| **Phase 2: Fill the gaps** | Go back through the same sections. You now know where things are. | The missing word or phrase in each sentence |
| **Phase 3: Explain it** | Navigate the guide a third time to connect ideas to business situations. | Two-to-four-sentence answers tied to the learning objectives |

**Rule for all phases:** Find your answer in the guide first. If you can’t find it, write down where you looked, then move on and come back later.

## Phase 1: Learn the words

Find each term in the guide and write a short definition in your own words (one sentence is enough). Record the page number so you can find it again.

| # | Term | Where to look | Your definition | Page |
| --- | --- | --- | --- | --- |
| T1 | Block storage | What is Amazon Elastic Block Store? |  |  |
| T2 | EBS volume | Amazon EBS volumes |  |  |
| T3 | EC2 instance | What is Amazon Elastic Block Store? |  |  |
| T4 | Attach (a volume) | Amazon EBS volumes |  |  |
| T5 | Availability Zone (for a volume) | Amazon EBS volumes → Features and benefits |  |  |
| T6 | Data persistence | Amazon EBS volumes → Features and benefits |  |  |
| T7 | Volume type | Amazon EBS volume types |  |  |
| T8 | General Purpose SSD (gp3) | Amazon EBS volume types |  |  |
| T9 | Provisioned IOPS SSD (io2) | Amazon EBS volume types |  |  |
| T10 | Cold HDD (sc1) | Amazon EBS volume types |  |  |
| T11 | IOPS | Amazon EBS volume types (tip: search “IOPS”) |  |  |
| T12 | EBS snapshot | EBS snapshots |  |  |
| T13 | Incremental backup | EBS snapshots |  |  |
| T14 | EBS encryption | EBS encryption |  |  |
| T15 | Amazon Data Lifecycle Manager | Amazon Data Lifecycle Manager |  |  |
| T16 | Recycle Bin | Recycle Bin |  |  |

## Phase 2: Fill the gaps

Go back through the same sections. Fill in each blank with the word or phrase the guide uses. Use your Phase 1 page numbers to get there faster.

**What is Amazon EBS?**

1. (F1) Amazon EBS provides scalable, high-performance \_\_\_\_\_\_\_\_\_\_\_\_\_\_ storage resources that can be used with Amazon EC2 instances.
2. (F2) For most volume types, you pay for the storage and performance that you \_\_\_\_\_\_\_\_\_\_\_\_\_\_.

**Amazon EBS volumes**

3. (F3) An EBS volume is a durable storage device that you can \_\_\_\_\_\_\_\_\_\_\_\_\_\_ to your instances.
4. (F4) Once attached, you use a volume as you would use a physical \_\_\_\_\_\_\_\_\_\_\_\_\_\_.
5. (F5) Volumes persist \_\_\_\_\_\_\_\_\_\_\_\_\_\_ from the running life of an EC2 instance.
6. (F6) The volume and the instance must be in the same \_\_\_\_\_\_\_\_\_\_\_\_\_\_.
7. (F7) When you create a volume, it is automatically \_\_\_\_\_\_\_\_\_\_\_\_\_\_ within its Availability Zone to prevent data loss if a single piece of hardware fails.

**Amazon EBS volume types**

8. (F8) General Purpose SSD (gp3) offers a \_\_\_\_\_\_\_\_\_\_\_\_\_\_ percent lower price per GiB than the older gp2.
9. (F9) Provisioned IOPS SSD (io2) is designed for I/O-intensive \_\_\_\_\_\_\_\_\_\_\_\_\_\_ workloads.
10. (F10) Cold HDD (sc1) is for infrequently accessed data where the lowest storage \_\_\_\_\_\_\_\_\_\_\_\_\_\_ matters.

**EBS snapshots**

11. (F11) Snapshots are point-in-time \_\_\_\_\_\_\_\_\_\_\_\_\_\_ of EBS volumes.
12. (F12) Snapshots are incremental: only the blocks that have \_\_\_\_\_\_\_\_\_\_\_\_\_\_ since your most recent snapshot are saved.
13. (F13) Snapshots are stored in Amazon \_\_\_\_\_\_\_\_\_\_\_\_\_\_, redundantly across multiple Availability Zones.

**Encryption and automation**

14. (F14) Snapshots of encrypted volumes are automatically \_\_\_\_\_\_\_\_\_\_\_\_\_\_.
15. (F15) Amazon Data Lifecycle Manager automates the creation, retention, and \_\_\_\_\_\_\_\_\_\_\_\_\_\_ of EBS snapshots.
16. (F16) Recycle Bin lets you restore accidentally \_\_\_\_\_\_\_\_\_\_\_\_\_\_ EBS snapshots.

## Phase 3: Explain it

Navigate the guide a third time. Answer each question in two to four sentences, in your own words. Point to at least one section of the guide that supports your answer.

**LO1: What EBS is, and how it differs from S3**

1. (A1) Your manager asks, “We already use S3. Why would we also pay for EBS?” Explain the difference using a business comparison, such as the hard drive inside a work laptop versus an off-site storage warehouse.

**LO2: Volumes, servers, and location**

2. (A2) A company shuts down one of its EC2 servers. Using the guide, explain what can happen to the data on its EBS volume, and why that matters for the business.
3. (A3) The IT team wants to connect a volume in one Availability Zone to a server in a different Availability Zone. What does the guide say, and what could they use to move the data instead?

**LO3: Choosing a volume type**

*This may feel more like an IT question than a business one. It isn’t.* You won’t be the person configuring volumes, but you may be the person approving the budget, signing the vendor contract, or explaining why the website crashed on Black Friday. Infrastructure is a business decision: pick too little and customers wait, carts are abandoned, and staff sit idle; pick too much and the company pays every month for speed it never uses. The goal is to match the infrastructure to what the business actually needs, the same way you wouldn’t rent a semi truck to deliver one pizza or a scooter to move a warehouse.

4. (A4) Match each business to a volume type from the guide and explain your choice in one sentence each:
   - A busy online store’s checkout database that must respond instantly
   - A small company’s everyday office server and employee virtual desktops
   - Old log files kept for compliance and rarely opened
5. (A5) Use the [AWS Pricing Calculator](https://calculator.aws/#/) to price a 500 GB **gp3** volume and a 500 GB **io2** volume in the US East (Ohio) Region. Record both monthly costs. When is the more expensive option worth it? Need help? Step-by-step instructions are available at <https://github.com/TMPenwell/aws_academy_isap/blob/main/step-by-step_exercises/estimate_and_compare_EBS_costs.md>&#32;

**LO4: Protecting business data**

6. (A6) An employee accidentally deletes important records from a volume. Explain how snapshots could help, and why it matters that they are stored in Amazon S3.
7. (A7) A small business owner says, “I’ll never remember to make backups.” Which service from the guide solves this, and what does it do?
8. (A8) A healthcare company must protect patient data. What does the guide say about EBS encryption that would reassure its compliance officer?

## Product: Check your learning

Tick each statement you can do confidently. If you can’t, go back to the phase listed and review.

- [ ] I can explain what EBS is and how it differs from S3. (LO1 · T1–T3, F1, F3–F4, A1)
- [ ] I can explain how volumes connect to servers and why the Availability Zone matters. (LO2 · T4–T6, F5–F7, A2–A3)
- [ ] I can pick a volume type for a business need and explain the cost tradeoff. (LO3 · T7–T11, F2, F8–F10, A4–A5)
- [ ] I can explain how snapshots, encryption, and automated backups protect data. (LO4 · T12–T16, F11–F16, A6–A8)

**Reflection**

1. (P1) How did finding information in the guide change between Phase 1 and Phase 3?
2. (P2) Which EBS decision (volume type, backups, or encryption) would matter most to a business you know, and why?

## Finding documentation on your own

In a job, nobody will hand you a link. Here is how to find the EBS User Guide yourself, and the same path works for any AWS service.

1. Go to [docs.aws.amazon.com](https://docs.aws.amazon.com/).
2. Search for or select the service you need, such as **Amazon EBS**.
3. Open its **User Guide**.
4. Read it in the browser, use the search box, or download the **PDF** version to search it all at once.

Most software companies work the same way. Microsoft, Salesforce, Google, and QuickBooks all publish documentation sites, usually found by searching “\[product name\] documentation” or “\[product name\] user guide.”

**Try it (P3):** Without using a link from these notes, find the AWS documentation page for **Amazon EFS** (Elastic File System). Write the title of its user guide: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

## CIPP in review

This activity followed the CIPP model from start to finish.

| Part | What it was in this activity |
| --- | --- |
| **Context** | Why EBS matters to a business, and why using documentation is a skill employers value |
| **Input** | The Amazon EBS User Guide and the tips for navigating it |
| **Process** | Three passes through the guide: learn the words, fill the gaps, explain it |
| **Product** | Your completed notes, the self-check, and the ability to find answers on your own |

The next time you need to learn a new tool at work, try the same three passes: learn the terms, find the details, then explain how it applies to your job.

## Answer key

Check your work after you finish each phase. Definitions in your own words are fine as long as they match the meaning.

**Phase 1: Terms**

| # | Sample definition |
| --- | --- |
| T1 | Storage that works like a hard drive for a server, saving data in small fixed pieces (blocks) |
| T2 | A durable cloud hard drive you attach to an EC2 server |
| T3 | A virtual server rented from AWS through Amazon EC2 |
| T4 | Connecting a volume to a server so the server can use it like its own drive |
| T5 | The single AWS location where a volume lives; the server using it must be in the same one |
| T6 | Data on the volume can survive even after the server it was attached to is shut down |
| T7 | A kind of volume designed for a use case, trading speed against cost |
| T8 | The everyday, balanced-cost SSD choice for most apps, office servers, and boot drives |
| T9 | The high-performance SSD for demanding, busy databases |
| T10 | The lowest-cost hard-disk choice, for data that is rarely accessed |
| T11 | Input/output operations per second: how many read and write requests a volume can handle each second |
| T12 | A point-in-time backup copy of a volume |
| T13 | A backup that saves only what changed since the last one, which saves money |
| T14 | Scrambling data with keys from AWS KMS so only authorized users can read it |
| T15 | A service that automatically creates, keeps, and deletes snapshots on a schedule |
| T16 | A safety net for restoring snapshots that were deleted by accident |

**Phase 2: Fill the gaps**

F1 block · F2 provision · F3 attach · F4 hard drive · F5 independently · F6 Availability Zone · F7 replicated · F8 20 · F9 database · F10 cost · F11 backups · F12 changed · F13 S3 · F14 encrypted · F15 deletion · F16 deleted

**Phase 3: What a strong answer includes**

- **A1:** EBS is the working hard drive attached to a server (fast, used by running apps like databases); S3 is off-site storage for any amount of files (backups, photos, archives). Most businesses need both.
- **A2:** EBS volumes persist independently of the server, so the data can survive (depending on the delete-on-termination setting). Business data isn’t lost just because a server goes away.
- **A3:** The volume and server must be in the same Availability Zone. Take a snapshot and create a new volume from it in the other zone.
- **A4:** Checkout database = io2 (Provisioned IOPS SSD); office server and virtual desktops = gp3 (General Purpose SSD); old compliance logs = sc1 (Cold HDD).
- **A5:** Costs vary with current pricing; io2 should cost more. It’s worth it when slow performance would cost sales or productivity, such as a busy checkout database.
- **A6:** Restore a new volume from the most recent snapshot. Because snapshots are stored in S3 across multiple Availability Zones, the backup survives even if the original volume’s location has a problem.
- **A7:** Amazon Data Lifecycle Manager automatically creates, keeps, and deletes snapshots, so backups happen without anyone remembering.
- **A8:** EBS encryption uses AES-256 with AWS KMS keys, and snapshots of encrypted volumes, plus volumes made from them, are automatically encrypted.

**Product:** P1 and P2 are personal reflections. P3: “Amazon Elastic File System User Guide” (accept the current title).

**Source:** [Amazon EBS User Guide (PDF)](https://docs.aws.amazon.com/pdfs/ebs/latest/userguide/ebs-ug.pdf)
