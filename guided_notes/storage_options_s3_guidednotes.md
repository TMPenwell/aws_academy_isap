# Storage Options and S3 Storage Classes

Learn the main ways AWS stores data and how S3 storage classes let a business pay less for data it rarely uses. This guide supports AWS Certified Cloud Practitioner exam task 4.1.

---

## Introduction

A company keeps active files on desks, last year's files in a cabinet down the hall, and seven-year-old tax records in an off-site warehouse. The warehouse is cheap, but getting a box back takes a day. AWS storage works the same way: the faster you need data back, the more you pay to store it.

**Business lens:**
Not all data is equally valuable day to day. Matching each kind of data to the right storage tier is one of the easiest ways to cut a cloud bill.

> **Think about it:**
> A bank stores this week's transactions, last year's monthly statements, and loan records it must keep for seven years. Which does it need instantly? Which could it wait a day for?

---

## Part 1: Three kinds of AWS storage

| Service | Plain-language idea | Everyday comparison | Bank example |
| --- | --- | --- | --- |
| **Amazon S3** (Simple Storage Service) | Stores files ("objects") you reach over the internet; priced by how much you store | An unlimited online filing cabinet | Customer statements, backups, documents |
| **Amazon EBS** (Elastic Block Store) | A hard drive attached to one EC2 server | The hard drive inside your laptop | The website server's operating system and app files |
| **Amazon EFS** (Elastic File System) | A shared folder many servers can use at once | A shared network drive at work | Files several servers need at the same time |

**What you're looking at:**
S3 is the one you'll see most on the exam and on a business's bill. The rest of this guide focuses on its storage classes.

---

## Part 2: S3 storage classes

Every S3 storage class keeps your data safe. The difference is **how fast you can get it back** and **what you pay to store it**.

| Storage class | Best for | How fast you get data back | Minimum storage time | Bank example |
| --- | --- | --- | --- | --- |
| **S3 Standard** | Data used often | Milliseconds | None | This week's account activity |
| **S3 Intelligent-Tiering** | Data whose use is unknown or changes | Milliseconds (archive tiers: minutes to hours) | None | A new app whose usage nobody can predict |
| **S3 Express One Zone** | The fastest access, in one Availability Zone | Single-digit milliseconds | 1 hour | High-speed data analysis |
| **S3 Standard-IA** (Infrequent Access) | Data used rarely but needed fast | Milliseconds | 30 days | Last year's monthly statements |
| **S3 One Zone-IA** | Rarely used data you could re-create; stored in one Availability Zone | Milliseconds | 30 days | Copies of reports that can be rebuilt |
| **S3 Glacier Instant Retrieval** | Long-term data used a few times a year | Milliseconds | 90 days | Records pulled for a quarterly audit |
| **S3 Glacier Flexible Retrieval** | Backups and disaster recovery | Minutes to hours | 90 days | Full system backups |
| **S3 Glacier Deep Archive** | Records kept for years for legal reasons | Hours | 180 days | Seven-year loan records |

**What you're looking at:**
As you move down the table, storage gets cheaper and retrieval gets slower. S3 Glacier Deep Archive is AWS's lowest-cost storage class.

**Business lens:**

- **Cheaper storage isn't free to use.** Classes for rarely used data charge to retrieve it and have minimum storage times. Delete data early and you still pay for the minimum.
- **Intelligent-Tiering does the sorting for you.** It moves data to cheaper tiers when nobody uses it, for a small monthly monitoring fee.
- **Lifecycle rules automate savings.** A company can set S3 to move data to a cheaper class as it ages, such as Standard → Standard-IA after 30 days → Glacier Deep Archive after a year.

> **Think about it:**
> Why would a bank store re-creatable reports in S3 One Zone-IA but never store original customer records there?

---

## Guided notes

Fill in the blanks.

1. (1) ________ is a hard drive attached to one EC2 server, while (2) ________ is a shared folder many servers can use.
2. S3 (3) ________ is the default class for data used often.
3. S3 Intelligent-Tiering moves data that hasn't been used for (4) ________ days to a cheaper tier.
4. S3 One Zone-IA stores data in only (5) ________ Availability Zone.
5. S3 Glacier (6) ________ is the lowest-cost storage class, built for long-term records.
6. Storing data for less than a class's (7) ________ storage time still costs as if you kept it the full time.

> **Exam tip:**
> Frequent use = S3 Standard. Unknown use = Intelligent-Tiering. Rare use, fast access = Standard-IA or Glacier Instant Retrieval. Long-term archive = Glacier Flexible Retrieval or Deep Archive. Re-creatable data = One Zone-IA.

---

## Check yourself

Match each bank need to a storage class.

1. Seven-year-old loan records the law requires the bank to keep
2. This week's account activity that customers check daily
3. Reports the bank could rebuild if they were lost
4. Records an auditor pulls a few times a year and needs immediately
5. Data for a new app whose usage nobody can predict yet

---

## Try it in the AWS Pricing Calculator

1. Open the [AWS Pricing Calculator](https://calculator.aws/#/) and add **Amazon S3** to an estimate.
2. Find the list of S3 storage classes in the configuration.
3. Enter 1,000 GB in **S3 Standard** and note the monthly cost.
4. Enter the same 1,000 GB in **S3 Glacier Deep Archive** instead. How much does the monthly cost drop?

> **Think about it:**
> If the Deep Archive price is so much lower, why doesn't the bank put everything there?

---

## Answer key

<details>
<summary>Show answers</summary>

**Guided notes:** (1) Amazon EBS (2) Amazon EFS (3) Standard (4) 30 (5) one (6) Deep Archive (7) minimum

**Check yourself:**

1. S3 Glacier Deep Archive
2. S3 Standard
3. S3 One Zone-IA
4. S3 Glacier Instant Retrieval (or S3 Standard-IA)
5. S3 Intelligent-Tiering

**Think about it (Part 2):** One Zone-IA keeps data in a single Availability Zone. If that data center fails, the data can be lost. Re-creatable reports can be rebuilt; original customer records can't.

**Think about it (Pricing Calculator):** Deep Archive takes hours to retrieve, charges to get data back, and has a 180-day minimum. Data customers need right away has to stay in a faster class.

</details>

---

## Sources

- [Amazon S3 storage classes](https://aws.amazon.com/s3/storage-classes/)
- [AWS Pricing Calculator](https://calculator.aws/#/)
