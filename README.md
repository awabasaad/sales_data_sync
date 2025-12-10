# 🚀 Vanguard Sync: Sales Data Synchronization Engine

> **Idempotent. Resilient. Automated.** Transform your raw API metrics into actionable Google Sheets data with confidence.

---

## 🎯 Project Mission

The **Vanguard Sync Engine (`sales_data_sync`)** is a robust Python automation solution engineered to be the single source of truth for your weekly sales reporting. It eliminates manual data entry, guarantees data quality, and ensures high availability through advanced error handling.

We designed this tool to bridge the gap between internal REST APIs and stakeholder reporting tools (Google Sheets), adhering strictly to DevOps best practices for production reliability.

### ✨ Core Pillars of Reliability

| Pillar | Benefit | Implementation Detail |
| :--- | :--- | :--- |
| **Idempotency** | **Guaranteed Consistency:** Eliminates the risk of duplicate records or data drift. | The tool performs a full data clear (rows A2:End) before every write operation. |
| **Resilience** | **Zero Downtime from API Glitches:** Automatically handles transient network issues and high load. | Built-in exponential backoff and retries (`tenacity`) for 429/5xx HTTP errors. |
| **Data Integrity** | **Actionable, Clean Data:** Ensures all data written is correctly formatted and typed. | Strict validation, UTC date standardization (`YYYY-MM-DD`), and decimal precision (0.00) in `utils.py`. |
| **Observability** | **Instant Auditing:** Provides clear, machine-readable feedback on every execution. | Structured JSON logging to `stdout` and a detailed execution summary report. |

---

## 🛠️ Technical Specifications

### Tech Stack

| Component | Technology | Role |
| :--- | :--- | :--- |
| **Runtime** | Python 3.11+ | Core orchestration and logic. |
| **API Comm.** | `requests` | Secure data fetching (supports API Key/Basic Auth). |
| **Data Sync** | `gspread` | High-performance batch writing to Google Sheets. |
| **Resilience** | `tenacity` | Advanced retry and backoff mechanism. |
| **Security** | `.env` / Service Account | Secure secrets management and headless cloud authentication. |

### 📂 Project Structure
sales_data_sync/
├── config.py             # Handles secure loading and validation of ALL environment variables (Pydantic).
├── logger_config.py      # Centralized structured logging setup (JSON).
├── main.py               # Orchestrates the fetch -> process -> sync workflow.
├── sheets_client.py      # Manages Google Sheets auth, header check, and the idempotent write.
├── utils.py              # Contains API fetch logic, normalization, and row validation.
└── Dockerfile            # Production-ready containerization recipe.

## 🚀 Getting Started

### Prerequisites

1.  Python 3.10+ installed.
2.  Google Service Account key file (`service_account.json`) with **Editor** permissions on the target Sheet.
3.  Target Google Sheet ID and Worksheet Name.

### Step-by-Step Installation

1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/YourUsername/sales_data_sync.git](https://github.com/YourUsername/sales_data_sync.git)
    cd sales_data_sync
    ```
2.  **Install Dependencies:**
    ```bash
    pip install -r requirements.txt
    ```
3.  **Configure Secrets:** Copy and populate the environment variables. **Do not commit the `.env` file!**
    ```bash
    cp .env.example .env
    ```
    *Ensure you set `API_ENDPOINT_URL`, `GOOGLE_SHEET_ID`, and authentication credentials.*

### Execution Modes

| Mode | Command | Use Case |
| :--- | :--- | :--- |
| **1. Local Test Run** | `./run.sh` | **Development & Debugging.** Quick execution on your host machine. |
| **2. Safe Mode (Dry Run)** | Set `SAFE_MODE="True"` in `.env`, then `./run.sh` | **Validation.** Simulates the entire process without touching the sheet. |
| **3. Containerized Run (Production)** | `docker-compose run --rm sales-sync` | **Deployment.** The recommended method for scheduled, consistent execution (via Cron/K8s/Systemd). |

---

## 📅 Deployment and Scheduling

For robust, production-grade scheduling, we recommend using the **Containerized Run (Docker)** within a timer mechanism.

### Example: Weekly Cron Job

Run every Sunday at 01:00 AM (0 1 * * 0):

```bash
# This example uses the local python installation (replace paths)
0 1 * * 0 /usr/bin/python3 /path/to/sales_data_sync/main.py >> /var/log/sales-sync.log 2>&1

Example: Kubernetes CronJob
​Deploy the Docker image as a CronJob resource for highly scalable and reliable scheduling within a cluster environment.

​🛡️ Security and Best Practice
​Principle of Least Privilege: The Service Account should only have Editor access to the specific spreadsheet, not the entire Drive.
​Secrets Management: Never hardcode secrets. All credentials are handled via environment variables (config.py). In cloud environments, replace the .env system with a dedicated Secret Manager (AWS Secrets Manager, GCP Secret Manager, etc.).

