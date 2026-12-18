# How To View AWS Global Infrastructure Coverage Regions

**[Made by Tasha Penwell with Scribe](https://scribehow.com/o/tRYqoVDKQseRHf1hnUYbNQ/viewer/How_To_View_AWS_Global_Infrastructure_Coverage_Regions__vwsPSLzlR9qxIAwvWLoMrQ?referrer=html_export)**

Learn how to navigate the official AWS global infrastructure portal to explore regional availability and zone details. This guide helps you identify where data centers are located to assist in your cloud architecture planning.

---

## Regions

### 1. AWS Global Infrastructure: Introduction

When you priced your EC2 server, you picked **US East (Ohio)** as the region. That wasn't just a menu setting. It decided *where in the world* your server physically runs. In this guide, you'll explore AWS's global map to see where those data centers are and why location is a business decision.

**What you're looking at:**
AWS organizes its infrastructure in layers:

- **Regions** are geographic areas, such as US East (Ohio) or Europe (Frankfurt). Each region runs independently of the others.
- **Availability Zones (AZs)** are separate data centers inside a region. Each has its own power and networking, so a problem in one zone doesn't take down the others.
- **Specialized regions** serve specific needs. One example is **AWS GovCloud**, which is built for U.S. government agencies and companies in regulated industries.

**Business lens:**
Choosing a region involves four business factors:

- **Customer experience.** Servers closer to customers respond faster. A slow website costs sales.
- **Compliance.** Some laws require certain data to stay inside a country or region. Banks, hospitals, and government contractors face strict rules about where their data lives.
- **Resilience.** Spreading systems across multiple zones or regions keeps a business running during an outage or natural disaster.
- **Cost.** Prices for the same service can vary from region to region, so location affects your budget too.

**In this guide, you will:**

1. Open the AWS Global Infrastructure page.
2. Browse coverage regions by continent.
3. Explore region details, including Availability Zones.

> **Think about it:**
> Your estimate was for a bank website. What risks would the bank face if all its systems ran in a single data center? Where else might it place a backup copy?

### 2. Navigate to [https://aws.amazon.com/about-aws/global-infrastructure/](https://aws.amazon.com/about-aws/global-infrastructure/)

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/52152810-0c77-45e8-890f-98d5bddabf1d/action-a4a78a8f2be7465ebdd12c01dcf4cebd_13faf63e9842464fb25a6bca2ed13096_text_export.jpeg)

### 3. Select North America from the region tabs

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/52152810-0c77-45e8-890f-98d5bddabf1d/action-a4a78a8f2be7465ebdd12c01dcf4cebd_2a92cd2b756445e38b912dd82a70fd7c_text_export.jpeg)

### 4. Select AWS GovCloud (US-East) by clicking its map marker and choosing it from the Geographic Regions list

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/a3edb2eb-f974-49b1-a315-27b891f5f6c5/action-1f69c5f89d254d369bc8e3a6169e3d90_80ee3dafd59c47c7a7244f51d63f2680_text_export.jpeg)

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/2e3bbe51-3560-4ffd-b358-ae5ec5cd2487/action-c3c9ae2bc737429bb94be29d523f92bf_6e69d0a4917b4bb5b1fa1e654174d095_text_export.jpeg)

### 5. Explore AWS GovCloud (US-East)

Click the **AWS GovCloud (US-East)** marker on the map, or pick it from the **Geographic Regions** list.

**What you're looking at:**
The left panel lists the **9 geographic regions** in North America. Each dot on the map marks one of them, and the selected region turns orange. Click a region to see two details:

- **Availability Zones: 3.** This region has three separate data centers, each with its own power and networking.
- **Launched: 2018.** This is the year AWS opened the region.

The legend at the bottom shows which regions are **Available** now and which are **Coming soon**. AWS keeps expanding, so this map changes over time.

**Business lens:**

- **GovCloud is a specialized region.** It's built for U.S. government agencies and the companies that work with them, such as defense contractors. It's designed to meet strict federal security and compliance requirements, and access is limited to vetted U.S. customers.
- **Three zones means resilience.** If one data center fails, systems can keep running in the other two. For a government agency or a bank, downtime can mean lost revenue, legal penalties, or a loss of public trust.
- **More regions means more choice.** Companies weigh distance to customers, legal requirements, and price when they pick where to run their systems.

