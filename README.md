# 🎬 Movie Ticket Booking Management - Pega Infinity

![Pega](https://img.shields.io/badge/Pega-Infinity%2025.1.3-blue)
![Case Management](https://img.shields.io/badge/Type-Case%20Management-green)
![Status](https://img.shields.io/badge/Status-Live-success)

> Enterprise-grade Case Management solution for automating end-to-end movie ticket booking with automated PDF ticket confirmation.

### 🔗 Live Application
**URL:** https://kr0jfr64.pegacea.net/prweb/app/sales-automation-2/7dDw8f1ha9sKuQCWTYEGQ4KIfKjcJMwn*/!STANDARD?pzuiactionzzz=CXtycX1mYzdlZjc2NzJmOTBjZDk4OTdiYjA3ZTIyYWMyNzIwZjk3NDBmYzNiYjZkMjZmZGM4Mjc5ZGUwNDdjYTJlMGJjMzQ2ZDU3NmU0NzU3NjBkMWQ2NzJiZDBjNTFhMzcyNGY=*
**Access:** Pega Infinity Trial - Preview Mode
**Version:** 25.1.3

### 📋 Overview
**Case Type:** Movie Ticket Request
**Platform:** Pega Platform 25.1.3 | Cosmos Design System

This application streamlines the movie ticket booking lifecycle from initial customer request to final ticket generation, ensuring SLA compliance and auditability.

### 🔄 6-Stage Case Lifecycle

| Stage | Name | Owner | Key Automation |
| :--- | :--- | :--- | :--- |
| 1 | Request Submission | Customer | Data Collection |
| 2 | Availability Check | System | Decision Table - Ticket Validation |
| 3 | Cost Calculation | System | Data Transform - TotalCost = Price * Quantity |
| 4 | Manager Approval | Manager | Approval / Rejection + Email |
| 5 | Booking Execution | System | Ticket ID (TICKET-XXX) + Seat Allocation |
| 6 | Resolution | System | Create PDF + Email Confirmation + Resolve |

**Stage 6 - Resolution Configuration (Your Evidence):**
- Create PDF: View=`Details`, File=`Ticket_Confirmation.pdf`, Category=`File`, Attach to Case=`Yes`
- Send Email: With Ticket Details + PDF Attachment
- Verification: Tested with Case ID T-13, Attachment count = 1

### ✨ Key Features

- **Data Model:** 20+ Properties (CustomerName, Email, Phone, MovieName, Theater, ShowDate, ShowTime, NoOfTickets, Price, TotalCost, TicketID, SeatNumbers)
- **Decision Management:** Decision Table for availability check
- **Declarative Logic:** Data Transforms for cost & ticket generation
- **Automation:** Create PDF & Correspondence
- **UI/UX:** Cosmos UI, Responsive Views
- **Personas:** Customer & Manager
- **Reporting:** Booking insights dashboard

### 🏗️ Architecture Flow
