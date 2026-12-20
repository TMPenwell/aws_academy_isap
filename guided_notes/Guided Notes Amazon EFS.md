# Guided Notes: Amazon EFS

Answer every question using the official Amazon EFS User Guide. You can complete these notes on your own or in class.

## Context: Why learn EFS?

Most offices have a shared drive: one place where everyone saves and opens the same files. Amazon EFS is that shared drive for cloud servers. Many servers can use the same files at once, and the storage grows or shrinks on its own as files are added or removed. For a business, that means no guessing how much storage to buy, and no paying for empty space.

**A skill you’ll use in almost any job:** Knowing how to use documentation to figure out how software works and fix problems is valued in nearly every industry. Being good at documentation doesn’t mean you’ve read all of it. It means you know how to *find* the answer when a question comes up. These notes help you practice exactly that.

These notes follow the CIPP model: **Context** (why this matters), **Input** (the resources you’ll use), **Process** (three passes through the documentation), and **Product** (what you can do at the end).

**Learning objectives.** By the end, you should be able to:

| # | Objective |
| --- | --- |
| LO1 | Explain what Amazon EFS is and how it differs from Amazon S3 and Amazon EBS, in business terms. |
| LO2 | Describe how EFS lets many servers share files, and the choice between Regional and One Zone file systems. |
| LO3 | Explain how EFS storage classes and lifecycle management help control cost. |
| LO4 | Explain how encryption, backup, and replication protect shared business files. |

**Exam connection (CLF-C02):** Domain 3, Task 3.6 (file services) and Domain 2 (encryption).

## Input: What you’ll use