> **Think about it:**
> Compare GovCloud (US-East) with **US East (Northern Virginia)** in the list. Why might a defense contractor choose GovCloud even if it costs more?

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/37ac4513-d789-4107-a52c-20ce77b6eaf2/action-bc52df9d416a485eae088bddf1fdd62e_e1f887366679492d8eaeb834b2bf3889_text_export.jpeg)

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/074c8bd5-e342-4abd-9ae5-be9224a299fd/action-75fdd8cbd7e84419833b0a5d33ca1d83_a8439a00064c46369ff89210782e1fb3_text_export.jpeg)

### 6. Select US East (Ohio) from the Geographic Regions list and click its map marker

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/38001d07-18eb-45b0-814d-5cc97fefb457/action-1e5f9b37c9f44d05a0266e2133573808_627a412ff7c44fe2af93b2103a1d5d87_text_export.jpeg)

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/5f46948d-ca7c-4ca9-b39c-cee69a3b11df/action-ecbecd268001442783922b532765c475_0b4e26eac18d4e219452b667eceacf21_text_export.jpeg)

### 7. Select Europe from the region tabs

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/3b218cba-7189-45cf-81d2-ab6c4298f456/action-dca89c49f52f46a29e0308a5efd6d130_dc6150479fb141e1bd72ab88248103b9_text_export.jpeg)

### 8. Review the regions available in Europe

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/53640a51-31a8-4988-8252-8e3133cea751/user_cropped_screenshot_5c671276b3744aed949aba9f1843fe92_text_export.jpeg)

### 9. Select North America from the region tabs

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/050e8eaa-de3a-4fd4-bb08-516175852c20/action-a04a30d8cc3244d4bf0e4bfc76b564df_badb80080d3544cfae2ee04d9ebb886e_text_export.jpeg)

---

## Edge Locations

### 10. Edge Locations: Introduction

Below the region list, you'll see a section called **Edge Locations**. We won't explore these in depth here, but you'll run into the term again, so it helps to know what it means.

**What they are:**
Edge locations are small AWS sites placed in major cities around the world, far more of them than there are full regions. They don't run your servers. Instead, they **store copies of frequently requested content**, such as images, videos, and web pages, close to your users. This is called **caching**, and the AWS service that handles it is **Amazon CloudFront**.

**A simple way to picture it:**
A **region** is like a company's central warehouse. An **edge location** is like a local convenience store that keeps the most popular items in stock, so customers don't have to wait for a delivery from the warehouse.

**Business lens:**
Speed affects revenue. When a product page or video loads in a fraction of a second instead of several seconds, customers are more likely to stay, browse, and buy. Edge locations help a company deliver that fast experience worldwide without building data centers in every country.

> **Think about it:**
> A streaming company has viewers on every continent. Why would edge locations matter more to that company than to a small local bakery's website?

### 11. Expand Edge Locations

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/0799a847-60a2-46b3-9a39-337fb031707e/action-ccd9797ea07f402ea8aa3d4122846365_608e4bea0bc949849b5c777bc17c3888_text_export.jpeg)

### 12. Review the North America Edge Locations

**What you're looking at:**
The summary puts AWS's North American footprint in one sentence: **31 Availability Zones across 9 Geographic Regions**, plus **31 Edge Network Locations** and **3 Edge Cache Locations**. Below that is a list of cities that host edge sites, including Ashburn, Chicago, Dallas/Fort Worth, New York, Phoenix, and **Columbus, OH**.

Notice the pattern: edge locations sit in or near **large population and business centers**. That's where most users are, so that's where fast content delivery matters most.

**Business lens:**

- **Regions run your systems. Edge locations deliver your content.** A company might run its servers in one region, but customers in dozens of cities still get fast load times through the edge network.
- **Proximity is a competitive advantage.** A shopper in Columbus who loads product images from a nearby edge site sees a faster page than one whose request travels across the country.

> **Think about it:**
> Look at the list of cities. Why do you think AWS chose these locations? What do they have in common from a business perspective?

![](https://colony-recorder.s3.us-west-1.amazonaws.com/files/2026-12-18/ddef4ad3-fe76-4b37-b0c6-7e1457d4d7d6/user_cropped_screenshot_4d55cbe6d37b4bf99ec7b3d8c28198be_text_export.jpeg)

---

*[Made with Scribe](https://scribehow.com/o/tRYqoVDKQseRHf1hnUYbNQ/viewer/How_To_View_AWS_Global_Infrastructure_Coverage_Regions__vwsPSLzlR9qxIAwvWLoMrQ?referrer=html_export)*
