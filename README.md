<h1 align="center">👋 Hi, I'm Oabusa Madubung</h1>
<h3 align="center">IT Graduate | IT Support | Service Desk | Infrastructure | Software Development</h3>

<p align="center">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoft-sql-server&logoColor=white" alt="SQL Server" />
  <img src="https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white" alt="MariaDB" />
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white" alt="PowerShell" />
  <img src="https://img.shields.io/badge/Windows_Server-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows Server" />
  <img src="https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" alt="Ubuntu" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
</p>

---

## 🧑‍💻 About Me

I'm an **Information Technology graduate** with a Diploma in Information Technology (NQF Level 6) from Belgium Campus iTversity and nine months of practical experience through Work Integrated Learning and volunteer contribution at Binary Bit Technologies.

My experience covers software development, application support, SQL data validation, API testing, technical troubleshooting, and root-cause analysis.

I also build independent infrastructure and IT support labs to develop practical skills in Windows Server administration, Active Directory, Linux server environments, help desk operations, and PowerShell automation.

🔹 **Currently seeking:** Entry-level opportunities in IT Support, Service Desk, IT Infrastructure, Application Support, and graduate IT programmes.

🔹 **Currently learning:** CompTIA Network+

🔹 **Interested in:** Systems Administration, IT Service Management, Cloud Technologies, Automation, Software Development, and Business Intelligence.

---

## 🛠️ Technical Skills

| **Category**                           | **Technologies & Skills**                                                                                  |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| **Software Development & API Testing** | JavaScript, Node.js, Express.js, React.js, HTML, CSS, Postman, REST APIs                                   |
| **Databases & Reporting**              | Microsoft SQL Server, SSMS, T-SQL, MariaDB, SQL Queries, Data Validation, Power BI                         |
| **Operating Systems**                  | Windows 10/11, Windows Server 2022, Ubuntu Linux                                                           |
| **Infrastructure & Administration**    | Active Directory Domain Services (AD DS), DNS, Static IP Addressing, PowerShell, Apache, VirtualBox        |
| **Networking**                         | TCP/IP, IPv4, Subnetting Fundamentals, DNS, DHCP, LAN/WAN, Basic Connectivity Troubleshooting              |
| **IT Service Management**              | osTicket, Incident Management, Ticket Lifecycle, SLA Configuration, Help Topics, Department & Agent Access |
| **Tools & Collaboration**              | Git, GitHub, Trello, Postman, VS Code, Microsoft 365                                                       |

---

## 📂 Featured Projects

### 🎫 HelpDesk Pro – Enterprise Help Desk Home Lab

*osTicket | Ubuntu Linux | Apache | PHP | MariaDB | ITSM | SLA Management*

A self-hosted IT Help Desk environment installed on Ubuntu Linux, configured to simulate a corporate IT Support department and its incident management workflow.

**Implementation:**

- Installed and deployed osTicket on an Ubuntu Linux virtual machine using Apache, PHP, and MariaDB.
- Created a dedicated application database and database user with appropriate permissions.
- Applied post-installation security measures to the application configuration.
- Configured two support departments: IT Support and Networking.
- Created three priority-based SLA plans: SEV-A, SEV-B, and SEV-C.
- Configured three Help Topics with departmental assignment and priority routing.
- Managed simulated support incidents from ticket submission through investigation and resolution.
- Documented hardware, network connectivity (DHCP), and Active Directory account-lockout scenarios, including root cause and verification.

