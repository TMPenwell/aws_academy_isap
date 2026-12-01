# Module 1 Guided Notes: Cloud Concepts Overview

Lyft Case Study: <https://aws.amazon.com/solutions/case-studies/lyft/>

## How to Use These Notes

Fill in each numbered blank as you work through AWS Academy Module 1. These notes follow the same order as the module, so you can keep them open beside it. You don't need a tech background. Every new term is explained in plain language.

You'll see four kinds of prompts. They're based on Keller's ARCS model of motivation:

| Prompt | What it does for you |
| --- | --- |
| **Attention** | A question or story that opens each topic |
| **Relevance** | Why the topic matters in a business career |
| **Confidence** | A quick self-check so you know you've got it |
| **Satisfaction** | A recap of what you can now explain |

### Learning Objectives

By the end of Module 1, you should be able to:

1. Define the different types of cloud computing models
2. Describe six advantages of cloud computing
3. Recognize the main AWS service categories and core services
4. Review the AWS Cloud Adoption Framework (CAF)

**Relevance:** You don't need to build cloud systems to work with them. Accountants budget for them. Marketers depend on them. Managers approve them. This module gives you the vocabulary to take part in those conversations.

## Section 1: What Is Cloud Computing?

**Attention:** Think about the last time you streamed a show, saved a file to Google Drive or called a Lyft. Where do you think that data actually lives?

My guess: __________________________________________

### Cloud Computing Defined

- Cloud computing is the (1) __________ delivery of compute power, databases, storage, applications and other IT resources
- It is delivered over the (2) __________
- It uses (3) __________ pricing
- The resources run on servers in large (4) __________ in different locations around the world

### Infrastructure as Software

- Cloud computing lets you stop thinking of infrastructure as (5) __________ and start using it as (6) __________ instead

### Traditional vs. Cloud Computing Model

| | Traditional model | Cloud model |
| --- | --- | --- |
| What it requires | Space, staff, physical security, planning and (7) __________ expenditure | Flexibility: changes are faster, easier and cheaper than with hardware |
| Getting new equipment | A long hardware (8) __________ cycle | Available in minutes |
| Planning capacity | Buy enough to handle your guessed (9) __________ peak | (10) __________ scaling: resources grow and shrink with demand |
| Routine IT work | Your staff does it all | Eliminates undifferentiated (11) __________ tasks |

**Plain language:** *Undifferentiated heavy lifting* is work every company has to do, like installing and maintaining servers, that doesn't make the company stand out to its customers.

**Example:** Buying servers the traditional way can mean a budget request, vendor quotes, approval, shipping and installation. That often takes weeks or months before anyone can use the equipment.

**Stop and Think:** What does it mean to "guess maximum peaks"? Picture a ticket website on the morning concert tickets go on sale. If the company buys enough servers for that one morning, what happens to those servers the rest of the year?

My answer: __________________________________________

### Cloud Service Models

There are three main service models. Each covers a different part of the cloud computing stack and gives you a different level of (12) __________ over IT resources.

| Model | Stands for | What it gives you | Restaurant analogy | Example |
| --- | --- | --- | --- | --- |
| IaaS | Infrastructure as a Service | The basic building blocks. It offers the most flexibility and (13) __________ control and is most like traditional IT. | Renting an empty kitchen: you bring the cooks and recipes | Amazon EC2 |
| PaaS | (14) __________ as a Service | The provider manages the hardware and operating system. You focus on deploying and managing your (15) __________ | Renting a stocked kitchen: you just cook | AWS Elastic Beanstalk |
| SaaS | (16) __________ as a Service | A finished product the provider runs and manages. You only focus on how to (17) __________ the software. | Ordering takeout | Gmail, Salesforce |

**Good to know:** There are other models too. You'll hear many tools described as "something as a service."

**Relevance:** The model a company chooses decides how many IT staff it needs and who is responsible when something breaks. That makes it a budgeting decision as well as a technical one.

### Cloud Deployment Models

| Model | Where it runs | Key points |
| --- | --- | --- |
| Cloud | All parts of the app run in the (18) __________ | Apps are built in the cloud or migrated there to get its benefits |
| Hybrid | Connects cloud resources with existing (19) __________ resources | Lets a company grow into the cloud while keeping its internal systems connected |
| On-premises | In the company's own data center. Also called a (20) __________ cloud. | Lacks many cloud benefits, but some companies prefer it for (21) __________ resources |

**Confidence Check:** A bank keeps customer records in its own data center but runs its marketing website on AWS. Which deployment model is that?

My answer: __________________________________________

### How AWS Compares to Traditional IT

You don't need to memorize these acronyms yet. The point: almost everything in a traditional IT department has a cloud equivalent.

