# Certificate Automation Architecture

## Overview

This project automates the complete certificate issuance process for FlowMate Talent using n8n, Google Sheets, Google Slides, Google Drive, Gmail and a certificate verification system.

The goal is simple:

> A student is approved in Google Sheets → n8n generates their personalized certificate → creates a unique QR code → inserts it into the certificate → exports the certificate as a PDF → stores the certificate → emails it to the student → records the certificate for verification.

This removes most of the manual work involved in issuing certificates.

---

# System Architecture

```text
                         ┌──────────────────────┐
                         │     Google Sheets     │
                         │                      │
                         │ Student information  │
                         │ Certificate status   │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │   n8n Trigger        │
                         │                      │
                         │ Watches for approved │
                         │ certificate updates  │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │ Eligibility Check    │
                         │                      │
                         │ Status = APPROVED   │
                         │ Email not sent       │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │ Prepare Certificate  │
                         │ Data                 │
                         │                      │
                         │ Name                 │
                         │ Programme            │
                         │ Date                 │
                         │ Certificate ID       │
                         │ Verification URL     │
                         └──────────┬───────────┘
                                    │
                    ┌───────────────┴───────────────┐
                    │                               │
                    ▼                               ▼
          ┌──────────────────┐            ┌──────────────────┐
          │ Verification     │            │ Generate QR Code  │
          │ Record            │            │                  │
          │                  │            │ QR points to      │
          │ Google Sheets    │            │ verification URL │
          └──────────────────┘            └────────┬─────────┘
                                                   │
                                                   ▼
                                         ┌──────────────────┐
                                         │ Upload QR Code   │
                                         │ to Google Drive  │
                                         └────────┬─────────┘
                                                  │
                                                  ▼
                                         ┌──────────────────┐
                                         │ Share QR Image   │
                                         │ publicly         │
                                         └────────┬─────────┘
                                                  │
                                                  ▼
                                         ┌──────────────────┐
                                         │ Copy Certificate │
                                         │ Template         │
                                         └────────┬─────────┘
                                                  │
                                                  ▼
                                         ┌──────────────────┐
                                         │ Personalize      │
                                         │ Google Slides    │
                                         │                  │
                                         │ Name             │
                                         │ Date             │
                                         │ Certificate ID   │
                                         └────────┬─────────┘
                                                  │
                                                  ▼
                                         ┌──────────────────┐
                                         │ Insert QR Code   │
                                         │ into certificate │
                                         └────────┬─────────┘
                                                  │
                                                  ▼
                                         ┌──────────────────┐
                                         │ Export Slides    │
                                         │ as PDF           │
                                         └────────┬─────────┘
                                                  │
                              ┌───────────────────┴──────────────────┐
                              │                                      │
                              ▼                                      ▼
                    ┌──────────────────┐                    ┌──────────────────┐
                    │ Upload PDF       │                    │ Rename PDF       │
                    │ to Drive         │                    │ Binary           │
                    └────────┬─────────┘                    └────────┬─────────┘
                             │                                       │
                             │                                       ▼
                             │                              ┌──────────────────┐
                             │                              │ Gmail             │
                             │                              │                  │
                             │                              │ Email certificate │
                             │                              │ to student       │
                             │                              └────────┬─────────┘
                             │                                       │
                             └───────────────────┬───────────────────┘
                                                 │
                                                 ▼
                                      ┌─────────────────────┐
                                      │ Update Google Sheet │
                                      │                     │
                                      │ Email Status        │
                                      │ Date Sent           │
                                      │ Certificate URL     │
                                      └─────────────────────┘

1. Student Data Source

The workflow starts with a Google Sheet.

The main sheet contains information such as:

Field	Purpose
Full Name	Student's name
Email	Student's email address
Programme	Training programme completed
Cohort	Training cohort
Completion Date	Date of completion
Certificate ID	Unique certificate identifier
Certificate Status	Controls whether a certificate should be issued
Email Status	Prevents duplicate emails
Date Sent	Records when the certificate was sent
Certificate URL	Stores the generated PDF location

The administrator only needs to update the student's certificate status to:

APPROVED

The automation handles the remaining process.

2. Certificate Eligibility Check

The Google Sheets Trigger watches for certificate status changes.

The workflow then checks two conditions:

Certificate Status = APPROVED

and

Email Status != Sent

Both conditions must be true.

This prevents the workflow from sending certificates to students who have not been approved and prevents accidental duplicate emails.

3. Certificate Data Preparation

The Prepare Certificate Data node creates a clean data structure that the rest of the workflow can use.

Example:

{
  "studentName": "Lucy",
  "programme": "Virtual Assistant Training Programme",
  "studentEmail": "student@example.com",
  "completionDate": "21 August 2026",
  "certificateId": "FMT-VA-2026-002",
  "certificateStatus": "APPROVED",
  "verificationUrl": "https://example.com/verify/FMT-VA-2026-002"
}

Keeping this data in one place makes the workflow easier to maintain.

4. Certificate ID

Every certificate needs a unique identifier.

Example:

FMT-VA-2026-001
FMT-VA-2026-002
FMT-VA-2026-003

The Certificate ID becomes the connection between:

The student's certificate
The QR code
The verification page
The verification database
The Google Sheet record

The ID should never be reused for another student.

5. Verification URL

The Certificate ID is included in the verification URL.

Example:

https://example.com/verify/FMT-VA-2026-002

When someone scans the QR code, they are taken to this URL.

The verification page uses the Certificate ID to retrieve the correct certificate information.

For example:

FMT-VA-2026-002
        ↓
Verification page
        ↓
Student Name
Programme
Completion Date
Certificate Status

This means the QR code does not need to contain the student's personal information.

It only needs to contain the verification URL.

6. Verification Database

The workflow writes certificate information to a separate Google Sheets verification tab.

Example:

Certificate ID	Student Name	Programme	Completion Date	Status
FMT-VA-2026-001	Valarie	Virtual Assistant Training Programme	21 August 2026	APPROVED
FMT-VA-2026-002	Lucy	Virtual Assistant Training Programme	21 August 2026	APPROVED

The verification website uses this data to display the correct certificate information.

This creates a simple certificate verification system without requiring a separate database.

7. QR Code Generation

n8n generates a QR code using the student's verification URL.

Example:

https://example.com/verify/FMT-VA-2026-002

The QR code is generated as an image and temporarily uploaded to Google Drive.

The image is then made publicly accessible so Google Slides can insert it into the certificate.

8. Certificate Template

The certificate is created in Google Slides.

The template contains placeholders such as:

{{FULL_NAME}}
{{COMPLETION_DATE}}
{{CERTIFICATE_ID}}
{{VERIFICATION_URL}}
{{QR_CODE}}

The automation replaces the text placeholders with the student's actual information.

The QR code is inserted separately as an image.

9. Template Copying

The workflow does not modify the original certificate template.

Instead, it creates a copy for every student.

Example:

FLOWMATE VA TALENT CERTIFICATE
                ↓
Copy
                ↓
FlowMate_VA_Certificate_Lucy_FMT-VA-2026-002

This protects the master certificate design from accidental changes.

10. Certificate Personalization

The Google Slides API replaces the placeholders with real student information.

For example:

{{FULL_NAME}}

becomes:

Lucy

and:

{{CERTIFICATE_ID}}

becomes:

FMT-VA-2026-002

The same process replaces the completion date and verification URL.

11. QR Code Placement

The QR code is inserted into the certificate using the Google Slides API.

The workflow controls:

QR code size
Horizontal position
Vertical position
Certificate slide
QR image URL

This allows the QR code to be positioned precisely inside the designated QR frame on the certificate.

The QR code remains unique for every certificate.

12. PDF Generation

Once the certificate has been personalized, Google Slides exports the completed presentation as a PDF.

The result is the student's final certificate.

Example filename:

Flowmate Talent Certificate - Lucy - FMT-VA-2026-002.pdf
13. Certificate Storage

The generated PDF is uploaded to a Google Drive folder.

This creates a permanent copy of the certificate that the organization can access later.

The workflow also records the certificate URL in the main Google Sheet.

14. Email Delivery

The generated certificate is attached to an automated Gmail message.

The email includes:

Student's name
Congratulations message
Certificate ID
Certificate of Completion
PDF attachment

The student receives the certificate without an administrator manually sending each email.

15. Final Google Sheets Update

After the certificate has been generated and sent, the workflow updates the student's record.

Typical values include:

Email Status: Sent
Date Sent: 21 August 2026
Certificate URL: [Google Drive certificate URL]

This gives the administrator a clear record of what has already been issued.

16. Duplicate Protection

The workflow checks:

Email Status != Sent

before generating the certificate.

Once the certificate is successfully sent, the workflow changes the status to:

Sent

This prevents the same certificate from being emailed repeatedly when the Google Sheet changes.

17. End-to-End Flow

The complete process is:

Administrator approves student
            ↓
Google Sheets detects update
            ↓
Check eligibility
            ↓
Prepare student data
            ↓
Create verification record
            ↓
Generate unique QR code
            ↓
Upload QR image
            ↓
Copy certificate template
            ↓
Replace certificate placeholders
            ↓
Insert QR code
            ↓
Export certificate as PDF
            ↓
Store PDF in Google Drive
            ↓
Attach PDF to Gmail
            ↓
Send certificate to student
            ↓
Update Google Sheet
            ↓
Student scans QR code
            ↓
Verification page opens
            ↓
Certificate details are displayed
18. Technologies Used
Technology	Role
n8n	Automation engine
Google Sheets	Student data and certificate records
Google Slides	Certificate template and personalization
Google Drive	QR and certificate storage
Gmail	Automated certificate delivery
Google Slides API	Dynamic QR placement
QR Server API	QR code generation
Verification website	Public certificate verification
19. What This Automation Solves

Without automation, an administrator would need to:

Find the approved student.
Create or edit the certificate.
Enter the student's name.
Enter the completion date.
Enter the Certificate ID.
Generate a QR code.
Add the QR code to the certificate.
Export the certificate.
Rename the PDF.
Upload the certificate.
Email the student.
Record that the certificate was sent.

The automation turns this into:

Approve student → Automation handles the rest.
20. Design Principle

The system separates certificate creation from certificate verification.

The PDF is the student's certificate.

The QR code provides a second layer of trust by allowing anyone with the certificate to verify its information online.

The Certificate ID acts as the unique key connecting the certificate, QR code and verification record.

21. Important Deployment Note

This repository contains an n8n workflow template.

The workflow references Google services and credentials that belong to the original deployment.

When importing this workflow into another n8n instance, the user must connect their own:

Google Sheets credentials
Google Drive credentials
Google Slides credentials
Gmail credentials
Google resources
Certificate template
Verification website

Credentials should never be committed to GitHub.

The workflow should be treated as a reusable blueprint rather than a ready-to-run deployment.

22. Security Considerations

Never publish:

OAuth tokens
API keys
Google service account credentials
Private spreadsheet URLs
Private Drive links
Student email addresses
Student personal information

Use environment-specific credentials and resources when deploying the workflow for a new organization.

23. Customization Points

The workflow can be adapted for:

Schools
Training academies
Bootcamps
Professional certification programmes
Corporate training
Online courses
Workshops
Conferences

The certificate design can be changed without rebuilding the entire automation.

The verification website can also be changed independently from the n8n workflow.

24. Expected Result

Once configured correctly, an administrator should only need to mark an eligible student as:

APPROVED

The system then handles certificate generation, QR creation, verification registration, PDF storage and email delivery automatically.

The result is a repeatable certificate issuing system that reduces manual work and creates a more professional graduate experience.


Then click **Commit changes**.

### What this document does

This is not just documentation for you. It explains the **architecture to another automation builder** so they can understand why every major node exists.

After you commit it, we move to:

**Step 4B → `docs/setup.md`**

That one will be the practical installation guide: **import JSON → connect credentials → configure Google Sheet → configure Slides → configure Drive → configure Gmail → configure verification URL → test → go live.**
Sure let's go to step 4B: docs/setup.md
Step 4B: Create docs/setup.md

In your GitHub repository:

Open the docs folder.
Click Add file → Create new file.
Name the file:
setup.md
Paste the entire content below:
# Setup Guide

This guide explains how to import, configure and deploy the certificate automation workflow in n8n.

The workflow is designed as a reusable template. You must connect your own Google accounts, files, folders and verification website before using it in production.

---

# 1. Requirements

Before importing the workflow, prepare:

- An n8n instance
- A Google account
- Google Sheets
- Google Slides
- Google Drive
- Gmail
- A certificate verification webpage
- A Google Slides certificate template
- A Google Sheet containing student information

You do not need to recreate the workflow from scratch.

Import the workflow from:

```text
workflows/certificate-automation.json
2. Import the Workflow

