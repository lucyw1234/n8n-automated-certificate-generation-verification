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
