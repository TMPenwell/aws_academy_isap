# Module 2 Guided Notes: Billing, Pricing, and Support

Nov 23, 2026 · @Tasha

## How to use this guide

Fill in the numbered blanks as you work through Module 2. Check your answers by number in the instructor key, then use the prompts to discuss, apply, and build flashcards. This guide maps to **Exam Domain 4: Billing, Pricing, and Support (12% of the AWS Certified Cloud Practitioner exam)**.

Each section follows Keller's ARCS model:

| Label | ARCS element | What you do |
| --- | --- | --- |
| **\[A\] Hook** | Attention | Start with a question or real-world scenario |
| **\[R\] Why it matters** | Relevance | Connect the concept to business decisions |
| **\[C\] Check yourself** | Confidence | Fill blanks, answer quick-check questions |
| **\[S\] Apply it** | Satisfaction | Use the concept in a scenario or activity |

**Legend**

- **Exam tip** = something the certification exam tests directly
- **Updated** = current AWS information that differs from the original module slides

**Targeted support labels**

- **Bridge** = a plain-language comparison for anyone new to tech. Read it before the notes.
- **Missed it? Try this** = a short practice task for each Check yourself question you got wrong or skipped
- **Go further** = a stretch task for when you feel confident

**Before you start:** rate yourself on each section in **My improvement plan** at the end of this guide. Use 1 = new to me, 2 = I've heard of it, 3 = I could explain it.

## Section 1: Fundamentals of Pricing

**\[A\] Hook:** Your phone plan charges for minutes and data. Storage is separate: you pay for it when you buy the phone, or monthly for a cloud plan like iCloud or Google One. AWS puts all three kinds of cost on one bill. Which would surprise you most?

**Bridge:** Think of AWS as a utility company. **Compute** is the thinking work, like paying a temp worker by the hour. **Storage** is a filing cabinet you rent by the drawer (per GB). **Data transfer** is a shipping fee: receiving packages is free, sending them out costs money.

### The three cost drivers

| Cost driver | How it's usually charged | Notes |
| --- | --- | --- |
| &#32;(1) \_\_\_\_\_\_\_\_ | Per hour or per (2) \_\_\_\_\_\_\_\_ | Varies by instance (3) \_\_\_\_\_\_\_\_ |
| &#32;(4) \_\_\_\_\_\_\_\_ | Per (5) \_\_\_\_\_\_\_\_ |  |
| &#32;(6) \_\_\_\_\_\_\_\_ | Per GB | **Inbound** is usually (7) \_\_\_\_\_\_\_\_; **outbound** is aggregated and (8) \_\_\_\_\_\_\_\_ |

**Exam tip:** Data transfer *within* a Region isn't always free. Traffic between Availability Zones is charged. Know in-Region vs cross-Region transfer.

### Three ways to pay for AWS