| Area | Traditional IT | AWS |
| --- | --- | --- |
| Security | Firewalls, access control lists (ACLs), administrators | Security groups, network ACLs, (22) __________ (Identity and Access Management) |
| Networking | Router, network pipeline, switch | Elastic Load Balancing, Amazon VPC (Virtual Private Cloud) |
| Compute | On-premises servers | Amazon Machine Images (AMIs) launched as Amazon (23) __________ instances |
| Storage and databases | DAS, SAN, NAS, relational databases | Amazon EBS, Amazon EFS, Amazon S3, Amazon RDS |

### Section 1 Recap

**Satisfaction:** Check off each statement you can now explain in your own words.

- [ ] Cloud computing is on-demand delivery of IT resources over the internet with pay-as-you-go pricing
- [ ] The cloud lets a company treat infrastructure as software instead of hardware
- [ ] The three service models are IaaS, PaaS and SaaS
- [ ] The three deployment models are cloud, hybrid and on-premises
- [ ] Almost anything done with traditional IT can be done with an AWS service

## Section 2: Six Advantages of Cloud Computing

**Attention:** You're launching a startup. Would you rather spend hundreds of thousands of dollars on servers before your first customer signs up, or pay a small monthly bill that grows as your business grows?

My choice and why: __________________________________________

### Advantage 1: Trade (24) __________ for Variable Expense

- **Capital expense (capex):** funds a company uses to acquire, upgrade and maintain (25) __________ assets
- **Variable expense:** an expense that can be changed or avoided. You only pay for what you (26) __________

**Relevance:** This is a finance decision, not just a tech decision. A server purchase is a large upfront cost that is depreciated over several years. A cloud bill is an operating expense that rises and falls with use, which frees up cash for other investments.

### Advantage 2: Benefit from Massive (27) __________

- AWS combines the usage of all its customers, so it gets much larger economies of scale
- AWS passes the savings on, so customers get lower (28) __________ costs than they could get on their own

**Stop and Think:** How is AWS like Costco or Sam's Club?

My answer: __________________________________________

### Advantage 3: Stop Guessing (29) __________

- Scale up or down on demand instead of overestimating or underestimating how many servers you need

**Relevance:** Guess too high and you pay for servers that sit idle. Guess too low and your website crashes on your busiest day, and you lose sales. Think back to the ticket website from Section 1.

### Advantage 4: Increase Speed and (30) __________

- New IT resources are available with a click in the console or a line of code
- The time it takes to get resources to developers drops from (31) __________ to minutes
- Because experimenting is cheaper and faster, the whole organization can move faster

**Stop and Think:** Have you used a tool you could start experimenting with right away, like Google Colab or Neon? What did you need to do to get set up? How is that different from installing software on your own computer?

My answer: __________________________________________

### Advantage 5: Stop Spending Money on Running and Maintaining (32) __________

- Focus on projects that (33) __________ your business instead of on infrastructure
- Spend time on customers, not on the heavy lifting of racking, stacking and powering servers

**Watch:** Your instructor will show a short video about Lyft. What did Lyft get to focus on because it didn't have to run its own data centers?

My answer: __________________________________________

### Advantage 6: Go (34) __________ in Minutes

- Deploy your app in multiple AWS (35) __________ around the world with a few clicks or lines of code
- Give customers lower (36) __________ and a better experience at minimal cost

**Plain language:** *Latency* is the delay between a user's action and the response. Lower latency means the app feels faster.

**Stop and Think:** In the Lyft example, who are the customers that benefit from lower latency? Hint: there's more than one group.

My answer: __________________________________________

### Confidence Check: Name That Advantage

| Scenario | Which advantage? |
| --- | --- |
| A. An online retailer adds servers only for Black Friday weekend | |
| B. A startup skips a large server purchase and pays monthly instead | |
| C. A marketing team tests a new app idea in one afternoon | |
| D. A company launches its app in Europe without building a data center there | |
| E. A hospital's IT team stops replacing failed hard drives and works on a patient portal instead | |

### Section 2 Recap

**Satisfaction:** Check off each advantage you can explain with a business example.

- [ ] Trade capital expense for variable expense
- [ ] Benefit from massive economies of scale
- [ ] Stop guessing capacity
- [ ] Increase speed and agility
- [ ] Stop spending money on running and maintaining data centers
- [ ] Go global in minutes

## Section 3: Introduction to AWS

**Attention:** When you check the weather on your phone, the app doesn't predict the forecast itself. It asks another computer for the answer. How do you think two pieces of software "talk" to each other?

My guess: __________________________________________

### What Are Web Services?

- A **web service** is software that makes itself available over the (37) __________
- It uses a standardized format, such as XML or (38) __________ , to send requests and responses
- Those requests and responses happen through an (39) __________ (application programming interface)

**Plain language:** An API works like a waiter. You order from a set menu, the kitchen does the work, and the waiter brings back what you asked for. You never need to see inside the kitchen.

