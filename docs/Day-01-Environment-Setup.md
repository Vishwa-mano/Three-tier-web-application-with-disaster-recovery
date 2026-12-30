                    Day 1 – Development Environment Setup

Project: Three-Tier Web Application with Disaster Recovery
Date: 29 December 2026
Status: Completed

1. Objective

Prepare a local development environment to build and test a three-tier web application using Docker, Python, Linux and Git, without creating paid AWS resources.

2. System Configuration

Component                                       Configuration

Operating System                                    Windows 11

Linux Environment                                  Ubuntu 26.04.1 LTS (WSL)

RAM                                                         8 GB

Docker                                                     29.1.3

Docker Compose                                             2.40.3

Python                                                     3.14.4

pip                                                        25.1.1

Git                                                        2.53.0

VS Code                                                    1.148.0


3. Tools Installed and Verified

Ubuntu through Windows Subsystem for Linux (WSL).
Docker Engine and Docker Compose.
Python and pip.
Python virtual environment.
Git version control.
Visual Studio Code with WSL connectivity.

4. Important Commands Executed

docker --version
docker compose version
docker info
python3 --version
python3 -m pip --version
git --version
code --version


5. Python Virtual Environment

Created and activated an isolated Python environment.

mkdir -p ~/three-tier-dr-project
cd ~/three-tier-dr-project
python3 -m venv venv
source venv/bin/activate

Verified the Python interpreter:

which python
python --version



6. Project Directory Structure

three-tier-dr-project/
├── app/
├── database/
├── nginx/
├── backups/
├── docker-compose.yml
└── README.md


7. Troubleshooting

Issue 1: pip was not installed.
Resolution: Installed pip and Python virtual environment packages using Ubuntu's package manager.

Issue 2: VS Code reported an invalid Python interpreter.
Resolution: Connected VS Code to Ubuntu using WSL and selected the project's virtual environment interpreter.

Issue 3: VS Code displayed Restricted Mode.
Resolution: Verified that the project folder was trusted.

8. Completion Summary

Successfully prepared the local development environment. Verified Docker, Docker Compose, Python, pip, Git and VS Code.


