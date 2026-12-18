# How to Create and Export AWS Cost Estimates

**[Made by Tasha Penwell with Scribe](https://scribehow.com/o/tRYqoVDKQseRHf1hnUYbNQ/viewer/How_to_Create_and_Export_AWS_Cost_Estimates__wwdXb5-oRy-vcw7BrP5IGA?referrer=html_export)**

Learn how to use the AWS Pricing Calculator to project monthly expenses for services like EC2 and S3. This guide walks you through configuring specific service parameters and exporting your final cost summary as a PDF.

---

### 1. Navigate to [https://calculator.aws/#/](https://calculator.aws/#/)

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/d194435f-d442-4938-b7a0-13287d1b4231/action-500b32669c6a416d85de8ab355e7385f_81bd9bab9533430d97330fa0079d9435_text_export.jpeg)

---

## EC2 Estimate

### 2. Click "Create estimate"

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/d194435f-d442-4938-b7a0-13287d1b4231/action-500b32669c6a416d85de8ab355e7385f_cb91a8c578174c41903c060983eae9b1_text_export.jpeg)

### 3. Search for "ec2" in the Find Service field

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/6744c195-484d-4025-bb4f-5e47ca61ca0a/action-97ff3045766644979c671a9665eb8771_cc639d90620c46e1b9182f635fdf8ffa_text_export.jpeg)

### 4. Click Configure on the Amazon EC2 card

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/49e5a822-43d5-4728-9ad3-1bd9a3af1187/action-d83d640985b7491fa5c1296e04dde19e_80633e5e7db4493f9d6ab5d548dbbca9_text_export.jpeg)

### 5. Type "Bank website" in the Description field

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/2295b409-b95c-473c-858a-a9ce9c9b2d15/action-845952cdedfa4a55a9512655961ab892_d51c819a79e84bf297ab04dd4816e5a1_text_export.jpeg)

### 6. Select US East (Ohio) (us-east-2) from the Choose a Region dropdown

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/83917481-bdb7-4001-b492-7059d7795769/action-803bd5eef5e54eddb6f9fe98b062ce49_2544ffc814aa4935861f066c9f40f116_text_export.jpeg)

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/04f6d224-c7ec-4f20-9190-c3d1f81c9c66/action-8b257feb111c454aa47560d7f30a1fd6_06b8e874fe0e454cbac1fbbe45dd0bf4_text_export.jpeg)

### 7. Configure your EC2 instance

Look at the settings in the EC2 configuration panel. Keep **Linux** as the operating system, **Constant usage** as the workload, and **1** as the number of instances. Based on these inputs, AWS recommends the lowest-cost option, **t4g.nano**.

**What you're looking at:**
An EC2 instance is a virtual server you rent from AWS. AWS offers more than 1,200 instance types. Each one is a different mix of processing power (vCPUs), memory (GiB), and network speed. The calculator starts you on the cheapest one, which may or may not suit the job.

**Business lens:**

- **Operating system affects cost.** Linux generally costs less than Windows because there is no license fee.
- **Workload pattern drives spending.** A server that runs constantly gets billed differently from one that only spikes at month-end, like a payroll system.
- **Cheapest isn't always right-sized.** The t4g.nano has only 0.5 GiB of memory. That's enough for a small test site but too little for a customer-facing app. If you under-buy, performance suffers. If you over-buy, you waste budget. Matching capacity to need is called **right-sizing**, and it's a core cloud cost-management skill.

> **Think about it:**
> If your company ran an online store with heavy holiday traffic, which workload option would you choose, and why?

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/ff4c1fa0-dab4-45c0-9599-9ad6d6ea78fa/action-cfaf99d7fd924246a6bf069375138605_c5826958433a4b1190f228051827e3ae_text_export.jpeg)

### 8. Review payment options

Scroll down to **Payment options**. These options price the t4g.nano instance you picked earlier. Leave the defaults selected: **Compute Savings Plans**, a **3-year** term, and **No upfront** payment.

**What you're looking at:**
AWS gives you a discount if you commit to a set amount of usage over time. There are two plan types:

- **Compute Savings Plans** save up to 66%. The discount follows you if you switch to other server types or services, including EC2, Fargate, and Lambda.
- **EC2 Instance Savings Plans** save up to 72%, but they lock you into one instance family in one region.

**Business lens:**

