# Expense Tracker

A simple Flask web application to manage income and expenses.

## Features
- Add income and expense transactions
- Delete transactions
- View total income, expenses, and balance
- Store transactions using SQLite

## Technologies
- Python
- Flask
- SQLite
- Docker
- Docker Compose

## Deployment Environment
- Platform: iximiuz Labs (temporary Ubuntu playground)
- Operating System: Ubuntu 26.04
- Docker version: 29.1.3
- Application port: 5000

## Deployment Steps
1. Update package lists: `sudo apt update`
2. Install Git and Docker: `sudo apt install -y git docker.io`
3. Start Docker: `sudo service docker start`
4. Clone the repository: `git clone https://github.com/shaheen1532001-a11y/ExpenseTracker.git`
5. Enter project directory: `cd ExpenseTracker`
6. Build image: `sudo docker build -t expense-tracker .`
7. Run container: `sudo docker run -d --name expense-tracker -p 5000:5000 --restart unless-stopped expense-tracker`

## Production URL
https://6b0ef7c148d54312baa3139d-2d7af8.node-eu-d241.iximiuz.com/

The URL is temporary and available only while the iximiuz Labs playground is running.

## Verification
- Container status: Running
- Port mapping: `5000:5000`
- Application response: `curl http://localhost:5000`
