<img width="1115" height="700" alt="supbaseDM" src="https://github.com/user-attachments/assets/7384ed3e-c478-4f2f-808a-e808b1c307a3" /># HubSpot CRM Pipeline & Deal Timeline
<img width="1401" height="787" alt="hubspotCRMdashboard" src="https://github.com/user-attachments/assets/5e4a7544-70fd-496b-a2e1-d79fc680369e" />
An automated data pipeline and Power BI dashboard that pulls live deal data from HubSpot CRM into a PostgreSQL database and tracks how long deals stay in each sales stage.
<img width="1115" height="700" alt="supbaseDM" src="https://github.com/user-attachments/assets/4cf14e4f-6e47-49e6-ac45-831a653a78fa" />
<img width="1762" height="580" alt="n8nworkflow" src="https://github.com/user-attachments/assets/80f60e3a-5a4a-4cdb-9b18-281af37ad4cd" />


## The Problem
Standard CRM reports show total pipeline value, but they make it hard to see which active deals are stalling. Exporting CSV files by hand breaks down as soon as deals move stages, and open deals without a close date get left out of cycle-time calculations.

## How It Works (Architecture)
1. **Extract & Load (HubSpot API → n8n → Supabase PostgreSQL):**
   - A scheduled **n8n** workflow pulls pipeline metadata, stage definitions, and deal records from the HubSpot CRM REST API.
   - Handles missing (`NULL`) dollar amounts and blank close dates safely before upserting records into **Supabase (PostgreSQL)** so re-runs never create duplicate rows.
2. **Data Warehouse Modeling (Star Schema):**
   - Built a 4-table star schema in PostgreSQL: `fact_deals` connected to `dim_stages`, `dim_pipelines`, and a pre-populated `dim_dates` table (`2020–2030`).
3. **Analytics & Visuals (Power BI Desktop):**
   - Connected Power BI to Supabase and wrote DAX measures for total pipeline value, closed-won revenue, open pipeline value, win rate, and average deal cycle length.
   - Used `COALESCE(close_date, TODAY())` so open deals without a close date still render accurately on the timeline up to the current date.
   - Built a dark-mode executive dashboard featuring Power BI's native Gantt chart (`Deal Lifecycle Timeline`) alongside stage-level pipeline breakdowns.

## Key Metrics Tracked
- **Total Pipeline Value:** Sum of all deal amounts across every funnel stage.
- **Closed Won Revenue:** Total revenue from won deals.
- **Open Pipeline Value:** Dollar value of active deals still in progress.
- **Win Rate %:** Won deals divided by all decided deals (`Closed Won` + `Closed Lost`).
- **Avg Deal Cycle (Days):** Average days from deal creation to close date (or today's date for open deals).

## Tech Stack
- **CRM Source:** HubSpot CRM API
- **Workflow Automation:** n8n
- **Database:** Supabase (PostgreSQL)
- **BI & Modeling:** Power BI Desktop (Power Query, Star Schema, DAX, Native Gantt Visual)
