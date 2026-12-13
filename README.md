# DocLine — Clinic and Pharmacy Software

[فارسی](README.fa.md)

> **This is a public showcase.** The source code is private and is not included in this repository.

A suite of Windows programs for clinics and pharmacies on one central server: reception and a live queue, appointments, the doctor's visit and prescription with Iran's full drug list, prescription pickup by code, stock, counter sales and the pharmacy till.

**Portfolio page:** https://sohaibbasharat.pro/en/projects/docline/

## Overview

DocLine is a suite of Windows programs for clinics and pharmacies, all connected to one central server: the secretary admits patients and books appointments, the doctor runs the visit and writes the prescription, and the pharmacy dispenses it with a 6-digit code and the patient's national ID. I started it in October 2026 and it is in active development.

Clinics and pharmacies usually run separate programs, with a paper prescription or an insurance tracking code as the only bridge between them. DocLine puts both sides on one central server so that several clinics (with several doctors) and several pharmacies across a city share one system; the clients talk to the server only through its API and never touch the database directly.

The clinic program has two parts. The secretary admits patients by national ID, runs the waiting queue and call-ins — updated live on every computer through SignalR — books appointments, sets the doctor's working hours, keeps the service tariffs, the laser and cosmetic procedure schedule, the clinic's supplies and the till. The doctor sees vital signs, ICD-10 diagnoses, history and drug allergies and the patient's full record, writes prescriptions by searching Iran's full drug list (about 4,000 generics and 34,000 products) with generics by default and ready-made templates, issues certificates and forms, and gets an activity report with Excel export. Insured prescriptions are filled into the insurers' e-prescription portals from inside the program, and the tracking code is printed on the prescription.

The pharmacy program finds a prescription by its 6-digit code and the patient's national ID (locking after repeated failed searches), dispenses it and sends the invoice to the till. Stock is tracked by batch and expiry: first-expiry-first-out, expired batches are never sold and nothing is sold without enough stock. Barcode counter sales, the pharmacy's own non-drug items, purchase invoices with Excel import, stocktaking, returns and sales reports are in the same program. Drug prices are updated with one Excel file: download, edit, upload, preview and apply.

The server is ASP.NET Core on .NET 10 with PostgreSQL (EF Core), JWT authentication and fixed roles (secretary, doctor, pharmacist, technician and cashier), and sensitive changes are recorded in an audit log. The clients are WPF with MVVM, installed and updated through Velopack. The drug list is read and merged automatically from Iran's Food and Drug Administration site. Each clinic's and pharmacy's licence, and switches for sections such as laser procedures and prescription referrals, are managed from a central admin panel.

## Features

- Patient admission by national ID and a live waiting queue with call-ins on every clinic computer
- Appointments, the doctor's working hours and service tariffs
- Laser and cosmetic procedure scheduling and clinic supplies
- Visits with vital signs, ICD-10 diagnoses, history and drug allergies
- Prescriptions from Iran's full drug list with generics by default and ready-made templates
- Prescriptions filled into insurers' e-prescription portals, with the tracking code printed
- Certificates, forms and a doctor activity report with Excel export
- Pharmacy pickup with a 6-digit code and national ID, locked after failed searches
- Stock by batch and expiry, first-expiry-first-out, no sale without stock
- Barcode counter sales, till, returns, purchase invoices and stocktaking
- Drug prices updated from one Excel file, previewed before they apply
- Separate roles for secretary, doctor, pharmacist, technician and cashier

## Tech stack

C#, .NET 10, WPF, CommunityToolkit.Mvvm, ASP.NET Core, SignalR, JWT, PostgreSQL, EF Core, WebView2, ClosedXML, Velopack, RTL UI

## My role

Full-stack developer: architecture, desktop clients, API, deployment and testing

_In active development. All patients, doctors, prescriptions and other data in the screenshots are fictional._

## Screenshots

![The doctor's visit screen: vital signs, diagnosis and prescribing from the drug list](screenshots/01.webp)
*The doctor's visit screen: vital signs, diagnosis and prescribing from the drug list*

![Today's reception and queue with each patient's status](screenshots/02.webp)
*Today's reception and queue with each patient's status*

![The secretary's dashboard: today's figures, the waiting queue and frequent tasks](screenshots/03.webp)
*The secretary's dashboard: today's figures, the waiting queue and frequent tasks*

![Booking appointments from the doctor's free slots](screenshots/04.webp)
*Booking appointments from the doctor's free slots*

![The doctor's weekly working hours](screenshots/05.webp)
*The doctor's weekly working hours*

![The clinic's service tariffs](screenshots/06.webp)
*The clinic's service tariffs*

![Laser and cosmetic procedure schedule with time, place and cost](screenshots/07.webp)
*Laser and cosmetic procedure schedule with time, place and cost*

![Clinic supplies with stock and purchases](screenshots/08.webp)
*Clinic supplies with stock and purchases*

![The patient record with past visits and prescriptions](screenshots/09.webp)
*The patient record with past visits and prescriptions*

![Doctor activity report: visits, prescriptions and the most prescribed drugs](screenshots/10.webp)
*Doctor activity report: visits, prescriptions and the most prescribed drugs*

![Dispensing a prescription with its 6-digit code and the patient's national ID](screenshots/11.webp)
*Dispensing a prescription with its 6-digit code and the patient's national ID*

![The pharmacy till: queued invoices and payment](screenshots/12.webp)
*The pharmacy till: queued invoices and payment*

![Pharmacy stock with batches, expiry dates and each item's stock card](screenshots/13.webp)
*Pharmacy stock with batches, expiry dates and each item's stock card*

![Pharmacy counter sale with search and basket](screenshots/14.webp)
*Pharmacy counter sale with search and basket*

![DocLine clinic sign-in for the doctor and the secretary](screenshots/15.webp)
*DocLine clinic sign-in for the doctor and the secretary*

---

Built by **Sohaib Basharat** · [sohaibbasharat.pro](https://sohaibbasharat.pro/en/)
