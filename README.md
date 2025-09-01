InvisiNav: Robust Playwright Crawler for Concealed Product Data
🔎 Overview

InvisiNav is a Python + Playwright automation project that securely scrapes hidden product tables from a web application, manages sessions, and enriches the dataset with Machine Learning insights.

It is designed for robustness, scalability, and security-awareness, making it a production-grade demonstration of test automation, data extraction, cybersecurity, and ML integration.

✨ Key Features

✅ Smart waiting strategies → ensures stable interaction with dynamic elements.

✅ Hidden navigation path handling → automates clicks through nested modals/tabs.

✅ Pagination & lazy-loaded content support → captures all 2,240+ entries.

✅ Session persistence → saves login state (auth.json) to skip re-authentication.

✅ Secure credential management → uses .env file, no hardcoded passwords.

✅ Audit logging → logs every run in audit.log.

✅ ML enrichment:

🔹 Anomaly Detection → flags unusual products using IsolationForest.

🔹 Category Prediction → predicts product categories from descriptions.

✅ Clean exports → JSON + CSV (both raw & ML-enriched).

✅ Error handling → gracefully manages failures.

📂 Project Structure
InvisiNav Robust Playwright Crawler for Concealed Product Data/
│── harvest_products.py         # Scraper + ML enrichment
│── process_dataset.py          # Data cleaning/export
│── ml_features.py              # ML anomaly detection + category prediction
│── security_utils.py           # Credential mgmt + audit logging
│── requirements.txt            # Dependencies
│── README.md                   # Documentation
│── .env.example                # Example creds
│── products.json               # Clean dataset (after run)
│── products.csv
│── products_enriched.json      # With ML features
│── products_enriched.csv
│── audit.log
│── auth.json                   # Session file (auto-created)

⚙️ Setup Instructions
1. Clone or extract the project
cd "D:\devops\InvisiNav Robust Playwright Crawler for Concealed Product Data"

2. Install dependencies
pip install -r requirements.txt
playwright install

3. Configure credentials

Copy .env.example → .env and add your credentials:

USERNAME=my_username
PASSWORD=my_password

🚀 Usage

Run the scraper (with headless mode for CI/CD):

python harvest_products.py --headless


Run with browser visible:

python harvest_products.py

What happens:

Loads session from auth.json if available.

If not, logs in using .env credentials and saves session.

Navigates hidden UI path:
Open Options → Inventory → Access Detailed View → Show Full Product Table

Scrapes entire product table (handles pagination/lazy-load).

Exports data → products.json & products.csv.

Runs ML enrichment → outputs products_enriched.json & products_enriched.csv.

Logs everything into audit.log.

📊 Outputs
File	Description
products.json	Raw product dataset in JSON
products.csv	Raw product dataset in CSV
products_enriched.json	ML-enriched dataset with anomaly detection & predicted category
products_enriched.csv	Same as above in CSV
auth.json	Saved Playwright session (auto-created)
audit.log	Logs of each run
🧠 ML Features
🔹 Anomaly Detection

Uses IsolationForest on numerical fields (Price, Score, Mass).

Adds Anomaly column:

1 → Normal

-1 → Anomaly

🔹 Category Prediction

Uses TF-IDF + Naive Bayes on product Description.

Learns categories from Brand as a proxy label.

Adds Predicted_Category column.

🔐 Cybersecurity Features

No credentials hardcoded — .env file is used.

Audit logs track every action (audit.log).

Session reuse reduces unnecessary logins (auth.json).

Input data is cleaned & sanitized (removes $, converts to float).

🛠 Troubleshooting

Browser not installed
Run:

playwright install


Login issues

Ensure .env has correct USERNAME & PASSWORD.

Delete auth.json to force fresh login.

ML errors

Ensure dataset isn’t empty.

Check that products.json exists before running enrichment.

Slow scraping

Network delays → tweak wait_for_timeout or increase timeout values in harvest_products.py.

📤 Submission Process

Push project to GitHub:

git init
git remote add origin <your-repo-url>
git add .
git commit -m "InvisiNav Playwright Scraper with ML"
git push -u origin main


Go to Submit Script page in your portal.

Paste GitHub repo URL.

Submit ✅

💡 Future Enhancements

 Add proxy rotation for stealth scraping.

 Integrate with Firebase/Google Sheets for real-time sync.

 Add dashboard visualization for anomalies & categories.

 Containerize with Dockerfile for reproducible runs.

👨‍💻 Author

Developed by Rahul Naduvinamani
Role Focus: AI/ML • Cybersecurity • Automation • DevOps<README.md code from assistant message>