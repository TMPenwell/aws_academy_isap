# How To Estimate Amazon EFS Costs Using AWS Pricing Calculator

**[Made by Tasha Penwell with Scribe](https://scribehow.com/o/tRYqoVDKQseRHf1hnUYbNQ/viewer/How_To_Estimate_Amazon_EFS_Costs_Using_AWS_Pricing_Calculator__yPDFXL8oSb6a3MHgqBQWBw?referrer=html_export)**

Learn how to accurately project your monthly expenses for Amazon Elastic File System across multiple AWS regions. This guide walks you through configuring storage classes, throughput settings, and access patterns to get a precise cost breakdown.

---

## 1. Comparing Amazon EFS Costs Across Regions: Ohio vs. N. California

Does it matter *where* your data lives? For your budget, yes. AWS charges different prices in different Regions, so the same storage setup can cost more depending on which data center you pick.

In this guide you'll get more practice with the AWS Pricing Calculator. You'll build two Amazon Elastic File System (EFS) estimates that are exactly the same except for the Region: **US East (Ohio)** and **US West (N. California)**. Then you'll compare them side by side.

**By the end of this walkthrough, you'll be able to:**

- Add the same service to one estimate more than once
- Change the Region on each entry
- Read the Estimate summary and spot cost differences between Regions

**Why this matters for business:** Picking a Region is a cost decision, not just a technical one. In this example, N. California costs **$7.50 more per month** than Ohio for the same storage. That adds up to **$90 a year**, about 11.5% more. Multiply that across dozens of services or several years and the gap gets big. Managers often have to weigh a Region's price against things like latency (how close it is to customers), compliance rules, and disaster recovery.

**Watch for this:** The Estimate summary adds up every service in the estimate. So the $1,650 yearly total covers *both* Regions together, not the cost of one deployment. To compare Regions, look at the **Monthly cost** for each row.

## 2. Navigate to [https://calculator.aws/#/](https://calculator.aws/#/)

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/b2f954d8-2c7a-4106-9a1e-28324a40d213/action-82bdc42ff9614803a3981105c20f67fd_1c85c81796a1458b8cb7636a74755491_text_export.jpeg)

---

# First EFS Estimate

## 3. Click "Create estimate"

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/b2f954d8-2c7a-4106-9a1e-28324a40d213/action-82bdc42ff9614803a3981105c20f67fd_7fe9b42fefc147fda76df6be39edce71_text_export.jpeg)

## 4. Select US West (N. California) from the Choose a Region dropdown

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/a78bbc5e-aad7-4798-aeee-3f3c8e3f6290/action-fea6e2465e8e4e5c8d586c6dd79de553_7a6ff9f5b5b0483590d9beee0814e418_text_export.jpeg)

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/9094bc61-9a83-42b5-a794-416a09c60129/action-0ffedf2482484a39a43a61d1f9a13b4b_52f52bd80d124502859d1d7c27122095_text_export.jpeg)

## 5. Search for "efs" in the Find Service field

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/3980c3a1-8ac3-474a-adde-d801b8ea7648/action-10be230e714e4ab7925a7be2789b0886_489694158a35415b8a7149e2137784e5_text_export.jpeg)

## 6. Click "Configure"

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/517063a1-31d3-44d4-b3db-2a0cff8c710f/action-cf5fd44a75e841b3a1b1a607324dbe7f_50b180147530473da97e7086d01718cf_text_export.jpeg)

## 7. Select Elastic Throughput

Under **Throughput Mode Selector**, open the dropdown and choose **Elastic Throughput**.

**Why this choice?** Throughput is how fast data can be read from and written to your file system. EFS offers two ways to pay for it:

- **Elastic Throughput** scales up and down on its own, and you pay only for what you use. It works well when workloads are unpredictable or come in bursts.
- **Provisioned Throughput** means you choose a fixed level ahead of time and pay for it whether you use it or not. It works well for steady, predictable workloads.

**Business tip:** Elastic is like paying for a ride-share per trip. Provisioned is like leasing a car: you pay every month whether you drive it or not. Use the same throughput mode in both estimates. If you don't, the comparison won't show the true cost difference between Regions.

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/8ccf9f2c-38a9-46cc-8f82-3b727b8ff371/action-e4450d039e4d491c91bcbffff3fd946c_fb4b3aa3c30b4c0f9846e2e8929123e9_text_export.jpeg)

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/ad8ea2ca-50c1-4f51-a605-2016db893a8d/action-b570b7f1b9d84b17aaa48ade0e09f3cd_0fd0f8ec7a9a4da9ad1b0933dfdfae6b_text_export.jpeg)

