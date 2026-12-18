# AWS Health API: Getting Alerts About AWS Problems Automatically

Learn how AWS tells businesses about outages and scheduled changes that affect their resources, and how the AWS Health API lets a company build those alerts into its own tools. This guide supports AWS Certified Cloud Practitioner exam task 4.3.

---

## Introduction

Think about a weather app. You can open it and check the forecast yourself, or you can turn on alerts so your phone buzzes when a storm is coming. AWS Health works the same way for problems with AWS:

- The **AWS Health Dashboard** is like opening the weather app. You look at it in the AWS console.
- The **AWS Health API** is like turning on alerts and connecting them to other apps. A company's own software can pull AWS Health information automatically.

**What you're looking at:**
An **API** (application programming interface) is a way for one piece of software to ask another for information. With the AWS Health API, a company's systems can ask AWS, "Is anything wrong that affects us?" without a person checking a website.

**Business lens:**
Every minute of downtime can cost money. Finding out about a problem automatically, instead of from angry customers, gives a business a head start.

> **Think about it:**
> The bank's website slows down at 2 a.m. Would the bank rather find out from an automatic alert or from customer complaints the next morning?

---

## Part 1: What AWS Health reports

AWS Health shares **events**: notices about things that could affect your AWS resources.

| Event type | Plain-language idea | Bank example |
| --- | --- | --- |
| **Service problems** | An AWS service is having issues | A problem in the Region where the bank's website runs |
| **Scheduled changes** | AWS plans maintenance or updates | An EC2 instance the bank uses is scheduled for an update |
| **Account notices** | Information about the bank's own account | A notice about one of the bank's resources |

---

## Part 2: Dashboard vs. API

| | AWS Health Dashboard | AWS Health API |
| --- | --- | --- |
| **How you use it** | A person views and searches events in the AWS console | Software requests events automatically |
| **Best for** | Checking what's happening right now | Building alerts into the company's own tools |
| **Support plan needed** | Available to all customers (included in Basic) | Business Support+, Enterprise Support, or Unified Operations |

**Connecting alerts to other tools:**
AWS Health events can also be sent to **Amazon EventBridge**, which can trigger actions automatically. For example, a business can send an email or text message, or post a notice to a team chat channel, when an AWS Health event affects its resources.

**Business lens:**

- **The API is tied to paid support.** A business on the free Basic plan can see the dashboard but can't use the API. This is one more feature to weigh when choosing a support plan.
- **Automation saves staff time.** Instead of someone checking a dashboard all day, alerts go straight to the people who need them.
- **Faster alerts protect customers.** The sooner the IT team knows, the sooner it can switch to a backup or warn customers.

> **Think about it:**
> The bank is on the Basic support plan. Its IT manager wants AWS Health alerts sent automatically to the team's chat app. What would the bank need to change, and what would it cost? (Hint: look back at the support plans in Module 2.)

---

## Guided notes

Fill in the blanks.

1. The AWS Health (1) ________ lets a person view and search events in the AWS console.
2. The AWS Health (2) ________ lets a company's software request events automatically.
3. To use the AWS Health API, a business needs the Business Support+, Enterprise Support, or (3) ________ Operations plan.
4. An account without one of those plans gets an error when it calls the AWS Health API.
5. AWS Health events can be sent to Amazon (4) ________ to trigger actions like sending a notification.

> **Exam tip:**
> AWS Health Dashboard = view events in the console. AWS Health API = access events programmatically, and it requires Business Support+ or higher.

---

## Check yourself

1. An IT employee wants to check whether AWS is having problems right now. Which tool should they open?
2. The bank wants its own monitoring software to pull AWS Health events automatically. Which tool does it need?
3. The bank is on the Basic plan and tries to use the AWS Health API. What happens?
4. The bank wants a text message sent to the on-call engineer whenever an AWS Health event affects its servers. Which AWS service can trigger that action?

---

## Try it in the AWS Pricing Calculator

1. Open the [AWS Pricing Calculator](https://calculator.aws/#/) and add **AWS Support** to an estimate, if it's listed.
2. Compare the monthly cost of the Business Support+ plan at two different AWS bill sizes.
3. If AWS Support isn't listed, use the [AWS Support pricing page](https://aws.amazon.com/premiumsupport/pricing/) instead.

> **Think about it:**
> The Health API is one reason to upgrade from Basic. What other features from Module 2's support plans would the bank get for the same price?

---

## Answer key

<details>
<summary>Show answers</summary>

**Guided notes:** (1) Dashboard (2) API (3) Unified (4) EventBridge

**Check yourself:**

1. The AWS Health Dashboard
2. The AWS Health API
3. It gets an error (`SubscriptionRequiredException`) because Basic doesn't include API access
4. Amazon EventBridge (for example, sending the text through Amazon SNS)

**Think about it (Part 2):** The bank would need to upgrade to Business Support+ or higher. Business Support+ starts at $29 per month or a percentage of the AWS bill, whichever is higher.

**Think about it (Pricing Calculator):** Technical support cases, faster response times, and more Trusted Advisor checks.

</details>

---

## Sources

- [AWS Health API](https://docs.aws.amazon.com/health/latest/ug/health-api.html)
- [Monitoring AWS Health events with Amazon EventBridge](https://docs.aws.amazon.com/health/latest/ug/cloudwatch-events-health.html)
- [AWS Support pricing](https://aws.amazon.com/premiumsupport/pricing/)