Open your n8n instance.

Go to:

Workflows

Then choose:

Import from File

Select:

workflows/certificate-automation.json

After importing, open the workflow and review every node before activating it.

The imported workflow contains the complete automation structure.

3. Connect Google Credentials

The workflow uses several Google services.

You will need to connect your own credentials.

Required credentials:

Google Sheets
Google Drive
Google Slides
Gmail

Do not use credentials from another person's n8n instance.

4. Prepare the Main Google Sheet

Create a Google Sheet for certificate issuance.

The main sheet should contain the information required by the workflow.

Recommended columns:

Column	Example
Full Name	Lucy Njuguna
Email	student@example.com
Programme	Virtual Assistant Training Programme
Cohort	August 2026
Completion Date	21 August 2026
Certificate ID	FMT-VA-2026-001
Certificate Status	APPROVED
Certificate URL	
Email Status	
Date Sent	

The exact column names matter because the n8n expressions reference them.

If you rename a column, update the corresponding expressions in the workflow.

5. Prepare Certificate IDs

Each certificate must have a unique Certificate ID.

Example:

FMT-VA-2026-001
FMT-VA-2026-002
FMT-VA-2026-003

A recommended structure is:

ORGANIZATION-PROGRAMME-YEAR-SEQUENCE

For example:

