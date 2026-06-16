# PowerWatchSA Console-Based Monitoring System

# Overview
PowerWatchSA is a console-based loadshedding monitoring and impact tracking system built using Python.
The system allows users to:

Track power outages
Monitor impact on community members
Generate reports and summaries


# Features Included

# Outage Management

Log new loadshedding outages
Automatically generate unique Log IDs
Capture:

Date
Area
Block
Stage
Scheduled vs actual times


Automatically calculates overrun time


# Alert System

Detects outages with overruns > 30 minutes
Flags vulnerable community members such as:

Medical patients
Clinics


Displays alerts when risk is detected


# Impact Reporting

Tracks impacts linked to outage logs
Automatically generates impact entries for vulnerable members
Stores:

Impact type (Medical, Financial, etc.)
Description of impact
Financial loss (if applicable)




# Data Analysis
# View Flagged Logs

Displays all outages where overrun > 30 minutes

# Block Summary

Shows impact per area and block
Links outages to affected community members

# Complaint Report

Shows only affected members and their impacts
Filters by significant overruns


# Financial Reporting

Calculates total financial losses from impact reports
Ignores non-financial entries (N/A)


# Input Validation

Ensures correct date format (YYYY-MM-DD)
Handles invalid user input gracefully


# Menu-Driven Interface
The system uses a simple console menu:
1. Log Outage
2. View Flagged Logs
3. View Block Summary
4. View Financial Losses
5. Generate Complaint Report
6. Exit


# Data Structure
The system stores data using Python dictionaries:
# CommunityMembers
Stores all registered users and businesses:

ID
Name
Area & Block
Vulnerability status


# OutageLog
Tracks all power outages:

Log ID
Area, Block, Stage
Scheduled vs Actual times
Overrun
Monitor


# ImpactReports
Links outages to real-world impacts:

Impact ID
Member affected
Description
Financial loss


# Key Functions

log_outage() → Records a new outage
calculate_overrun() → Calculates delay time
flag_vulnerable_alerts() → Detects at-risk members
generate_complaint_report() → Displays impacts
calculate_financial_loss() → Sums financial damages


# How to Run
Requirements:

Python 3 installed

Run the program:
Shellpython app.py``Show more lines

# Example Workflow

Select Log Outage
Enter outage details
System calculates overrun
Alerts triggered (if >30 mins)
Impact reports generated automatically
View reports from main menu


# Project Structure
PowerWatchSA/
│
├── PowerWatchSA.py


# Technologies Used

Python 3
Built-in libraries only (no external dependencies)


# Future Improvements

Graphical User Interface (GUI)
Database (SQLite / PostgreSQL)
Excel export
Real-time monitoring dashboard
Web application version


# Summary
PowerWatchSA is a simple but powerful console system that helps:
✔ Track power outages
✔ Monitor community impact
✔ Generate reports
✔ Identify at-risk individuals