## 8. Enter 500 in Desired Storage Capacity

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/4857ad9b-6ef3-42a4-8486-f6ba83f31d2e/action-6faa68eb6fa54660a88d9bb53807d20a_05c7515a69a843e5a741c403d42acf7e_text_export.jpeg)

## 9. Fill in the two storage-tier fields

- **Infrequent Access storage:** type **50**
- **Archive storage:** type **25**, then press **Tab**

With these numbers, your 500 GB is split like this:

| Tier | % of data | GB | How often it's accessed |
|---|---|---|---|
| Standard | 25% (whatever's left over) | 125 GB | Often |
| Infrequent Access | 50% | 250 GB | A few times over several months |
| Archive | 25% | 125 GB | About once a year |

**Why this matters:** Storage that gets used less often costs less. Moving data you rarely open into cheaper tiers can cut your bill a lot. The catch is that you pay a small fee each time you pull data back out of those tiers.

**Business tip:** Think of it like a company's records. Current files sit on your desk (Standard). Last quarter's reports go in a filing cabinet down the hall (Infrequent Access). Old tax records go to off-site storage (Archive). The cheaper the spot, the longer it takes and the more it costs to get something back.

**Reminder:** Use the exact same numbers (500 GB, 50%, 25%) in both the Ohio and N. California estimates. That way the Region is the only thing that changes the cost.

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/0e92714b-27e8-4bbb-9d39-541414786d4f/action-a3e1e1f3ef914904bf274537bdcb1e08_230782c6bd0d4d06b288956c99251ed4_text_export.jpeg)

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/554fa994-e897-4c46-b74c-2bf793ca65b8/action-72fa7534e53b4bb8bad161b54f3a4340_0397b2643c67426ab94544951eb1ee3f_text_export.jpeg)

## 10. Click "Show calculations"

Click "Total Storage + Access charges (monthly): 47.50 USD"

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/ca4f074b-0707-4cc4-89e7-afe2b6efbacc/action-86bda248d3ee4776b3169067b859d133_d7dd4d0757a7417882f7d21b5ddd9715_text_export.jpeg)

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/d95b2d40-8170-48f9-92ec-3534a30101d1/action-2b6e83fd2195407986e42a8f68b7079f_db7a92867e8145b1ac2984e97b272a4c_text_export.jpeg)

## 11. Elastic Throughput: reads and writes, explained simply

**Throughput** is how much data moves in and out of your file system. Elastic Throughput charges you only for the data that actually moves, so you're billed for activity, not for keeping capacity on standby.

**Read vs. write**

- **Read** means opening or downloading data that's already stored. Examples: a sales report, a product image loading on your website, an employee opening a shared spreadsheet.
- **Write** means saving new data or changing existing data. Examples: uploading a file, saving an edited document, an app logging each customer order.

**Business analogy: a warehouse**

- Storage is the shelf space you rent.
- **Reads** are boxes shipped *out* to customers.
- **Writes** are boxes received *in* from suppliers.
- You pay a handling fee for every box that moves either way. Receiving usually costs more because each item has to be checked in and put on the right shelf.

**Why "Elastic"?**
The price goes up and down with how busy you are. A slow month means a small bill. A busy month, like holiday sales or end-of-quarter reporting, means a bigger one. You never pay for capacity you didn't use.

**What the 250/250 numbers mean**
You're estimating that each month your business will:

- Pull out 250 GB of data (reads)
- Put in or change 250 GB of data (writes)

**Business takeaway**
Elastic is a **variable cost**: it rises and falls with usage, much like paying a sales commission instead of a fixed salary. That works well when you can't predict demand. If usage is high and steady, Provisioned Throughput, which is a **fixed cost**, may be cheaper.

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/88766742-153e-4c20-a6b8-61d3ecadec4d/action-6799f3dda3b04dd3bd58734025dfcf0f_8876c1dbc456473b92260d549fd2f051_text_export.jpeg)

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/54a1a7e3-ecce-4b2b-99cd-f8a77ff00f56/action-763bb5a2c9534fe3abf1da3c223bc086_3a1c53005c044ca1aa0dc144f33a1c98_text_export.jpeg)

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/f56ca6bb-122a-43d0-be5f-4995ccf8e72b/action-9e03e6e8d4454d20b641ed948d809219_934fe7768b3147bc9468c585af0cf672_text_export.jpeg)

