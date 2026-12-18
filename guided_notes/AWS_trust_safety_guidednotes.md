# AWS Trust & Safety: Reporting Abuse

Learn what counts as abuse of AWS resources, how to report it, and what a business should do if AWS contacts it about abuse. This guide supports AWS Certified Cloud Practitioner exam task 4.3.

---

## Introduction

A shopping mall rents space to hundreds of stores. If one store sells counterfeit goods or someone uses the parking lot to cause trouble, shoppers report it to mall security, not to the store's cashier. AWS works the same way. Millions of customers rent AWS resources, and when someone misuses them, the **AWS Trust & Safety team** handles the report.

**What you're looking at:**
**Abuse** means using AWS services in a way that breaks the **AWS Service Terms** or the **AWS Acceptable Use Policy**. Trust & Safety investigates reports of abuse and works to resolve them.

**Business lens:**
Customers are responsible for the content they host and the activity they run on AWS. If a company's account is hacked and used to send spam, the company is the one AWS contacts.

> **Think about it:**
> The bank's customers start receiving phishing emails that seem to come from a server hosted on AWS. Who should the bank contact: its own IT team, AWS Support, or someone else?

---

## Part 1: Types of abuse

| Type | Plain-language idea | Example |
| --- | --- | --- |
| **Spam or abusive email** | Unwanted or harmful email sent from AWS | Phishing emails pretending to be the bank |
| **Network attacks** | Harmful traffic coming from AWS resources | A flood of traffic that knocks a website offline (DDoS), or scanning for weak spots |
| **Objectionable content** | Harmful or illegal material hosted on AWS | A fake website hosted on AWS |
| **Copyright violations** | Someone else's protected work hosted without permission | Pirated movies on an AWS-hosted site, reported through a DMCA request |

---

## Part 2: How to report abuse

| Situation | Where to report |
| --- | --- |
| Most abuse | The [Report abusive activity from AWS resources form](https://aws.amazon.com/forms/report-abuse) |
| Many abuse events or IP addresses, or general questions | Email trustandsafety@support.aws.com |
| Spam sent through Amazon SES (AWS's email service) | Email email-abuse@amazon.com |

**Important:** AWS Support can't help with abuse reports. Don't open a support case for abuse.

**What to include in a report:**

- **For content:** the web address (URL) and a description.
- **For activity, such as an attack:** the IP address that was targeted, the date and time with time zone, and log samples.

**What happens next:** Trust & Safety may email you for more information and will let you know when the investigation is done. It won't share the details of the investigation.

---

## Part 3: If your business gets an abuse notice

Sometimes the business *is* the source of the problem, often without knowing it, such as when a server is hacked and used to send spam.

1. **Read the notice.** It includes the report AWS received and describes the suspected abuse.
2. **Respond.** Reply to Trust & Safety in the email thread that includes your AWS case number, and explain what you found and fixed.
3. **Fix the cause.** Remove the content or secure the hacked resource.

If suspension is necessary, AWS aims for the least invasive action, such as disabling only the specific resources involved.

**Business lens:**

- **Abuse notices are a business risk.** A suspended resource could take a website offline.
- **A hacked account costs money.** Attackers who take over an account can launch servers the business pays for.
- **Keep contact details current.** AWS reaches out by email, so the account's email addresses need to reach someone who will act.

> **Think about it:**
> Why would AWS disable only one server instead of the whole account? How does that protect the business?

---

## Guided notes

Fill in the blanks.

1. Abuse means using AWS in a way that breaks the AWS Service Terms or the AWS Acceptable (1) ________ Policy.
2. Abuse reports go to the AWS (2) ________ & Safety team, not to AWS (3) ________.
3. To report most abuse, use the AWS abuse (4) ________.
4. A report about an attack should include the target IP address, a (5) ________ with time zone, and log samples.
5. Customers are (6) ________ for the content they host and the activity they run on AWS.

> **Exam tip:**
> Suspected abuse of AWS resources = AWS Trust & Safety team, using the abuse form. AWS Support doesn't handle abuse reports.

---

## Check yourself

1. The bank's website is being flooded with traffic from an AWS IP address. Who should it contact?
2. A competitor copies the bank's marketing videos onto a site hosted on AWS. What kind of abuse report is this?
3. The bank gets an abuse notice saying one of its servers is sending spam. What should it do first?
4. An employee opens an AWS Support case to report a phishing site. Why won't that work?

---

## Try it in the AWS Pricing Calculator

An attacker who takes over an AWS account can launch servers that the business pays for.

1. Open the [AWS Pricing Calculator](https://calculator.aws/#/) and add **Amazon EC2**.
2. Change the number of instances from 1 to 20.
3. Note the monthly cost.

> **Think about it:**
> If attackers ran 20 servers in the bank's account for a month before anyone noticed, what would it cost? Which tools from Module 2 could warn the bank sooner? (Hint: think about AWS Budgets.)

---

## Answer key

<details>
<summary>Show answers</summary>

**Guided notes:** (1) Use (2) Trust (3) Support (4) form (5) timestamp (6) responsible

**Check yourself:**

1. AWS Trust & Safety, using the abuse form
2. A copyright violation, reported with a DMCA request
3. Read the notice, find and secure the affected server, and reply to Trust & Safety in the email thread with the case number
4. AWS Support can't help with abuse reports. The employee should use the abuse form.

**Think about it (Part 3):** Disabling only the affected resource stops the abuse while keeping the rest of the business running.

**Think about it (Pricing Calculator):** Costs vary by instance and Region. An AWS Budgets alert would warn the bank when spending passes a set amount.

</details>

---

## Sources

- [How do I report abuse of AWS resources?](https://repost.aws/knowledge-center/report-aws-abuse)
- [Report abusive activity from AWS resources form](https://aws.amazon.com/forms/report-abuse)
- [Abuse reporting FAQs](https://repost.aws/articles/ARDaJQbZSdSdKpFjrFMNmgzQ/abuse-reporting-faqs)
- [Abuse notice FAQs](https://repost.aws/articles/ARi420OrIGR0y_9pOOker1QQ/abuse-notice-faqs)
- [AWS Trust & Safety Center](https://www.repost.aws/selections/KPAyHwZPwXR0mLBGAX1YZ5Sw/aws-trust-safety-center)
