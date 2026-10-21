NewsGuard Databricks Dashboard Requirements
Business Objective

Build a proactive dealer-risk monitoring platform that helps CLS Risk Officers identify, prioritize, investigate, and monitor adverse media events affecting dealerships, owners, principals, guarantors, affiliates, dealer groups, parent companies, and related entities.

The dashboard should focus on:

Early risk detection
Critical event alerting
Dealer investigation
Risk trend monitoring
Storyline tracking
Entity resolution
Alert prioritization

The dashboard should not initially function as a dealership master-data repository or consolidated dealer profile solution.

Dashboard Architecture
Page 1 - Priority Alert Command Center
Purpose

Provide a real-time view of all events requiring immediate attention.

Top KPI Section

Display:

Critical Events
High Events
Material Events
Open Alert Candidates
Watchlist Dealers with New Events
Non-Watchlist Dealers with New Material Events
Priority Alert Table

Display:

Severity
Dealer Name
Dealer ID
Internal Risk Tier
Watchlist Flag
Risk Category
Risk Subcategory
Headline
Source Name
Publication Date
Matched Entity
Match Path
Recommended Action
Source URL

Default sort order:

Plain Text
Critical
High
Medium
Low
Newest Events
Material Event Trend

Chart:

Plain Text
Date
Severity
Count

View:

Plain Text
7 Days
30 Days
90 Days
180 Days
Risk Category Distribution

Categories:

Plain Text
Financial & Lending
Litigation
Regulatory
Reputation
Criminal
Operational
Real Estate
Catastrophic
Source Distribution

Show:

Plain Text
News Outlets
Litigation
Secretary of State
Social Media
Public Web
Highest Risk Dealers

Display:

Plain Text
Dealer
Material Events
Critical Events
High Events
Current Risk Score
Latest Event Date
Filters
Date
Severity
Risk Category
Source Type
Watchlist Flag
State
Internal Risk Tier
Page 2 - Dealer Search and Investigation
Purpose

Allow a risk officer to investigate a single dealer.

Search Options

Support search by:

Dealer ID
Dealer Name
DBA
Principal
Guarantor
Related Entity
Dealer Risk Summary

Display:

Risk Score
Highest Severity
Material Event Count
Critical Event Count
High Event Count
Latest Event Date
Watchlist Status
Dealer Risk Trend

Line Chart

Plain Text
Date
Risk Score

Views:

Plain Text
30 Days
90 Days
180 Days
All Time
News Category Trend

Stacked Chart

Plain Text
Date
Risk Category
Count
Severity Trend

Stacked Chart

Plain Text
Date
Severity
Count
Dealer News Timeline

Display:

Date
Severity
Risk Score
Risk Category
Headline
Source
Source Type
Matched Entity
Exposure Type
Storyline Stage
Action
URL

Newest first.

Storyline View

Display:

Storyline ID
Event Cluster ID
Storyline Stage
Canonical Item
Event Date
Severity
Additional Material Information Flag
Headline

Track progression from:

Plain Text
Early Signal
Initial Report
Corroboration
Escalation
Procedural Update
Resolution
Correction
Recurrence
Page 3 - Emerging Risk Monitoring
Purpose

Identify dealers whose risk is increasing before becoming Critical.

Largest Risk Score Increase

Display:

Dealer
Prior Score
Current Score
Score Increase
Latest Event
New Non-Watchlist Risk Events

Display:

Dealer
Date
Event
Severity
Category
Action
Early Warning Indicators

Display events involving:

Title Delays
Payoff Complaints
Inventory Movement
Vendor Complaints
Store Closure Signals
New Litigation
Ownership Events
Guarantor Exposure
Property Access Issues
Escalating Storylines

Show:

Plain Text
Previous Stage
Current Stage

Examples:

Plain Text
Early Signal → Corroboration
Corroboration → Escalation
Escalation → Resolution
Multi-Source Corroboration

Show events reported by multiple sources.

Example:

Plain Text
Social Media
+
News Outlet
+
Litigation
Page 4 - Risk and News Analytics
Purpose

Understand portfolio-wide media activity.

Reports
Material vs Non-Material Events
Events by Risk Category
Events by Risk Subcategory
Events by Source Type
Events by Source Reliability
Watchlist vs Non-Watchlist Events
Direct vs Indirect Exposure
One-Hop vs Multi-Hop Matches
Severity by Internal Risk Tier
Recommended Action Distribution
Ownership Event Distribution
Catastrophic Event Distribution
Page 5 - Alert and Data Quality Center
Purpose

Monitor platform quality and alert effectiveness.

Alert Analytics

Display:

Alert Count
Alerts by Severity
Alerts by Category
Alerts by Source
Alerts by Recommended Action
Duplicate Monitoring

Display:

Exact Duplicates
Syndicated Reposts
Same Event Different Coverage
Canonical Events
Supporting Events
Storyline Monitoring

Display:

Event Clusters
Storyline Counts
Storyline Progression
Events Adding New Information
Entity Matching Quality

Display:

Match vs No Match
Match Confidence Distribution
Match Path Distribution
Direct Exposure
Indirect Exposure
Relationship Hop Counts
Data Quality Checks

Display:

Missing Labels
Duplicate Item IDs
Duplicate URLs
Invalid Dealer References
Rows Excluded from Analytics
Genie Agent Objective

A risk officer should be able to ask questions in natural language.

Examples:

Alerts
Plain Text
Which dealers have Critical events today?
Plain Text
Show all active alerts.
Plain Text
Show dealers requiring urgent collateral review.
Dealer Investigation
Plain Text
Why is dealer D000123 considered high risk?
Plain Text
Show all litigation involving this dealer.
Plain Text
Show all guarantor related events.
Trends
Plain Text
Which dealers had the largest risk increase in 90 days?
Plain Text
Show new non-watchlist dealers with material events.
Storylines
Plain Text
Show storylines currently in escalation stage.
Plain Text
Which event clusters have multiple sources?
Ownership Events
Plain Text
Show ownership or succession related events.
Plain Text
Show guarantor divorce related alerts.
Plain Text
Show principal death events affecting dealerships.
Alert Logic

An event becomes a Priority Alert when:

Plain Text
keep_for_dashboard = true
AND
match_status = Matched
AND
material_risk_flag = true
AND
severity IN (Critical, High)

Alert payload should include:

Dealer Name
Severity
Risk Score
Risk Category
Headline
Source
Matched Entity
Match Path
Publication Date
Recommended Action
Source URL
Demo Flow
Open Priority Alert Command Center
Show today's Critical events
Select dealer from Dealer Search page
Display dealer risk trend
Display category trend
Display storyline timeline
Ask Genie:
Plain Text
Why is this dealer high risk?
Show alert recommendation
Show source URL
Show duplicate handling without inflating counts

This design stays aligned with the team's Databricks-focused approach using dashboards, Genie, and alerts rather than a complex custom application.