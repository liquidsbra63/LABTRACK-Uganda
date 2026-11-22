# LABTRACK Uganda

### Laboratory Management Information and Analytics Dashboard

**A web-based laboratory operations monitoring and decision-support prototype developed as a Health Informatics capstone project.**

**Live application:** https://labtrack-uganda.netlify.app/

**Source code:** https://github.com/liquidsbra63/LABTRACK-Uganda

---

## 1. Project Overview

LABTRACK Uganda is a web-based laboratory analytics dashboard designed to support laboratory managers and technologists in monitoring laboratory workload, turnaround time (TAT), processing status, departmental performance and operational efficiency.

The application transforms laboratory order data into interactive visualizations and key performance indicators to support evidence-informed operational decisions.

The system was developed as an academic prototype using synthetic laboratory records. It is not intended for clinical diagnosis, patient management or production use with identifiable patient information.

## 2. Problem Statement

Healthcare laboratories play an essential role in clinical decision-making. However, delays in laboratory testing, limited visibility into pending orders and fragmented performance reporting can affect service delivery.

Laboratory managers need accessible tools to identify workflow bottlenecks, assess turnaround-time compliance and monitor departmental performance.

LABTRACK Uganda demonstrates how web technologies and data analytics can address these operational information needs.

## 3. Project Objectives

1. Develop an interactive laboratory performance dashboard.
2. Monitor laboratory turnaround time, workload and processing status.
3. Integrate multiple data sources into a single analytical interface.
4. Implement secure staff authentication and role-based access.
5. Support operational monitoring through automated email alerts.
6. Evaluate usability, responsiveness, accessibility and browser compatibility.
7. Deploy a working cloud-hosted prototype accessible through HTTPS.

## 4. Key Features

### Dashboard and analytics

The application provides four main performance indicators:

- Total laboratory orders
- Average turnaround time
- Pending laboratory orders
- Turnaround-time compliance

Seven charts support analysis of departmental workload, daily order trends, turnaround time, order status, rejection patterns, compliance and departmental benchmark comparisons.

### Interactive filtering

Users can filter the dashboard by department and date range, reset filters and inspect chart tooltips.

### Data export

Authorized managers can export aggregated dashboard summaries in CSV format.

### Staff authentication

Supabase Authentication supports staff login, with separate manager and laboratory technologist roles.

Role-based permissions determine access to applicable dashboard functionality.

### Automated email alerts

A Supabase Edge Function evaluates departmental turnaround-time compliance against a configured threshold.

The demonstration alert logic uses:

- TAT compliance threshold below 80%
- Minimum of 10 eligible completed orders
- Consolidated email notifications
- A 24-hour cooldown to reduce repeated alerts

The function was tested through manual invocation. Continuous scheduled execution is not claimed as an implemented feature.

## 5. Data Sources

LABTRACK integrates three sources:

| Source | Description |
|---|---|
| Supabase PostgreSQL | 1,000 synthetic laboratory orders |
| Laboratory TAT benchmark CSV | Illustrative departmental turnaround-time targets |
| Uganda health reference CSV | Reference values used in a contextual comparison panel |

The synthetic laboratory orders include departments, test categories, timestamps, processing status, target turnaround time and rejection information.

The benchmark values are illustrative and should not be interpreted as official national laboratory standards.

The Uganda reference values are included for contextual demonstration; their source and comparability require verification before external research or policy use.

## 6. Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling and responsive layouts |
| JavaScript | Application logic, data processing and filtering |
| Chart.js | Interactive visualizations |
| Supabase PostgreSQL | Laboratory data storage |
| Supabase Authentication | Staff authentication |
| Supabase Row Level Security | Database access policies |
| Supabase Edge Functions | Server-side alert processing |
| Resend | Email delivery |
| Git and GitHub | Version control and source code hosting |
| Netlify | Cloud website deployment and HTTPS |

## 7. System Architecture

LABTRACK follows a browser-based client and cloud-backend architecture.

```text
                  LABTRACK USERS
               Manager / Technologist
                         |
                         v
                  Web Browser
                    HTTPS/TLS
                         |
                         v
                Netlify Web Hosting
                HTML / CSS / JS
                         |
             +-----------+-----------+
             |                       |
             v                       v
       Supabase Cloud          CSV Data Sources
       - Authentication        - TAT Benchmarks
       - PostgreSQL            - Health Reference
       - RLS Policies
             |
             v
       Supabase Edge Function
             |
             v
       Resend Email Service
             |
             v
       Authorized Alert Recipient
```

The browser loads the application from Netlify and accesses authorized laboratory records through Supabase.

JavaScript processes the retrieved data and updates the dashboard indicators and charts.

Private email-service credentials are handled by the server-side Edge Function rather than exposed in frontend code.

## 8. Repository Structure

