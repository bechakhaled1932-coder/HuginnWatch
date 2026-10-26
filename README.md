# 🦉 HuginnWatch
### Network Security Monitoring & Vulnerability Assessment

**HuginnWatch** is a network security monitoring application designed to help administrators track server exposure, identify potentially risky services, correlate scan findings with known vulnerabilities, and obtain AI-assisted security recommendations.

The project combines **Django REST Framework**, **Streamlit**, **Nmap**, the **National Vulnerability Database (NVD)**, and the **OpenAI API**.

## Features

### Network Monitoring
- Register and manage monitored servers by name and IP address.
- Trigger network scans from the dashboard.
- Identify open TCP ports and detected service information using Nmap.
- Store scan results, timestamps, and vulnerability findings.

### Vulnerability Assessment
- Analyze selected services and ports using predefined security rules.
- Query the NVD API for CVE information associated with detected services.
- Display vulnerability descriptions and available severity information.
- Present potential security findings in the dashboard.

> **Note:** A detected service or a matching CVE does not automatically prove that a server is vulnerable. Findings should be validated against the exact product, version, configuration, and applicable vulnerability criteria.

### AI-Assisted Security Analysis
The enhanced analysis feature uses the OpenAI API with `gpt-4o-mini` to generate a human-readable assessment of the latest scan.

The analysis is designed to provide:
- An overall risk assessment.
- Key findings organized by port and service.
- Actionable security recommendations.
- A rule-based fallback when OpenAI is unavailable or cannot be used.

AI-generated assessments are advisory and should be reviewed by a qualified administrator.

### Dashboard and Authentication
- Streamlit dashboard for server management and scan inspection.
- User registration and login.
- JWT-based authentication between the interface and backend API.
- Per-user server records and scan history.

## Technology Stack

| Component | Technology |
|---|---|
| Backend | Django, Django REST Framework |
| Frontend | Streamlit |
| Authentication | Simple JWT |
| Network scanning | Nmap |
| Vulnerability intelligence | NVD CVE API |
| AI-assisted analysis | OpenAI API |
| Database configuration | MariaDB/MySQL |
| Development environment | Python, Linux, VMware |

## Architecture

```text
                 Network Administrator
                          |
                          v
                 Streamlit Dashboard
                          |
                   Authenticated API
                          |
                          v
                Django REST Framework
                          |
             +------------+------------+
             |            |            |
             v            v            v
         Nmap Scan    NVD API      OpenAI API
             |        CVE Lookup   AI Analysis
             |            |            |
             +------------+------------+
                          |
                          v
                  Scan Results
                          |
                          v
                 Django Data Models
                          |
                          v
                  Configured Database
```

This diagram describes the logical responsibilities of the application. Database configuration and deployment details should be verified before using it as a production architecture diagram.

## Repository Structure

The current repository includes the following main components:

```text
HuginnWatch/
├── HuginnWatch/
│   ├── models.py
│   ├── views.py
│   └── urls.py
├── HuginnWatch_project/
│   ├── settings.py
│   └── urls.py
├── app.py
├── manage.py
├── db.sqlite3
└── .gitignore
```

- `app.py`: Streamlit user interface.
- `HuginnWatch/views.py`: API endpoints, scan execution, NVD queries, and AI analysis.
- `HuginnWatch/models.py`: server and scan-result data models.
- `HuginnWatch_project/settings.py`: Django configuration.
- `manage.py`: Django management commands.

## Getting Started

### Prerequisites

- Python compatible with the Django project.
- Nmap installed and available on the backend host.
- MariaDB/MySQL configured if using the database settings currently defined by the project.
- An OpenAI API key for cloud-based AI analysis.
- Internet access for NVD and OpenAI API requests.

### 1. Clone the Repository

```bash
git clone https://github.com/bechakhaled1932-coder/HuginnWatch.git
cd HuginnWatch
```

### 2. Create a Virtual Environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

The repository does not currently provide a verified `requirements.txt`. Identify the dependencies used by the source code and install the compatible versions before running the application.

At minimum, the inspected source imports Django, Django REST Framework, Simple JWT, Streamlit, Requests, and the OpenAI Python SDK. A MySQL-compatible database driver is also required for the configured database backend.

### 4. Configure Secrets and the Database

Before running the application:

- Move the Django secret key, database credentials, NVD API key, and OpenAI API key into environment-based configuration.
- Rotate credentials that have been exposed in the public repository.
- Configure MariaDB/MySQL and verify that the configured database exists.
- Ensure the Django migrations are present and can be applied.
- Verify whether `db.sqlite3` is required or can be removed from version control.

Do not deploy the existing configuration unchanged.

### 5. Start the Backend

From the repository root, after configuring the environment and dependencies:

```bash
python manage.py migrate
python manage.py runserver 0.0.0.0:8000
```

The development server binds to all network interfaces. Restrict access through the VM network configuration and firewall. Do not expose Django's development server directly to an untrusted network.

### 6. Start the Frontend

In a second terminal, activate the virtual environment and run:

```bash
streamlit run app.py
```

The current Streamlit code targets the backend API at `http://127.0.0.1:8000/api/v1`. Update this configuration if the backend runs on another host or in a separate virtual machine.

### 7. Use the Dashboard

1. Open the Streamlit URL displayed in the terminal.
2. Register an account and log in.
3. Add a server by entering its name and IP address.
4. Trigger a scan for that server.
5. Review the detected ports and vulnerability findings.
6. Request an AI-assisted analysis when needed.

Only scan systems for which you have explicit authorization.

## Security Considerations

- Never hardcode API keys, Django secret keys, or database credentials.
- Validate all scan targets before executing Nmap.
- Restrict backend API access and protect administrator accounts.
- Treat CVE matches as potential findings requiring validation.
- Review AI-generated remediation advice before applying changes.
- Keep scan results and server inventories protected from unauthorized access.

## Known Limitations to Verify

- Scheduled scanning is not confirmed in the inspected implementation.
- Service-to-CVE correlation currently uses service-oriented keyword queries and predefined port-based rules.
- MariaDB/MySQL configuration and the tracked SQLite database need reconciliation.
- Dependency versions and supported Python versions have not been established.
- Production deployment and hardened authentication settings require further review.

## License

No license has been confirmed. Add a suitable license before permitting reuse or redistribution.