FMT-VA-2026-001

where:

FMT = FlowMate Talent
VA = Virtual Assistant
2026 = Certificate year
001 = unique certificate number

The Certificate ID must be unique.

Never assign the same Certificate ID to two different students.

6. Create the Verification Sheet

Create a second tab in the same Google Spreadsheet.

Recommended tab name:

Certificate Verification

Use these columns:

Certificate ID	Student Name	Programme	Completion Date	Status
FMT-VA-2026-001	Student One	Virtual Assistant Training Programme	21 August 2026	APPROVED

The automation writes verification records into this sheet.

The verification website can then use the Certificate ID to retrieve the correct record.

7. Build the Certificate Template

Create the certificate in Google Slides.

The template should contain the required design elements and text placeholders.

Use these exact placeholders:

{{FULL_NAME}}
{{COMPLETION_DATE}}
{{CERTIFICATE_ID}}
{{VERIFICATION_URL}}

If using automated QR insertion, include:

{{QR_CODE}}

as the QR placeholder.

Do not change the spelling of the placeholders unless you also update the n8n workflow.

8. Prepare the Certificate Template

The original certificate should remain untouched.

The workflow creates a copy of the template for each student.

For example:

MASTER CERTIFICATE TEMPLATE
        ↓
Student certificate copy
        ↓
