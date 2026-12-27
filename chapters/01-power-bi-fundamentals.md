# Chapter 1 — Power BI Fundamentals, Architecture, and Tenants

**PL-300 | Microsoft Power BI Data Analyst Associate**

In this chapter, you'll learn how Power BI fits together, where different tasks happen, and how content gets shared and secured.

## Learning Objectives

By the end of this chapter, you should be able to:

- Explain the Power BI workflow.
- Identify the main Power BI components.
- Differentiate semantic models, reports, dashboards, and apps.
- Understand tenants, workspaces, capacities, and licenses.
- Explain the difference between Power Query and DAX.
- Identify storage modes and basic security concepts.
- Build your first Power BI visualization.

---

## 1.1 What Is Power BI?

Power BI is Microsoft's business intelligence and data visualization platform, integrated with Microsoft Fabric.

It helps organizations turn raw data into meaningful insights through interactive reports and dashboards.

### Running Example — Trailside Bikes

Imagine a fictional bicycle shop with multiple locations. The owner wants to answer three questions:

1. Which products sell best?
2. How much revenue does each store generate?
3. Are monthly sales increasing or decreasing?

Power BI helps answer these questions using data rather than guesswork.

---

## 1.2 The Six-Step Analyst Workflow

| Step | Action | Example |
|---|---|---|
| 1. Connect | Retrieve data | Import sales from Excel |
| 2. Prepare | Clean and transform data | Remove unwanted spaces |
| 3. Model | Create relationships and calculations | Connect sales and products |
| 4. Visualize | Build interactive visuals | Create a revenue chart |
| 5. Publish and Share | Distribute insights | Share reports with managers |
| 6. Maintain | Refresh and secure content | Update sales data regularly |

**Remember:** Connect → Prepare → Model → Visualize → Share → Maintain.

---

## 1.3 Power BI Components

| Component | Primary Purpose |
|---|---|
| Power BI Desktop | Free Windows application for preparing data, building models, writing DAX, and designing reports |
| Power BI Service | Online platform for creating, publishing, sharing, managing, and refreshing content |
| Power BI Mobile | Access and interact with published content on mobile devices |
| Power BI Report Server | Host and manage reports on-premises |

### Which tool should you use?

- Build a data model → Power BI Desktop.
- Share a report with your team → Power BI Service.
- Check sales while traveling → Power BI Mobile.
- Host reports on-premises → Power BI Report Server.

> Exam Tip: Dashboards are created in the Power BI Service, not Power BI Desktop.

---

## 1.4 The Building Blocks of Power BI

### Semantic Model

Formerly called a dataset, a semantic model is the reusable data foundation behind Power BI reports.

It includes:

- Tables and columns
- Relationships
- Measures and calculations
- Business logic
- Security rules

One semantic model can support multiple reports.

For example, the Finance and Sales teams can use the same Total Revenue measure without creating separate versions of the calculation.

### Star Schema

A star schema is a recommended modeling approach in Power BI.

| Table Type | Purpose | Example |
|---|---|---|
| Fact | Records measurable business events | Sales |
| Dimension | Describes business entities | Products, Stores, Calendar |

A simple star schema:

```mermaid
flowchart TD
    Products --> Sales
    Stores --> Sales
    Calendar --> Sales
```

Example relationship:

`Products[ProductID] (1) → Sales[ProductID] (*)`

One product can appear in many sales transactions.

### Reports, Dashboards, and Apps

| Item | Purpose | Example |
|---|---|---|
| Visual | A single graphical representation | Revenue bar chart |
| Report | One or more interactive analysis pages | Monthly sales analysis |
| Dashboard | Single-page overview in the Service | Executive KPI summary |
| App | Published collection of selected content | Management reporting package |

**Remember:**

- Semantic model = Data foundation
- Visual = Individual chart
- Report = Detailed analysis
- Dashboard = Quick overview
- App = Organized distribution

> Exam Tip: A dashboard can contain tiles from multiple reports and semantic models.

---

## 1.5 Tenants, Workspaces, Capacity, and Licenses

### Understanding the Architecture

| Term | Meaning |
|---|---|
| Tenant | The organization's overall Microsoft Fabric environment and administrative policies |
| Workspace | A collaborative area for creating and managing content |
| Capacity | Computing resources that support workloads |
| License | The capabilities available to an individual user |

### Real-World Example

Trailside Bikes has:

- One organizational tenant.
- A Sales workspace.
- A Finance workspace.
- Reports and semantic models inside each workspace.
- Employees with different permissions and licenses.

### Licensing

| License or Capacity | Key Takeaway |
|---|---|
| Free | Personal use and viewing appropriately shared content in eligible capacity |
| Power BI Pro | Publish, share, and collaborate in standard workspaces |
| Premium Per User (PPU) | Per-user access to additional Premium capabilities |
| Fabric Capacity | Dedicated computing resources for organizational workloads |

Eligible Fabric F64 or higher capacity and existing Power BI Premium capacity can allow authorized Free users to consume shared Power BI content.