- **Commitment vs. flexibility.** A bigger discount means less freedom to change later. It works like a cell phone contract: a lower monthly price in exchange for staying put.
- **Term length is a forecasting decision.** A 3-year commitment saves more, but only if you're confident the business will still need that capacity in 3 years.
- **Payment timing affects cash flow.** All upfront gives the deepest discount but ties up cash now. No upfront spreads the cost as a monthly operating expense. Finance teams weigh this the same way they weigh buying vs. leasing equipment.

> **Think about it:**
> Picture a startup that isn't sure it will still exist in 3 years. Which plan, term, and payment option should it choose, and what does it give up by choosing that way?

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/3f4a4407-e59d-4cff-a61f-82b0aaecc31a/action-375f2926ab204ea5aa0e1b89cdac6a9a_f019d891c18645dc830bcc87954c49ed_text_export.jpeg)

### 9. Show the cost calculations

Click **Show calculations** to see how AWS arrived at the estimate.

**What you're looking at:**
The calculator shows how the same server can cost different amounts depending on how you pay. Opening **Show calculations** reveals the math: hourly rate × hours per month × number of instances. Below that, you'll see optional add-ons: **EBS** (storage), **Detailed monitoring**, **Data transfer**, and **Additional costs**.

**Business lens:**

- **Same server, different price.** The gap between $3.07 and $1.41 comes entirely from the purchasing decision, not the technology. Multiplied across hundreds of servers, that choice becomes a major budget line.
- **Show your work.** Managers and finance teams won't approve a number they can't trace. Knowing how the estimate is built lets you defend it in a budget meeting.
- **Watch for hidden costs.** The compute price is only part of the bill. Storage, monitoring, and especially data transfer are common sources of surprise cloud charges.

> **Think about it:**
> What is the percentage difference between the two monthly prices? Use that to estimate what a company running 500 of these servers would save per year.

Click "0.000000 USD On-Demand (monthly) + 1.533000 USD Normalized Compute Savings Plans instances (monthly) = 1.533000 USD Total cost (monthly): 1.53300..."

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/cf5b9c25-baf0-4140-84a2-412c6017be5b/action-1cfe5b40c929434aa06703c9a3d81e3b_3d8dc7fa865244ce8aa4bab37b102cab_text_export.jpeg)

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/04e1cd16-b981-4db1-8c85-445b10d0a8ad/action-fea22fb74b0c42688ab35bb2a0b37dfd_168255c18b0c443fad4adae5f48f2b99_text_export.jpeg)

### 10. Click "Save and add service"

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/54f3b953-501b-4e23-98bf-100e1e900e26/action-eb5669684bb744f7bc288e3205675bc5_4878265001e848ecb7b77628f8c9009e_text_export.jpeg)

### 11. From compute to storage

You've now priced a **server**: the computing power that runs an application. Your EC2 estimate came to **$0.00 upfront and $1.53/month**. Click **Save and add service** to keep that estimate and add the next piece.

An application needs more than computing power. It also needs a place to **store data**: product images, customer files, reports, backups. On AWS, that's usually **Amazon S3 (Simple Storage Service)**.

Next, you'll add S3 to the same estimate. Your bill will start to look like a real company's cloud budget: several services, each priced differently, all adding up to one monthly total.

> **Keep in mind:**
> Computing (EC2) is billed by **time**: how long the server runs. Storage (S3) is billed by **volume**: how much data you keep and how often you access it. As you work through the next steps, watch how this different pricing model changes the decisions you make.

---

## S3 Estimate

### 12. S3 Estimate: Introduction

Every business runs on data: customer records, invoices, product photos, marketing videos, financial reports. All of it needs a secure, reliable place to live. **Amazon S3 (Simple Storage Service)** is AWS's answer. It's one of the most widely used cloud services in the world.

**What S3 is:**
S3 is **object storage**. Think of it as an unlimited digital filing cabinet that you can reach from anywhere. You don't buy hard drives or worry about running out of space. You pay only for what you store and use.

**How S3 pricing works:**
Your S3 cost is driven by three main factors:

- **How much data you store**, measured in GB per month
- **How often you access it.** Frequently used data costs more to store but less to retrieve.
- **How much data you move**, such as uploads, downloads, and requests

**Business lens:**
Not all data is equally valuable day to day. This week's sales dashboard gets opened constantly. Seven-year-old tax records almost never do, but the law may require you to keep them. S3 lets you match the **storage tier to the data's value**, much like a company keeps active files at desks and moves old records to off-site storage.

