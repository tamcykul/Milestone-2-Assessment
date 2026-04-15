# AWS Security and Access Control Review

## Overview
This task analyzes a poorly configured AWS environment and proposes secure best practices.

## Issues Identified
- Use of root account for daily operations
- SSH access open to the internet (0.0.0.0/0)
- Unrestricted S3 access
- Shared login credentials across team members

## Improvements Suggested
- Use IAM users and roles instead of root account
- Restrict SSH access using specific IP addresses
- Apply least privilege principle for S3 buckets
- Enable proper access control policies

## Security Best Practices
- Enable Multi-Factor Authentication (MFA)
- Use Security Groups for controlled access
- Rotate credentials regularly
- Use separate IAM roles per function

## Deliverables
- 600–900 word analysis
- Corrected secure architecture diagram

## Learning Outcome
Understanding AWS security principles and how to design secure cloud systems.
