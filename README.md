# HomeBalance
**A Python CLI application for managing household chores.**

## Video Demo: 
[Watch the HomeBalance Demo](https://youtu.be/WoWUUcKlEPU)

## Project Overview
Traditional chore checklists track whether tasks have been completed, but they do not necessarily reflect how household responsibilities are distributed.

HomeBalance aims to address this problem by providing a structured way to coordinate household chores and track individual contributions. Instead of simply counting completed tasks, it assigns credits to chores based on their estimated effort, allowing household members to monitor their contributions more fairly.

The application is designed for shared households, hostels, and other living arrangements where responsibilities are distributed among multiple individuals.

This project began as my CS50P final project. My goal is to apply core Python programming concepts to practical problem. 

## Features
- **Chore Management:** Create, edit, delete, and manage household chores. 
- **Member Management: Add and m**anage household members. 
- **Effort-Based Credits:** Assign credit values to chores based on their estimated effort. 
- **Chore Assignment:** Assign responsibilities to specific household members or leave chores unassigned. 
- **Completion Tracking:** Record completed chores and award credits to responsible members. 
- **Deadline Tracking:** Monitor upcoming, due-today, and overdue chores. 
- **Monthly Contribution Tracking:** Compare each member's earned credits against their monthly target. 
- **Credit History:** Keep a record of completed chores and earned credits. 

## Installation
### 1. Clone the Repository
```bash
git clone https://github.com/YTLim-1206/HomeBalance.git
cd HomeBalance
```
### 2. Create a Virtual Environment (optional but recommended)
```bash
python -m venv .venv
```
Activate the environment: 
**Windows Powershell:**
```bash
.venv\Scripts\Activate.ps1
```
**macOS / Linux:**
```bash
source .venv/bin/activate
```
### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

## How to Run
Start the application:
```bash
python project.py
```
### Running Tests
Run the test suite using pytest:
```bash
pytest test_project.py -v
```
> [!TIP]
> This program works case-insensitively, but be sure to use the command in the exact word as instructed in the program. 

## How It Works
### 1. Effort-Based Credit System
Each chore is assigned a credit value based on its estimated effort. More demanding chores can receive higher credit values, allowing contributions to be measured beyond the number of tasks completed.
When a household member completes an assigned chore, the corresponding credits are awarded to that member.
### 2. Monthly Contribution Targets
Each household member has a monthly credit target based on the household's agreed contribution distribution.
Members can monitor their progress by comparing their earned credits against their monthly targets.
### 3. Chore Tracking
Chores can have deadlines, assigned members, and recurring frequencies. The application tracks their completion status and displays relevant deadline information.

## Technologies Used
- Python
- CSV (data storage)
- pytest (testing)
- tabulate (CLI table formatting)
- Git & GitHub (version control)

## Project Structure
```text
HomeBalance/
│
├── project.py
├── test_project.py
├── requirements.txt
├── README.md
├── .gitignore
│
└── data/
    ├── Chores.csv
    ├── Members.csv
    └── CreditHistory.csv
```

## Future improvements
### In Progress
- **Django Integration:** Transition from a local Python CLI application into a web application using Django.
### Planned Improvements
- **Individual Contribution Percentage:** Provide a clearer breakdown of each member's contribution to total household credits.
- **Credit Adjustment System:** Introduce credit deductions for overdue chores and uncompleted assigned responsibilities.
- **Community Voting System:** Allow household members to propose additional chores and vote on their credit values.
- **Change History:** Maintain records of modifications made to chore details.
- **Flexible Monthly Targets:** Adjust contribution targets to account for vacations, illness, or temporary absences.
- **Multi-Device Synchronization:** Enable shared access across devices with appropriate authentication.
- **Notifications:** Introduce reminders and notifications for upcoming deadlines and assigned chores.

## Contributing
Contributions, suggestions, and ideas for improvement are welcome!
If you would like to contribute:
1. Open an issue with the `enhancement` label to suggest a new feature or improvement.
2. Fork the repository, make your changes, and submit a pull request.
Please provide a clear description of any proposed changes.
Thank you for your interest in HomeBalance!