# Innovation Lab Development Log

**Student:** Lateesha Williams  
**Project:** AI Code Review Assistant  
**Track:** Software Engineering & Code Generation  
**Institution:** Texas A&M University-Texarkana  
**Semester:** Fall 2026

## Phase 1: Project Planning

- Selected an AI-powered code review assistant as the project concept.
- Identified the project's objectives and functional requirements.
- Identified ethical concerns involving privacy, security, AI reliability, and human oversight.
- Selected Python and Streamlit as the primary development technologies.

## Phase 2: Application Development

- Configured the Python virtual environment.
- Installed Streamlit and established the application interface.
- Implemented a Python code input area and review button.
- Added empty input validation.
- Integrated Python's Abstract Syntax Tree (AST) module to detect syntax errors without executing submitted code.

## Phase 3: AI Integration — December 3, 2026

- Installed the Google Gen AI SDK.
- Created a Gemini API key.
- Configured secure API key storage using Streamlit's secrets management.
- Integrated Gemini for automated code analysis and improvement recommendations.

### Technical Challenges and Solutions

| Challenge | Solution |
|---|---|
| StreamlitSecretNotFoundError | Investigated the secrets file configuration. |
| TOMLDecodeError | Corrected the API key formatting. |
| HTTP 404 error | Retrieved the available Gemini models and updated the model selection. |
| HTTP 503 error | Switched to Gemini 3.5 Flash-Lite. |

Successfully generated an AI-powered code review identifying a division-by-zero error.

## Phase 4: Ethical Safeguards — December 3, 2026

Implemented the following safeguards:

- Pattern-based sensitive information detection.
- Explicit user consent before external AI processing.
- Maximum input length of 15,000 characters.
- System instructions to mitigate prompt injection.
- Screening of AI-generated responses for recognizable sensitive information.
- AI accuracy and reliability disclaimers.
- Human approval and rejection controls.
- Prevention of automatic code execution and modification.

## Phase 5: Functional Testing — December 3, 2026

| Test | Objective | Result |
|---|---|---|
| 1 | Empty input validation | Passed |
| 2 | Syntax error detection | Passed |
| 3 | Sensitive data detection | Passed |
| 4 | User consent enforcement | Passed |
| 5 | AI-powered code review | Passed |
| 6 | Human approval | Passed |
| 7 | Human rejection | Passed |

All seven planned manual functional tests were completed successfully. These tests demonstrate the application's core functionality but do not establish comprehensive security or reliability.

## Phase 6: Version Control — December 3, 2026

- Created a requirements.txt file to document dependencies.
- Configured .gitignore to exclude sensitive and unnecessary files.
- Created README documentation.
- Initialized a local Git repository.
- Committed the application source code.
- Successfully uploaded the project to GitHub.

**Repository:** https://github.com/Latwilliams7/AI-Code-Review-Assistant

## Development Reflection

Throughout this project, I gained practical experience integrating generative AI into a software application, troubleshooting API errors, implementing ethical safeguards, and using version control.

One of the most important lessons was that AI integration requires more than generating responses. Developers must also consider privacy, security, reliability, and human oversight.

The completed prototype demonstrates how traditional software analysis and generative AI can work together while maintaining user control. Future improvements could include more advanced sensitive data detection, automated testing, additional programming language support, and stronger prompt injection defenses.