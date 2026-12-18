# Reserved Instance Flexibility and Sharing in AWS Organizations

Learn how a Reserved Instance (RI) discount can stretch to cover different servers, and how one discount can be shared across accounts in a company. This guide supports AWS Certified Cloud Practitioner exam task 4.1.

---

## Introduction

When you buy a Reserved Instance, you aren't buying a physical server. You're buying a **discount** that AWS applies automatically to servers that match it. Two questions decide how much value the company gets from that discount:

1. **How flexible is it?** Does it only cover one exact server, or can it cover similar ones?
2. **Who can use it?** Does it only help the account that bought it, or the whole company?

**Business lens:**
An unused discount is wasted money. A company that understands RI flexibility and sharing gets more savings from the same purchase.

> **Think about it:**
> You buy a 12-month gym membership, then move across town. Would you rather have a membership that works only at one location, or at every location in the chain?

---

## Part 1: Regional vs. zonal Reserved Instances

When you buy an RI, you choose its **scope**: a whole Region or one Availability Zone (one data center inside a Region). Both cost the same. What changes is what you get.

| Feature | Regional RI | Zonal RI |
| --- | --- | --- |
| **Price** | Same | Same |
| **Where the discount applies** | Any Availability Zone in the Region | One Availability Zone only |
| **Covers different server sizes?** | Yes, within the same instance family (Linux, default tenancy) | No, exact size only |
| **Reserves server space?** | No | Yes, in that Availability Zone |

**What you're looking at:**
A **regional RI** is like the gym membership that works at every location. A **zonal RI** works at one location, but it guarantees you a spot even when the gym is packed.

**Business lens:**

- **Flexibility protects the investment.** If the IT team moves a server to another data center or changes its size, a regional RI keeps saving money.
- **Guaranteed space has value too.** For a system that must never be turned away, such as a bank's payment system during a busy holiday, a zonal RI's reserved capacity can matter more than flexibility.

---

## Part 2: Instance size flexibility

Regional RIs (Linux, default tenancy) can cover **different sizes** within the same instance family. AWS uses a **normalization factor** to compare sizes, like counting pizza slices.

| Instance size | Normalization factor ("slices") |
| --- | --- |
| small | 1 |
| medium | 2 |
| large | 4 |
| xlarge | 8 |
| 2xlarge | 16 |

**Example from AWS:** A t2.medium RI is worth 2 slices. If you're running two t2.small instances (1 slice each) in the same Region, the RI discount covers both of them in full.

**What you're looking at:**
The RI buys a number of slices, not one specific server. You can spend those slices on one big server or several small ones in the same family.

> **Think about it:**
> The bank bought an RI for one t2.large (4 slices). The IT team replaced that server with four t2.small instances. Is the discount still fully used? Why?

---

## Part 3: Sharing RI discounts across an organization

In AWS Organizations, all accounts share one consolidated bill. RI and Savings Plans discounts can be shared across those accounts.

**How sharing works:**

1. The discount applies **first to the account that bought it**.
2. Any unused discount can then be shared with other accounts in the organization that have sharing turned on.
3. The **management account** (the account that pays the bill) controls sharing. It can turn sharing off for specific accounts in **Billing preferences**.

**Bank example:**
The Finance account buys an RI but only uses half of it. With sharing on, the unused half can lower the Website account's bill. With sharing off, the unused half goes to waste.

**Business lens:**

- **Sharing lowers the total bill.** AWS warns that turning sharing off can raise your monthly bill.
- **Sharing complicates chargeback.** If Finance paid for the RI but Website got part of the savings, who gets credit? Companies need a rule for this.
- **Sometimes sharing is turned off on purpose.** A department that paid for its own commitment may want to keep all the savings.

> **Think about it:**
> You're the finance manager. Marketing bought RIs and wants to keep all the savings. IT wants sharing on so the whole company saves. Which would you choose, and why?

---

## Guided notes

Fill in the blanks.

1. Regional and zonal RIs cost the (1) ________ price.
2. Only a (2) ________ RI reserves server space in a specific Availability Zone.
3. Instance size flexibility works only for (3) ________ RIs on Linux with default tenancy.
4. A medium instance has a normalization factor of (4) ________, so one medium RI can cover two small instances.
5. In an organization, an RI discount applies first to the account that (5) ________ it.
6. Only the (6) ________ account can turn RI discount sharing on or off.

> **Exam tip:**
> Regional = flexible (any AZ, any size in the family). Zonal = reserved capacity in one AZ. In Organizations, RI and Savings Plans discounts can be shared across accounts, and the management account controls sharing.

---

## Check yourself

1. The IT team moves a server from one Availability Zone to another in the same Region. Which RI scope keeps the discount working?
2. A bank needs guaranteed server space for its payment system during the holidays. Which RI scope fits?
3. A t2.xlarge RI (8 slices) is in place. How many t2.medium instances (2 slices each) can it fully cover?
4. The Finance account's RI is only half used. What has to be true for the Website account to get the other half?

---

## Try it in the AWS Pricing Calculator

1. Open your EC2 estimate in the [AWS Pricing Calculator](https://calculator.aws/#/).
2. Scroll to **Payment options** and look for the Reserved Instances choices.
3. Compare a 1-year and a 3-year term. How much more does the longer commitment save each month?

---

## Answer key

<details>
<summary>Show answers</summary>

**Think about it (Part 2):** Yes. Four t2.small instances × 1 slice = 4 slices, which matches the t2.large RI's 4 slices, as long as the RI is regional, Linux, default tenancy, and in the same Region.

**Guided notes:** (1) same (2) zonal (3) regional (4) 2 (5) bought (owns) (6) management

**Check yourself:**

1. Regional
2. Zonal
3. Four (8 ÷ 2 = 4)
4. Both the Finance account and the Website account must have discount sharing turned on, and both must be in the same organization.

</details>

---

## Sources

- [Regional and zonal Reserved Instances (scope)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/reserved-instances-scope.html)
- [How Reserved Instance discounts are applied](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/apply_ri.html)
- [Turning off Reserved Instance and Savings Plans discount sharing](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/ri-turn-off.html)
