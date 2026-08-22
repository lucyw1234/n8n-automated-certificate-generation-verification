# Automated Certificate Generation & Verification with n8n

> Turn one approved row in Google Sheets into a personalised certificate, a unique QR verification link, a PDF and an automated email.

This project is an end-to-end certificate automation system built with **n8n and Google Workspace**.

It was built to solve a simple operational problem:

**Certificate issuing should not require someone to manually create, download, rename, upload and email every certificate.**

Once a graduate is approved in Google Sheets, the workflow handles the rest.

---

## What This Automation Does

The workflow automates the certificate lifecycle from approval to delivery and verification.

```text
                    ┌─────────────────────┐
                    │    Google Sheets    │
                    │  Certificate Record │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │ Approval + Duplicate │
                    │      Check          │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │ Prepare Certificate │
                    │       Data          │
                    └──────────┬──────────┘
                               │
                ┌──────────────┴──────────────┐
                ▼                             ▼
       ┌──────────────────┐          ┌──────────────────┐
       │ Verification     │          │ Generate QR Code │
       │ Record           │          └────────┬─────────┘
       └──────────────────┘                   │
                                              ▼
                                    ┌──────────────────┐
                                    │ Upload QR Code   │
                                    │ to Google Drive  │
                                    └────────┬─────────┘
                                             │
                                             ▼
                                    ┌──────────────────┐
                                    │ Google Slides    │
                                    │ Certificate      │
                                    └────────┬─────────┘
                                             │
                                             ▼
                                    ┌──────────────────┐
                                    │ Personalise      │
                                    │ Certificate      │
                                    └────────┬─────────┘
                                             │
                                             ▼
                                    ┌──────────────────┐
                                    │ Insert QR Code   │
                                    └────────┬─────────┘
                                             │
                                             ▼
                                    ┌──────────────────┐
                                    │ Export PDF       │
                                    └────────┬─────────┘
                                             │
                              ┌──────────────┴──────────────┐
                              ▼                             ▼
                    ┌──────────────────┐          ┌──────────────────┐
                    │ Google Drive     │          │ Gmail            │
                    │ Store PDF        │          │ Email Graduate   │
                    └──────────────────┘          └────────┬─────────┘
                                                           │
                                                           ▼
                                                 ┌──────────────────┐
                                                 │ Update Sheet     │
                                                 │ Mark as Sent     │
                                                 └──────────────────┘


The Problem

Certificate issuing often involves the same repetitive work:

Check whether a student completed the programme.
Create their certificate.
Add their name and completion details.
Generate a verification QR code.
Add the QR code to the certificate.
Export the certificate as PDF.
Save the certificate.
Email it to the student.
Record that it was sent.
Provide a way for employers or institutions to verify it.

Doing this manually for a few students is manageable.

Doing it for hundreds of graduates becomes an operational problem.

This workflow removes most of that manual work.

What Happens After Approval?

The administrator only needs to update the certificate record.

For example:

Certificate Status = APPROVED

The workflow detects the change and starts the certificate issuing process.

It then:

validates the record
prepares the student data
creates the verification record
generates a unique QR code
creates a copy of the certificate template
personalises the certificate
inserts the QR code
exports the certificate as PDF
stores the PDF
emails the graduate
updates the original record

The goal is simple:

Approve once. Let the workflow handle the rest.

Key Features
Automated Certificate Generation

Certificates are generated from a reusable Google Slides template.

The original template remains untouched.

For every graduate, the workflow creates a new certificate copy.

Personalized Certificate Data

The workflow dynamically inserts information such as:

Student name
Completion date
Certificate ID
Verification URL

The certificate template uses placeholders such as:

{{FULL_NAME}}
{{COMPLETION_DATE}}
{{CERTIFICATE_ID}}
{{VERIFICATION_URL}}
{{QR_CODE}}
Unique Certificate IDs

Every certificate receives a unique identifier.

Example:

FMT-VA-2026-001
FMT-VA-2026-002
FMT-VA-2026-003

The Certificate ID connects the student's:

Google Sheet record
       ↓
Certificate
       ↓
QR Code
       ↓
Verification URL
       ↓
Verification record

This creates a traceable certificate lifecycle.

QR Code Verification

Every certificate contains a QR code.

The QR code points to a unique verification URL.

Example:

https://your-domain.com/verify/FMT-VA-2026-001

When someone scans the certificate, they are taken to the verification page for that specific certificate.

The verification page can display information such as:

Student name
Programme
Completion date
Certificate ID
Verification status

This means the QR code does not simply point to a generic webpage.

It points to the specific certificate being verified.

Google Sheets as the Control Centre

The main Google Sheet acts as the operational control panel.

A typical structure is:

Column	Purpose
Full Name	Graduate's name
Email	Graduate's email
Programme	Training programme
Cohort	Cohort information
Completion Date	Programme completion date
Certificate ID	Unique certificate identifier
Certificate Status	Controls eligibility
Certificate URL	Stored certificate location
Email Status	Prevents duplicate sending
Date Sent	Records delivery date

The workflow watches the certificate status.

A certificate is processed when:

Certificate Status = APPROVED

The workflow also checks:

Email Status ≠ Sent

This prevents accidental duplicate certificate emails.

Certificate Verification Database

A separate Google Sheet can store the public verification records.

Example:

Certificate ID	Student Name	Programme	Completion Date	Status
FMT-VA-2026-001	Student One	Virtual Assistant Training Programme	21 August 2026	APPROVED
FMT-VA-2026-002	Student Two	Virtual Assistant Training Programme	21 August 2026	APPROVED

This creates a simple certificate verification database without requiring a traditional database platform.

Technology Stack
Technology	Purpose
n8n	Workflow automation
Google Sheets	Certificate records and verification data
Google Slides	Certificate template and personalisation
Google Drive	QR code and certificate storage
Google Slides API	QR code insertion
Gmail	Certificate delivery
QR Code API	QR code generation
Website	Public certificate verification
Workflow Architecture

The automation is divided into several logical stages.

1. Trigger

The Google Sheets Trigger watches for certificate updates.

2. Eligibility Check

The workflow checks:

Certificate Status = APPROVED

and:

Email Status ≠ Sent

Only eligible certificates continue.

3. Data Preparation

Student information is normalised into a consistent structure.

4. Verification Record

The certificate information is written to the verification sheet.

5. QR Generation

A QR code is generated using the certificate's unique verification URL.

6. Certificate Creation

A copy of the Google Slides certificate template is created.

7. Personalisation

The student's information replaces the template placeholders.

8. QR Insertion

The QR code is inserted into the certificate using the Google Slides API.

9. PDF Export

The completed certificate is exported as a PDF.

10. Storage

The PDF is uploaded to Google Drive.

11. Email Delivery

Gmail sends the certificate to the graduate.

12. Record Update

The original Google Sheet is updated with:

Email Status = Sent
Date Sent = [date]
Certificate URL = [URL]
What You Get

This repository provides:

Ready-to-import n8n workflow

A sanitised workflow template that can be imported directly into n8n and configured with your own accounts.

Google Sheets structure

The required spreadsheet structure is documented so you can recreate the system.

Certificate template instructions

Instructions for preparing a Google Slides certificate with the required placeholders.

QR verification architecture

A clear explanation of how the QR code connects a physical or digital certificate to its verification page.

Configuration guide

Instructions for replacing the example IDs, credentials and URLs with your own.

Architecture documentation

A breakdown of how the complete system works from trigger to certificate delivery.

Requirements

Before importing the workflow, you will need:

An n8n instance
A Google account
Google Sheets
Google Slides
Google Drive
Gmail
A certificate Google Slides template
A public certificate verification page
A QR code generation service
Google Slides Template

The certificate template should contain the required placeholders.

Example:

{{FULL_NAME}}

{{COMPLETION_DATE}}

{{CERTIFICATE_ID}}

{{VERIFICATION_URL}}

{{QR_CODE}}

The placeholders are used by the automation to identify where dynamic information belongs.

Do not change the placeholder names unless you also update the workflow.

Certificate ID Structure

A certificate ID should be unique for every certificate.

A simple structure is:

ORG-PROGRAMME-YEAR-SEQUENCE

Example:

FMT-VA-2026-001

Where:

FMT = Organisation
VA = Programme
2026 = Year
001 = Certificate sequence

The exact format can be changed to suit your organisation.

The important rule is:

Never issue two certificates with the same Certificate ID.

Installation
1. Clone or download the repository

Download the workflow from:

workflow/
2. Import the workflow into n8n

Open n8n and import the JSON workflow.

3. Connect your credentials

Connect your own:

Google Sheets credentials
Google Drive credentials
Google Slides credentials
Gmail credentials
4. Configure Google Sheets

Replace the example spreadsheet with your own certificate management sheet.

5. Configure Google Slides

Replace the example presentation with your own certificate template.

6. Configure Google Drive

Choose the folders where QR codes and certificates should be stored.

7. Configure verification

Replace the example verification domain:

https://your-domain.com/verify/

with your own verification URL.

8. Test

Create a test student record.

Set:

Certificate Status = APPROVED

Then verify that:

the certificate is generated
the information is correct
the QR code works
the PDF is created
the email arrives
the verification page displays the correct student
the Google Sheet is updated
the certificate is not sent twice
Important Security Note

The workflow in this repository is designed to be reusable.

Do not publish:

API keys
OAuth tokens
private student information
private Google Drive files
production credentials
private spreadsheet IDs
private certificate templates

Before publishing your workflow, replace production identifiers with placeholders.

Customisation

The system can be adapted for:

Training academies
Online courses
Coaching programmes
Bootcamps
Workshops
Professional development programmes
Employee training
Certification programmes
Events

The same architecture can be reused anywhere an organisation needs to issue and verify certificates at scale.

Why This Architecture?

The system deliberately uses tools many small organisations already understand.

Instead of introducing a complex database and custom backend immediately, Google Sheets acts as the operational data layer while n8n handles the automation.

This keeps the system:

easy to understand
easy to maintain
inexpensive to operate
simple for non-technical administrators

The verification layer can later be moved to a dedicated database or application as the organisation grows.

Project Status

Production-tested workflow

The architecture has been tested across the complete certificate lifecycle:

Approval
→ Verification Record
→ QR Generation
→ Certificate Personalisation
→ QR Insertion
→ PDF Export
→ Storage
→ Email Delivery
→ Verification
→ Status Update
Built With

n8n + Google Workspace + QR Verification

Designed as a reusable automation architecture for organizations that issue certificates at scale.

License

This project is provided as a reusable reference implementation.

Review and configure all credentials, URLs, spreadsheet IDs and storage locations before using it in production.


### Then save it

At the bottom, click:

**Commit changes**

For the commit message, use:

```text
Create project documentation and architecture overview

Then click Commit changes.
