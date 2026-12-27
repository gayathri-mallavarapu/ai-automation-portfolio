
# Project 01: Customer Enquiry Organizer

## Project Overview
A customer enquiry management tracker created using Google Sheets.

## Business Problem
Small businesses receive multiple customer enquiries. Managing them manually can be time-consuming and may lead to missed enquiries.

## Project Objective
To organize customer details, categorize enquiries, and track their current status.

## Tools Used
- Google Sheets
- Google Docs

## Key Features
- Customer information management
- Enquiry categorization
- Status tracking
- Organized customer records

## Project Demo
[Watch my project demo](https://drive.google.com/file/d/1vc8mUhOeBZiyD2dAbG1t7V0WjyT-AnN2/view?usp=sharing)

## Project Files
- Customer enquiry spreadsheet
- Project documentation PDF
- Project screenshot

## Project Type
Beginner-level manual project. This is not an AI-powered automation yet.

---

## Project 02: Customer Enquiry Automation

### Project Overview
An automated workflow built using n8n and Google Sheets to manage customer enquiries and update their statuses based on enquiry categories.

### Tools Used
- n8n
- Google Sheets

### Workflow Process
1. **Trigger:** Google Sheets Trigger detects when a new customer enquiry is added.
2. **Condition:** The IF node checks whether the enquiry category is "Pricing".
3. **Action:** If the condition is true, the Update Row node automatically changes the enquiry status from "New" to "In Progress".

### Testing
Successfully tested the workflow with multiple customer enquiries, including Rahul and Anjali.

### Project Outcome
- Reduced manual status updates.
- Improved enquiry tracking.
- Automated repetitive tasks using workflow integration.

### Limitation
Currently, only Pricing enquiries are automatically updated. Other enquiry categories are not processed by this workflow.

### Documentation
Project 02 - Customer Enquiry Automation.pdf

