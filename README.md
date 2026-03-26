# API Automation Framework

This repository contains an enterprise‑grade API automation framework built with **Python + pytest + requests**.  
It is designed for scalability, maintainability, and CI/CD integration.
pi-automation-framework/ │ ├── core/                   # Core engine │   ├── api_client.py       # Wrapper around requests │   ├── config_manager.py   # Reads env configs (dev/stage/prod) │   ├── logger.py           # Central logging │   ├── utils.py            # Common helpers │ ├── endpoints/              # API endpoint definitions │   ├── users_endpoints.py │   ├── products_endpoints.py │ ├── payloads/               # Request payload builders │   ├── user_payloads.py │   ├── product_payloads.py │ ├── schemas/                # JSON Schema for response validation │   ├── user_schema.json │   ├── product_schema.json │ ├── data/                   # External test data │   ├── users.json │   ├── products.json │   ├── testdata.yaml │ ├── tests/                  # Test cases │   ├── test_users.py │   ├── test_products.py │   ├── conftest.py         # Fixtures │ ├── reports/                # pytest-html / allure results │ ├── loadtests/              # Performance suites │   ├── jmeter/ │   ├── k6/ │ ├── coverage/               # Automation coverage docs │   ├── api_coverage.md │ ├── ci/                     # CI/CD configs │   ├── github-actions.yml │   ├── jenkinsfile │ ├── requirements.txt        # Dependencies ├── pytest.ini              # Pytest config └── README.md

---

## 🔑 Key Features
- **Core layer**: reusable API client, config manager, logging.  
- **Endpoints layer**: centralized API routes.  
- **Payloads layer**: reusable request bodies.  
- **Schemas layer**: JSON Schema validation for responses.  
- **Data layer**: externalized test data for parameterization.  
- **Tests layer**: pytest suites with fixtures.  
- **Reports layer**: Allure + HTML reports.  
- **Loadtests layer**: performance testing (JMeter/k6).  
- **Coverage layer**: documents automation scope.  
- **CI layer**: ready for GitHub Actions/Jenkins integration.  

---

## 🚀 Getting Started

### 1. Install dependencies
```bash
pip install -r requirements.txt


2. Run tests
pytest -v --html=reports/report.html --self-contained-html --alluredir=reports/allure-results


3. View reports
- HTML Report: reports/report.html
- Allure Report:
allure serve reports/allure-results


4. CI/CD Integration
- GitHub Actions workflow (ci/github-actions.yml) runs tests automatically on push/PR.
- Reports are uploaded as artifacts for easy download.

📈 Roadmap
- ✅ Playwright + Python UI automation
- ✅ GitHub pipeline & PR hygiene
- 🔜 Backend/API automation (this repo)
- 🔜 Database & ETL testing
- 🔜 Postman / RestAssured integration
- 🔜 AI‑driven QA (Testim/Mabl)
- 🔜 Performance testing (JMeter/k6)
- 🔜 Cloud testing (BrowserStack/Sauce Labs)

🤝 Contribution
- Fork the repo, create a branch, and submit a PR.
- Ensure tests and reports run cleanly before merging.

---

This README makes your repo look **professional and industry‑ready**. It explains the structure, features, setup, and roadmap clearly.  

👉 Do you want me to also prepare a **starter `api_client.py` + one sample test file** so you can commit them along with this README as your first push?