Flowmate Talent Certificate - Lucy - FMT-VA-2026-002.pdf

This prevents the master certificate from being overwritten.

9. Prepare Google Drive Folders

Create folders for:

Certificate QR Codes

and:

Issued Certificates

The workflow stores QR images and completed certificate PDFs in these locations.

Replace the folder IDs in the imported workflow with the IDs from your own Google Drive.

10. Find a Google Drive Folder ID

Open the required Google Drive folder.

The URL will look similar to:

https://drive.google.com/drive/folders/XXXXXXXXXXXXXXXX

The section after /folders/ is the folder ID.

Example:

XXXXXXXXXXXXXXXX

Use this ID in the relevant Google Drive node.

11. Configure the Google Sheets Trigger

Open:

Watch for Eligible Update

Select your Google Sheets credential.

Then select:

Document

and:

Sheet

The trigger should watch the column responsible for certificate approval.

For example:

Certificate Status

The workflow is designed to react when a student's certificate status becomes:

APPROVED
12. Configure the Eligibility Check

The node:

Eligible And Not Sent?

contains two checks.

First:

Certificate Status = APPROVED

Second:

Email Status != Sent

Both conditions should remain enabled.

This prevents certificates from being generated for unapproved students.

It also prevents duplicate certificate emails.

13. Configure Prepare Certificate Data

The:

Prepare Certificate Data

node converts the spreadsheet information into the fields used by the rest of the workflow.

It prepares:

studentName
programme
studentEmail
completionDate
certificateId
certificateStatus
verificationUrl

Review the expressions carefully after importing the workflow.

The most important mappings are:

Full Name → studentName
Email → studentEmail
Programme → programme
Completion Date → completionDate
Certificate ID → certificateId
Certificate Status → certificateStatus
14. Configure the Verification URL

The verification URL follows this structure:

https://YOUR-DOMAIN.com/verify/CERTIFICATE-ID

Example:

https://flowmateva.com/verify/FMT-VA-2026-001

Replace the domain in:

Prepare Certificate Data

with the domain where your verification page is hosted.

The same URL is used by the QR code.

15. Configure the QR Code Generator

The:

Generate QR Code

node generates a QR image from the verification URL.

The QR data should point to:

verificationUrl

not directly to the PDF.

This is important.

The QR code should open the verification page first.

For example:

QR Code
   ↓
https://flowmateva.com/verify/FMT-VA-2026-001
   ↓
Verification page
   ↓
Certificate details
16. Configure QR Code Storage

The:

Upload QR Code

node uploads the generated QR image to Google Drive.

Select your own:

Google Drive credential

and:

QR Code folder

The QR image must be accessible to Google Slides when the workflow inserts it.

17. Configure QR Code Sharing

The:

Share QR Code

node makes the QR image readable.