```text
LABTRACK-Uganda/
|
|-- index.html
|
|-- css/
|   |-- style.css
|
|-- js/
|   |-- app.js
|   |-- auth.js
|   |-- supabaseClient.js
|
|-- data/
|   |-- laboratory_orders.csv
|   |-- laboratory_tat_benchmarks.csv
|   |-- uganda_health_reference.csv
|
|-- README.md
```

Additional development utilities may also be present in the repository.

## 9. Running the Application Locally

### Prerequisites

- A modern web browser
- Visual Studio Code or another code editor
- A local web server such as VS Code Live Server
- Internet access for Supabase services
- Authorized LABTRACK staff credentials

### Installation

Clone the repository:

```bash
git clone https://github.com/liquidsbra63/LABTRACK-Uganda.git
```

Open the project folder:

```bash
cd LABTRACK-Uganda
```

Open the project in Visual Studio Code and start `index.html` using Live Server.

The application can then be accessed through a local address such as:

```text
http://127.0.0.1:5500/index.html
```

The local port may vary.

**Note:** Dashboard access requires a correctly configured Supabase project and an authorized staff account. Cloning the repository does not automatically provide access to the database or private services.

## 10. Live Demonstration

Visit:

https://labtrack-uganda.netlify.app/

The website is publicly reachable, but dashboard access requires valid LABTRACK staff credentials.

For assessment purposes, demonstration credentials should be provided privately to the lecturer or authorized examiner.

Do not publish passwords or administrative secrets in this repository.

## 11. Security and Data Governance

The prototype incorporates several security measures:

- HTTPS access through Netlify
- Supabase staff authentication
- Manager and technologist roles
- PostgreSQL Row Level Security policies
- Restricted access to alert logs
- Server-side handling of email API credentials
- Synthetic laboratory data instead of identifiable patient records

The project uses synthetic records for academic demonstration and does not require disclosure of real patient information.

Production deployment with real patient data would require further privacy, security, governance and regulatory assessment.

## 12. Standards and Interoperability

LABTRACK does not currently implement an HL7 FHIR API or HL7 v2 messaging.

Future interoperability development could map laboratory orders and reports to relevant HL7 FHIR resources, including:

- `ServiceRequest` for laboratory orders
- `Specimen` for laboratory samples
- `Observation` for laboratory findings
- `DiagnosticReport` for laboratory reports

Terminology standards such as LOINC and SNOMED CT could support standardized representation of laboratory tests and clinical concepts.

These are proposed extensions, not features already implemented.

## 13. Testing and Evaluation

The prototype underwent functional and interface testing.

### Functional verification

- Successful manager and technologist login
- Retrieval of 1,000 synthetic laboratory orders
- Dashboard indicator calculations
- Chart rendering and tooltips
- Department and date filtering
- Filter reset
- Role-based functionality
- Email-alert triggering and cooldown behavior
- Live Netlify deployment

### Browser testing

The application was tested using:

- Google Chrome
- Mozilla Firefox
- Microsoft Edge

Core dashboard functions operated successfully in the tested browsers.

### Responsive design

Layouts were visually checked at mobile, tablet and desktop viewport sizes.

### Lighthouse results

| Environment | Performance | Accessibility | Best Practices | SEO |
|---|---:|---:|---:|---:|
| Clean Chrome desktop | 99 | 96 | 96 | 90 |
| Clean Chrome mobile, initial | 58 | 96 | 96 | 90 |
| Clean Chrome mobile, after chart animation change | 60 | 96 | 96 | 90 |

The mobile performance result remains below the desired target and is an acknowledged limitation.

Lighthouse accessibility results are automated indicators and do not constitute full WCAG 2.2 AA certification.

## 14. Known Limitations

The current prototype has several limitations:

1. It uses synthetic rather than live clinical data.
2. Mobile performance requires further optimization.
3. It does not currently support HL7 FHIR integration.
4. Email alerts were demonstrated through manual function invocation rather than a confirmed continuous schedule.
5. External health reference figures require independent source verification.
6. Additional stakeholder evaluation and production security assessment would be needed before operational deployment.

## 15. Future Improvements

Potential future development includes:

- HL7 FHIR integration with laboratory information systems
- Standardized laboratory coding using LOINC
- Improved mobile performance
- Scheduled alert evaluation
- Expanded usability testing with laboratory staff
- Additional operational analytics
- Improved accessibility and offline-capable workflows

## 16. Academic Information

**Project:** LABTRACK Uganda — Laboratory Management Information and Analytics Dashboard

**Student:** Ibrahim Mutyaba

**Registration Number:** 2026MHIAWD-A002

**Programme:** Master of Health Informatics and Analytics

**Course Unit:** Introduction to Information Technology

**University:** Clarke International University

**School:** School of Public Health Management

**Supervisor:** Mr. Abal Alex

**Submission Date:** 23 November 2026

## 17. Disclaimer

LABTRACK Uganda is an academic demonstration project.

The application uses synthetic laboratory data and should not be used as a production clinical laboratory information system without additional validation, security review, regulatory assessment and operational testing.

---

**Developed by Ibrahim Mutyaba | Clarke International University | 2026**
