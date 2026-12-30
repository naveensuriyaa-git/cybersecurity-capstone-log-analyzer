Cybersecurity Capstone Log Analyzer

A beginner-friendly defensive cybersecurity project built with Python and Flask on Android using Termux.

Features

- Analyzes sample authentication logs.
- Counts failed login attempts by IP address.
- Classifies activity as LOW, MEDIUM, or HIGH severity.
- Generates a security analysis report.
- Displays results in a local web dashboard.
- Includes automated tests for severity classification.

Technologies

- Python
- Flask
- HTML and CSS
- Git and GitHub
- Termux on Android

Project Files

- "app.py" — Web dashboard.
- "log_analyzer.py" — Log analysis and report generation.
- "sample_logs.txt" — Synthetic training logs.
- "security_report.txt" — Generated analysis report.
- "test_analyzer.py" — Automated severity tests.

How to Run

Install Python and Git in Termux, then install Flask:

pkg install python git
pip install flask

Run the dashboard:

python app.py

Open this address in your phone's browser:

"http://127.0.0.1:5000"

Run the analyzer:

python log_analyzer.py

Run the tests:

python test_analyzer.py

Severity Rules

- 1 failed login: LOW
- 2 failed logins: MEDIUM
- 3 or more failed logins: HIGH

These are demonstration thresholds, not proof of malicious activity.

Security and Limitations

This project is intended for defensive cybersecurity learning. It uses synthetic sample logs and is configured for local educational use. Analyze only logs you own or have permission to examine.

Future Improvements

- Add time-based detection.
- Add dashboard charts.
- Improve input validation and error handling.
- Expand integration testing.

Disclaimer

For educational and defensive cybersecurity purposes only.


A Python and Flask cybersecurity dashboard that analyzes sample authentication logs, detects repeated failed logins, and generates security reports.


cd ~/cybersecurity-capstone
git remote add origin https://github.com/YOUR-USERNAME/cybersecurity-log-analyzer.git