**In this section, you will:**

1. Add S3 to your existing estimate.
2. Enter a storage amount and choose a storage class.
3. See how your choices affect the monthly cost.

> **Think about it:**
> List three types of data a retail company stores. Which would it need instantly, and which could it wait hours to retrieve?

### 13. Search for "s3" in the Find Service field

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/0d005f20-998a-4783-90e7-a3d6c42e1e72/action-11c0a264b6ef49358c57c21a3f3d8de4_fa0d963055454498a413fcda2edf4ba7_text_export.jpeg)

### 14. Click Configure on the Amazon Simple Storage Service (S3) card

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/51d75ee9-3342-4405-9eeb-82a74204e5b6/action-bc3c5e593b924b438395414af128718e_6223e40534a243008a30c356c788e71e_text_export.jpeg)

### 15. Type "Bank backups" in the Description field

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/8aa55858-6a78-4466-8cfc-f6ce327c0cf3/action-79d395b895b240f897607e1f3e597ec5_31a4458924f84f00bdc74f512afdb9cf_text_export.jpeg)

### 16. Click "Save and view summary"

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/51e95e63-8491-433d-bc62-30f4a613a341/action-a8796928cebc47d985d50a9afa327812_b7fd02c26a8045ff9e62581ee2c0d5cf_text_export.jpeg)

### 17. From estimate to decision

You've now priced two core building blocks of a cloud application: **compute (EC2)** and **storage (S3)**. Click **Save and view summary** to see both services together in one estimate.

Notice the S3 monthly cost shows **$0.00**. That doesn't mean storage is free. Small amounts of data cost fractions of a cent, so the total rounds down. At business scale, with terabytes of customer data, images, and backups, storage can become one of the largest lines on a cloud bill.

An estimate only creates value when someone uses it to make a decision. Next, you'll **export your estimate as a PDF**. That turns your work into a document you can share with a manager, attach to a budget request, or compare against other options.

> **Keep in mind:**
> In business, the analysis is only half the job. The other half is communicating it. A clear, exportable cost estimate is often what turns "we should move to the cloud" into an approved project.

---

## Export Estimate

### 18. Export Estimate: Introduction

You've built a cloud budget. The **Estimate summary** shows your work in three numbers:

- **Upfront cost: $0.00.** You chose not to prepay.
- **Monthly cost: $1.53.** This is the ongoing operating expense.
- **Total 12-month cost: $18.36.** This is the annual figure, which is the number decision-makers usually ask for first.

Notice that $1.53 × 12 = $18.36. Because you picked **No upfront**, the annual cost is simply the monthly cost spread across the year. If you had paid upfront, part of the total would show up front and the monthly cost would drop.

**Why exporting matters:**
An estimate that stays in your browser can't influence a decision. Exporting it as a **PDF** gives you a professional, shareable document. You can:

- Attach it to a budget proposal or business case
- Compare it side by side with an on-premises (company-owned hardware) option
- Keep it as a baseline to check against actual AWS bills later

**Business lens:**
Cloud costs fall under **operating expenses (OpEx)**, not large upfront capital purchases (CapEx). Finance teams care about this difference because it affects budgeting, cash flow, and how costs appear on financial statements. Your exported estimate gives them the forecast they need.

**In this section, you will:**

1. Open the **Export** menu.
2. Select **PDF**.
3. Confirm and download your estimate.

> **Think about it:**
> If you presented this estimate to a manager, what question would they most likely ask first, and does your PDF answer it?

### 19. Open Export, select PDF, and confirm with OK

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/0fd0a50b-c183-4029-8e94-f7e86a05db3f/action-7827a564b00243a4b61ae1ff0304721a_f0435e4248ee44ca9bf834567b30021a_text_export.jpeg)

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/eaf3a6ab-1702-4dc4-8d99-1a3843fad529/action-b11eafac0a33499881152bb155da0574_6fad019689eb4221a8290ebd7a49adec_text_export.jpeg)

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/de6dd748-90de-4665-bbe1-c32ddedba00c/action-ca47ccf63bb0436b85c35f319015dc92_2046cd3e44c045f7abf40ca3feec9dd4_text_export.jpeg)

---

*[Made with Scribe](https://scribehow.com/o/tRYqoVDKQseRHf1hnUYbNQ/viewer/How_to_Create_and_Export_AWS_Cost_Estimates__wwdXb5-oRy-vcw7BrP5IGA?referrer=html_export)*
