# Guided Notes: Amazon S3

Dec 20, 2026 · @Tasha

Answer every question using the official Amazon S3 User Guide. You can complete these notes on your own or in class.

## Context: Why learn S3?

Almost every business stores files: product photos, invoices, customer records, backups. Amazon S3 is one of the most widely used ways to store those files in the cloud, so knowing how it works helps you make smarter decisions about cost, risk, and growth. These notes are organized with the CIPP model: **Context** (why this matters), **Input** (the resources you’ll use), **Process** (three passes through the documentation), and **Product** (what you can do at the end).

**A skill you’ll use in almost any job:** Knowing how to use documentation to figure out how software works and fix problems is valued in nearly every industry, from accounting to healthcare to marketing. Being good at documentation doesn’t mean you’ve read all of it; nobody reads a 3,000-page guide cover to cover. It means you know how to *find* the answer when a question comes up. That is exactly what these notes help you practice.

**Learning objectives.** By the end, you should be able to:

| # | Objective |
| --- | --- |
| LO1 | Explain what Amazon S3 is and how businesses use it. |
| LO2 | Describe how S3 organizes data using buckets, objects, keys, and Regions. |
| LO3 | Match S3 storage classes and lifecycle rules to business needs and cost. |
| LO4 | Explain how S3 protects data, including access controls, versioning, and Object Lock. |

**Exam connection (CLF-C02):** Domain 3, Task 3.6 (storage services) and Domain 2 (security).

## Input: What you’ll use