The workflow uses:

Role: Reader
Type: Anyone

This allows Google Slides to retrieve the QR image.

If your organization's security policy does not allow public Drive files, replace this architecture with another publicly accessible image-hosting method.

18. Configure the Certificate Template Copy

Open:

Copy Certificate Template

Select the Google Drive credential connected to your account.

Replace the template file ID with your own Google Slides certificate template ID.

The template ID is found in the Google Slides URL:

https://docs.google.com/presentation/d/XXXXXXXXXXXXXXXX/edit

The section between /d/ and /edit is the presentation ID.

19. Configure Certificate Personalization

The:

Personalize Certificate

node replaces the certificate placeholders.

For example:

{{FULL_NAME}}

becomes:

Lucy Njuguna

and:

{{CERTIFICATE_ID}}

becomes:

FMT-VA-2026-002

Check that every placeholder in the Google Slides template matches the workflow.

20. Configure QR Placement

The QR insertion process uses the Google Slides API.

The relevant nodes are:

Find QR Placeholder
Extract QR Placeholder
Insert QR Into Certificate

The QR position is controlled using EMU measurements.

The important values are:

width
height
translateX
translateY

These control the QR code's:

Size
Horizontal position
Vertical position

If the QR code needs to be moved, adjust these values rather than manually changing each generated certificate.

21. Configure PDF Export

The:

Export the personalized certificate as PDF

node converts the completed Google Slides certificate into a PDF.

The export uses:

application/pdf

The output becomes the certificate that will eventually be emailed to the student.

22. Configure Certificate Storage

The:

Upload Certificate PDF

node uploads the generated PDF to Google Drive.

Select your own certificate folder.

The filename can include:

Certificate ID
Student Name

Example:

FMT-VA-2026-002 - Lucy.pdf
23. Configure PDF Rename

The:

Rename Binary

node changes the PDF filename before it is attached to Gmail.

Example:

Flowmate Talent Certificate - Lucy - FMT-VA-2026-002.pdf

This makes the attachment easier for students to identify.

24. Configure Gmail

Open:

Email Certificate to Student

Connect your Gmail credential.

The recipient should come from:

studentEmail

The subject should include the student's name and Certificate of Completion.

The PDF generated by the workflow should be attached to the email.

Before going live, send test certificates to an internal test email address.

25. Configure Final Google Sheets Update

The:

Mark Certificate Sent

node updates the original student record.

Recommended fields:

Email Status = Sent
Date Sent = current date
Certificate URL = generated PDF URL

This creates an audit trail for issued certificates.

26. Configure Verification Website

The certificate verification website must contain a route such as:

/verify/FMT-VA-2026-001

The website should:

Read the Certificate ID from the URL.
Query the verification data source.
Find the matching Certificate ID.
Display the student's certificate information.
Show whether the certificate is valid.

Example:

https://example.com/verify/FMT-VA-2026-002

The page should display information similar to:

Certificate Verified

Certificate ID
FMT-VA-2026-002

Student
Lucy Njuguna

Programme
Virtual Assistant Training Programme

Completion Date
21 August 2026

Status
APPROVED
27. Test the Verification System

Before sending a real certificate:

Add a test student.
Give the student a unique Certificate ID.
Add the student to the verification sheet.
Generate the certificate.
Scan the QR code.
Confirm that the correct verification page opens.
Confirm that the student's name is correct.
Confirm that the programme is correct.
Confirm that the date is correct.
Confirm that the Certificate ID matches.

Do not move to production until the QR verification works correctly.

28. End-to-End Test

Run one complete test.

Use a test student with a test email address.

Set:

Certificate Status = APPROVED

Then confirm:

✓ n8n detects the approved student
✓ Eligibility check passes
✓ Certificate data is prepared
✓ Verification record is created
✓ QR code is generated
✓ QR code is inserted
✓ Certificate is personalized
✓ PDF is generated
✓ PDF is uploaded
✓ Email is sent
✓ PDF is attached
✓ Google Sheet is updated
✓ QR code scans successfully
✓ Verification page shows the correct student
29. Production Checklist

Before activating the workflow, verify:

Google
 Google Sheets credential connected
 Google Drive credential connected
 Google Slides credential connected
 Gmail credential connected
Spreadsheet
 Main sheet columns are correct
 Certificate IDs are unique
 Certificate Status is configured
 Email Status is configured
 Verification sheet exists
Certificate
 Master certificate template exists
 Placeholders are correct
 QR placeholder is correctly positioned
 Certificate design is final
 PDF export works
QR
 QR generation works
 QR image is accessible
 QR points to the correct domain
 QR opens the correct certificate
 QR data matches the certificate
