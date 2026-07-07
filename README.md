# InvoiceForge

> A modern invoicing application for freelancers, agencies, consultants, and small businesses.

## Vision

InvoiceForge is designed to make creating professional invoices fast and effortless. Rather than functioning as accounting software, it focuses on one task—creating, managing, and exporting invoices—with a clean, modern user experience.

The philosophy is simple:

- Minimal typing
- Maximum automation
- Beautiful PDF output
- Professional architecture
- Easy to extend

---

# Project Goals

## Version 1 (MVP)

- Company settings
- Customer management
- Product/Service catalog
- Draft invoices
- Invoice finalization
- PDF generation
- Invoice history
- PDF download & reprint

---

# Design Principles

- User should type as little as possible.
- Everything should be searchable.
- Products and Services share one Catalog.
- GST is optional.
- Invoices are the source of truth.
- PDFs are generated outputs.
- Finalized invoices are immutable.
- Historical data is preserved using snapshots.
- Build for future expansion without overcomplicating Version 1.

---

# Architecture

Presentation Layer
↓
Flask Routes / Controllers
↓
Service Layer (Business Logic)
↓
Repository Layer (Database Access)
↓
SQLite Database

---

# Core Entities

Workspace
Company Settings
Customer
Catalog Item
Tax Profile
Invoice
Invoice Item

Future:
- Payments
- Quotes
- Receipts
- Reports
- Client Portal

---

# Invoice Lifecycle

Draft
↓
Finalized
↓
PDF Generated
↓
Sent
↓
Paid
↓
Archived

Only Draft invoices are editable.

---

# Data Model Notes

## Customer

Stores customer information.

Invoices store a snapshot of customer data so historical invoices never change.

---

## Catalog Item

One catalog for both Products and Services.

Each invoice stores a snapshot of:

- Name
- Description
- Unit
- Price
- Tax

Changing a catalog item never affects existing invoices.

---

## Invoice

Stores:

- Invoice Number
- Customer Snapshot
- Company Snapshot
- Line Items
- Totals
- Notes
- Terms
- Status
- PDF Location

Invoices are the source of truth.

---

# Tax Philosophy

GST is completely optional.

Supported initially:

- No Tax
- GST

Future support may include additional tax profiles.

---

# Folder Structure

invoiceforge/
│
├── app/
│   ├── routes/
│   ├── services/
│   ├── repositories/
│   ├── models/
│   ├── pdf/
│   ├── templates/
│   ├── static/
│   ├── utils/
│   └── config.py
│
├── instance/
│   └── invoiceforge.db
│
├── generated_invoices/
│
├── tests/
│
├── docs/
│
├── requirements.txt
│
├── run.py
│
└── README.md

---

# Planned Modules

Dashboard

Customers

Catalog

Invoices

Settings

Reports (Future)

Authentication (Future)

---

# Version Roadmap

Version 1
- Working invoicing system

Version 2
- Payments
- Reports
- Search improvements

Version 3
- Quotes
- Receipts
- Email invoices

Version 4
- Multi-workspace
- Client Portal
- Cloud Sync

---

# Tech Stack

Backend
- Python
- Flask

Database
- SQLite
- SQLAlchemy

PDF
- ReportLab

Frontend
- HTML
- CSS
- JavaScript

Future
- Docker
- PostgreSQL