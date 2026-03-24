# AWS S3 + IAM Least Privilege Security Lab

## Overview
This project demonstrates how to secure an Amazon S3 bucket using IAM least-privilege principles, encryption, and access controls. The goal was to simulate a real-world cloud security scenario and validate permissions using AWS CLI.

---

## Architecture
- Amazon S3 (Private Bucket)
- AWS IAM (User + Custom Policy)
- AWS CLI (CloudShell)

---

## What I Implemented
- Created a private S3 bucket with Block Public Access enabled
- Enabled server-side encryption (SSE-S3)
- Uploaded a test object to simulate stored data
- Created an IAM user with no default permissions
- Designed a custom IAM policy allowing only `s3:GetObject`
- Attached the policy to enforce strict least privilege

---

## Access Control Testing
I validated permissions using AWS CLI:

### Allowed:
- Download object when full path is known

### Denied:
- Listing bucket contents (`s3:ListBucket`)
- Uploading objects (`s3:PutObject`)
- Deleting objects (`s3:DeleteObject`)

This demonstrates proper least-privilege enforcement.

---

## Key Security Concepts
- Least Privilege Access Control
- IAM Policy Design
- S3 Bucket Security Best Practices
- Access Validation via CLI

---

## Tools Used
- AWS S3
- AWS IAM
- AWS CloudShell (CLI)

---

## Outcome
Successfully built and tested a secure cloud storage environment with restricted access controls, simulating real-world security practices used in cloud environments.