Email
 Gmail credential works
 Student email mapping is correct
 Email subject is correct
 Email body is correct
 PDF attachment works
Verification
 Verification page is live
 Certificate ID lookup works
 Student details are correct
 Status is displayed correctly
 Invalid Certificate IDs are handled
30. Going Live

After successful testing:

Turn on the n8n workflow.
Add the real student records.
Assign unique Certificate IDs.
Confirm the students who are eligible.
Change their certificate status to:
APPROVED

The automation will handle the certificate issuing process.

31. Important: Change These Values After Import

The GitHub workflow is a template.

Before using it, replace the original deployment's resources with your own.

At minimum, review:

Google Sheet ID
Google Sheet tab
Google Slides template ID
Google Drive folder IDs
Verification domain
Google credentials
Gmail credential

Do not blindly activate the imported workflow.

Always run a test certificate first.

32. Recommended Deployment Process

For a new organization, use this order:

1. Create Google Sheet
2. Create verification sheet
3. Create certificate template
4. Create Drive folders
5. Build verification page
6. Import n8n workflow
7. Connect Google credentials
8. Replace resource IDs
9. Configure verification URL
10. Test QR generation
11. Test certificate generation
12. Test PDF export
13. Test email
14. Test QR verification
15. Run end-to-end test
16. Activate workflow
33. Architecture Summary

The automation follows this principle:

APPROVE
   ↓
GENERATE
   ↓
VERIFY
   ↓
DELIVER
   ↓
RECORD

The administrator approves the certificate.

n8n handles the repetitive work.

The student receives the finished certificate.

Anyone can scan the QR code and verify the certificate.

The organization retains a record of what was issued.

34. Final Note

This workflow is intentionally built from commonly available Google services and n8n nodes.

It can be adapted to different organizations by replacing:

Certificate design
Google Sheet
Google Drive folders
Google credentials
Email branding
Certificate ID format
Verification domain

The underlying automation pattern remains the same.


Then click **Commit changes**.

### Your `docs/` folder should now look like this

```text
docs/
├── architecture.md
└── setup.md

Next is Step 4C: docs/troubleshooting.md. That one is particularly important for your GitHub project because it will document the actual problems we encountered while building this system, including QR placeholder errors, invalid Google Slides object IDs, missing node references, PDF/binary issues and verification problems.

Sure let's go to troubleshooting.md
docs/troubleshooting.md

Paste the following into your GitHub file:

# Troubleshooting Guide

This guide covers the most common problems you may encounter when setting up or running the certificate automation workflow.

---

## 1. Certificate is not generated

### Symptoms

The Google Sheets row is marked as approved, but no certificate is generated.

### Check

1. Open the n8n workflow.
2. Check the `Watch for Eligible Update` node.
3. Confirm the Google Sheet trigger is connected to the correct spreadsheet.
4. Confirm the correct sheet/tab is selected.
5. Confirm the workflow is Active.
6. Check that the certificate status matches the value expected by the workflow.

### Expected value

The workflow currently expects:

```text
APPROVED

If your spreadsheet uses another value such as Approved, Ready or Completed, update the condition in:

Eligible And Not Sent?
2. Certificate is generated but the email is not sent
Symptoms

The certificate PDF is created successfully, but the student does not receive an email.

Check

Open:

Email Certificate to Student

Confirm:

The Gmail credential is connected.
The student's email exists in the Google Sheet.
The studentEmail field is mapped correctly.
The certificate PDF reaches the Gmail node as binary data.

The workflow uses the student's email from the Email column.

3. QR code is missing from the certificate
Symptoms

The certificate is generated but the QR code does not appear.

Check

The Google Slides template must contain the QR placeholder:

{{QR_CODE}}

The placeholder must exist as text inside a Google Slides element.

The workflow searches the presentation for this placeholder using:

Find QR Placeholder

and:

Extract QR Placeholder

If the placeholder was deleted or renamed, the workflow will not be able to locate it.

Fix

Open the certificate template and make sure the placeholder is exactly:

{{QR_CODE}}

Do not add spaces or change the spelling.

4. Error: "Could not find {{QR_CODE}} in the presentation"
Cause

The workflow cannot find the QR placeholder in the copied Google Slides presentation.

Fix

Check the original certificate template.

Make sure:

{{QR_CODE}}

exists on the correct slide.

Also make sure the template being copied by:

Copy Certificate Template

is the correct Google Slides file.

5. Error: "Referenced node doesn't exist"
Cause

An n8n expression references a node name that does not exist in the imported workflow.