**Your main resource:** the [Amazon EFS User Guide (PDF)](https://docs.aws.amazon.com/efs/latest/ug/efs-ug.pdf).

The guide is written for IT professionals, and much of it covers setup commands you won’t need. Each question tells you which section to look in. Focus on the plain-language explanations in the first few chapters.

**Sections you’ll use most**

| Section in the guide | What it covers |
| --- | --- |
| What is Amazon Elastic File System? | What EFS is and what it supports |
| How it works | File system types, mount targets, and how servers connect |
| Features | Storage classes, lifecycle management, throughput, encryption, consistency |
| Backing up and replicating data | AWS Backup and replication |
| Securing your data | Encryption and access control |

**Navigation tips**

- Open the PDF’s **bookmarks** or **table of contents** panel to jump to a section.
- Press **Ctrl+F** (Windows) or **Cmd+F** (Mac) to search for a term.
- Write down the page number where you found each answer. You’ll come back to these pages in Phases 2 and 3.
- Skip command-line examples and setup steps unless a question sends you there.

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
| T1 | File storage | What is Amazon Elastic File System? |  |  |
| T2 | Serverless | What is Amazon Elastic File System? |  |  |
| T3 | Elastic (storage) | What is Amazon Elastic File System? |  |  |
| T4 | File system | How it works |  |  |
| T5 | Network File System (NFS) | What is Amazon Elastic File System? |  |  |
| T6 | Mount / mount target | How it works |  |  |
| T7 | Regional file system | How it works |  |  |
| T8 | One Zone file system | How it works |  |  |
| T9 | Storage class | Features |  |  |
| T10 | EFS Infrequent Access (IA) | Features |  |  |
| T11 | EFS Archive | Features |  |  |
| T12 | Lifecycle management | Features |  |  |
| T13 | Encryption at rest | Features (or Securing your data) |  |  |
| T14 | Encryption in transit | Features (or Securing your data) |  |  |
| T15 | AWS Backup | Backing up and replicating data |  |  |
| T16 | Replication | Backing up and replicating data |  |  |

## Phase 2: Fill the gaps

Go back through the same sections. Fill in each blank with the word or phrase the guide uses. Use your Phase 1 page numbers to get there faster.

**What is Amazon EFS?**

1. (F1) Amazon EFS provides serverless, fully \_\_\_\_\_\_\_\_\_\_\_\_\_\_ file storage so that you can share file data without provisioning or managing storage capacity.
2. (F2) EFS is built to scale on demand to \_\_\_\_\_\_\_\_\_\_\_\_\_\_ without disrupting applications.
3. (F3) EFS storage grows and \_\_\_\_\_\_\_\_\_\_\_\_\_\_ automatically as you add and remove files.
4. (F4) EFS supports the Network File \_\_\_\_\_\_\_\_\_\_\_\_\_\_ version 4 protocol.
5. (F5) Using EFS with Microsoft \_\_\_\_\_\_\_\_\_\_\_\_\_\_-based EC2 instances is not supported.

**How it works**

6. (F6) Regional file systems store data redundantly across multiple geographically separated \_\_\_\_\_\_\_\_\_\_\_\_\_\_ within the same AWS Region.
7. (F7) One Zone file systems store data within a \_\_\_\_\_\_\_\_\_\_\_\_\_\_ Availability Zone.
8. (F8) A mount target provides an IP \_\_\_\_\_\_\_\_\_\_\_\_\_\_ where a server can connect to (mount) the file system.

**Features**

9. (F9) The three EFS storage classes are EFS Standard, EFS Infrequent Access, and EFS \_\_\_\_\_\_\_\_\_\_\_\_\_\_.
10. (F10) Lifecycle management automatically \_\_\_\_\_\_\_\_\_\_\_\_\_\_ data between storage classes according to the rules set for the file system.
11. (F11) You can enable encryption at rest when \_\_\_\_\_\_\_\_\_\_\_\_\_\_ a file system.
12. (F12) You can enable encryption in transit when you \_\_\_\_\_\_\_\_\_\_\_\_\_\_ the file system.

**Backing up and replicating data**

13. (F13) EFS replication is continual and designed to recover data and get running again within \_\_\_\_\_\_\_\_\_\_\_\_\_\_.
14. (F14) EFS always prioritizes file system operations over \_\_\_\_\_\_\_\_\_\_\_\_\_\_ operations.

## Phase 3: Explain it

Navigate the guide a third time. Answer each question in two to four sentences, in your own words. Point to at least one section of the guide that supports your answer.

*This may feel more like an IT question than a business one. It isn’t.* Choosing between S3, EBS, and EFS decides how fast teams can work together, how much the company pays for storage it doesn’t use, and whether files survive an outage. Picking the right infrastructure for the job is a business decision.

**LO1: What EFS is, and how it differs from S3 and EBS**

1. (A1) Complete this comparison using an office analogy:
   - S3 is like \_\_\_\_\_\_\_\_\_\_\_\_\_\_ (an off-site storage warehouse)
   - EBS is like \_\_\_\_\_\_\_\_\_\_\_\_\_\_
   - EFS is like \_\_\_\_\_\_\_\_\_\_\_\_\_\_

   Then explain in two sentences why a business might use all three.

**LO2: Sharing files across servers**

2. (A2) A marketing agency runs its design software on 10 cloud servers, and every designer needs the same brand files. Explain why EFS fits better than giving each server its own EBS volume.
3. (A3) A company must choose between a Regional and a One Zone file system for its customer order files. Using the guide, explain the tradeoff and which you’d recommend.
4. (A4) The IT team plans to connect EFS to Windows servers. What does the guide say, and why should a manager know this before approving the project?

**LO3: Controlling cost**

5. (A5) An architecture firm keeps every project file forever, but most are never opened after the project ends. Which EFS features from the guide would lower its storage bill, and how?
6. (A6) Complete the step-by-step exercise [How To Estimate Amazon EFS Costs Using AWS Pricing Calculator](https://github.com/TMPenwell/aws_academy_isap/blob/main/step-by-step_exercises/estimate_EFS_different_regions.md), which builds the same EFS file system in US East (Ohio) and US West (N. California). Then answer:
   - Monthly cost in N. California: \_\_\_\_\_\_ · Ohio: \_\_\_\_\_\_ · Difference per month: \_\_\_\_\_\_ · per year: \_\_\_\_\_\_
   - Which parts of the bill changed between the two Regions, and which stayed the same?
   - The exercise puts 50% of the data in Infrequent Access and 25% in Archive. Why would a business do that, and what’s the catch?
   - Give one reason a business might choose N. California even though it costs more.
7. (A7) **Real-world case: a university running out of room.** A university’s IT office is managing how much file storage it uses in Microsoft 365. One option is to store course files in the learning management system (LMS) instead of Microsoft when they don’t need to be shared or edited there.
   - What business problem is the IT office trying to solve?
   - How is this similar to what EFS lifecycle management does?
   - Name one risk or tradeoff of moving files to the LMS. Think about who can access them and how easy they are to find.

**LO4: Protecting shared files**

8. (A8) A law firm stores client files on EFS. Explain the two kinds of encryption the guide describes and why the firm needs both.
9. (A9) A storm takes an entire AWS Region offline. Which EFS feature from the guide helps the business keep working, and how quickly is it designed to recover?

## Product: Check your learning

Tick each statement you can do confidently. If you can’t, go back to the phase listed and review.

- [ ] I can explain what EFS is and how it differs from S3 and EBS. (LO1 · T1–T5, F1–F5, A1)
- [ ] I can explain how many servers share EFS and the Regional versus One Zone choice. (LO2 · T6–T8, F6–F8, A2–A4)
- [ ] I can explain how storage classes and lifecycle management lower cost. (LO3 · T9–T12, F9–F10, A5–A7)
- [ ] I can explain how encryption, backup, and replication protect shared files. (LO4 · T13–T16, F11–F14, A8–A9)

**Reflection**

1. (P1) How did finding information in the guide change between Phase 1 and Phase 3?
2. (P2) Think of a team you’ve worked on (a class project, a job, a club). Would EFS, S3, or EBS have fit its file needs best, and why?

## Finding documentation on your own

In a job, nobody will hand you a link. Here is how to find the EFS User Guide yourself, and the same path works for any AWS service.

1. Go to [docs.aws.amazon.com](https://docs.aws.amazon.com/).
2. Search for or select the service you need, such as **Amazon EFS**.
3. Open its **User Guide**.
4. Read it in the browser, use the search box, or download the **PDF** version to search it all at once.

Most software companies work the same way. Microsoft, Salesforce, Google, and QuickBooks all publish documentation sites, usually found by searching “\[product name\] documentation” or “\[product name\] user guide.”

**Try it (P3):** Without using a link from these notes, find the AWS documentation page for **Amazon RDS** (Relational Database Service). Write the title of its user guide: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

## CIPP in review

This activity followed the CIPP model from start to finish.

| Part | What it was in this activity |
| --- | --- |
| **Context** | Why EFS matters to a business, and why using documentation is a skill employers value |
| **Input** | The Amazon EFS User Guide and the tips for navigating it |
| **Process** | Three passes through the guide: learn the words, fill the gaps, explain it |
| **Product** | Your completed notes, the self-check, and the ability to find answers on your own |

The next time you need to learn a new tool at work, try the same three passes: learn the terms, find the details, then explain how it applies to your job.

## Answer key

Check your work after you finish each phase. Definitions in your own words are fine as long as they match the meaning.

**Phase 1: Terms**

| # | Sample definition |
| --- | --- |
| T1 | Storing data as files in folders, the way a shared office drive works |
| T2 | No servers or storage capacity for the customer to set up or manage; AWS handles it |
| T3 | Storage that grows and shrinks automatically as files are added or removed |
| T4 | The shared drive itself: the storage that servers connect to and save files in |
| T5 | The standard way computers share files over a network; EFS supports version 4 |
| T6 | Connecting a server to the file system; a mount target is the network address servers connect through |
| T7 | A file system that stores copies across multiple Availability Zones in a Region (recommended) |
| T8 | A file system stored in a single Availability Zone, usually cheaper but less protected |
| T9 | A storage option priced by how often files are used |
| T10 | A lower-cost class for files that aren’t opened often |
| T11 | The lowest-cost class for files that are rarely, if ever, opened |
| T12 | Rules that automatically move files to cheaper storage classes as they go unused |
| T13 | Protecting files while they’re stored |
| T14 | Protecting files while they move between a server and the file system |
| T15 | The AWS service that backs up EFS file systems |
| T16 | Keeping a continually updated copy of the file system, which can be in another Region |

**Phase 2: Fill the gaps**

F1 elastic · F2 petabytes · F3 shrinking · F4 System · F5 Windows · F6 Availability Zones · F7 single · F8 address · F9 Archive · F10 transitions · F11 creating · F12 mount · F13 minutes · F14 backup

**Phase 3: What a strong answer includes**

- **A1:** S3 = off-site storage warehouse; EBS = the hard drive inside one computer; EFS = the shared office drive everyone uses. Each fits a different need, so a business often uses all three.
- **A2:** With EFS, all 10 servers share one set of files, so everyone works from the same version. Separate EBS volumes would mean 10 copies to keep in sync.
- **A3:** Regional stores copies across multiple Availability Zones, so it survives one zone failing; One Zone is cheaper but less protected. For customer orders, Regional is the safer recommendation.
- **A4:** EFS isn’t supported on Windows-based EC2 instances. A manager needs to know so the project isn’t approved, budgeted, and built on a platform that won’t work.
- **A5:** Infrequent Access and Archive storage classes, plus lifecycle management to move old project files there automatically.
- **A6:** In the exercise, N. California is $72.50/month and Ohio is $65.00/month: $7.50 more per month, $90 per year (students’ numbers may differ if prices change). Reads cost the same in both Regions; writes and storage are cheaper in Ohio. Moving rarely used data to Infrequent Access and Archive lowers the storage bill, but there’s a fee each time data is pulled back out. Reasons to pick N. California anyway: lower latency for West Coast customers, compliance or data-residency rules, service availability, disaster recovery, or existing systems already running there.
- **A7:** The problem is paying for (or running out of) storage capacity in Microsoft 365. Like lifecycle management, the idea is to move files that don’t need premium features to a place where they cost less to keep. Tradeoffs: files may be harder to find or share outside the course, access may end when a course closes, and someone has to decide which files go where.
- **A8:** Encryption at rest protects stored files; encryption in transit protects files as they travel. A law firm needs both to protect confidential client information.
- **A9:** Replication keeps a continually updated copy, which can be in another Region, and is designed to recover within minutes.

**Product:** P1 and P2 are personal reflections. P3: “Amazon Relational Database Service User Guide” (accept the current title).

**Source:** [Amazon EFS User Guide (PDF)](https://docs.aws.amazon.com/efs/latest/ug/efs-ug.pdf)
