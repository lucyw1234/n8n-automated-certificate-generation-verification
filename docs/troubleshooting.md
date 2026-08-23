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