For example:

$('Code').item.json.qrObjectId

If the actual node is named:

Extract QR Placeholder

the expression will fail.

Fix

Check the exact node name before using an expression.

For example:

$('Extract QR Placeholder').item.json.qrObjectId

Node names are important in n8n expressions.

If you rename a node, review any expressions that reference it.

6. Error: Invalid Google Slides object ID
Example
The object ID should start with a word character
Cause

Google Slides has strict requirements for object IDs.

An ID such as:

qr_FMT -VA-2026-003_2058

contains an invalid space.

Fix

Create an object ID using only:

letters
numbers
underscores
hyphens
colons

A safe pattern is:

qr_FMT_VA_2026_003_2058

The workflow should generate the object ID rather than relying on a manually entered value.

7. QR code is generated but cannot be scanned
Possible causes

The QR code may contain:

an incorrect verification URL
a private URL
a broken website route
a temporary URL
a URL that returns a 404 page
Check

Open the value generated by:

verificationUrl

It should look similar to:

https://yourdomain.com/verify/FMT-VA-2026-001

Open the URL directly in an incognito/private browser window.

If the page does not load without being logged in, the QR verification system is not publicly accessible.

Important

Always test the QR code using a phone that is not logged into the website's administration system.

The goal is to confirm that a graduate or employer can scan the certificate and immediately view the verification page.

8. Verification page shows the wrong student
Cause

The verification page is using hardcoded certificate information instead of retrieving the certificate from the verification database.

Correct architecture

The QR code should contain only the certificate verification URL.

For example:

https://yourdomain.com/verify/FMT-VA-2026-001

The verification page should then use the Certificate ID to retrieve:

Student Name
Programme
Completion Date
Certificate Status

from the verification data source.

Do not

Do not hardcode individual student names into the verification page.

9. Verification page returns 404
Cause

The website does not have a working route for:

/verify/[certificateId]
Example

If the QR code points to:

https://yourdomain.com/verify/FMT-VA-2026-001

the website must have a verification page that accepts:

FMT-VA-2026-001

as the certificate ID.

Check

Test the route manually:

https://yourdomain.com/verify/FMT-VA-2026-001

If it returns 404, fix the website route before issuing certificates.

10. Verification data is missing
Symptoms

The verification page loads but shows no student information.

Check

Confirm that the verification spreadsheet contains a row with the matching Certificate ID.

Example:

Certificate ID	Student Name	Programme	Completion Date	Status
FMT-VA-2026-001	Jane Doe	Virtual Assistant Training Programme	21 August 2026	APPROVED

The Certificate ID must match exactly.

For example:

FMT-VA-2026-001

is different from:

FMT-VA-2026-001 

because the second value contains a trailing space.

11. Certificate URL is undefined
Symptoms

The Google Sheet is updated, but the Certificate URL column contains:

undefined
Cause

The workflow is trying to read the certificate URL before the PDF has been uploaded to Google Drive.

The correct sequence is:

Generate PDF
      ↓
Upload Certificate PDF
      ↓
Get uploaded file information
      ↓
Update Google Sheet

The Google Sheet should use the output from:

Upload Certificate PDF

not the output from the PDF export node.

Check

Confirm the expression points to the uploaded PDF node, for example:

$('Upload Certificate PDF').item.json.webViewLink
12. PDF is generated but has the wrong filename
Cause

The binary file may still have the original Google export filename.

Fix

The workflow uses:

Rename Binary

to create a cleaner filename.

Example:

Flowmate Talent Certificate - Jane Doe - FMT-VA-2026-001.pdf

If the filename is incorrect, check the expressions inside:

Rename Binary
13. Duplicate certificates are generated
Cause

The workflow may process the same approved row more than once.

The workflow uses:

Certificate Status

and:

Email Status

to prevent unnecessary reprocessing.

The expected logic is:

Certificate Status = APPROVED
AND
Email Status != Sent
Fix

After a successful email, the workflow updates:

Email Status = Sent

Do not manually change the status back to a blank value unless you intentionally want to reprocess the certificate.

14. Certificate ID problems

Every certificate should have a unique Certificate ID.

Example:

FMT-VA-2026-001
FMT-VA-2026-002
FMT-VA-2026-003

Never reuse a Certificate ID for another graduate.

The same Certificate ID should appear consistently in:

Google Sheets
Certificate PDF
QR verification URL
Verification spreadsheet
Verification page
15. Date appears incorrectly
Cause

Google Sheets may store dates as serial numbers.

The workflow converts the spreadsheet date using:

DateTime.fromISO('1899-12-30')
  .plus({ days: $json['Completion Date'] })
  .toFormat('dd MMMM yyyy')

If your Google Sheet provides the date as a normal date string instead of a serial number, this conversion may need to be changed.

Expected output

For example:

21 August 2026
16. QR code position or size is incorrect

QR positioning is controlled inside:

Insert QR Into Certificate

The important values are:

width
height
translateX
translateY

For example:

"size": {
  "width": {
    "magnitude": 700000,
    "unit": "EMU"
  },
  "height": {
    "magnitude": 700000,
    "unit": "EMU"
  }
}

Increasing width and height makes the QR code larger.

Changing:

translateX

moves it horizontally.

Changing:

translateY

moves it vertically.

Important

Make small changes and test the generated PDF after each adjustment.

17. QR code looks blurry or messy
Possible causes
QR image resolution is too low.
QR code is being stretched.
QR code is too small.
The QR code has insufficient white space around it.
The QR code is being placed over another design element.

The workflow currently requests a:

500x500

QR image.

If the QR code needs to be displayed larger, increase the generated image resolution rather than stretching a small image.

18. Certificate has unwanted white space
Cause

The Google Slides page size does not match the intended certificate dimensions or the certificate artwork does not fill the slide.

Fix

Check the Google Slides page size and the background/design dimensions.

The certificate should fill the entire slide before exporting to PDF.

Test the exported PDF rather than relying only on the Google Slides editor preview.

19. Google credentials stop working
Symptoms

n8n reports authentication or permission errors.

Check

The workflow uses Google services for:

Google Sheets
Google Drive
Google Slides
Gmail

Reconnect the affected credential if necessary.

Also verify that the Google account has access to:

the certificate template
the certificate folders
the spreadsheet
Gmail
20. Imported workflow does not work immediately

This workflow is designed as a reusable template.

After importing it into another n8n instance, you must replace environment-specific configuration.

At minimum, review:

Google Sheets

Replace:

Spreadsheet ID
Sheet names
Google credentials
Google Drive

Replace:

Certificate template ID
QR code folder
Certificate PDF folder
Google Drive credentials
Google Slides

Replace:

Google Slides credentials
Certificate template
Placeholder text
Gmail

Replace:

Gmail credentials
Sender account
Email content if required
Verification website

Replace:

https://lucynjuguna.com/verify/

with the verification URL for your own website.

Final Testing Checklist

Before sending certificates to real graduates, test the complete process from beginning to end.

Test 1: Spreadsheet trigger

Set a test student to:

Certificate Status = APPROVED

Confirm that n8n starts the workflow.

Test 2: Certificate data

Confirm:

Student name is correct.
Programme is correct.
Completion date is correct.
Certificate ID is correct.
Test 3: QR code

Scan the QR code from the final PDF.

Confirm that it opens the correct verification URL.

Test 4: Verification

Confirm that the verification page displays the same:

Student name
Programme
Completion date
Certificate ID
Status

as the certificate.

Test 5: PDF

Open the attached PDF and check:

certificate fills the page
no unwanted white space
QR code is positioned correctly
QR code is readable
certificate ID is correct
student name is correct
date is correct
Test 6: Email

Confirm:

correct recipient
correct subject
correct student name
correct Certificate ID
correct PDF attachment
Test 7: Google Sheet

Confirm that the original issue sheet is updated with:

Email Status = Sent
Date Sent = [date]
Certificate URL = [PDF URL]
Test 8: Duplicate protection

Run the workflow again without changing the student's status.

Confirm that another certificate is not sent.

Production Rule

Do not issue certificates until all of these have passed.

Google Sheet
     ↓
APPROVED
     ↓
Certificate generated
     ↓
QR generated
     ↓
QR inserted
     ↓
PDF exported
     ↓
PDF uploaded
     ↓
Verification record created
     ↓
Email sent
     ↓
Google Sheet updated
     ↓
Graduate scans QR
     ↓
Certificate verified

A successful test means the entire chain works, not just that the PDF was generated.


### One important improvement to the repository

Because you are publishing this workflow for other people to import, **do not publish your actual credentials, spreadsheet IDs, Drive folder IDs or private URLs as if they were ready-to-use configuration**.

Your current JSON contains environment-specific IDs such as:

- Google Sheet ID
- Google Slides template ID
- Drive folder IDs
- credential IDs
- your `lucynjuguna.com` verification URL

Before making the repository public, we should sanitize those.

**Next step should be `docs/architecture.md` review**, because that is where we can make the project really strong. It should explain the architecture visually and explain why each stage exists, from approval in Google Sheets all the way to QR verification and email delivery.