PPU workspace consumers generally require a PPU license.

> Remember: A license provides capabilities. Permissions determine which content a person can access.

### Workspace Roles

| Role | Responsibilities |
|---|---|
| Admin | Manage workspace settings, access, and content |
| Member | Manage content and publish or update workspace apps |
| Contributor | Create, edit, and delete workspace content |
| Viewer | View and interact with content without workspace editing rights |

A Contributor can update an existing workspace app if the Admin delegates that permission.

> Exam Tip: Give users only the permissions necessary to perform their responsibilities.

---

## 1.6 Power Query vs. DAX

Power Query and DAX solve different problems.

| Power Query | DAX |
|---|---|
| Uses the M language | Uses Data Analysis Expressions |
| Prepares and transforms data | Creates calculations |
| Removes unwanted rows | Calculates totals and averages |
| Corrects data types | Creates dynamic KPIs |
| Combines data sources | Performs time intelligence |
| Commonly runs during refresh | Measures evaluate when requested |

**Memory Trick:** Power Query prepares the ingredients. DAX calculates the results.

### Calculated Columns vs. Measures

| Calculated Column | Measure |
|---|---|
| Produces a value for each row | Produces a calculation based on filter context |
| Calculated during refresh in Import models | Evaluated on demand |
| Values stored in Import models | Results calculated as needed |
| Useful for categories and slicers | Useful for dynamic KPIs |

Examples:

**Calculated column:**

```dax
Sale Amount =
Sales[Quantity] * Sales[UnitPrice]
```

**Measure:**

```dax
Total Revenue =
SUMX(Sales, Sales[Quantity] * Sales[UnitPrice])
```

> Exam Tip: If a calculation must change when users select a slicer, a measure is usually the appropriate choice.

---

## 1.7 Hands-On Lab — Trailside Bikes

### Objective

Create a simple Power BI report that calculates total sales revenue.

### Step 1 — Enter Data

Open Power BI Desktop.

Select **Home → Enter data**.

Name the table `Sales`.

| SaleID | Product | Quantity | UnitPrice |
|---|---|---:|---:|
| S101 | Helmet | 2 | 35 |
| S102 | Bike Lock | 3 | 20 |
| S103 | Light | 4 | 15 |

### Step 2 — Prepare the Data

Select **Transform data**.

In Power Query:

- Set Quantity to Whole Number.
- Set UnitPrice to Fixed Decimal Number.
- Trim unnecessary spaces from text columns.
- Select Close & Apply.

### Step 3 — Create a Measure

Select **New measure**.

```dax
Total Revenue =
SUMX(
    Sales,
    Sales[Quantity] * Sales[UnitPrice]
)
```

### Step 4 — Create Visualizations

Create a Card displaying Total Revenue.

**Expected result: $190**

Create a bar chart using:

- Category: Product
- Value: Total Revenue

Expected results:

| Product | Revenue |
|---|---:|
| Helmet | $70 |
| Bike Lock | $60 |
| Light | $60 |
| Total | $190 |

### Challenge

Add a slicer for Product.

Select Helmet.

The revenue card should display **$70**.

Why? The measure responds to the selected filter context.

---

## 1.8 Power BI Storage Modes

| Storage Mode | How It Works | Best Use |
|---|---|---|
| Import | Copies data into the semantic model | Fast interactive analysis |
| DirectQuery | Sends queries to the underlying data source | Situations requiring current source data or where importing is impractical |
| Dual | Can behave as Import or DirectQuery, depending on the query | Supporting composite models |
| Direct Lake | Accesses supported Delta tables in Fabric OneLake | Large Fabric-based analytics solutions |

### Important Differences

- Import data must be refreshed to reflect source updates.
- DirectQuery performance depends heavily on the underlying source.
- Direct Lake requires supported Microsoft Fabric infrastructure.
- DirectQuery does not automatically guarantee real-time results.

> Exam Tip: Choose a storage mode based on data freshness, data volume, performance, and infrastructure requirements.

---

## 1.9 Security and Permissions

### Row-Level Security (RLS)

RLS restricts which rows of data authorized users can see.

Example:

Trailside Bikes has two regions:

- North
- South

The North regional manager should only see North sales.

The South regional manager should only see South sales.

RLS makes this possible without creating a separate report for each manager.

### Build Permission

Build permission allows authorized users to create new reports and other supported content using an existing semantic model.

### Important Security Rules

- Workspace permissions control user capabilities.
- RLS controls visibility of model rows.
- Build permission supports reuse of semantic models.
- RLS restricts workspace Viewers, not Admins, Members, or Contributors with model editing access.
- Hiding pages or visuals is not a reliable security control.
- Never publish confidential business data publicly.

> Exam Tip: When a question asks how to restrict rows for different users, think RLS.

---

## 1.10 Data Refresh and Gateways

Power BI reports need accurate and current data.

### Refresh

A refresh updates imported semantic model data from its underlying sources.

### On-Premises Data Gateway

A gateway provides a secure connection between supported data sources within a private network and Microsoft cloud services.

