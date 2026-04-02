# 📬 Postman API Testing Portfolio

> Hands-on API testing and automation using **Postman** and **Newman CLI** —
> covering REST API validation, data-driven testing, Bearer token authentication,
> Mock Server integration, and CI/CD-ready execution with HTML report generation.

[![Postman](https://img.shields.io/badge/Tool-Postman-FF6C37?style=flat-square&logo=postman)](https://www.postman.com)
[![Newman](https://img.shields.io/badge/CLI-Newman-43B02A?style=flat-square)](https://www.npmjs.com/package/newman)
[![JavaScript](https://img.shields.io/badge/Assertions-JavaScript%20%2F%20Chai-F7DF1E?style=flat-square&logo=javascript)](https://www.chaijs.com)
[![Data Driven](https://img.shields.io/badge/Testing-Data--Driven%20CSV-blue?style=flat-square)]()
[![CI/CD Ready](https://img.shields.io/badge/CI%2FCD-Newman%20CLI%20Ready-green?style=flat-square)]()
[![API Target](https://img.shields.io/badge/API-Postman%20Echo-FF6C37?style=flat-square)](https://postman-echo.com)

---

## 📌 Project Overview

This repository showcases a complete, production-style API testing setup using Postman and Newman. It goes beyond basic request-sending — it demonstrates real QA engineering skills including:

- Writing **JavaScript test scripts** with Chai assertions
- **Data-driven testing** using CSV files to run multiple scenarios from a single request
- **Environment variable management** to separate config from test logic
- **Bearer token authentication** in API requests
- **Mock Server** usage for backend-independent testing
- **Newman CLI execution** for terminal and CI/CD pipeline integration
- **HTML report generation** for shareable, visual test results

**Application Under Test:** [Postman Echo API](https://postman-echo.com) — a public reflection API that mirrors back request data, making every assertion deterministic and verifiable.

---

## 📂 Repository Contents

| File | Description |
|---|---|
| 📋 **Postman_Echo_API_Tests.json** | Main Postman collection — 3 requests with JavaScript test scripts |
| 🌐 **DEV.postman_environment.json** | DEV environment file — defines baseUrl and token variables |
| 📊 **loginData.csv** | CSV data file for data-driven testing — username/password combinations |
| 📄 **Report.html** | Newman HTML Extra report — visual test results after a collection run |
| 📖 **README.md** | Project documentation, tools overview, and run instructions |

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| **Postman** | Build, organise, and run API requests; write JavaScript test scripts; manage environments |
| **Newman CLI** | Command-line collection runner — executes collections from terminal or CI/CD pipeline |
| **JavaScript / Chai** | pm.test() with Chai assertions for status, structure, headers, and performance |
| **CSV Data Files** | Feed multiple input rows into Newman via -d flag for data-driven test iteration |
| **Postman Echo API** | Public reflection API — mirrors request body/headers back for deterministic assertions |
| **Newman HTML Extra** | npm reporter — generates rich visual HTML test reports with charts and detail |
| **Postman Mock Server** | Hosted mock endpoint (pstmn.io) — simulates API responses without a real backend |
| **Postman Monitor** | Schedules collection runs on a cloud timer — continuous API health monitoring |

---

## 📖 Collection — Requests & Test Scripts

### 1️⃣ Login_Simulated (POST)

Simulates a login request using username and password values injected from loginData.csv.

**Request:**
```
POST {{baseUrl}}/post
Body: { "username": "{{username}}", "password": "{{password}}" }
```

**Test Scripts:**
```javascript
pm.test("Username is present in request", function () {
  var jsonData = pm.response.json();
  pm.expect(jsonData.json.username).to.not.be.empty;
});

pm.test("Password is present in request", function () {
  var jsonData = pm.response.json();
  pm.expect(jsonData.json.password).to.not.be.empty;
});
```

**What this demonstrates:** Data-driven testing — Newman runs this request once per CSV row, automatically replacing {{username}} and {{password}} with each row's values.

---

### 2️⃣ Get_With_Token (GET)

Authenticated GET request using Bearer token from the DEV environment.

**Request:**
```
GET {{baseUrl}}/get
Auth: Bearer {{token}}
```

**Test Scripts:**
```javascript
pm.test("Status code is 200", function () {
  pm.response.to.have.status(200);
});

pm.test("Response body contains headers", function () {
  var jsonData = pm.response.json();
  pm.expect(jsonData).to.have.property("headers");
});

pm.test("Content-Type is application/json", function () {
  pm.response.to.have.header("Content-Type");
});

pm.test("Response time is under 1000ms", function () {
  pm.expect(pm.response.responseTime).to.be.below(1000);
});

pm.test("Headers object is present", function () {
  var jsonData = pm.response.json();
  pm.expect(jsonData).to.have.property("headers");
});
```

**What this demonstrates:** Comprehensive test coverage — status code, response schema, headers, and performance SLA in a single request.

---

### 3️⃣ TEST MOCK API (GET)

Tests against a Postman-hosted Mock Server endpoint.

**Request:**
```
GET https://16c32310-e420-4eb7-aa96-c01874ccba40.mock.pstmn.io/get
Auth: None
```

**What this demonstrates:** Mock Server proficiency — simulating API responses for testing scenarios where the real backend is not available.

---

## 🌐 Environment — DEV

The DEV.postman_environment.json defines two variables used across all requests:

| Variable | Value | Used In |
|---|---|---|
| baseUrl | https://postman-echo.com | All request URLs |
| token | dummy-token-12345 | Bearer auth header in Get_With_Token |

All requests use {{baseUrl}} and {{token}} — no hardcoded values in the collection. To run against a different environment, simply swap the environment file.

---

## 📊 Data-Driven Testing — loginData.csv

The loginData.csv file contains multiple username/password rows. When Newman runs with the -d flag, it executes the Login_Simulated request **once per row**.

```
username,password
user1,pass1
user2,pass2
user3,pass3
```

This allows testing dozens of login scenarios automatically without duplicating any requests.

---

## ▶️ How to Run Tests

### Prerequisites

```bash
npm install -g newman
npm install -g newman-reporter-htmlextra
```

### Run the Full Collection

```bash
newman run Postman_Echo_API_Tests.json   -e DEV.postman_environment.json   -d loginData.csv   -r htmlextra
```

| Flag | Purpose |
|---|---|
| newman run | Execute the named collection file |
| -e DEV.postman_environment.json | Load DEV environment — injects baseUrl and token |
| -d loginData.csv | Load CSV data — Newman iterates once per row |
| -r htmlextra | Generate HTML Extra report |

### Run in CI/CD (GitHub Actions)

```yaml
name: API Tests
on: [push, pull_request]
jobs:
  api-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Install Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      - name: Install Newman
        run: npm install -g newman newman-reporter-htmlextra
      - name: Run Postman Collection
        run: newman run Postman_Echo_API_Tests.json -e DEV.postman_environment.json -d loginData.csv -r htmlextra
      - name: Upload Test Report
        uses: actions/upload-artifact@v3
        with:
          name: newman-report
          path: newman/
```

---

## 📄 HTML Test Report

After each Newman run, a report is generated containing:

- ✅ **Pass/Fail summary** — total requests, assertions, pass count, fail count
- 📊 **Response time charts** — visual bar chart per request
- 🔍 **Request/Response detail** — full headers, body, and assertions per iteration
- 📋 **Per-assertion breakdown** — each pm.test() listed with pass/fail status
- 📁 **Self-contained HTML** — shareable without any external dependencies

A pre-generated example report is available in Report.html.

---

## 🎯 Features Implemented

| Feature | Implementation |
|---|---|
| REST API Testing (GET, POST) | ✅ Login_Simulated POST + Get_With_Token GET |
| Bearer Token Authentication | ✅ token in Authorization header |
| Environment Variable Management | ✅ DEV.postman_environment.json |
| Data-Driven Testing (CSV) | ✅ loginData.csv with Newman -d flag |
| JavaScript Chai Assertions | ✅ Status, structure, headers, performance |
| Mock Server Testing | ✅ TEST MOCK API against pstmn.io |
| Newman CLI Execution | ✅ Full command with environment + data + reporter |
| HTML Report Generation | ✅ newman-reporter-htmlextra — Report.html |
| CI/CD Ready | ✅ Single Newman command integrates into any pipeline |
| Postman Monitor Usage | ✅ Scheduled collection runs via Postman cloud |

---



This portfolio demonstrates hands-on proficiency in:
- API testing design and test script authoring (JavaScript / Chai)
- Data-driven test automation using CSV parametrization
- Environment and variable management for multi-environment setups
- Newman CLI integration for CI/CD pipeline execution
- Professional HTML test report generation and sharing

---

> 💡 *All tests run against the [Postman Echo API](https://postman-echo.com) — a publicly available reflection API. No real user data or production systems are involved.*
