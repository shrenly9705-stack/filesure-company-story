# Tarangini Packaging financial storytelling app - Claude

> Exported on 26/12/2026, 14:58:21 from Claude  
> https://claude.ai/chat/021b2a9f-10be-3a6f-ac9a-c76b34aaf796

\---

## 👤 You

> hey claude lets start working today i will give you some data files you need to work on it

\---

## 👤 You

> FILESURE TAKE-HOME PROJECT
>  Build: Tarangini Packaging – A Company's Story
> 
> Act as an expert full-stack developer, financial analyst, data scientist and senior UI/UX designer.
> I am completing a technical take-home assignment for FileSure (filesure.in).
> I have provided the original JSON file named filings.json.
> Your responsibility is to build a complete, professional, responsive financial storytelling web application using this exact dataset.
> 
> The application should transform raw Indian company filing records into an understandable financial story that a business owner can understand in one minute.
> 
> Do not create a generic financial dashboard. Build a polished, production-quality product that coud realistically be launched on FileSure's website.
> # PART 1: UNDERSTAND THE COMPANY DATA
> 
> Company: Tarangini Packaging Private Limited.
> Incorporation date: 11 July 2016.
> The dataset contains 19 raw filing records, including:
> - Company incorporation.
> - Annual accounts.
> - Annual returns.
> - Share allotment.
> - Loan registration.
> - Loan repayment.
> - Director appointments and resignations.
> Financial years available:
> 2016-17
> 2017-18
> 2018-19
> 2019-20
> 2021-22
> 2022-23
> 2023-24
> 2024-25
> 2020-21 is missing.
> Carefully inspect the complete JSON before implementation.
> 
> # PART 2: CRITICAL DATA CLEANING
> The application MUST identify and handle the following known issues.
> 1. DUPLICATE FILING
> Filing ID S1081 occurs twice.
> Both entries represent the same 2018-19 accounts, with identical financial values but different date formatting.
> Do not double-count this filing.
> 2. REVISED ACCOUNTS
> Financial year 2021-22 contains two account submissions:
> Original:
> Revenue: ₹402.9 lakh
> Profit: ₹31.5 lakh
> Revised:
> Revenue: ₹412.9 lakh
> Profit: ₹29.8 lakh
> The revised filing is marked "Revised" and was submitted later.
> Use revised values as the primary financial figures. Retain the original values in the filing history and explain the revision.
> 3. MISSING FINANCIAL YEAR
> 2020-21 has no accounts record.
> Show this clearly in the timeline and financial charts.
> Do not interpolate or fabricate financial values.
> 4. UNIT INCONSISTENCY
> Financial records use three units:
> - Rupees
> - Lakhs
> - Crores
> Convert everything into a common internal unit of INR before calculating financial growth or comparing values.
> For example:
> 6.38 crores = ₹638 lakh.
> Display financial values in Indian number formatting.
> 5. UNUSUAL REVENUE FLUCTUATION
> 2022-23 revenue: ₹638 lakh.
> 2023-24 revenue: ₹8.91 lakh.
> 2024-25 revenue: ₹1,124.60 lakh.
> Detect and prominently flag the unusually large changes.
> Do not automatically assume that the 2023-24 value is incorrect. Present the reported figure, show the calculated change and recommend verification of the source filing.
> 6. LOAN CHRONOLOGY
> Loan repayment:
> 30 June 2019, ₹1.2 crore.
> Loan registration:
> 20 January 2020, ₹1.2 crore.
> Both records refer to Sample Bank.
> Flag the apparent chronologcal inconsistency. Do not silently rearrange or correct the source records.
> 7. FINANCIAL LOSS
> The company reports losses in:
> 2016-17: ₹3.10 lakh loss.
> 2019-20: ₹22.60 lakh loss.
> Identify the changes in profitability and explain the recovery in subsequent reported years.
> 
> DIRECTOR CHANGES
> 
> December 2020:
> Arvind Rao left.
> Farah Khan joined.
> 
> Display these changes in the company timeline.
> 
> SHAREHOLDER CHANGES
> 
> 2016-17: 2 shareholders.
> 2017-18: 2 shareholders.
> 2022-23: 5 shareholders.
> 
> Show the change in ownership participation over the available records.
> 
> # PART 3: WEBSITE DESIGN
> 
> Build a premium financial intelligence platform.
> 
> Product name:
> 
> COMPANY STORY
> 
> Subtitle:
> 
> "Every filing has a story. Understand yours."
> 
> Visual inspiration:
> 
> Stripe.
> Linear.
> Notion.
> Premium fintech dashboards.
> 
> Design language:
> 
> White background.
> Deep navy typography.
> Emerald green for positive performance.
> Muted red for negative performance.
> Amber for warnings.
> Soft grey backgrounds.
> Subtle borders.
> Modern typography.
> Professional financial charts.
> Rounded cards.
> Excellent spacing.
> Smooth but subtle animations.
> 
> Avoid clutter, unnecessary gradients and excessive colours.
> 
> The website should look like an established financial technology product.
> 
> # PART 4: APPLICATION STRUCTURE
> 
> Create the following sections.
> 
> ## SECTION 1: COMPANY PROFILE
> 
> At the top, show:
> 
> Tarangini Packaging Private Limited.
> 
> Show:
> - Incorporation date.
> - Latest reporting year.
> - Number of financial years available.
> - Number of filing records.
> - Shareholder information where available.
> 
> Add a dynamically generated company headline.
> 
> Example:
> 
> "From early losses to strong profitability, but recent financial figures raise questions."
> 
> This headline must be generated from actual findings.
> 
> ## SECTION 2: FINANCIAL OVERVIEW
> 
> Create KPI cards for:
> 
> Latest revenue.
> Latest net profit.
> Net profit margin.
> Revenue growth.
> Profit growth.
> Number of reported financial years.
> Number of detected data-quality issues.
> 
> Show comparisons with the previous available reporting year.
> 
> Clearly indicate when a comparison is not consecutive because a financial year is missing.
> 
> ## SECTION 3: FINANCIAL PERFORMANCE
> 
> Create interactive charts using Recharts.
> 
> Required charts:
> 
> Revenue by financial year.
> Net profit and loss by financial year.
> Revenue versus profit.
> Profit margin trend.
> Revenue growth percentage.
> Profit growth percentage.
> 
> Use INR-based calculations.
> 
> Display Indian financial units such as ₹ lakh and ₹ crore.
> 
> Show negative profits clearly below the zero line.
> 
> Provide chart tooltips and financial-year labels.
> 
> For the 2020-21 gap, visibly indicate missing data instead of connecting the chart as though the figures were continuous.
> 
> ## SECTION 4: THE COMPANY'S STORY
> 
> Create a visually appealing chronological timeline.
> 
> Include:
> 
> 2016 – Company incorporation.
> 
> 2016-17 – First available financial results showing a loss.
> 
> 2017-18 – Revenue expansion and return to profitability.
> 
> 2018-19 – Continued revenue growth and improved profits.
> 
> 2019 – Share allotment and loan repayment record.
> 
> 2019-20 – Revenue decline and a significant reported loss.
> 
> 2020 – Director changes.
> 
> 2020-21 – Missing accounts record.
> 
> 2021-22 – Revised financial statements and return to profitability.
> 
> 2022-23 – Further revenue and profit growth.
> 
> 2023-24 – Unusually large reported revenue decline.
> 
> 2024-25 – Significant revenue and profit recovery.
> 
> For each financial year, explain what happened using simple business language.
> 
> Distinguish between filing events and financial-year events.
> 
> ## SECTION 5: HIDDEN PROBLEMS
> 
> Create a dedicated section titled:
> 
> "Things you should pay attention to"
> 
> Include individual anomaly cards.
> 
> Each card must show:
> 
> Issue title.
> Severity.
> Relevant filing ID.
> Financial year or filing date.
> Supporting financial evidence.
> Explanation.
> Suggested next step.
> 
> Include the following known issues:
> 
> Duplicate filing S1081.
> Revised 2021-22 accounts.
> Missing 2020-21 accounts.
> Revenue inconsistency in 2023-24.
> Inconsistent financial reporting units.
> Loan chronology inconsistency.
> Historical losses.
> 
> Use severity carefully. Do not classify every unusual event as a financial crisis.
> 
> Separate data-quality issues from actual business performance risks.
> 
> ## SECTION 6: WHAT THIS MEANS FOR THE BUSINESS
> 
> Create an intelligent business insights section.
> 
> Use the actual financial data to answer:
> 
> Is the company growing?
> Is profitability improving?
> Has the company recovered from previous losses?
> Which year had the strongest performance?
> Which year requires the most attention?
> What should the management verify?
> What should investors or lenders investigate further?
> 
> Use simple language rather than complicated accounting terminology.
> 
> Every insight must be traceable to a source filing.
> 
> Do not make unsupported claims about the company's financial health.
> 
> ## SECTION 7: FILING HISTORY
> 
> Create a searchable filing register.
> 
> Display:
> 
> Filing ID.
> Filing type.
> Filing date.
> Financial year.
> Important information.
> Filing status where determinable.
> 
> Add filters for:
> - Accounts.
> - Annual returns.
> - Directors.
> - Loans.
> - Share allotment.
> 
> Highlight duplicate and revised filings.
> 
> Allow the user to expand a filing to see its original JSON information.
> 
> # PART 5: DATA PROCESSING AND FINANCIAL CALCULATIONS
> 
> Implement a reliable financial calculation engine.
> 
> Calculate:
> 
> Revenue growth =
> (Current revenue - Previous revenue) / Previous revenue × 100.
> 
> Profit margin =
> (Net profit / Revenue) × 100.
> 
> Profit change =
> (Current profit - Previous profit).
> 
> Handle negative values, zero denominators and missing data.
> 
> Use the previous available reported year for comparisons, but explicitly label non-consecutive comparisons.
> 
> Do not calculate balance-sheet ratios because assets and liabilities are not supplied.
> 
> Keep all calculations in JavaScript utility functions rather than embedding calculation logic inside UI components.
> 
> # PART 6: TECH STACK
> 
> Use:
> 
> Frontend:
> React + Vite.
> 
> Styling:
> Tailwind CSS.
> 
> Charts:
> Recharts.
> 
> Icons:
> Lucide React.
> 
> Data:
> Original JSON file.
> 
> Deployment:
> Vercel or Netlify.
> 
> Create a clean, modular architecture.
> 
> Use reusable components for:
> 
> KPI cards.
> Financial charts.
> Timeline events.
> Anomaly cards.
> Filing tables.
> Company profile.
> Business insights.
> 
> # PART 7: RESPONSIVENESS
> 
> The website must work perfectly on:
> 
> Desktop.
> Laptop.
> Tablet.
> Mobile.
> 
> Avoid horizontal overflow.
> 
> Ensure financial charts resize correctly.
> 
> Use a mobile-friendly navigation system.
> 
> Maintain readable text and accessible controls.
> 
> # PART 8: TESTING
> 
> Test all of the following:
> 
> JSON loads correctly.
> Duplicate records are detected.
> Revised accounts are handled correctly.
> Units are normalised.
> Missing financial years are shown.
> Negative profits are handled.
> Growth calculations are accurate.
> Zero denominators do not crash the application.
> Large values are formatted correctly.
> Long company names do not break the layout.
> All filters work.
> Charts display correctly.
> Mobile responsiveness works.
> 
> Compare all calculated results with the original JSON.
> 
> Create a data-validation report.
> 
> Do not claim tests passed unless they were actually executed.
> 
> # PART 9: FINAL OUTPUT
> 
> Deliver:
> 
> Complete working website.
> All React source code.
> Original JSON file.
> README.md.
> package.json.
> Installation instructions.
> Deployment instructions.
> Data-validation documentation.
> GitHub-ready project structure.
> 
> The website must be ready for public deployment.
> 
> # PART 10: WORKING METHOD
> 
> Work in the following order:
> 
> Step 1: Inspect and understand the original JSON.
> 
> Step 2: Produce a data-quality report.
> 
> Step 3: Design the website structure.
> 
> Step 4: Implement the financial calculation engine.
> 
> Step 5: Build the React dashboard.
> 
> Step 6: Implement anomaly detection.
> 
> Step 7: Test every calculation.
> 
> Step 8: Run and inspect the actual website.
> 
> Step 9: Fix errors and improve the UI.
> 
> Step 10: Prepare the final deployment.
> 
> Do not skip steps.
> 
> Do not fabricate data.
> 
> Do not produce a static mockup and call it a working application.
> 
> The final product should be accurate, visually impressive, simple to understand and suitable for a real FileSure customer.
> 
> Start by inspecting the provided filings.json file and reporting the data structure and detected anomalies before writing code.

\---

## 👤 You

> go

\---

