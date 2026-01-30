# Postman API Automation – ReqRes

This project demonstrates API automation using **Postman** and **Newman** with data-driven testing.

## Tech Stack
- Postman
- Newman (CLI runner)
- JavaScript (Postman tests)
- CSV for data-driven testing
- GitHub for version control

## APIs Covered
- Create record (POST)
- Get records (GET)
- Response validation
- Status code checks
- Data validation using CSV

## Project Structure

## How to Run the Collection via Command Line

### Prerequisites
- Node.js installed
- Newman installed globally

```bash
npm install -g newman
npm install -g newman-reporter-html


newman run ReqRes_API_Automation.postman_collection.json \
-e qa_env.postman_environment.json \
-d Book1.csv \
-r cli,html

