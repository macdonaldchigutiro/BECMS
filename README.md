# SBECMS

## Supermarkets Blockchain-Enabled Change Management System

**SBECMS** is a multi-role supermarket change management system originally developed as a prototype to manage, record and monitor customer change transactions across multiple supermarket outlets.

The system was designed around the idea of using a blockchain-enabled approach to improve traceability, accountability and transparency when supermarket customers leave or collect change.

> **Project Status:** Original 2023 prototype preserved for portfolio and future redevelopment.

---

## 💡 Project Purpose

In many retail environments, customers may leave small amounts of change with a supermarket and later return to collect it.

SBECMS was designed to provide a structured digital system for recording these transactions and maintaining an auditable history of money added and withdrawn.

The system supports multiple supermarkets, administrators and till operators through role-based interfaces.

---

## 👥 User Roles

### Super Admin

The Super Admin can:

* View overall supermarket activity
* Manage supermarket outlets
* Manage users
* View transaction history
* Monitor change addition and collection usage
* Access usage charts and reporting

### Shop Admin

A Shop Admin can:

* Manage cashiers
* View supermarket-specific transaction history
* Monitor supermarket activity
* Manage access credentials for till operators

### Cashier / Till Operator

A cashier can:

* Add customer change
* Record change collection
* View transaction history
* Track customer balances
* Record client identifiers for transactions

---

## ✨ Core Features

* User authentication
* Role-based dashboards
* Supermarket/outlet management
* Cashier management
* Add Change functionality
* Take Change functionality
* Customer balance tracking
* Transaction history
* Multi-store administration
* Audit-style transaction records
* Dashboard analytics
* Form validation and error handling
* Searchable transaction tables
* Export to Excel
* Export to PDF
* Print reporting

---

## 📊 Dashboard & Reporting

The Super Admin dashboard provides a high-level overview of system usage across participating supermarkets.

The original prototype includes visual comparisons for:

* Change addition usage
* Change collection usage
* Supermarket activity

Transaction history can also be reviewed at multiple levels, including:

* Super Admin
* Shop Admin
* Cashier / Till Operator

---

## 🏗️ Project Structure

```text
BECMS/
│
├── docs/
│   └── screenshots/
│
├── src_files/
│   ├── addchange.html
│   ├── admdashboard.html
│   ├── adminhistory.html
│   ├── casdashboard.html
│   ├── cashier.html
│   ├── datatables.css
│   ├── home.html
│   ├── homesidebar.html
│   ├── index.html
│   ├── shopadminhistory.html
│   ├── shophistory.html
│   ├── supermarkets.html
│   ├── takechange.html
│   └── users.html
│
├── .gitignore
└── README.md
```

---

## 🛠️ Technologies Used

The original prototype was developed using:

* HTML5
* CSS3
* JavaScript
* Bootstrap
* AdminKit dashboard components
* DataTables
* SweetAlert
* Web3-related JavaScript components

---

## 📸 Screenshots

### Login

![SBECMS Login](docs/screenshots/login.png)

### Super Admin Dashboard

![Super Admin Dashboard](docs/screenshots/super-admin-dashboard.png)

### Shop Admin Dashboard

![Shop Admin Dashboard](docs/screenshots/shop-admin-dashboard.png)

### Cashier Dashboard

![Cashier Dashboard](docs/screenshots/cashier-dashboard.png)

### Add Change

![Add Change](docs/screenshots/add-change.png)

### Transaction History

![Transaction History](docs/screenshots/transaction-history.png)

---

## 🔄 Typical Workflow

1. A supermarket outlet is registered.
2. A Shop Admin is assigned to the outlet.
3. Cashiers or till operators are created.
4. A customer leaves change with the supermarket.
5. The cashier records the amount and customer identifier.
6. The customer balance is updated.
7. When the customer collects change, the transaction is recorded as change out.
8. The new balance is calculated.
9. Administrators can review transaction history and usage reports.

---

## 🔐 Security & Access

The prototype includes role-specific access and passcode-based user management.

Future versions should strengthen security through:

* Secure password hashing
* Token/session-based authentication
* Server-side validation
* Role-based authorization
* Environment-based secrets
* Audit logging
* Database-level access controls

---

## 🚧 Current Status

This repository preserves the original working prototype developed in 2023.

Some dependencies, styling resources and older implementation choices may require updating before the application is used as a modern production system.

The project is being retained as both:

* A software portfolio project
* A foundation for a future modernised version

---

## 🚀 Future Development — SBECMS 2.0

A future version could include:

* Modern React or Next.js frontend
* Secure backend API
* PostgreSQL database
* Improved role-based authentication
* Responsive mobile design
* Modern dashboard analytics
* Immutable transaction audit records
* Better blockchain integration
* QR-based customer identification
* Automated reporting
* Cloud deployment
* Improved security and testing

---

## 👨‍💻 Developer

**Macdonald Chigutiro**

Software developer interested in practical business systems, digital transformation, web development and blockchain-enabled applications.

---

## 📄 Note

SBECMS is an experimental and educational software project. The current repository represents the original prototype and should not be treated as production-ready financial software without further security, testing and architectural improvements.
