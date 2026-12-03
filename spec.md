PPE Request Manager

Purpose
Construction workers often times need to replace their PPE, such as; hard hats, safety glasses, gloves, vests, and hearing protection. The PPE Request Manager will allow workers to submit requests and will then allow supervisors to approve, or deny, and also track them.

Users
Worker
- Submits PPE replacement requests, by emailing the supervisor the pdf form created by the prompts the app give you.
- records if they took from current PPE

Supervisor
- Reviews current stalk, requests and approves order requests.

Safety Manager
- Tracks and manages recording of PPE current stock, requests, and compliance.
- Informed when new stalk comes in and hands out PPE.
  
Inputs
- Employee name
- photo of current PPE and an explination of its condintion
- PPE type
- Quantity needed to be ordered
- Reason for request
- personal measurements/sizing.
- Urgency level
- What task they were doing to cause this (for future tracking and work place corrections)

Rules
- They have to answer each question
- Each request will receive an ID.
- New requests start as Pending.
- Managers can approve or deny requests.
- When a request is approved, it can be marked Completed/Fullfilled.
- Requests tally up in amounts of item types needed (if the manger feels they need to make a order in bulk)

Outputs
- Request confirmation
- Request status
- Request History
- Open requests list
- Report of Approval
- reports current stock

Screens

Home Screen
- Allows to overview dashboard

Submit Request Screen
- Workers enter request detail

Request Tracking Screen
- Track existing requests

Approval Screen
- Managers approve or deny requests.

Reports Screen
- Displays request startistics.

Platform and Structure

Web App

Files:
* index.html
* style.css
* script.js
* AGENTS.md
* spec.md

Out of Scope
- Inventory management
- Payroll
- Purchasing
- Vendor Management

Validation Plan

Test1: Submit complete request.

Expected: Request saved successfully.

Test 2: Leave required field blank.

Expected: Validation error displayed.

Test 3: Approve request.

Expected: Status changes to Approved.

Test 4: Deny request.

Expected: Status changes to Denied.

Test 5: Complete request.

Expected: Status changes to Fulfilled.

Test 6: Submit multiple requests.

Expected: Unique IDs assigned.

Team Split Responsibilities:
Isaiah Garcia: Worker submission interface.

Kaylen Turley: Request tracking and approval features.

Jose Pinillos: Reports, testing, validation.
