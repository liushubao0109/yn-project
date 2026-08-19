---
name: Bug report
about: Create a report to help us improve
title: ''
labels: ''
assignees: ''

---

Description:
When users attempt to upload an Excel file larger than 10 MB to the knowledge base, the system displays an error message and the file upload fails.

Expected Result:
The system should successfully upload supported Excel files within the configured maximum file size limit and display a successful upload message.

Actual Result:
The file upload fails when the Excel file size exceeds 10 MB, even though the file format is supported. An error message is displayed: "File upload failed."

Environment:
Application: AI Knowledge Base Platform
Browser: Google Chrome
Operating System: Windows 11

Steps to Reproduce:
1、Log in to the system.
2、Navigate to the Knowledge Base page.
3、Click Upload File.
4、Select an Excel file larger than 10 MB.
5、Click Upload.

Step Screenshots:

Severity:
Major
（• Blocker— Blocks testing or prevents the system from being used.
• Critical— Critical failure affecting core functionality or causing severe data loss.
• Major— Significant functional issue with a major business impact.
• Normal— General issue with limited impact on functionality.
• Trivial— Minor UI, text, formatting, or cosmetic issue.
）
Priority:（High、Medium、 Low）
High

Reporter:
Xu
