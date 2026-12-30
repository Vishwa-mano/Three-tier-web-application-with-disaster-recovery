

# Day 2 – Flask Application Setup and Testing

## 1. Objective

Set up a Python Flask application for the Three-Tier Web Application with Disaster Recovery project and verify that the application is running successfully.

## 2. Environment Details

| Component | Version / Details |
|---|---|
| Operating System | Ubuntu (WSL) |
| Python | 3.14.4 |
| Flask | 3.1.3 |
| Docker | 29.1.3 |
| Code Editor | Visual Studio Code |
| Version Control | Git and GitHub |

## 3. Project Structure

```text
three-tier-dr-project/
├── app/
│   ├── app.py
│   └── requirements.txt
├── backups/
├── database/
├── docs/
│   ├── Day-01-Environment-Setup.md
│   └── Day-02-Environment-Setup.md
├── nginx/
├── screenshot/
├── .gitignore
├── docker-compose.yml
└── README.md
```

## 4. Tasks Completed

### Task 1: Activate Python Virtual Environment

```bash
source venv/bin/activate
```

### Task 2: Install Python Dependencies

```bash
pip install -r app/requirements.txt
```

### Task 3: Verify Flask Installation

```bash
python -m flask --version
```

### Task 4: Create Flask Application

Created the Python application file:

```text
app/app.py
```

Configured the Flask application with two endpoints:

- `/` – Returns the project name and application status.
- `/health` – Returns the application health status.

### Task 5: Start the Flask Application

```bash
python app/app.py
```

The application started successfully on port 5000.

### Task 6: Test Application Endpoints

**Main endpoint:**

```text
http://localhost:5000
```

Expected response:

```json
{
  "message": "Three-Tier Web Application",
  "project": "AWS Disaster Recovery",
  "status": "Application is running"
}
```

**Health endpoint:**

```text
http://localhost:5000/health
```

Expected response:

```json
{
  "status": "healthy"
}
```

## 5. Issues and Troubleshooting

| Issue | Resolution |
|---|---|
| Incorrect Python version command | Used `python --version` |
| Git empty identity error | Configured Git username and email |
| GitHub authentication required | Configured GitHub authentication using PAT |
| Application endpoint testing | Verified using browser |

## 6. Git and GitHub Activities

Initialized the local Git repository, configured the remote GitHub repository, staged the project files and committed the changes.

```bash
git add .
git commit -m "Update Day 2 documentation"
git push origin main
```

## 7. Final Result

- Python virtual environment activated.
- Flask dependencies installed successfully.
- Flask application started successfully.
- Main application endpoint tested.
- Health endpoint returned a healthy response.
- Project documentation and screenshots organized.
- Changes committed and pushed to GitHub.

## 8. Screenshots

Add screenshots of:

1. Python and Flask version verification.
2. Successful dependency installation.
3. Flask application running in the terminal.
4. Main endpoint response.
5. Health endpoint response.
6. GitHub repository showing uploaded files.


