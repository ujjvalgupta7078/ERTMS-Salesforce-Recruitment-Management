# Enterprise Recruitment & Talent Management System (ERTMS)

A Salesforce-based recruitment management application designed to manage the complete hiring lifecycle, including candidates, job openings, applications, interview scheduling, hiring decisions, role-based access, automation, reports, and dashboards.

## Project Overview

ERTMS provides a centralized recruitment platform for recruiters and hiring managers. The system helps manage candidates, departments, job openings, job applications, interview stages, and final hiring decisions while enforcing business rules and role-based access.

## Core Objects

### Candidate
Stores candidate information such as:
- Email
- Phone
- Current Company
- Current CTC
- Expected CTC
- Experience
- Notice Period
- Skills
- Resume Link
- Candidate Status

### Department
Stores organizational department information:
- Department Name
- Department Code

### Job Opening
Stores job vacancy information:
- Job Title
- Department
- Employment Type
- Experience Required
- Job Description
- Job Status
- Location
- Minimum Salary
- Maximum Salary

### Application
Represents a candidate's application for a specific job opening:
- Candidate
- Job Opening
- Applied Date
- Application Status
- Interview Date
- Interview Type
- Interview Feedback
- Final Decision
- Recruiter Notes

## Recruitment Workflow

Typical recruitment lifecycle:

Applied → Screening → Shortlisted → Interview → Selected / Rejected

Each Application maintains its own recruitment status, allowing the same candidate to apply for multiple job openings independently.

## Automation

The project includes Salesforce Flows for recruitment automation:

- **Application Auto Screening**
  Automates initial application screening logic.

- **Application Interview Scheduling**
  Supports interview scheduling when an application reaches the interview stage.

- **Interview Date 1 Day Reminder**
  Provides interview reminder automation.

- **Application Candidate Status Sync**
  Handles candidate/application status-related automation according to configured business logic.

## Validation Rules

Business validation is implemented to maintain data quality:

- Candidate experience cannot be negative.
- Maximum Salary cannot be less than Minimum Salary.
- Interview Date is required when Application Status is Interview.
- Interview Type is required when Application Status is Interview.

## Security & Access Control

The project uses:

- Salesforce Role Hierarchy
- Profiles
- Permission Sets
- Organization-Wide Defaults
- Grant Access Using Hierarchies

### Recruiter Access

Recruiters can manage recruitment records based on configured permissions.

### Hiring Manager Access

Hiring Managers have restricted business access:

| Object | View | Create | Edit | Delete |
|---|---|---|---|---|
| Candidate | Yes | No | No | No |
| Department | Yes | No | No | No |
| Job Opening | Yes | No | Yes | No |
| Application | Yes | No | Yes | No |

This allows Hiring Managers to review candidates and departments while updating job openings, interviews, feedback, and hiring decisions.

## Reports

The system contains recruitment reports including:

- All Applications
- Application Status Report
- Applications by Job Opening
- Candidate Recruitment Pipeline
- Interview Candidates

## Dashboard

The Recruitment Dashboard provides visual analytics for:

- Total Applications
- Interview Candidates
- Application Status Distribution
- Candidate Recruitment Pipeline
- Applications by Job Opening

## Sample Data

The demo environment includes:

- 4 Departments
- 6 Job Openings
- 11 Candidates
- 16 Applications

## Salesforce Metadata Included

This repository contains Salesforce metadata for:

- Custom Objects
- Custom Fields
- Validation Rules
- Flows
- Permission Sets
- Page Layouts
- Custom Tabs
- Recruitment Management Lightning App

## Technologies Used

- Salesforce Platform
- Salesforce Lightning Experience
- Salesforce Flow Builder
- Salesforce Security Model
- Salesforce Reports & Dashboards
- Salesforce CLI
- Visual Studio Code
- Git
- GitHub

## Project Structure

```text
force-app/
└── main/
    └── default/
        ├── applications/
        ├── flows/
        ├── layouts/
        ├── objects/
        ├── permissionsets/
        └── tabs/