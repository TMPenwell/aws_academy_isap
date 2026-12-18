# Cost Allocation Tags and the Cost and Usage Report

Learn how labels on AWS resources let a business see who is spending what, and how those labels show up in the Cost and Usage Report. This guide supports AWS Certified Cloud Practitioner exam task 4.2.

---

## Introduction

Picture a company credit card shared by every department. When the bill arrives, finance sees one big total, but nobody knows which department spent what. Now imagine every purchase came with a sticky note: *Marketing*, *IT*, *Finance*. Suddenly the bill makes sense.

On AWS, those sticky notes are called **tags**. When a tag is used to track costs, it's called a **cost allocation tag**.

**What you're looking at:**
A tag is a label made of two parts: a **key** and a **value**. For example:

| Key | Value |
| --- | --- |
| Department | Marketing |
| Project | Mobile app |
| Environment | Testing |

**Business lens:**
Tags turn one confusing cloud bill into a report finance can act on. They make **chargeback** possible: billing each department for its own share of cloud spending.

> **Think about it:**
> The bank's AWS bill jumped 40% last month. Without tags, how would finance figure out which department caused it?

---

## Part 1: Two kinds of cost allocation tags

| | AWS-generated tags | User-defined tags |
| --- | --- | --- |
| **Who creates them** | AWS (or an AWS Marketplace seller) | You |
| **Prefix in reports** | `aws:` | `user:` |
| **Example** | `aws:createdBy` shows who created a resource | `user:Department` = Marketing |
| **Can you edit the name?** | No; the `aws:` prefix is reserved | Yes; you pick the key and value |

**What you're looking at:**
AWS-generated tags answer questions AWS can track on its own, such as who created a resource. User-defined tags answer the questions your business cares about, such as which department, project, or customer a cost belongs to.

---

## Part 2: Turning tags on for billing

Adding a tag to a resource isn't enough. It has to be **activated** before it shows up in billing tools.

1. **Create and apply** the tag to your resources, such as `Department = Marketing` on the Marketing team's servers.
2. **Activate** the tag in the Billing and Cost Management console. AWS-generated and user-defined tags are activated separately.
3. **Wait.** Activated tags can take up to 24 hours to appear.

**Who can activate tags:** only the **management account** of an organization (the account that pays the bill) or a standalone account.

**Business lens:**

- **Tag from day one.** Tags only help with costs that are tagged. A resource that was never tagged lands in the "untagged" pile.
- **Agree on names.** If one team writes `Department` and another writes `dept`, the report splits them into two groups. Companies set a tagging policy so everyone uses the same keys.
- **Plan for untagged costs.** Some costs always end up untagged. Finance needs a rule for them, such as splitting them evenly.

> **Think about it:**
> Marketing tags its servers `Department = Marketing`. IT tags its servers `Team = IT`. What problem will finance run into when it groups costs by department?

---

## Part 3: The link to the Cost and Usage Report

The **Cost and Usage Report (CUR)** is AWS's most detailed billing file. It lists every charge, line by line, and AWS delivers it to Amazon S3.

Once a tag is activated, it shows up in the CUR:

- Each line item carries the tags that apply to it, in a **resource tags** column.
- Only **activated** tags appear there.
- An analyst can filter or group by any tag key, such as `Department`, to total each department's spending.

**What you're looking at:**
Tags are the bridge between the CUR's millions of rows and a business question like "How much did Marketing spend?" Without tags, the CUR shows *what* was spent. With tags, it also shows *who* spent it.

**Business lens:**
An analyst can load the CUR into Amazon Athena or a dashboard tool like Tableau or Power BI, group it by the `Department` tag, and produce a monthly chargeback report for every department.

---

## Guided notes

Fill in the blanks.

1. A tag is made of a (1) ________ and a (2) ________.
2. AWS-generated tags start with the prefix (3) ________, and user-defined tags start with (4) ________ in reports.
3. Tags must be (5) ________ in the Billing console before they appear in billing tools.
4. Only the (6) ________ account of an organization can activate cost allocation tags.
5. Activated tags can take up to (7) ________ hours to appear.
6. In the Cost and Usage Report, tags appear in the resource (8) ________ column.

> **Exam tip:**
> AWS-generated = created by AWS, `aws:` prefix. User-defined = created by you, `user:` prefix. Both must be activated before they show up in Cost Explorer or the Cost and Usage Report.

---

## Check yourself

1. The bank wants to know how much its mobile app project costs each month. What tag would you create?
2. A manager wants to know which employee launched an expensive server. Which kind of tag helps?
3. IT tagged every server last week, but the tags don't appear in Cost Explorer. What step was probably missed?
4. Finance wants to bill each department for its cloud use. Which report, combined with tags, gives the most detailed data?

---

## Try it in the AWS Pricing Calculator

1. Open the [AWS Pricing Calculator](https://calculator.aws/#/) and create an estimate with two services, one for Marketing and one for IT.
2. Type the department name in each service's **Description** field, such as "Marketing website."
3. View the summary. Notice how the descriptions let you see each department's share, the same way tags do on a real AWS bill.

> **Think about it:**
> The calculator's description is like a tag on an estimate. Why is a real tag on a running resource more useful to finance than a note in an estimate?

---

## Answer key

<details>
<summary>Show answers</summary>

**Guided notes:** (1) key (2) value (3) aws: (4) user: (5) activated (6) management (7) 24 (8) tags

**Check yourself:**

1. A user-defined tag, such as `Project = Mobile app`
2. An AWS-generated tag, such as `aws:createdBy`
3. The tag wasn't activated in the Billing console (or it's been less than 24 hours since activation)
4. The Cost and Usage Report (CUR)

**Think about it (Part 2):** The report treats `Department` and `Team` as two different keys, so finance can't group all costs by department in one view. The company needs one agreed key name.

**Think about it (Pricing Calculator):** An estimate is a forecast. A tag on a running resource tracks what was actually spent, every month, in the real bill and the CUR.

</details>

---

## Sources

- [Using AWS cost allocation tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html)
- [User-defined cost allocation tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/custom-tags.html)
- [CUR 2.0 resource tags column](https://docs.aws.amazon.com/cur/latest/userguide/table-dictionary-cur2-resource-tags.html)
