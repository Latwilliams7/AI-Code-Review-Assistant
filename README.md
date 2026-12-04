
# AI Code Review Assistant

## Project Overview

The AI Code Review Assistant is a web-based application that analyzes Python code using traditional syntax analysis and generative artificial intelligence.

This project was developed for the Innovation Lab at Texas A&M University-Texarkana under the Software Engineering & Code Generation track.

## Features

- AI-powered Python code review
- Python syntax error detection
- Potential bug identification
- Security vulnerability analysis
- Code readability recommendations
- Performance improvement suggestions
- Sensitive data detection
- Human-in-the-loop approval and rejection

## Technologies Used

- Python
- Streamlit
- Google Gemini 3.5 Flash-Lite
- Google Gen AI SDK
- Abstract Syntax Tree (AST)
- Regular Expressions (Regex)
- Git and GitHub
- Visual Studio Code

## Ethical Safeguards

The application incorporates responsible AI practices to reduce privacy, security, and reliability risks.

- Explicit user consent before AI analysis
- Sensitive information screening
- Input length validation
- Local syntax analysis
- Prompt injection mitigation
- AI-generated output screening
- Human approval and rejection
- AI accuracy disclaimers
- No automatic code execution or modification
- Secure API key storage

## Installation

1. Clone the repository.
2. Open the project folder.
3. Create a virtual environment:

   python3 -m venv .venv

4. Activate the virtual environment:

   source .venv/bin/activate

5. Install the required dependencies:

   python -m pip install -r requirements.txt

6. Obtain a Gemini API key from Google AI Studio.
7. Create a .streamlit/secrets.toml file.
8. Add your API key using the following format:

   GEMINI_API_KEY = "YOUR_API_KEY"

9. Run the application:

   python -m streamlit run app.py

## Testing Results

Seven manual functional tests were completed successfully:

| Test | Result |
| --- | --- |
| Empty input validation | Passed |
| Syntax error detection | Passed |
| Sensitive data detection | Passed |
| User consent enforcement | Passed |
| AI-powered code review | Passed |
| Human approval | Passed |
| Human rejection | Passed |

## Limitations

- Currently supports Python code only.
- AI recommendations may contain inaccuracies.
- Sensitive data detection is pattern-based and may miss confidential information.
- Prompt injection mitigation is not guaranteed.
- Requires an internet connection and Gemini API access.
- Approval decisions are stored only during the current session.
- Functional testing does not guarantee complete security.

## Future Improvements

- Support additional programming languages.
- Improve sensitive data detection.
- Add downloadable code review reports.
- Expand automated testing.
- Improve prompt injection defenses.

## Author

Lateesha Williams

Texas A&M University-Texarkana

Bachelor of Science in Computer Science

Innovation Lab - Fall 2026
# AI-Code-Review-Assistant