🔗 [**View Repository – HelpDesk Pro**](https://github.com/Reignmad/HelpDesk-Pro-IT-Service-Management-Implementation.git)

---

### 🖥️ Enterprise Windows Server & Active Directory Home Lab

*Windows Server 2022 | Windows 10 | Active Directory | DNS | PowerShell | VirtualBox*

An independent enterprise infrastructure lab demonstrating Windows Server administration, domain management, user provisioning, and PowerShell automation.

**Implementation:**

- Deployed a Windows Server 2022 domain controller and Windows 10 client.
- Configured static IP addressing and DNS forwarding.
- Designed six organisational units (IT, HR, Finance, Sales, Marketing, and Operations) to simulate a corporate structure.
- Developed PowerShell scripts to bulk-create **1,000 test user accounts** across organisational units.
- Automated password resets for **995 test accounts** using PowerShell.
- Joined a Windows workstation to the domain and validated login and account-administration workflows.
- Documented the environment, configurations, and troubleshooting procedures.

🔗 [**View Repository – Active Directory Lab**](https://github.com/Reignmad/Active-Directory-Lab.git)

---

### ☁️ CloudOps Deployment Monitoring

*Docker | Docker Compose | GitHub Actions | GHCR | Nginx | Prometheus | Grafana | Node Exporter | OCI Ubuntu VM*

An automated CI/CD and observability platform demonstrating container orchestration, reverse proxying, systems monitoring, and cloud deployment on Oracle Cloud Infrastructure.

**Implementation:**

- Containerized a Node.js application (`./app/Dockerfile`) alongside Nginx (`1.27-alpine`), Prometheus (`v2.55.1`), Grafana (`11.3.1`), and Node Exporter (`v1.8.2`) using Docker Compose on an isolated bridge network (`cloudops-net`) with persistent volumes.
- Configured Nginx as a reverse proxy on port `80` exposing `/health` and `/api/status` endpoints while routing internal container traffic.
- Set up Prometheus and Node Exporter to scrape application and Linux host metrics, paired with Grafana (`:3001`) provisioned with a Prometheus datasource.
- Built a two-stage GitHub Actions workflow (`build-and-push` and `deploy-to-oci`) that builds from `./app/Dockerfile`, pushes `:latest` and commit-SHA tags to GitHub Container Registry (GHCR), and deploys over SSH to an OCI Ubuntu VM.
- Resolved lowercase GHCR repository naming constraints and subdirectory build context configuration to achieve end-to-end automated deployments on pushes to `main`.
- Documented architecture, service networking, deployment runbooks, and troubleshooting lessons in a wiki-style repository README.

🔗 [**View Repository – CloudOps Deployment Monitoring**](https://github.com/Reignmad/cloudops-deployment-monitoring.git)

---

## 💼 Practical Experience

### Binary Bit Technologies

**Work Integrated Learning (WIL) – ICT Development**  
3 November 2025 – 30 April 2026  
*Preceded by volunteer contribution: 27 August 2025 – 31 October 2025*

Practical exposure to:

- Building and maintaining client-facing web applications and internal systems (booking, scheduling, e-commerce, and operational).
- Backend functionality and frontend interface development using JavaScript, with some PHP exposure.
- Investigating software bugs and data-related issues through structured troubleshooting and root-cause analysis.
- SQL database validation and data consistency checks.
- REST API testing using Postman.
- Translating business requirements into technical tasks.
- Sprint task tracking using Trello.
- Technical documentation and Git/GitHub version control.

---

## 🎓 Education

**Diploma in Information Technology – NQF Level 6**  
Belgium Campus iTversity  
Graduated: 15 May 2026

Academic focus: Software Development, Web Development, and Databases.

---

## 📜 Certifications & Professional Development

| **Certification** | **Issuer** | **Status**         |
| ----------------- | ---------- | ------------------ |
| SQL Associate     | DataCamp   | Completed          |
| CompTIA Network+  | CompTIA    | Currently studying |

---

## 📫 Let's Connect

<p align="center">
  <a href="https://www.linkedin.com/in/oabusa-madubung">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:oabusamadubung41@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://github.com/Reignmad">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
  <a href="https://reignmad.github.io">
    <img src="https://img.shields.io/badge/Portfolio-222222?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio" />
  </a>
</p>

---

<p align="center">
  <i>"Bridging the gap between software development and IT infrastructure through practical learning and problem-solving."</i>
</p>