> **Tip:** *These values don't have to add up to your storage amount. Storage is what you keep, and reads/writes are how much you use it.*
>
> **Tip:** Most business systems read more than they write.

## 12. Click "Save and add service"

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/7fd6f34b-e9ae-4795-9a20-a39985c6c009/action-98d3ad499a074096ad2c455fbc672f0d_c7202b17731b49488ca7d73a1d1ed9ae_text_export.jpeg)

## 13. N. California estimate complete: $72.50/month

Open **Show calculations** and look at the breakdown. Throughput costs **$25.00/month** of that total:

- Reads: 250 GB × $0.03 = $7.50
- Writes: 250 GB × $0.07 = $17.50

Writes cost more than twice as much per GB as reads. The remaining $47.50 pays for storing your 500 GB across the three tiers.

Now click **Save and add service** to build the same file system in **US East (Ohio)**. Enter exactly the same values:

- Elastic Throughput
- 500 GB storage
- 50% Infrequent Access, 25% Archive
- 250 GB reads, 250 GB writes

The only change is the Region. That way, any cost difference comes from *where* the data lives, not *how* it's set up. Before you start, write down your guess: will Ohio cost more or less, and why?

---

# Ohio EFS Estimate

## 14. Select US East (Ohio) from the Choose a Region dropdown

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/dee32937-a337-4368-a690-e8f04dcfa511/action-5662d1d6a382454ea717200f5946ecf4_6a49c2db50cc48f5b443ac7899ef29e0_text_export.jpeg)

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/d7a0e91c-c9b1-4029-abcc-084a45cda724/action-719b4d529b2b4dc49ae88b1e6e389f00_06d6a85e14344357bf1af407c175494b_text_export.jpeg)

## 15. Search for "efs" in the Find Service field

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/fb2e05d3-7130-4873-afb4-3260064d1298/action-9d1f607961a243e5ab8c2b3cba9a17b2_6bbb9214fae7441fb51780f64539f719_text_export.jpeg)

## 16. Click "Configure"

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/169e5f87-7765-41c5-af27-60657e906727/action-3bde614bbd5b420cba201e9884ffbef5_ca86b69789724807b8226f2e44999b15_text_export.jpeg)

## 17. Select Elastic Throughput from the Throughput Mode Selector

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/83e9f988-753b-4a96-bd11-4d1f928eef0c/action-2cecb3526f2e443dad542f2cd2b9c99f_05166f1fd880460cbf719f2d60522d19_text_export.jpeg)

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/25308278-0759-4841-a0af-d321a879c545/action-384da8b88cd74020a90c515e58b6ade8_1cbd102b716b472eb9f82b629db48426_text_export.jpeg)

## 18. Enter 500 in Desired Storage Capacity

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/1a7d70e5-8a7a-4833-9953-071aeb408a55/action-9aaf24cfc3494851ae65b290c36aa85d_c8b0014694aa4e13bd06de8caa4757a0_text_export.jpeg)

## 19. Enter 50 in the Infrequent Access storage percentage field

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/41ba16d5-99b5-468d-864a-e026901459a6/action-3a68445704184fd9a5a64e1b57005720_ce5e2c3a1f03477d81786bad73c320a5_text_export.jpeg)

## 20. Enter 25 in the Archive storage percentage field

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/a7e109fe-1e6f-4bca-b56d-fde4873ba147/action-fd01c887b5ea40efa3919a4bd442b927_b018e09363414d5698371d614201e720_text_export.jpeg)

## 21. Click "Show calculations"

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/1d2ed773-af56-470b-bb07-9934bb8af73a/action-346000f3fa3546799352ba0084f5be38_a3268e6d700840a6a6d7a87c729f1047_text_export.jpeg)

## 22. Enter 250 in the Read Data Transferred value field

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/5f6a5126-a435-4b69-b18e-a50c1e0eaaef/action-72ea395544c74b2190e2d3180dad9efc_51e9770eb0de421782d9b7574f1c72ba_text_export.jpeg)

## 23. Enter 250 in the Write Data Transferred value field

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/3b677f3f-1134-4dda-8627-24fab9786aa9/action-7e46cce5a9a54f2e88970abe19984b23_a8ed74be62e4430f9852544fa33a0b3f_text_export.jpeg)

