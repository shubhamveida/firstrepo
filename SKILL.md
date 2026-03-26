---
name: pdf-reader
description: Extracts text from PDF files to use as context for coding or documentation. Trigger on "read pdf", "summarize pdf", or "analyze document".
---

# Skill: PDF Intelligence Agent

## 1. Procedure
1.  **Dependency Check**: Ensure `pypdf` or `pdfminer.six` is installed in the local environment.
2.  **Extraction**: Use a Python script to extract text from the specified PDF path.
3.  **Analysis**: 
    - If the user asks for a **Summary**: Identify the top 5 key takeaways.
    - If the user asks for **Code**: Find technical specs in the PDF and convert them into a JSON schema or class definition.
4.  **Reporting**: Print the extracted text or summary directly into the chat.

## 2. Success Criteria
- The text content of the PDF is successfully read and displayed.
- No "Binary Data" errors appear in the chat.
