# Companies House KYB Risk Analysis

## Overview
SQL-based analysis of 598,277 UK companies from the Companies House register, identifying financial crime risk indicators relevant to Know Your Business (KYB) screening. Built using Python, pandas, SQLite, matplotlib and seaborn.

This project was built because Companies House data is a core tool in AML and KYB due diligence — I reference it daily in my compliance work at Savills and wanted to demonstrate the ability to analyse it programmatically at scale.

## Dataset
- **Source:** Companies House Basic Company Data (download.companieshouse.gov.uk)
- **File:** BasicCompanyData-2026-06-01-part7_7.csv
- **Records:** 598,277 companies
- **Columns:** 55 fields including company status, SIC codes, incorporation dates, country of origin, and up to 10 previous company names

## Key Findings

### Shell Company and Name Change Risk
- **2,118 companies** identified with 3 or more name changes — a classic obfuscation typology
- Companies previously named using sequential numbering (e.g. NEWINCCO 636, NEWINCCO 637) identified — a known shelf company indicator
- VTX Holdings and VTX Subco incorporated on the same date with sequential previous names — potential related entity structure

### Offshore Jurisdiction Risk
- **989 companies** registered from British Virgin Islands — the world's most prominent shell company jurisdiction
- **886 from Jersey, 408 from Isle of Man, 215 from Guernsey** — UK offshore tax havens
- **84 from Seychelles, 78 from Panama, 74 from Cayman Islands** — high risk offshore jurisdictions
- Total of 5 high risk offshore jurisdictions identified in top 15 foreign origin countries

### Financial Distress Risk
- **11,015 companies** currently in liquidation
- **43,519 companies** with active proposal to strike off
- Recently incorporated companies (post-2020) already in liquidation identified — accelerated failure is a financial crime indicator
- U.B. Shipping Liner Services Limited identified — Cayman Islands origin, shipping sector, in liquidation, no SIC code — multiple red flags in one entity

### Data Quality Finding
- Companies House uses em dashes in status fields (e.g. 'Active – Proposal to Strike off') rather than standard hyphens — discovered through DISTINCT value checking and corrected in queries

## SQL Queries Built
1. Company status breakdown across 598,277 companies
2. Companies with 3+ name changes
3. Companies in liquidation with name changes
4. Recently incorporated companies already in distress
5. Country of origin distribution
6. Offshore jurisdiction companies in financial distress
7. High risk company profiling using CASE WHEN statements

## Visualisations
- Foreign origin companies bar chart with high risk jurisdictions highlighted in red
- Company status distribution chart with financially distressed categories highlighted

## Tools and Libraries
- Python, pandas, SQLite, matplotlib, seaborn
- SQL — SELECT, FROM, WHERE, GROUP BY, HAVING, ORDER BY, LIMIT, CASE WHEN, LIKE, IS NOT NULL, DISTINCT

## Skills Demonstrated
- SQL database creation and querying at scale
- Financial crime typology identification from real company data
- Data quality investigation and correction
- KYB risk indicator analysis
- Python data visualisation
