
# AI-Powered iOS Crash Analysis & Jira Automation

An AI-assisted engineering automation solution that converts Firebase crash notification emails into structured crash records and automatically creates Jira tickets for developer investigation.

## 1. Project Overview

Designed and implemented an automated crash analysis and issue-tracking workflow using Google Gemini Studio workflows, Google Sheets, Google Apps Script, and Jira REST APIs.

The objective is to reduce manual crash-report analysis, improve crash visibility, and ensure developers receive actionable crash-related tasks without repetitive manual intervention.

The workflow executes twice daily — every morning and evening.

## 2. System Architecture

The automation pipeline follows this sequence:

```text
┌────────────────────────────────────┐
│    Firebase Crash Notification    │
│               Emails               │
└──────────────────┬─────────────────┘
                   │
                   ▼
┌────────────────────────────────────┐
│        Google Gemini Studio        │
│             Workflow               │
│                                    │
│         Ask Gemini Skills          │
│         AI Crash Analysis          │
└──────────────────┬─────────────────┘
                   │
                   ▼
┌────────────────────────────────────┐
│       Crash Information            │
│          Extraction                │
│                                    │
│ Bundle ID | Date | Title           │
│ Description | Platform | Metadata  │
└──────────────────┬─────────────────┘
                   │
                   ▼
┌────────────────────────────────────┐
│           Google Sheets            │
│                                    │
│      Structured Crash Records      │
│      Append New Entries            │
└──────────────────┬─────────────────┘
                   │
                   ▼
┌────────────────────────────────────┐
│        Google Apps Script          │
│        Engineering Assistant      │
│                                    │
│       Code-Based Automation        │
└──────────────────┬─────────────────┘
                   │
                   ▼
┌────────────────────────────────────┐
│            Jira REST API           │
│                                    │
│       Automated Ticket Creation   │
└──────────────────┬─────────────────┘
                   │
                   ▼
┌────────────────────────────────────┐
│         Development Team           │
│                                    │
│      Crash Investigation & Fix     │
└────────────────────────────────────┘

       Scheduled Execution:
          Morning & Evening
```

## 3. End-to-End Workflow

### Step 1: Firebase Crash Email Collection

Firebase sends crash notification emails containing information about application crashes.

The workflow processes these emails twice daily, in the morning and evening, to identify and collect crash-related information.

### Step 2: AI-Powered Crash Analysis

Google Gemini Studio workflows, using Ask Gemini skills, analyze the crash notification emails and extract relevant information.

The extracted information includes:

- Application Bundle Identifier
- Crash Date
- Crash Title
- Crash Description
- Platform (iOS)
- Other available crash-related metadata

This converts unstructured email information into structured crash records.

### Step 3: Google Sheets Integration

After extracting the crash information, the workflow pushes structured data into a designated Google Sheet.

Each execution appends new crash information at the bottom of the sheet, maintaining a centralized record of processed crash reports.

Google Sheets acts as an intermediate data store for the automation pipeline.

### Step 4: Google Apps Script Automation

To avoid unnecessary Gemini token consumption for deterministic operations, Google Apps Script handles downstream automation.

A dedicated Apps Script project, organized under an Engineering Assistant setup, contains the required integration logic and Jira API configuration.

Its responsibilities include:

- Reading structured crash records from Google Sheets.
- Preparing Jira issue details.
- Managing Jira API authentication.
- Triggering Jira REST API requests.
- Handling ticket creation responses.

### Step 5: Automated Jira Ticket Creation

Google Apps Script invokes the Jira REST API to create crash-related development tickets using the extracted information.

Once successfully created, tickets become available in Jira for developers to review, investigate, prioritize, and resolve.

### Step 6: Developer Execution

Developers can start their investigation using automatically created Jira tickets instead of manually reviewing Firebase crash emails and creating tickets themselves.

## 4. Technology Stack

| Technology | Purpose |
|---|---|
| Google Gemini Studio | AI workflow orchestration |
| Ask Gemini Skills | Crash information analysis and extraction |
| Firebase Crash Reporting | Crash notification source |
| Google Sheets | Structured crash data storage |
| Google Apps Script | Code-based automation |
| Jira REST API | Automated issue creation |
| iOS | Application crash platform |

## 5. My Contributions

- Designed the end-to-end AI-assisted crash automation architecture.
- Created Gemini Studio workflows for scheduled crash email processing.
- Used Ask Gemini skills to extract structured crash information.
- Integrated Google Sheets as an intermediate data store.
- Implemented Google Apps Script for deterministic processing and Jira integration.
- Integrated Jira REST APIs for automated ticket creation.
- Separated AI-based analysis from code-based execution to minimize unnecessary LLM usage.
- Established twice-daily automated execution.

## 6. Engineering Benefits

- Reduced manual effort in crash email analysis.
- Automated structured crash information extraction.
- Centralized crash records in Google Sheets.
- Reduced repetitive Jira ticket creation.
- Reduced unnecessary LLM usage by delegating deterministic tasks to Apps Script.
- Improved visibility and availability of crash-related development tasks.
- Enabled developers to begin investigating reported crashes more efficiently.

## 7. Project Execution Model

The workflow operates twice daily:

**Morning Execution**
- Processes available Firebase crash notifications.
- Extracts crash details using Gemini.
- Updates Google Sheets.
- Triggers Jira ticket creation through Apps Script.

**Evening Execution**
- Processes subsequent crash notifications.
- Extracts and records additional crash information.
- Triggers the Jira integration workflow.

## 8. Project Scope & Security

This repository documents the architecture, integration approach, workflow, and engineering contributions.

It does not contain proprietary company source code, Firebase email contents, production credentials, Jira API tokens, internal project identifiers, or confidential application information.

The implementation uses AI-assisted analysis for information extraction and code-based automation for structured data processing and Jira integration.

---

**Project Focus:** Generative AI | Mobile Engineering | Workflow Automation | Engineering Productivity