Example:

Trailside Bikes keeps its sales database on a local server.

Its gateway allows the Power BI Service to access that database for supported refreshes or queries.

**Remember:** Gateway = Bridge between cloud services and private-network data sources.

---

## 1.11 PL-300 Quick Reference

| If the question asks about... | Think... |
|---|---|
| Cleaning data | Power Query |
| Dynamic calculations | DAX measures |
| Reusable business logic | Semantic model |
| Connecting tables | Relationships |
| Recommended model structure | Star schema |
| Interactive analysis | Report |
| Single-screen KPI monitoring | Dashboard |
| Distributing content | App |
| Team collaboration | Workspace |
| Restricting data rows | RLS |
| Reusing a semantic model | Build permission |
| Updating imported data | Refresh |
| Connecting to local data | Gateway |
| Querying the underlying source | DirectQuery |

---

## 1.12 Knowledge Check

Try answering these questions before looking at the answers.

### Question 1

A product column contains unnecessary spaces. Which tool should you use?

- A. DAX
- B. Power Query
- C. Dashboard
- D. RLS

### Question 2

A revenue calculation must change when a user selects a store. What should you create?

- A. Measure
- B. Workspace
- C. Static text box
- D. Gateway

### Question 3

Two departments need to use the same revenue calculation in different reports. What should they reuse?

- A. Dashboard tile
- B. Mobile application
- C. Semantic model
- D. CSV export

### Question 4

An executive wants a single page containing KPIs from multiple reports. What should you create?

- A. Dashboard
- B. Calculated column
- C. Workspace role
- D. Power Query transformation

### Question 5

An organization needs to distribute selected reports together to managers. What should it publish?

- A. Measure
- B. Power BI app
- C. Relationship
- D. Gateway

### Question 6

Regional managers should only see transactions from their assigned regions. Which feature should you implement?

- A. Hide report pages
- B. Change chart colors
- C. Row-Level Security
- D. Remove slicers

### Question 7

An analyst needs to create a new report from an existing semantic model. Which permission is relevant?

- A. Build
- B. Capacity
- C. Refresh
- D. Gateway

### Question 8

Which storage mode sends queries to the underlying data source when needed?

- A. Import
- B. DirectQuery
- C. Dashboard
- D. PPU

### Question 9

Which workspace role can view reports without editing workspace content?

- A. Admin
- B. Member
- C. Contributor
- D. Viewer

### Question 10

What normally makes changes in a source available to an imported semantic model?

- A. Renaming the report
- B. Pinning a visual
- C. Refreshing the model
- D. Creating a workspace

---

## 1.13 Answer Key

| Question | Answer | Explanation |
|---|---|---|
| 1 | B | Power Query cleans and transforms data. |
| 2 | A | Measures respond to filter context. |
| 3 | C | A semantic model provides reusable calculations and business logic. |
| 4 | A | Dashboards provide single-screen KPI monitoring. |
| 5 | B | Apps distribute curated Power BI content. |
| 6 | C | RLS restricts access to model rows. |
| 7 | A | Build permission supports creating content from an existing model. |
| 8 | B | DirectQuery queries the underlying source. |
| 9 | D | Viewers consume content without workspace editing rights. |
| 10 | C | Refresh updates imported model data. |

**Personal study goal: Score at least 9 out of 10 before moving forward.**

---

## 1.14 Chapter Completion Checklist

- [ ] I understand the six-step Power BI workflow.
- [ ] I can explain Desktop, Service, and Mobile.
- [ ] I understand semantic models and star schemas.
- [ ] I can differentiate reports, dashboards, and apps.
- [ ] I understand workspace roles and licenses.
- [ ] I can explain Power Query versus DAX.
- [ ] I understand calculated columns and measures.
- [ ] I understand basic storage modes.
- [ ] I understand RLS and Build permission.
- [ ] I completed the Trailside Bikes mini-lab.
- [ ] I completed the knowledge check.

---

## 1.15 Official Learning Resources

Continue studying with Microsoft Learn:

- [Official PL-300 Exam Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)
- [Power BI Service Fundamentals](https://learn.microsoft.com/en-us/power-bi/service-basic-concepts)
- [Power BI Workspace Roles](https://learn.microsoft.com/en-us/power-bi/collaborate-share/service-roles-new-workspaces)
- [Power BI Licensing](https://learn.microsoft.com/en-us/power-bi/fundamentals/service-features-license-type)
- [Power BI Calculation Options](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-calculations-options)
- [Row-Level Security](https://learn.microsoft.com/en-us/power-bi/desktop-rls)
- [Direct Lake Overview](https://learn.microsoft.com/en-us/fabric/fundamentals/direct-lake-create-lakehouse)

---

## What's Next?

**Chapter 2 — Connecting to Data and Power Query**

We will explore data sources, data profiling, transformation techniques, cleaning, merging, and appending queries.

---

*An independent PL-300 learning resource created for aspiring data analysts. Examples and practice questions are original educational materials, not actual Microsoft certification exam questions.*
