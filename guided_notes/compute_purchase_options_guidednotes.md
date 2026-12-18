# Compute Purchase Options: How to Pay for AWS Servers

Learn the ways AWS sells computing time, what each one trades away for its price, and how to match each option to a business need. This guide supports AWS Certified Cloud Practitioner exam task 4.1.

---

## Introduction

A movie theater sells seats several ways: the walk-up price, a season pass, cheap standby seats you can lose if a paying customer shows up, and a private screening room. AWS sells computing time the same way.

**What you're looking at:**
Every option runs the same kind of server (an EC2 instance). What changes is **how you pay** and **what you give up** in exchange for a lower price: flexibility, a long-term commitment, or the risk of losing the server.

**Business lens:**
Choosing a purchase option is a budgeting decision, not a technical one. The same server can cost very different amounts depending on how well the business can predict its needs.

> **Think about it:**
> Your company's website runs all day, every day. Its month-end payroll report runs for a few hours and can restart if it stops. Should both be paid for the same way? Why or why not?

---

## Compare the options

| Option | Plain-language idea | Savings vs On-Demand | Commitment | Best fit (bank example) |
| --- | --- | --- | --- | --- |
| **On-Demand** | Pay by the second, no contract | None (the starting point) | None | A brand-new app with unknown traffic |
| **Savings Plans** | Promise to spend a set dollar amount per hour | Up to 72% | 1 or 3 years | The website, which runs steadily all year |
| **Reserved Instances** | Promise to use a specific server type in a specific Region | Up to 72% (Standard RIs) | 1 or 3 years | A server setup that won't change |
| **Spot Instances** | Use AWS's spare servers; AWS can take them back | Up to 90% | None | Overnight report jobs that can pause and restart |
| **Dedicated Hosts** | Rent a whole physical server just for you | Saves on software licenses, not on AWS prices | Optional | Software licensed per physical server or core |
| **Dedicated Instances** | Your servers run on hardware no other customer shares | None; costs more | None | Rules that require separate hardware |
| **Capacity Reservations** | Hold server space in one Availability Zone so it's ready when needed | None by itself; you pay even if it sits unused | You choose how long | Disaster recovery or a big event like Black Friday |

**Business lens:**

- **More commitment, lower price.** Savings Plans and Reserved Instances reward you for predicting your needs 1 or 3 years ahead.
- **More risk, lower price.** Spot Instances are the cheapest, but only for work that can survive being interrupted.
- **Some options aren't about saving money.** Dedicated Hosts, Dedicated Instances, and Capacity Reservations solve licensing, compliance, and availability problems.

---

## Guided notes

Fill in the blanks.

1. Spot Instances can save up to (1) ________% but can be taken back with a (2) ________-minute warning.
2. (3) ________ Hosts let you bring software licenses you already own.
3. Capacity Reservations guarantee (4) ________, not a discount.
4. Savings Plans and Reserved Instances require a (5) ________- or 3-year commitment.

> **Exam tip:**
> Spot = cheapest but can be interrupted. Dedicated Hosts = licensing. Capacity Reservations = guaranteed space, not savings.

---

## Check yourself

Match each bank need to a purchase option.

1. A month-end report job that can stop and restart without harm
2. The website, which will run steadily for the next 3 years
3. Software the bank licenses per physical processor core
4. Servers that must be available during a disaster, no matter what
5. A new mobile app whose traffic nobody can predict yet

---

## Try it in the AWS Pricing Calculator

1. Open your EC2 estimate in the [AWS Pricing Calculator](https://calculator.aws/#/).
2. Scroll to **Payment options**.
3. Which options from the table can you choose there?
4. Switch between two of them and note how the monthly cost changes.

> **Think about it:**
> A startup isn't sure it will still exist in 3 years. Which option would you recommend, and what does it give up by choosing that way?

---

## Answer key

<details>
<summary>Show answers</summary>

**Guided notes:** (1) 90 (2) two (3) Dedicated (4) capacity (5) 1

**Check yourself:**

1. Spot Instances
2. Savings Plans (or Reserved Instances)
3. Dedicated Hosts
4. Capacity Reservations
5. On-Demand

</details>

---

## Sources

- [Amazon EC2 pricing](https://aws.amazon.com/ec2/pricing/)
- [Amazon EC2 purchasing options](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html)
- [Spot Instance interruption notices](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-instance-termination-notices.html)
