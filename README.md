
# Postman API Testing Portfolio
This project demonstrates API automation skills and CI/CD-ready execution using Newman.
## Overview
This repository showcases hands-on API testing and automation using Postman and Newman.

## Tools & Technologies
- Postman
- Newman CLI
- JavaScript (Chai assertions)
- CSV data-driven testing

## Features Implemented
- REST API testing (GET, POST)
- Environment and variable management
- Data-driven testing using CSV
- Collection Runner execution
- Mock Server and Monitor usage
- Newman CLI execution
- HTML report generation

## How to Run Tests
```bash
newman run collections/Postman_Echo_API_Tests.json \
-e environments/DEV.postman_environment.json \
-d data/loginData.csv \
-r htmlextra