## 24. Click "Show calculations"

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/4a98b019-8675-4835-b163-402d4fa2a0f2/action-33ce9273f6814958aeab273021104765_81888604b98b456ba0cbac308dd37a30_text_export.jpeg)

## 25. Ohio estimate complete: $65.00/month

Open **Show calculations** and compare it with California:

| | N. California | Ohio | Difference |
|---|---|---|---|
| Reads (250 GB) | $0.03/GB = $7.50 | $0.03/GB = $7.50 | $0.00 |
| Writes (250 GB) | $0.07/GB = $17.50 | $0.06/GB = $15.00 | $2.50 |
| Storage (500 GB) | $47.50 | $42.50 | $5.00 |
| **Monthly total** | **$72.50** | **$65.00** | **$7.50** |

The setup is identical, but Ohio costs less. Reads cost the same in both Regions. The savings come from cheaper writes and cheaper storage.

Next, click **Save and view summary** to see both estimates side by side and look at the full-year totals.

## 26. Click "Save and view summary"

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/8dc0fb9c-ebc4-4bda-b4cf-a1b1f3141fa2/action-4eff54146dd74c47b82bd93db2169302_37ad01d4897b48d6aa8bfdc832194d4a_text_export.jpeg)

---

# Review Estimates

## 27. Review your estimates side by side

Both EFS estimates now show up on the summary page under **My Estimate**, each with its own row. This is where you compare Regions directly.

**Tip: sort the table.** Click a column header to sort the rows by that column. Click **Monthly cost** to put the Regions in order by price, so the cheaper option stands out right away. Click the header again to flip the order. Sorting is especially handy once an estimate has many services or Regions and you need to find the biggest cost drivers fast.

**Read the summary carefully:**

- **Monthly cost (each row):** what one Region costs. Use these to compare.
- **Monthly cost (top summary, $137.50):** both Regions added together.
- **Total 12 months cost ($1,650):** both Regions combined for a full year. This isn't the cost of one deployment. It's what you'd pay to run the file system in *both* Regions, as you might for disaster recovery.

**The bottom line:** For an identical setup, Ohio saves **$7.50/month**, or **$90/year**, compared with N. California.

## 28. Sort the table

Click "Monthly cost"
Click "Region"

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/a8ef44b1-544d-4063-9c9b-c1d97b1c2e72/action-b0d55cc7e8e547dd980d568e0d773bc0_8c693d0e021d461c94edc06618a8be77_text_export.jpeg)

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-20/f44b64a0-be5b-415f-9edf-1d2d43e7d81f/action-4ab4b4abcfc743e8abbb464e9571f89d_1c5db6cbd98c49b08504e66def65c5e8_text_export.jpeg)

## 29. Is cheaper always better?

In this exercise, N. California cost more than Ohio, and that's typical. US West (N. California) is usually one of the more expensive AWS Regions in the U.S., in part because land, electricity, and operating costs run higher there.

Still, the lowest price doesn't automatically make a Region the right choice. A business might pick California anyway because of:

- **Latency (speed):** Data travels faster over shorter distances. If most of your customers or employees are on the West Coast, California keeps apps and websites responsive. A slow website can cost more in lost sales than the Region saves.
- **Compliance and data residency:** Some industries, contracts, or laws require data to stay in a particular location. Meeting those rules isn't optional.
- **Service availability:** Not every AWS service or feature is offered in every Region. The service you need may only exist in certain ones.
- **Disaster recovery:** Running in two Regions far apart (like Ohio *and* California) keeps your business going if one goes down because of a power outage, earthquake, or storm.
- **Existing infrastructure:** If your other systems already run in California, keeping new resources nearby avoids data transfer fees and extra complexity.

**Business takeaway:** Choosing a Region is a **trade-off decision**. Weigh the cost savings against performance, risk, and legal requirements. Spending an extra $90 a year is easy to justify if it keeps customers happy, meets a compliance rule, or protects the business from downtime.

---

*[Made with Scribe](https://scribehow.com/o/tRYqoVDKQseRHf1hnUYbNQ/viewer/How_To_Estimate_Amazon_EFS_Costs_Using_AWS_Pricing_Calculator__yPDFXL8oSb6a3MHgqBQWBw?referrer=html_export)*