### What Is AWS?

- AWS is a secure (40) __________ platform that offers a broad set of global cloud-based products
- It gives on-demand access to compute, storage, network, database and other IT resources and management tools
- You pay only for the individual services you need, for as long as you (41) __________ them
- AWS services work together like (42) __________

**Good to know:** Building an app from small, independent pieces is the idea behind *microservices*. You'll hear that term again later.

### Categories of AWS Services

AWS groups its services into categories. You don't need to memorize them.

| | | |
| --- | --- | --- |
| Analytics | Developer Tools | Mobile |
| Application Integration | End User Computing | Networking and Content Delivery |
| AR and VR | Game Tech | Robotics |
| Blockchain | Internet of Things | Satellite |
| Business Applications | Machine Learning | Security, Identity, and Compliance |
| Compute | Management and Governance | Storage |
| Cost Management | Media Services | |
| Customer Engagement | Migration and Transfer | |
| Database | | |

**Relevance:** Circle two categories that connect to your major or the job you want. Explain why.

My answer: __________________________________________

### Simple Solution Example

The cloud is hard to picture because you can't see or touch it. Sketch the example your instructor draws here.

My sketch:

### Choosing a Service

- The service you pick depends on your (43) __________ goals and your technical requirements

### Ways to Interact with AWS

| Tool | What it is | Who usually uses it |
| --- | --- | --- |
| AWS Management (44) __________ | A website where you point and click | Beginners and quick tasks |
| AWS (45) __________ (Command Line Interface) | A tool where you type text commands | IT staff who repeat or automate tasks |
| AWS (46) __________ (Software Development Kits) | Code libraries for programming languages | Developers building apps |

### Section 3 Recap

**Satisfaction:** Check off each statement you can now explain.

- [ ] AWS is a secure cloud platform with a broad set of global cloud-based services
- [ ] AWS has many service categories, and each category has many services to choose from
- [ ] You choose a service based on business goals and technical requirements
- [ ] There are three ways to interact with AWS: the console, the CLI and the SDKs

**Stop and Think:** Nearly everything AWS offers is described as "something as a service." Why do you think that is?

My answer: __________________________________________

## Section 4: Moving to the AWS Cloud with the Cloud Adoption Framework

**Attention:** A company decides to move to the cloud. Is that only the IT department's job? List three other departments or roles you think should be involved.

My list: __________________________________________

### What Is the AWS Cloud Adoption Framework (AWS CAF)?

- It gives guidance and best practices to help an organization plan its approach to cloud computing across the whole company and throughout the IT (47) __________
- It helps companies speed up successful cloud (48) __________
- It is organized into six (49) __________
- Each perspective has a set of (50) __________

### Six Core Perspectives

The six perspectives fall into two groups.

| Business capabilities | Technical capabilities |
| --- | --- |
| Business | Platform |
| (51) __________ | Security |
| Governance | (52) __________ |

**Analogy:** A family doctor isn't a heart surgeon or a brain surgeon, but they know the basics of every body system. In the same way, you don't need to be an expert in all six perspectives, but you should be familiar with each one.

### The Six Perspectives at a Glance

| Perspective | Key stakeholders | What it focuses on | Capabilities |
| --- | --- | --- | --- |
| **Business** | Business managers, finance managers, budget owners, strategy stakeholders | Build a strong business (53) __________ for cloud adoption. Make sure business strategy and goals align with IT strategy and goals. | IT finance, IT strategy, benefits realization, business risk management |
| **People** | Human resources, staffing, people managers | Evaluate roles and new skill needs, and identify (54) __________ . Use that to prioritize training, staffing and changes that build an (55) __________ organization. | Resource, incentive, career, training and organizational change management |
| **Governance** | CIO, program managers, enterprise architects, business analysts, portfolio managers | Maximize the business (56) __________ of IT investment and minimize business risks | Portfolio management, program and project management, business performance measurement, license management |
| **Platform** | CTO, IT managers, solutions architects | Describe the design of the future cloud environment in detail. Set principles for building new solutions and (57) __________ on-premises workloads to the cloud. | Compute, network, storage and database provisioning; systems and solution architecture; application development |
| **Security** | CISO, IT security managers, IT security analysts | Make sure the organization meets its security objectives. Focus on visibility, auditability, control and agility. | Identity and access management (IAM), detective control, infrastructure security, data protection, (58) __________ response |
| **Operations** | IT operations managers, IT support managers | Define how business runs day to day, quarter to quarter and year to year. Identify process changes and (59) __________ needed for cloud adoption. | Service monitoring, application performance monitoring, resource inventory management, release and change management, reporting and analytics, business continuity and disaster recovery, IT service catalog |

**Plain language:** An *agile organization* can adapt quickly when conditions change.

**Relevance:** The Business perspective is where many business majors will sit, but finance, HR and management roles show up in several perspectives. Which perspective matches the job you want after graduation? Why?