**Your main resource:** the [Amazon S3 User Guide (PDF)](https://docs.aws.amazon.com/pdfs/AmazonS3/latest/userguide/s3-userguide.pdf).

The guide is thousands of pages long. You do **not** need to read it all. Almost every answer is in the first chapter, **What is Amazon S3?** Each question tells you which section to look in.

**Sections you’ll use most**

| Section in the guide | What it covers |
| --- | --- |
| What is Amazon S3? (opening paragraph) | What S3 is and how businesses use it |
| Features of Amazon S3 | Storage classes, storage management, access and security, strong consistency |
| How Amazon S3 works | Buckets, objects, keys, versioning, bucket policies, access points, Regions |
| Paying for Amazon S3 | How S3 charges you |

**Navigation tips**

- Open the PDF’s **bookmarks** or **table of contents** panel to jump to a section.
- Press **Ctrl+F** (Windows) or **Cmd+F** (Mac) to search for a term.
- Write down the page number where you found each answer. You’ll come back to these pages in Phases 2 and 3.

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
| T1 | Object storage | What is Amazon S3? (opening paragraph) |  |  |
| T2 | Bucket | How Amazon S3 works → Buckets |  |  |
| T3 | Object | How Amazon S3 works → Objects |  |  |
| T4 | Metadata | How Amazon S3 works → Objects |  |  |
| T5 | Object key | How Amazon S3 works → Keys |  |  |
| T6 | Region | How Amazon S3 works → Regions |  |  |
| T7 | Storage class | Features of Amazon S3 → Storage classes |  |  |
| T8 | S3 Intelligent-Tiering | Features of Amazon S3 → Storage classes |  |  |
| T9 | S3 Lifecycle | Features of Amazon S3 → Storage management |  |  |
| T10 | S3 Versioning | How Amazon S3 works → S3 Versioning |  |  |
| T11 | Bucket policy | How Amazon S3 works → Bucket policy |  |  |
| T12 | S3 Block Public Access | Features of Amazon S3 → Access management and security |  |  |
| T13 | S3 Object Lock | Features of Amazon S3 → Storage management |  |  |
| T14 | Strong read-after-write consistency | Features of Amazon S3 → Strong consistency |  |  |

## Phase 2: Fill the gaps

Go back through the same sections. Fill in each blank with the word or phrase the guide uses. Use your Phase 1 page numbers to get there faster.

**What is Amazon S3?**

1. (F1) Amazon S3 is an \_\_\_\_\_\_\_\_\_\_\_\_\_\_ storage service that offers industry-leading scalability, data availability, security, and performance.
2. (F2) Customers of all sizes can use S3 to store and protect \_\_\_\_\_\_\_\_\_\_\_\_\_\_ amount of data.
3. (F3) S3 use cases include data lakes, websites, mobile applications, backup and restore, \_\_\_\_\_\_\_\_\_\_\_\_\_\_, enterprise applications, IoT devices, and big data analytics.

**How Amazon S3 works**

4. (F4) A bucket is a \_\_\_\_\_\_\_\_\_\_\_\_\_\_ for objects.
5. (F5) Objects consist of object data and \_\_\_\_\_\_\_\_\_\_\_\_\_\_.
6. (F6) Every object in a bucket has exactly \_\_\_\_\_\_\_\_\_\_\_\_\_\_ key.
7. (F7) Objects stored in an AWS Region never \_\_\_\_\_\_\_\_\_\_\_\_\_\_ the Region unless you explicitly transfer or replicate them to another Region.
8. (F8) With S3 Versioning, you can preserve, retrieve, and \_\_\_\_\_\_\_\_\_\_\_\_\_\_ every version of every object stored in your buckets.

**Features of Amazon S3**

9. (F9) S3 Intelligent-Tiering automatically moves data between \_\_\_\_\_\_\_\_\_\_\_\_\_\_ access tiers when your access patterns change.
10. (F10) With S3 Lifecycle, you can \_\_\_\_\_\_\_\_\_\_\_\_\_\_ objects to other storage classes or expire objects that reach the end of their lifetimes.
11. (F11) S3 Object Lock prevents objects from being \_\_\_\_\_\_\_\_\_\_\_\_\_\_ or overwritten for a fixed amount of time or indefinitely.
12. (F12) By default, S3 buckets and the objects in them are \_\_\_\_\_\_\_\_\_\_\_\_\_\_.
13. (F13) S3 provides strong read-after-write consistency for requests in \_\_\_\_\_\_\_\_\_\_\_\_\_\_ AWS Regions.

**Paying for Amazon S3**

14. (F14) Amazon S3 charges you only for what you actually \_\_\_\_\_\_\_\_\_\_\_\_\_\_, with no hidden fees and no overage charges.

## Phase 3: Explain it

Navigate the guide a third time. Answer each question in two to four sentences, in your own words. Point to at least one section of the guide that supports your answer.

**LO1: What S3 is and how businesses use it**

1. (A1) A local bakery owner asks, “What is Amazon S3, and why would I use it?” Explain it without technical jargon, and give two uses from the guide that fit her business.

**LO2: How S3 organizes data**

2. (A2) Using a filing cabinet as a comparison, explain how buckets, objects, and keys work together.
3. (A3) A company stores European customer data in an S3 bucket in a European Region. According to the guide, will that data move to another Region on its own? Why does this matter for laws about where data is kept?

**LO3: Storage classes, lifecycle, and cost**

4. (A4) An accounting firm must keep tax records for seven years but rarely opens anything older than one year. Which S3 features from the guide would help it lower storage costs over time? Explain how.
5. (A5) Use the [AWS Pricing Calculator](https://calculator.aws/#/) to price 500 GB in S3 Standard and in S3 Glacier Deep Archive in the US East (Ohio) Region. Record both monthly costs, then explain when the cheaper option would *not* be the right choice.

**LO4: How S3 protects data**

6. (A6) A new employee worries that anyone on the internet can see the company’s files once they’re in S3. Using the guide, explain what S3 does by default and name one feature that controls who gets access.
7. (A7) Someone accidentally deletes an important contract from a bucket. Which feature from the guide could help recover it, and which feature could have stopped it from being deleted in the first place?

## Product: Check your learning

Tick each statement you can do confidently. If you can’t, go back to the phase listed and review.

- [ ] I can explain what Amazon S3 is to someone with no tech background. (LO1 · T1, F1–F3, A1)
- [ ] I can describe how buckets, objects, keys, and Regions fit together. (LO2 · T2–T6, F4–F7, A2–A3)
- [ ] I can pick a storage class and lifecycle rule for a business need and explain the cost tradeoff. (LO3 · T7–T9, F9–F10, A4–A5)
- [ ] I can explain how S3 keeps data private and recoverable. (LO4 · T10–T13, F8, F11–F12, A6–A7)

**Reflection**

1. (P1) How did finding information in the guide change between Phase 1 and Phase 3?
2. (P2) Which S3 feature would matter most to a business you know, and why?

## Finding documentation on your own

In a job, nobody will hand you a link. Here is how to find the S3 User Guide yourself, and the same path works for any AWS service.

1. Go to [docs.aws.amazon.com](https://docs.aws.amazon.com/).
2. Search for or select the service you need, such as **Amazon S3**.
3. Open its **User Guide**.
4. Read it in the browser, use the search box, or download the **PDF** version to search it all at once.

Most software companies work the same way. Microsoft, Salesforce, Google, and QuickBooks all publish documentation sites, usually found by searching “\[product name\] documentation” or “\[product name\] user guide.”

**Try it (P3):** Find the user guide for **Amazon EC2** without using a link from these notes. Write the title of its first section: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

## CIPP in review

This activity followed the CIPP model from start to finish.

| Part | What it was in this activity |
| --- | --- |
| **Context** | Why S3 matters to a business, and why using documentation is a skill employers value |
| **Input** | The Amazon S3 User Guide and the tips for navigating it |
| **Process** | Three passes through the guide: learn the words, fill the gaps, explain it |
| **Product** | Your completed notes, the self-check, and the ability to find answers on your own |

The next time you need to learn a new tool at work, try the same three passes: learn the terms, find the details, then explain how it applies to your job.

## Answer key

Check your work after you finish each phase. Definitions in your own words are fine as long as they match the meaning.

**Phase 1: Terms**

| # | Sample definition |
| --- | --- |
| T1 | Storing data as whole objects (file plus description), each found by a unique name |
| T2 | A container for objects |
| T3 | The basic thing stored in S3: the data plus its metadata |
| T4 | Name-value pairs that describe an object |
| T5 | The unique name of an object within a bucket; each object has exactly one |
| T6 | The geographic area you choose for a bucket; data stays there unless you move it |
| T7 | An option designed for a use case, trading cost against how quickly and often data is accessed |
| T8 | A class that moves data between access tiers automatically as use changes, to save money |
| T9 | Rules that move objects to other storage classes or delete them when they expire |
| T10 | Keeping multiple versions of an object so earlier versions can be restored |
| T11 | A resource-based permissions policy attached to a bucket; only the owner can add it |
| T12 | Settings, on by default, that keep buckets from being made public |
| T13 | Stops objects from being deleted or overwritten for a set time or indefinitely |
| T14 | After you save or delete an object, the next request immediately sees the change |

**Phase 2: Fill the gaps**

F1 object · F2 any · F3 archive · F4 container · F5 metadata · F6 one · F7 leave · F8 restore · F9 four · F10 transition · F11 deleted · F12 private · F13 all · F14 use

**Phase 3: What a strong answer includes**

- **A1:** Online storage for any amount of files, paid only for what you use; uses such as website images and backup and restore.
- **A2:** Bucket = the drawer, object = the document (with a label of details, the metadata), key = the unique label used to find it.
- **A3:** No; objects never leave the Region unless someone transfers or replicates them, which helps meet data-location laws.
- **A4:** Storage classes for older records (Standard-IA, Glacier) plus S3 Lifecycle rules that move files automatically as they age; Intelligent-Tiering is also acceptable.
- **A5:** Costs vary with current pricing. Deep Archive is wrong for files needed quickly or often, because getting files back takes longer.
- **A6:** Buckets and objects are private by default, and Block Public Access is on by default; access is controlled with IAM, bucket policies, or access points.
- **A7:** S3 Versioning can restore an earlier version; S3 Object Lock could have prevented the deletion.

**Product:** P1 and P2 are personal reflections; no single right answer. P3: “What is Amazon EC2?” (accept the current first section title of the EC2 User Guide).

**Source:** [Amazon S3 User Guide (PDF)](https://docs.aws.amazon.com/pdfs/AmazonS3/latest/userguide/s3-userguide.pdf)
