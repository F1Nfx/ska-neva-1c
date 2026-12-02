<div align="center">

# SKA-Neva: Football Club Financial Management

**A standalone 1C:Enterprise 8.3 configuration developed from scratch for managing the finances of a fictional football club.**

[![Platform](https://img.shields.io/badge/Platform-1C%3AEnterprise%208.3-yellow.svg)]()
[![Language](https://img.shields.io/badge/Language-1C-red.svg)]()
[![Project Type](https://img.shields.io/badge/Type-Pet%20Project-blue.svg)]()

</div>

---

## Table of Contents

- [Project Overview](#project-overview)
- [Implemented Features](#implemented-features)
- [Tech Stack](#tech-stack)
- [How to Deploy](#how-to-deploy)
- [Screenshots](#screenshots)

---

## Project Overview

This project was created as a pet project to practice designing 1C architecture, working with metadata, writing business logic using the built-in language, and creating analytical reports using the Data Composition System (DCS). The system is designed to manage the financial operations of a football club, from planning the budget to printing financial contracts.

---

## Implemented Features

| Area | Description |
| :--- | :--- |
| **Subsystems** | The user interface is logically split into "Club" and "Finance" sections with nested subsystems for "Budget" and "Payments". |
| **Catalogs** | Players, Counterparties (sponsors, suppliers, agents), Budget Items, and CFD (Centers of Financial Responsibility: Main squad, Academy, Youth team). |
| **Documents** | Budget (planning), Contract (employment/transfer/sponsorship), Payment (actual cash flow). |
| **Accumulation Register** | `ClubBudget` register used to accumulate planned and actual financial data. |
| **Business Logic** | Budget limit control. When posting a payment, the system checks the remaining budget. Exceeding the limit triggers an error and prevents posting. |
| **Reports (DCS)** | Plan/Fact Budget (grouped by CFD and items) and Cash Flow (detailed by contracts). |
| **Print Forms** | Generation of a printable contract form using a custom layout and spreadsheet document. |
| **Access Rights** | Basic role-based access (Manager can only view the Club section; Financier has full access). |

---

## Tech Stack

* **Platform:** 1C:Enterprise 8.3 (Educational version)
* **Language:** 1C built-in language
* **Tools:** 1C Configurator, Data Composition System (DCS), Spreadsheet Documents

---

## How to Deploy

1. Download the configuration export file (`.cf`) from the repository.
2. Open the 1C Configurator and create a new empty infobase (without configuration).
3. Go to `Configuration` -> `Open configuration from file` and select the downloaded `.cf` file.
4. Press `F7` (Update database configuration) and then `F5` to launch the application.

---

## Screenshots

*(Replace the placeholders below with actual screenshots of your project)*

### Main Interface
`[Insert screenshot of the Finance section]`

### Plan/Fact Report
`[Insert screenshot of the DCS report]`

### Printed Contract
`[Insert screenshot of the printed contract form]`