My answer: __________________________________________

### Confidence Check: Which Perspective?

| Scenario | Perspective |
| --- | --- |
| A. The CFO asks whether moving to the cloud will save money over five years | |
| B. HR needs to plan training so employees can use new cloud tools | |
| C. A team must make sure customer credit card data is protected | |
| D. Leadership wants to track whether the cloud project delivers value and stays within license limits | |
| E. The IT support team plans how to keep systems running if a region goes down | |

### Section 4 Recap

**Satisfaction:** Check off each statement you can now explain.

- [ ] For most organizations, cloud adoption is not instant. It takes a deliberate strategy and alignment across the whole company.
- [ ] AWS CAF helps organizations make efficient, effective plans for their cloud adoption journey
- [ ] AWS CAF organizes its guidance into six areas of focus called perspectives
- [ ] Each perspective has a set of business or technical capabilities owned by key stakeholders

## Module 1 Wrap-Up

**Satisfaction:** Look back at the learning objectives. Check off each one you can now do.

- [ ] Define the different types of cloud computing models
- [ ] Describe six advantages of cloud computing
- [ ] Recognize the main AWS service categories and core services
- [ ] Review the AWS Cloud Adoption Framework

### Reflection

One thing that surprised me: __________________________________________

One question I still have: __________________________________________

How cloud computing could affect my future career: __________________________________________

### Vocabulary

| Term | Plain-language meaning |
| --- | --- |
| Cloud computing | On-demand IT resources delivered over the internet with pay-as-you-go pricing |
| IaaS (Infrastructure as a Service) | Rent the basic building blocks (servers, storage, networking) and manage the rest yourself |
| PaaS (Platform as a Service) | The provider manages hardware and operating systems; you manage your apps |
| SaaS (Software as a Service) | A finished app the provider runs; you just use it |
| Cloud deployment | Every part of an app runs in the cloud |
| Hybrid deployment | Cloud resources connected to a company's existing on-premises systems |
| On-premises (private cloud) | Resources run in the company's own data center |
| Elastic scaling | Resources automatically grow or shrink with demand |
| Undifferentiated heavy lifting | Necessary IT work that doesn't set a company apart from competitors |
| Capital expense (capex) | Money spent to buy, upgrade or maintain physical assets |
| Variable expense | A cost that changes with use and can be avoided |
| Economies of scale | Lower cost per unit that comes from operating at large volume |
| Latency | The delay between a user's action and the response |
| AWS Region | A geographic area where AWS has data centers |
| Amazon EC2 instance | A virtual server you rent in the AWS Cloud |
| AMI (Amazon Machine Image) | A template used to launch an EC2 instance |
| Web service | Software that makes itself available over the internet |
| XML and JSON | Standard formats for sending data between software |
| API (application programming interface) | A set of rules that lets one piece of software request work from another |
| Microservices | Building an app from small, independent pieces |
| AWS CAF | AWS guidance for planning cloud adoption across a whole organization |
| Agile organization | An organization that adapts quickly when conditions change |

## Instructor Answer Key

Remove this section before giving the notes to students.

**Section 1:** (1) on-demand · (2) internet · (3) pay-as-you-go · (4) data centers · (5) hardware · (6) software · (7) capital · (8) procurement · (9) maximum · (10) Elastic · (11) heavy-lifting · (12) control · (13) management · (14) Platform · (15) applications · (16) Software · (17) use · (18) cloud · (19) on-premises · (20) private · (21) dedicated · (22) IAM · (23) EC2

**Section 2:** (24) Capital Expense · (25) physical · (26) use · (27) Economies of Scale · (28) variable · (29) Capacity · (30) Agility · (31) weeks · (32) Data Centers · (33) differentiate · (34) Global · (35) Regions · (36) latency

**Section 3:** (37) internet · (38) JSON · (39) API · (40) cloud · (41) use · (42) building blocks · (43) business · (44) Console · (45) CLI · (46) SDKs

**Section 4:** (47) lifecycle · (48) adoption · (49) perspectives · (50) capabilities · (51) People · (52) Operations · (53) case · (54) gaps · (55) agile · (56) value · (57) migrating · (58) incident · (59) training

**Confidence checks**

- Section 1 (bank): Hybrid
- Section 2: A. Stop guessing capacity · B. Trade capital expense for variable expense · C. Increase speed and agility · D. Go global in minutes · E. Stop spending money on running and maintaining data centers
- Section 4: A. Business · B. People · C. Security · D. Governance · E. Operations

**Discussion prompts (sample answers)**

- Ticket website: the extra servers sit idle most of the year, and the company keeps paying for them
- Costco: AWS buys at huge volume across all its customers and passes the lower cost along, like a warehouse club
- Lyft customers: both riders and drivers benefit from a faster app