1. **Pay for what you (9) \_\_\_\_\_\_\_\_**
   - No large upfront (10) \_\_\_\_\_\_\_\_ (capital expense)
   - No need to buy servers, software licenses, or lease facilities
   - All services are available (11) \_\_\_\_\_\_\_\_ with no long-term contracts
   - **Talking point 1:** Read the [Lyft case study](https://aws.amazon.com/solutions/case-studies/lyft). Lyft gets up to eight times more riders at its busiest times, like Saturday night, than at quiet times. How does paying only for what you use help a company whose demand swings that much? What would Lyft have to buy if it ran its own data center instead?
2. **Pay less when you (12) \_\_\_\_\_\_\_\_**
   - Reserved Instances (RIs) save up to (13) \_\_\_\_\_\_\_\_% vs On-Demand (**Updated:** AWS changed its advertised maximum RI discount from 75% to 72%. Note: The module slides still show the older 75% figure. Source: [Amazon EC2 Reserved Instances pricing](https://aws.amazon.com/ec2/pricing/reserved-instances/pricing/))
   - Savings Plans offer similar discounts with more flexibility. AWS now recommends Savings Plans over RIs.
3. **Pay less by using (14) \_\_\_\_\_\_\_\_**
   - Volume-based discounts and (15) \_\_\_\_\_\_\_\_ pricing (S3, EBS, EFS)
   - The more you use, the (16) \_\_\_\_\_\_\_\_ you pay per GB

**Good to know (not a way to pay): AWS lowers prices as it (17) \_\_\_\_\_\_\_\_**

- AWS passes on savings from economies of (18) \_\_\_\_\_\_\_\_
- **Talking point 2:** The "Costco effect." How does a giant retailer keep prices low?
- **Clarification:** When AWS cuts a price, your On-Demand usage gets the lower price automatically. New instance generations usually give better performance for the money, but they are not always cheaper per hour. AWS does not move your EC2 instances to a new generation for you; you decide when to switch.

### Reserved Instance payment options

| Option | Upfront payment | Discount |
| --- | --- | --- |
| AURI: All Upfront | (19) \_\_\_\_\_\_\_\_ | (20) \_\_\_\_\_\_\_\_ |
| PURI: Partial Upfront | Some | Medium |
| NURI: No Upfront | (21) \_\_\_\_\_\_\_\_ | (22) \_\_\_\_\_\_\_\_ |

**\[R\] Why it matters:** Choosing a Reserved Instance (RI) option is a **cash-flow decision**. A company with cash on hand saves more by paying upfront; a company protecting cash pays more over time.

### Other pricing facts

- **Custom pricing:** for (23) \_\_\_\_\_\_\_\_-volume projects with unique requirements
- **AWS Free Tier:** for (24) \_\_\_\_\_\_\_\_ customers, on certain services
- **Services with no charge:** Amazon VPC, AWS IAM, Elastic Beanstalk, AWS CloudFormation, automatic scaling, and (25) \_\_\_\_\_\_\_\_ billing (**Updated:** remove OpsWorks, which has reached end of life)
- **Watch out:** a free service can launch resources that **do** cost money. Think of Uber: the app is free, but every ride it books costs money. In the same way, Elastic Beanstalk is free, but the EC2 instances it creates are not.

### Consolidated billing

- One (26) \_\_\_\_\_\_\_\_ for multiple accounts
- Combined usage can unlock volume (27) \_\_\_\_\_\_\_\_ discounts
- You can still track each (28) \_\_\_\_\_\_\_\_'s charges

**\[C\] Check yourself**

1. Which data transfer direction is usually free?
2. Which RI option gives the largest discount?
3. Name one free service and one cost it could still create.

**Missed it? Try this**

| Question | Review | Targeted practice |
| --- | --- | --- |
| 1. Free transfer direction | The three cost drivers table | A video site uploads 100 GB of videos and streams 5,000 GB to viewers. Which amount shows up on the bill? |
| 2. Largest RI discount | Reserved Instance payment options table | Rank AURI, PURI, and NURI twice: by cash paid upfront, then by discount. What pattern do you see? |
| 3. Free service, real cost | The Watch out bullet | Finish the sentence: "CloudFormation is free, but the (29) \_\_\_\_\_\_\_\_ it builds are not." |

**Go further:** A company plans a 3-year commitment but expects to switch to a different instance type next year. Compare an All Upfront RI with a Savings Plan. Which fits, and why? Use the decision tree and documentation below.

*Diagram: If the instance type might change, a Compute Savings Plan fits best (Choosing a pricing commitment · 2 questions, 3 outcomes)*

Start at the top. Each "no" or "yes" narrows the choice, and payment is picked last.

**Documentation to help:**

- [Savings Plans types](https://docs.aws.amazon.com/savingsplans/latest/userguide/plan-types.html): Compute vs EC2 Instance Savings Plans
- [Reserved Instance types](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/reserved-instances-types.html): Standard vs Convertible RIs
- [Amazon EC2 Reserved Instances pricing](https://aws.amazon.com/ec2/pricing/reserved-instances/pricing/)

**\[S\] Apply it:** A startup expects steady traffic for 3 years but has little cash. Which RI payment option fits, and why?

## Section 2: Total Cost of Ownership (TCO)

**\[A\] Hook:** Your company's server room has 40 servers. Besides the servers, what else are you paying for? List as many costs as you can in 60 seconds. Then watch [a technician’s tour inside an AWS data center](https://www.aboutamazon.com/news/aws/aws-data-center-inside) and add anything you missed. Watch for the security checkpoints, the cables, the power equipment, the cooling, and the staff.

**Bridge:** Buying a delivery truck is a **capital expense (capex)**: a big payment upfront. Paying for rides only when you need them is an **operating expense (opex)**. Total Cost of Ownership (**TCO)** totals everything the truck really costs over time: fuel, insurance, repairs, the garage, and the driver.

### On-premises vs cloud

|  | On-premises | Cloud |
| --- | --- | --- |
| Who owns the hardware? | (30) \_\_\_\_\_\_\_\_ | The service (31) \_\_\_\_\_\_\_\_ |
| Cost type | Mostly fixed costs and (32) \_\_\_\_\_\_\_\_ | Pay for what is (33) \_\_\_\_\_\_\_\_ |
| Scaling up | Expensive and (34) \_\_\_\_\_\_\_\_ | Provisioned when needed |
| Scaling down | Does **not** reduce (35) \_\_\_\_\_\_\_\_ costs | Decommissioned when no longer used |

**Talking point 3:** A company that runs its own data center has to buy everything upfront. These big purchases are capital expenses (capex). Which purchases directly run the company's systems (direct costs)? Which ones support the building and keep it safe (indirect costs)?

Sort these purchases into the table: computers that run the company's apps and website, equipment that stores company data, the building or room that holds it all, backup power for outages, equipment that connects everything to the internet, air conditioning to keep equipment from overheating, fire protection, and cameras and locked doors.

| Direct costs (running the servers) | Indirect costs (supporting infrastructure) |
| --- | --- |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |

**Talking point 4:** In this context, who is the "customer"? Picture a local bank that moves its online banking app to AWS. Two groups could be called customers: the bank, which pays AWS, and the people who use the app to check their balances. Which one is AWS's customer? Who gets the bill, and who decides which services to buy? How might the move still affect the bank's own customers?

### What is TCO?

- A financial (36) \_\_\_\_\_\_\_\_ that identifies the **direct** and **indirect** costs of a system
- Used to:
  - Compare running a workload on-premises vs on (37) \_\_\_\_\_\_\_\_
  - Budget and build a business (38) \_\_\_\_\_\_\_\_ for moving to the cloud

### TCO cost categories

| Category | Includes |
| --- | --- |
| Server costs | Hardware, (39) \_\_\_\_\_\_\_\_, facilities |
| Storage costs | Hardware, administration, (40) \_\_\_\_\_\_\_\_ |
| Network costs | Hardware, administration, facilities |
| IT labor costs | Cost to (41) \_\_\_\_\_\_\_\_ the solution |

- **Direct costs:** tied to running a server, such as (42) \_\_\_\_\_\_\_\_, floor space, storage, and IT operations
- **Indirect costs:** supporting infrastructure, such as network and (43) \_\_\_\_\_\_\_\_ infrastructure

**\[S\] Apply it, sorting activity:** The local bank from talking point 4 still runs its own server room. Its monthly costs include: the electric bill for the computers, the cabinets that hold the computers, equipment that connects the computers to each other, extra storage for backup copies of customer data, air conditioning for the server room, security guards, and software subscriptions. Sort each cost into the table. Then mark with a star (\*) each cost that would shrink or disappear if the bank moved to AWS.

| Direct costs (running the computers) | Indirect costs (supporting the server room) |
| --- | --- |
|  |  |
|  |  |
|  |  |
|  |  |

**Notice:** most of these are monthly costs, not upfront purchases like the ones in talking point 3. Owning a data center means paying both.

**Talking point 5:** If the bank moves to AWS, does it still need its IT staff? Someone still has to set up the cloud services, watch the monthly AWS bill, protect customer data, and help employees when something breaks. Which jobs disappear, and which change? Which of these new tasks could a business major do?

### AWS Pricing Calculator

Use it to:

- Estimate (44) \_\_\_\_\_\_\_\_ costs
- Find opportunities to (45) \_\_\_\_\_\_\_\_ costs
- Model solutions (46) \_\_\_\_\_\_\_\_ building them
- Explore price points and the math behind an estimate
- Find instance types and contract terms that meet your needs
- Name estimates and create named (47) \_\_\_\_\_\_\_\_ of services

**\[S\] Apply it:** The local bank wants to know what its website would cost to run on AWS each month. Build the estimate yourself in the AWS Pricing Calculator. No AWS account is needed.

Follow the step-by-step guide with screenshots: [How to Create and Export AWS Cost Estimates](https://github.com/TMPenwell/aws_academy_isap/blob/main/step-by-step_exercises/How%20to%20Create%20and%20Export%20AWS%20Cost%20Estimates.md). The steps in brief:

**Part 1: Price the server (EC2)**

1. Go to <https://calculator.aws/#/> and click **Create estimate**.
2. Search for “ec2” in the **Find Service** field, then click **Configure** on the Amazon EC2 card.
3. Type "Bank website" in the **Description** field. Select **US East (Ohio) (us-east-2)** from the **Choose a Region** dropdown.
4. Keep **Linux**, **Constant usage**, and **1** instance. The calculator recommends the lowest-cost option, **t4g.nano**.
5. Scroll to **Payment options**. Leave the defaults: **Compute Savings Plans**, **3-year** term, **No upfront**.
6. Click **Show calculations** to see the math behind the estimate.
7. Click **Save and add service**.

**Part 2: Price the storage (S3)**

8. Search for “s3” in the **Find Service** field, then click **Configure** on the Amazon Simple Storage Service (S3) card.
9. Type "Bank backups" in the **Description** field.
10. Click **Save and view summary**.

**Part 3: Export the estimate**

11. Review the **Estimate summary**: upfront cost, monthly cost, and total 12-month cost. Record them in the table below.
12. Open the **Export** menu, select **PDF**, then confirm and download your estimate.

**What you just created an estimate for**

| Term | Plain-language meaning | Why the bank cares |
| --- | --- | --- |
| **Amazon EC2** (Elastic Compute Cloud) | Computers you rent from AWS by the hour or second, instead of buying servers | The bank pays only while the website runs and can add computers on busy days, such as when paychecks deposit |
| **Amazon S3** (Simple Storage Service) | Online storage for files, priced per GB stored | Backup copies of customer data are safe offsite, and the bank pays only for what it stores |
| **Region** | A geographic area where AWS has data centers, such as US East (Ohio) | Affects price, speed, and legal rules (see below) |
| **Estimate** | A forecast of monthly cost, not a bill | Lets the bank budget and build a business case before spending anything |

**Why the Region choice matters**

- **Price:** the same service can cost different amounts in different Regions. Try switching EC2 to another Region and compare.
- **Speed:** data travels faster to customers who are close by. An Ohio bank with Ohio customers picks a nearby Region.
- **Laws and rules:** some industries, like banking and healthcare, must keep customer data in certain places. The Region decides where the data physically lives.
- **Service availability:** not every AWS service is offered in every Region.

**Explore it:** Follow the step-by-step guide with screenshots: [How To View AWS Global Infrastructure Coverage Regions](https://github.com/TMPenwell/aws_academy_isap/blob/main/step-by-step_exercises/global_infrastructure.md). The steps in brief:

1. Go to <https://aws.amazon.com/about-aws/global-infrastructure/>.
2. Select **North America** from the region tabs.
3. Click the **AWS GovCloud (US-East)** map marker, or pick it from the **Geographic Regions** list. Note its Availability Zones and launch year.
4. Select **US East (Ohio)**, the Region you used in your estimate.
5. Select **Europe** and review the Regions there.
6. Return to **North America** and expand **Edge Locations**. Review the cities listed.

**Think about it:**

- The bank’s website runs in US East (Ohio). What risks would the bank face if all its systems ran in a single data center? Where else might it keep a backup copy?
- Why might a defense contractor choose GovCloud (US-East) over US East (Northern Virginia), even if it costs more?
- A clothing company sells mostly in Europe. Which Region would you look at first, and which of the reasons above drove your choice?

| Service | What it does for the bank | Monthly cost |
| --- | --- | --- |
| Amazon EC2 | Runs the website |  |
| Amazon S3 | Stores backup copies of data |  |
| **Total** |  |  |

**Discuss:**

- How does your monthly total compare with the server room costs from the sorting activity?
- In Show calculations, compare the On-Demand price with the Compute Savings Plans price. What is the percentage difference? What does the bank have to commit to in exchange for the lower price?
- Which costs from the sorting activity does this estimate leave out? (Think about staff time.)

### Hard vs soft benefits

| Hard benefits (easy to measure) | Soft benefits (hard to measure) |
| --- | --- |
| Reduced spending on compute, storage, networking, security | Reuse of services and apps to redefine solutions |
| Lower hardware and software (48) \_\_\_\_\_\_\_\_ | Increased developer (49) \_\_\_\_\_\_\_\_ |
| Lower operational, backup, and disaster recovery costs | Improved customer (50) \_\_\_\_\_\_\_\_ |
| Fewer operations personnel | Agile processes that respond to new opportunities |
|  | Increased (51) \_\_\_\_\_\_\_\_ reach |

- **Cloud TCO:** what you will spend on technology *after* adoption. Easy to calculate but gives a (52) \_\_\_\_\_\_\_\_ view of total financial impact.
- **Return on Investment (ROI):** the value generated, considering both spending and (53) \_\_\_\_\_\_\_\_. Starts with **hard** benefits.
- Soft savings can be (54) \_\_\_\_\_\_\_\_ valuable than hard savings.

**\[R\] Why it matters:** As a business major, you may build the business case for a cloud migration. A TCO-only case can undersell the cloud; include ROI and soft benefits.

**Talking point 6:** Read the [New York Times case study](https://aws.amazon.com/solutions/case-studies/nytimes-aurora/). The Times moved the system that runs its subscriptions to Amazon Aurora, a cloud database service. Name one hard benefit (easy to put a number on) and one soft benefit (harder to measure). Which soft benefit matters most to a subscriber, and would a TCO-only comparison have captured it? Bonus: search for Amazon Aurora in the [AWS Pricing Calculator](https://calculator.aws/#/) to see how it is priced.

**\[C\] Check yourself**

1. Name two direct and two indirect costs of an on-premises data center.
2. Why can a TCO-only comparison be misleading?
3. Classify "improved customer satisfaction" as a hard or soft benefit.

**Missed it? Try this**

| Question | Review | Targeted practice |
| --- | --- | --- |
| 1. Direct vs indirect costs | TCO cost categories table and the two bullets below it | Redo the sorting activity. Then explain one item to a classmate: why is it direct or indirect? |
| 2. Why TCO alone misleads | Cloud TCO and ROI bullets | A company moves its website to AWS. Write one hard benefit and one soft benefit. Which one would a TCO spreadsheet miss? |
| 3. Hard vs soft benefit | Hard vs soft benefits table | Classify five more: lower hardware costs, faster product launches, fewer operations staff, global reach, developer productivity. |

**Go further:** Write a 5-sentence business case for a local company moving its order system to AWS. Include one TCO number you would need to find, one hard benefit, and one soft benefit.

## Section 3: AWS Organizations

**\[A\] Hook:** A company has 30 AWS accounts: one per department, plus test accounts. How does finance get *one* bill, and how does IT stop interns from launching expensive servers?

**Bridge:** Picture a company org chart. The **root** is the top of the chart, **OUs** are departments, and **accounts** are teams. An **SCP** works like a company rule posted in a department, such as "no purchases over $1,000." It applies to every team under that department.

### What is AWS Organizations?

- A (55) \_\_\_\_\_\_\_\_ account management service
- Consolidates multiple AWS accounts into an (56) \_\_\_\_\_\_\_\_
- Includes consolidated (57) \_\_\_\_\_\_\_\_ and account management
- Helps meet budget, (58) \_\_\_\_\_\_\_\_, and compliance needs

**Main benefits**

1. Centrally managed (59) \_\_\_\_\_\_\_\_ policies across accounts
2. Controlled access to AWS (60) \_\_\_\_\_\_\_\_
3. Automated account (61) \_\_\_\_\_\_\_\_ and management
4. Consolidated (62) \_\_\_\_\_\_\_\_ across accounts

### Terminology

| Term | Definition |
| --- | --- |
| Organization (root) | The (63) \_\_\_\_\_\_\_\_ of the hierarchy |
| Organizational unit (OU) | A (64) \_\_\_\_\_\_\_\_ for accounts; can be nested inside other OUs |
| Account | The (65) \_\_\_\_\_\_\_\_ of the tree |
| Service control policy (SCP) | Allows or denies access to AWS (66) \_\_\_\_\_\_\_\_ for accounts in an OU |

- The hierarchy looks like an (67) \_\_\_\_\_\_\_\_ tree, with the root at the top
- A policy attached to a node flows (68) \_\_\_\_\_\_\_\_ to all branches and leaves below it
- An OU has only (69) \_\_\_\_\_\_\_\_ parent; each account belongs to only (70) \_\_\_\_\_\_\_\_ OU

**\[S\] Apply it:** The local bank now has five AWS accounts: **Finance**, **Marketing**, **Website** (the live site customers use), **Website testing**, and **Intern sandbox** (where interns practice). Group them into an organization tree, the way the bank’s org chart groups teams into departments.

1. Look at the example diagram on the AWS page [AWS Organizations terminology and concepts](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_getting-started_concepts.html). Notice how the root sits at the top, OUs group accounts, and policies attach to OUs or accounts. To see how OUs are created and nested, read [Managing organizational units (OUs)](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_ous.html).
2. Name the two top OUs. Hint: one for business departments, one for technology.
3. Place each account under an OU. Put the two practice accounts in the OU inside an OU.
4. The bank wants to stop anyone in the practice accounts from launching expensive servers, without limiting the live website. Mark where you would attach that SCP.

*Diagram: Fill in the bank's organization tree (Fill-in organization tree · root, 3 OUs, 5 accounts)*

**Check:** If you attached the SCP at the root instead, which accounts would it affect? Why is that a problem for the live website?

### Security with AWS Organizations

| Tool | Controls access for... |
| --- | --- |
| IAM policies | AWS services, users, (71) \_\_\_\_\_\_\_\_, and roles |
| SCPs | AWS services for individual accounts or groups of accounts in an (72) \_\_\_\_\_\_\_\_ |

- An SCP affects **all** IAM users, groups, and roles in an account, including the account (73) \_\_\_\_\_\_\_\_ user
- **Talking point 7:** Why should an SCP restrict even the root user?
- **Exam tip:** SCPs do **not** apply to the management (payer) account.

### Accessing AWS Organizations

- AWS Organizations (74) \_\_\_\_\_\_\_\_
- AWS (75) \_\_\_\_\_\_\_\_ (command line)
- AWS (76) \_\_\_\_\_\_\_\_ (software development kits)
- HTTPS Query (77) \_\_\_\_\_\_\_\_

**\[R\] Why it matters:** Organizations gives finance one consolidated bill with volume discounts, and gives IT guardrails. It's where governance and cost control meet.

**\[C\] Check yourself**

1. What is the difference between an IAM policy and an SCP?
2. If an SCP denies a service at an OU, which accounts are affected?
3. How does consolidated billing lower costs?

**Missed it? Try this**

| Question | Review | Targeted practice |
| --- | --- | --- |
| 1. IAM policy vs SCP | Security with AWS Organizations table | Finish the sentence: "IAM policies control what a (78) \_\_\_\_\_\_\_\_ can do. SCPs set the most an (79) \_\_\_\_\_\_\_\_ can do." |
| 2. Who an SCP affects | Terminology table and the tree bullets | Sketch a root with two OUs (Finance and Dev), each holding two accounts. Deny a service at Dev. Circle every affected account. |
| 3. Consolidated billing savings | Consolidated billing (Section 1) | Two accounts each store 30 TB in S3. Explain why storing 60 TB on one bill can cost less per GB. Hint: tiered pricing. |

**Go further:** Design an OU structure for a university's AWS use. Name the OUs, and write one SCP you would attach to student accounts.

## Section 4: AWS Billing and Cost Management

**\[A\] Hook:** Your manager asks, "Why did our AWS bill jump 40% last month, and what will next quarter cost?" Which tool do you open first?

**Bridge:** Think of your banking app. The monthly statement is **AWS Bills**. The spending-by-category chart is **Cost Explorer**. The low-balance text alert is **AWS Budgets**. The transaction history you download as a spreadsheet is the **Cost and Usage Report**.

### Overview

AWS Billing and Cost Management is the service you use to:

- (80) \_\_\_\_\_\_\_\_ your AWS bill
- Monitor (81) \_\_\_\_\_\_\_\_
- (82) \_\_\_\_\_\_\_\_ costs
- Forecast future costs and usage, filter and (83) \_\_\_\_\_\_\_\_ data, and set custom time periods

### AWS Billing Dashboard

- Shows month-to-(84) \_\_\_\_\_\_\_\_ AWS expenses
- Identifies which services drive most of your (85) \_\_\_\_\_\_\_\_
- **Spend Summary:** last month's spend, month-to-date estimate, and this month's (86) \_\_\_\_\_\_\_\_
- **Month-to-Date Spend by Service:** top services and their share of (87) \_\_\_\_\_\_\_\_

### The four tools

| Tool | Use it to... | Key facts |
| --- | --- | --- |
| **AWS Bills** | See last month's costs for each (88) \_\_\_\_\_\_\_\_ | Monthly bill plus a detailed breakdown |
| **AWS Cost Explorer** | Visualize and analyze costs and (89) \_\_\_\_\_\_\_\_ over time | Free. Past (90) \_\_\_\_\_\_\_\_ months; forecast up to (91) \_\_\_\_\_\_\_\_ months (**Updated:** 18, not 3). Forecasts show an 80% prediction interval. |
| **AWS Budgets** | Get (92) \_\_\_\_\_\_\_\_ when costs go over budget or are forecast to | Monthly, quarterly, or annual; custom dates; alerts by (93) \_\_\_\_\_\_\_\_ or Amazon SNS |
| **AWS Cost and Usage Report (CUR)** | Get the most (94) \_\_\_\_\_\_\_\_ cost and usage data | Hourly or daily line items; delivered to an Amazon (95) \_\_\_\_\_\_\_\_ bucket; updated at least once a day. **Updated:** now delivered as CUR 2.0 through Data Exports |

**Exam tip:** Cost Explorer = *look back and analyze*. Budgets = *set a limit and get alerted*. CUR = *the most detailed raw data*.

**Talking point 8:** Why would a company care which Availability Zone has the most traffic, or which linked account spends the most?

**Start here:** An **Availability Zone** is one of the separate data centers inside a Region. A **linked account** is one of the accounts on the bank’s single consolidated bill, like Finance or Intern sandbox from Section 3. Picture the bank’s AWS bill jumping 40% last month, as in the hook above. Discuss:

- Most of the website’s traffic runs through one Availability Zone. What happens to customers if that data center has an outage?
- The Marketing account spent the most last month. Who should pay for that spending, and who should explain it?
- The Intern sandbox account suddenly spent more than the live Website account. What question would you ask first?

**Talking point 9:** CUR files land in S3. How could an analyst pull them into Excel, Athena, or a dashboard?

**Start here:** The **Cost and Usage Report (CUR)** is a giant spreadsheet-style file that lists every AWS charge, line by line. AWS drops a fresh copy into **Amazon S3**, the online storage you priced in Section 2. The bank’s finance team wants to know where the 40% jump came from. Three ways an analyst could work with the file:

| Tool | How it works | Best for |
| --- | --- | --- |
| **Excel** | Download the file from S3 and open it | A quick look at a small amount of data |
| **Amazon Athena** | Ask questions of the file where it sits in S3, using SQL, without downloading it | Large files too big for Excel |
| **A dashboard tool** (such as Tableau or Power BI) | Connect to the data and build charts that update as new reports arrive | Monthly reports for managers |

Discuss:

- The CUR has millions of rows. Which tool would you pick, and why?
- Which tool would you use to show the bank’s managers spending by department every month?
- What question would you ask the data first to explain the 40% jump?

**\[R\] Why it matters:** These tools let business teams do **chargeback**: billing each department for its share of cloud spend.

**\[C\] Check yourself**

1. Which tool would you use to get an email when spending passes $500?
2. How far back can Cost Explorer show data? How far forward can it forecast?
3. Where is the Cost and Usage Report delivered?

**\[S\] Apply it:** Match each need to a tool: (a) explain last quarter's spike, (b) warn the team before overspending, (c) load line-item data into a BI tool, (d) review last month's invoice.

**Missed it? Try this**

| Question | Review | Targeted practice |
| --- | --- | --- |
| 1. Alert at $500 | The four tools table | Match each banking-app feature in the Bridge to its AWS tool without looking. Then check. |
| 2. Cost Explorer range | Cost Explorer row, Key facts | Make a flashcard: "Cost Explorer looks back \_\_\_ months and forecasts \_\_\_ months." Quiz yourself daily this week. |
| 3. Where CUR is delivered | CUR row and talking point 9 | In one sentence, explain why delivering CUR to S3 helps an analyst build a dashboard. |

**Go further:** Sketch a chargeback process. Which tool shows each department's spend, how would you label resources by department, and what would finance send each department monthly? (Labels connect to cost allocation tags in Beyond the module.)

**What’s a tag?** A tag is a label you stick on an AWS resource, made of a key and a value, like a price sticker that says *Department: Marketing*. Once a tag is turned on for billing, AWS can group costs by it. See [Using AWS cost allocation tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html).

**Section 4 chargeback frame:** use this table to sketch the bank’s chargeback process.

| Step | What happens | Tool or action |
| --- | --- | --- |
| 1. Label | Every resource gets a department label |  |
| 2. Turn on | The labels are switched on so they show up in billing |  |
| 3. Track | Finance sees each department’s spending |  |
| 4. Warn | Each department hears before it overspends |  |
| 5. Bill | Finance sends each department its share |  |

## Section 5: Technical Support

**Updated:** AWS replaced its support plans. The module slides list Basic, Developer, Business, and Enterprise. The current plans, and the ones the exam uses, are **Basic, Business Support+, Enterprise Support, and Unified Operations**. Developer, Business (classic), and Enterprise On-Ramp end January 1, 2027.

**\[A\] Hook:** Your online store goes down on Black Friday. How fast do you need a human expert, and how much would you pay for that speed?

**Bridge:** Support plans work like roadside assistance tiers. **Basic** is the owner's manual and a customer service line. Mid tiers send help fast when you break down. Top tiers give you a dedicated mechanic who checks your car before anything goes wrong.

### Key support resources

| Resource | What it does |
| --- | --- |
| **Technical Account Manager (TAM)** | Your designated primary (96) \_\_\_\_\_\_\_\_ of contact; gives proactive guidance and architecture reviews |
| **AWS Trusted Advisor** | Checks your account against best practices to cut costs and improve performance, security, and fault (97) \_\_\_\_\_\_\_\_ |
| **AWS Health Dashboard** | Personalized view of AWS service health and alerts when your resources are (98) \_\_\_\_\_\_\_\_ (**Updated:** formerly Personal Health Dashboard) |
| **Billing and account help** | Every plan, including Basic, gets 24/7 customer service for account and billing questions. Enterprise Support and Unified Operations add a **designated Senior Billing and Account Specialist**, the closest match to the old Concierge Support team. (**Updated:** “Concierge” was the name used with the old plans.) |

### The four support plans

| Plan | Best for | Starting price | Key features |
| --- | --- | --- | --- |
| **Basic** | Everyone (included) | Free | 24/7 customer service, documentation, forums, core Trusted Advisor checks, AWS Health Dashboard. **No technical support cases.** |
| **Business Support+** | (99) \_\_\_\_\_\_\_\_ workloads | $29/month | 24/7 AI-assisted troubleshooting; human experts on critical cases in under (100) \_\_\_\_\_\_\_\_ minutes |
| **Enterprise Support** | Business-critical workloads | $5,000/month | Designated (101) \_\_\_\_\_\_\_\_; under 15-minute critical response; Well-Architected reviews |
| **Unified Operations** | (102) \_\_\_\_\_\_\_\_-critical workloads | $50,000/month | Global designated team; 24/7 monitoring; (103) \_\_\_\_\_\_\_\_-minute critical response |

**How support pricing works:** the starting price is the least you pay each month. If you spend a lot on AWS, you pay a percentage of your AWS bill instead. You pay whichever is higher.

Example with Business Support+ (minimum $29, or 9% of your AWS bill):

| Monthly AWS bill | 9% of the bill | You pay |
| --- | --- | --- |
| $200 | $18 | **$29** (the minimum is higher) |
| $5,000 | $450 | **$450** (9% is higher) |

The percentage drops as spending grows, so very large customers pay a smaller share. See [AWS Support pricing](https://aws.amazon.com/premiumsupport/pricing/), or estimate a plan in the [AWS Pricing Calculator](https://calculator.aws/#/).

**Exam tip:** Each higher plan includes everything in the plan below it.

### Case severity and response times

| Severity | What it means | Business Support+ | Enterprise | Unified Operations |
| --- | --- | --- | --- | --- |
| General guidance | General question or feature request | < 24 hours | < 24 hours | < 24 hours |
| System impaired | Non-critical functions behaving abnormally | < (104) \_\_\_\_\_\_\_\_ hours | < 12 hours | < 12 hours |
| Production system impaired | Important functions impaired or degraded | < 4 hours | < (105) \_\_\_\_\_\_\_\_ hours | < 4 hours |
| Production system down | Business significantly impacted | < 1 hour | < 1 hour | < 1 hour |
| Business-critical system down | Business at risk; critical functions unavailable | < (106) \_\_\_\_\_\_\_\_ minutes | < 15 minutes | 5 minutes |

**\[R\] Why it matters:** Picking a support plan is a risk-versus-cost decision. What does one hour of downtime cost the business compared with the plan's monthly price?

**\[C\] Check yourself**

1. Which plan is the lowest that lets you open technical support cases?
2. Which plans include a designated TAM?
3. What is the critical response time for Enterprise Support?

**\[S\] Apply it:** Recommend a plan for each: (a) a student learning AWS, (b) a small business running its online store, (c) a bank running mission-critical payment systems.

**Missed it? Try this**

| Question | Review | Targeted practice |
| --- | --- | --- |
| 1. Lowest plan with technical cases | Basic row, Key features | In one sentence, state what Business Support+ adds that Basic does not. |
| 2. Plans with a designated TAM | The four support plans table | Find every plan whose features say "designated." List them and what each designates. |
| 3. Enterprise critical response | Case severity table | Cover the table and fill in the Business-critical row from memory. Check, then repeat until correct. |

**Go further:** An online store earns $12,000 per hour on Black Friday. Estimate the cost of a 4-hour outage. Compare it with one year of Business Support+ and one year of Enterprise Support at their starting prices. Which plan can the store justify?

Sources: [AWS Support plans](https://aws.amazon.com/premiumsupport/plans/) · [AWS Support response times](https://docs.aws.amazon.com/awssupport/latest/user/case-management.html) · [AWS Support plan announcement](https://aws.amazon.com/blogs/aws/new-and-enhanced-aws-support-plans-add-ai-capabilities-to-expert-guidance)

## Beyond the module: exam topics to add

The exam tests these Domain 4 topics, but Module 2 does not cover them. Each needs content.

| Exam task | Topic | Link to Guided Notes |
| --- | --- | --- |
| 4.1 | Compute purchase options: On-Demand, Spot Instances, Savings Plans, Dedicated Hosts, Dedicated Instances, Capacity Reservations | <https://github.com/TMPenwell/aws_academy_isap/blob/main/guided_notes/compute_purchase_options_guidednotes.md> |
| 4.1 | Reserved Instance flexibility and RI behavior in AWS Organizations | <https://github.com/TMPenwell/aws_academy_isap/blob/main/guided_notes/reserved_instances_guidednotes.md> |
| 4.1 | Storage options and tiers (for example, S3 storage classes) | <https://github.com/TMPenwell/aws_academy_isap/blob/main/guided_notes/storage_options_s3_guidednotes.md> |
| 4.2 | Cost allocation tags (AWS-generated vs user-defined) and their link to the Cost and Usage Report | <https://github.com/TMPenwell/aws_academy_isap/blob/main/guided_notes/cost_allocation_usage_reports.md> |
| 4.3 | AWS technical resources: whitepapers, re:Post, Knowledge Center, Prescriptive Guidance | <https://github.com/TMPenwell/aws_academy_isap/blob/main/guided_notes/AWS_technical_resources.md> |
| 4.3 | AWS Trust and Safety team (reporting abuse) | <https://github.com/TMPenwell/aws_academy_isap/blob/main/guided_notes/AWS_trust_safety_guidednotes.md> |
| 4.3 | AWS Partner Network, AWS Marketplace, ISVs, system integrators, partner benefits | <https://github.com/TMPenwell/aws_academy_isap/blob/main/guided_notes/AWSPartnerNetwork.guidednotes.md> |
| 4.3 | AWS Professional Services and solutions architects | <https://github.com/TMPenwell/aws_academy_isap/blob/main/guided_notes/AWS_Professional_Services_guidednotes.md> |
| 4.3 | AWS Health API | <https://github.com/TMPenwell/aws_academy_isap/blob/main/guided_notes/AWS_health_api_guidednotes.md> |

## My improvement plan

Rate each section before and after the module. For any section still at 1 or 2, do its **Missed it? Try this** tasks, then rate it again. Scale: 1 = new to me, 2 = I've heard of it, 3 = I could explain it.

| Section | Can I explain... | Before (1–3) | After (1–3) | Targeted practice I'll do | Done |
| --- | --- | --- | --- | --- | --- |
| 1. Fundamentals of Pricing | how AWS charges and the ways to pay less? |  |  |  |  |
| 2. Total Cost of Ownership | why TCO alone can mislead a business case? |  |  |  |  |
| 3. AWS Organizations | how an SCP flows through accounts? |  |  |  |  |
| 4. Billing and Cost Management | which tool to use for which money question? |  |  |  |  |
| 5. Technical Support | which plan fits which business? |  |  |  |  |

**All 3s?** Do every **Go further** task, then start the topics in Beyond the module.

## Vocabulary and build-your-own flashcards

Make your own flashcards. Writing the card yourself is active learning; it builds memory better than reading someone else's.

### How to build a strong flashcard

1. **Front:** the term, or a scenario question ("A team needs an email alert at $500 spend. Which tool?")
2. **Back:** a definition **in your own words**, in one sentence
3. **Add an example:** a business situation where the term applies
4. **Add a contrast:** how it differs from a similar term (Cost Explorer vs Budgets)
5. **Test yourself:** sort cards into "know it" and "still learning"; review "still learning" daily

### Terms to make cards for

| Term | My definition (own words) | Business example |
| --- | --- | --- |
| Capital expense (capex) vs operating expense (opex) |  |  |
| Total Cost of Ownership (TCO) |  |  |
| Return on Investment (ROI) |  |  |
| Hard benefit vs soft benefit |  |  |
| Reserved Instance (RI) |  |  |
| Savings Plan |  |  |
| Tiered pricing |  |  |
| Consolidated billing |  |  |
| AWS Organizations / root |  |  |
| Organizational unit (OU) |  |  |
| Service control policy (SCP) |  |  |
| Availability Zone (AZ) |  |  |
| Spend Summary |  |  |
| Month-to-Date Spend by Service |  |  |
| AWS Cost Explorer |  |  |
| AWS Budgets |  |  |
| AWS Cost and Usage Report (CUR) |  |  |
| Cost allocation tag |  |  |
| Technical Account Manager (TAM) |  |  |
| AWS Trusted Advisor |  |  |
| AWS Health Dashboard |  |  |

## Instructor key

Remove this section before sharing with students.

### Answers to blanks, by number

- **Section 1:** (1) compute (2) second (3) type (4) storage (5) GB (6) data transfer (7) free (8) charged (9) use (10) investment (11) on demand (12) reserve (13) 72 (14) more (15) tiered (16) less (17) grows (18) scale (19) all (20) largest (21) none (22) smallest (23) high (24) new (25) consolidated (26) bill (27) pricing (28) account (29) resources
- **Section 2:** (30) company (owner) (31) provider (32) capex (33) used (34) time-consuming (35) fixed (36) estimate (37) AWS (38) case (39) software (40) facilities (41) administer (42) power (43) storage (44) AWS (45) reduce (46) before (47) groups (48) capex (49) productivity (50) satisfaction (51) global (52) narrow (53) savings (54) more
- **Section 3:** (55) free (56) organization (57) billing (58) security (59) access (60) services (61) creation (62) billing (63) top (64) container (65) leaves (66) services (67) upside-down (68) down (69) one (70) one (71) groups (72) OU (73) root (74) console (75) CLI (76) SDKs (77) API (78) user (or group, role) (79) account
- **Section 4:** (80) pay (81) usage (82) budget (83) group (84) date (85) expenses (86) forecast (87) costs (88) service (89) usage (90) 13 (91) 18 (92) alerts (93) email (94) detailed (95) S3
- **Section 5:** (96) point (97) tolerance (98) impacted (99) production (100) 30 (101) TAM (102) mission (103) 5 (104) 12 (105) 4 (106) 30

### Talking point notes

| Talking point | Suggested answer |
| --- | --- |
| 1. Lyft case study | Lyft uses Auto Scaling to add servers during peaks and remove them when demand drops, so it pays for busy hours only when they happen. In its own data center, Lyft would have to buy enough servers for its Saturday-night peak, and most of them would sit idle the rest of the week. Bonus fact: in 2014 Lyft launched in 24 new cities in 24 hours, which on-demand capacity made possible. |
| 2. Costco effect | Huge scale lowers unit costs, and AWS passes some savings on as lower prices |
| 3. Capex: direct vs indirect | Direct: computers (servers), data storage equipment, the building or room. Indirect: backup power, internet connection equipment, air conditioning, fire protection, cameras and locked doors. Accept other sorts if students can justify them. |
| 4. Who is the "customer"? | The organization buying AWS services (the bank), not its end users. The bank pays the bill and chooses the services. Its own customers still feel the results: a faster, more reliable app is a soft benefit, which comes up later in this section. |
| 5. Do IT jobs disappear? | Mostly they shift. Hardware repair and server-room work shrink. Cloud setup, security, and cost management grow. Business majors fit cost tracking, budgeting, and analytics roles, such as reviewing the AWS bill and charging departments for their use. |
| 6. Soft-benefit case studies | Hard: projected database TCO 26% lower over 5 years; database operational work down 36%; migration took 18 weeks instead of a projected 18 months. Soft: maintenance now runs with zero downtime (the old system went offline at least 15 minutes twice a year), so subscribers can still sign up during maintenance; engineers keep using PostgreSQL, the company’s existing standard. TCO alone misses the uptime and subscriber-experience value. |
| 7. Why SCPs restrict the root user | SCPs cap the whole account, so no one in it can exceed the guardrail. They don't apply to the management account. |
| 8. Why AZ or linked-account metrics matter | They show which team or location is spending. That enables chargeback (billing Marketing for Marketing’s use) and spotting waste, such as servers left running in the Intern sandbox. Traffic piled into one Availability Zone is also a risk: if that data center fails, customers can’t reach the site. |
| 9. Getting CUR data into analysis tools | Download smaller files into Excel; query large files in place in S3 with Amazon Athena (SQL); or connect a dashboard tool for recurring reports. Millions of rows point to Athena. Monthly manager reports point to a dashboard. A good first question: which service or linked account grew the most compared with last month? |

### Section 2 sorting activity answers

- **Direct:** electric bill for the computers\*, computer cabinets\*, backup storage\*, software subscriptions
- **Indirect:** equipment connecting the computers\*, air conditioning\*, security guards\*
- **Starred (\*) costs** shrink or disappear because AWS owns and runs that equipment. Software subscriptions usually remain, though some move to AWS-managed services. Accept other sorts if students can justify them.

### Section 3 organization tree answers

- **OUs:** Business (Finance, Marketing) and Technology (Website), with a Testing OU inside Technology (Website testing, Intern sandbox). Accept other sensible names.
- **SCP:** attach it to the Testing OU. It flows down to both practice accounts and leaves the live Website account alone.
- **Check:** at the root, the SCP would affect every account, including Website, so the live site could lose the servers it needs.

### Section 4 chargeback frame answers (Go further)

1. **Label:** add a user-defined cost allocation tag to each resource, such as Department = Marketing.
2. **Turn on:** activate the tag in the Billing console’s cost allocation tags page. Only the management account can do this, and tags can take up to 24 hours to appear.
3. **Track:** AWS Cost Explorer, filtered or grouped by the Department tag (or by linked account).
4. **Warn:** AWS Budgets, one budget per department, with email alerts.
5. **Bill:** a monthly report of each department’s tagged costs, built from Cost Explorer or the Cost and Usage Report. Untagged costs need a rule, such as splitting them evenly.

### Targeted support answers and use

- **Using the ratings:** group students by sections rated 1 or 2. Assign the Bridge paragraphs as pre-reading for students new to tech.
- **Section 1:** the 5,000 GB streamed out is billed; uploads are free. AURI = most upfront, largest discount; NURI = none, smallest. Blank: resources (such as EC2 instances). Go further: a Compute Savings Plan, because its discount applies to any instance family. A Standard RI can't be exchanged; a Convertible RI can, at a smaller discount.
- **Section 2:** Hard: lower hardware costs, fewer operations staff. Soft: faster product launches, global reach, developer productivity. TCO misses soft benefits.
- **Section 3:** user (or group, role); account. Only the two Dev accounts are affected. Combined usage reaches cheaper pricing tiers sooner.
- **Section 4:** statement = Bills, chart = Cost Explorer, alert = Budgets, spreadsheet = CUR. 13 months back, 18 months forward. S3 lets analysts query CUR with Athena or load it into BI tools.
- **Section 5:** Business Support+ adds technical support cases. Enterprise Support (designated TAM); Unified Operations (designated team). Business-critical: under 15 minutes. Go further: outage = $48,000; Business Support+ ≈ $348/year at $29/month; Enterprise ≈ $60,000/year at $5,000/month.

### Sources

- [Amazon EC2 Reserved Instances pricing](https://aws.amazon.com/ec2/pricing/reserved-instances/pricing/)
- [AWS Cost Explorer documentation](https://docs.aws.amazon.com/console/billing/costexplorer)
- [AWS Support plans](https://aws.amazon.com/premiumsupport/plans/)
