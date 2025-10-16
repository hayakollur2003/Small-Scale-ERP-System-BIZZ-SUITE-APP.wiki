# 📖 User Guide

This guide provides a detailed walkthrough of all the features and modules available in BizSuite Pro.

## Table of Contents
1.  [Getting Started](#1-getting-started)
2.  [The Dashboard](#2-the-dashboard)
3.  [Finance Management](#3-finance-management)
4.  [Products & Inventory](#4-products--inventory)
5.  [Customer Management](#5-customer-management)
6.  [Invoicing Workflow](#6-invoicing-workflow)
7.  [Reporting](#7-reporting)
8.  [Settings](#8-settings)

---

### 1. Getting Started
To begin using BizSuite Pro, you have two options:
* **Sign Up:** Create a secure, private account using your email and a password. All your data will be linked exclusively to this account.
* **Demo Mode:** Click the "Demo Mode" button to explore the application with pre-loaded sample data. This is a great way to test features without creating an account.

### 2. The Dashboard
The Dashboard is your mission control center. It provides a high-level overview of your business's health.
* **Key Metrics (KPIs):** At the top, you'll find real-time cards for Total Revenue, Net Profit, New Customers, and Items Sold.
* **Charts:** Visualize your financial performance with the "Revenue vs Expenses" bar chart.
* **Quick Actions:** Instantly access common tasks like adding a new product, customer, or expense.
* **Low Stock Alerts:** This section automatically flags any products that are running low or are out of stock, helping you manage reordering.

### 3. Finance Management
This module is for tracking every dollar that comes in and goes out.
* **Adding an Expense:** Click the "Add Expense" button. A modal will appear where you can enter the expense category, amount, date, and an optional description.
* **Transaction History:** This is a complete, chronologically sorted list of all sales (from invoices) and expenses.
* **Filtering:** Use the filter controls to narrow down the transaction list by a specific date range or by type (Sales only or Expenses only).
* **Financial Summary:** The card on the right provides a clear summary of your total revenue, total expenses, and the resulting net profit based on the filtered data.

### 4. Products & Inventory
This is where you manage what you sell.
* **Adding/Editing Products:** Use the "Add Product" button to open a modal. Fill in details like Name, SKU, Category, Quantity, Sale Price, and Unit Cost. To edit, click the "Edit" button on any product in the list.
* **Inventory List:** This provides a dedicated view of your stock levels, unit costs, and the total value of your stock for each item.
* **Stock Status:** The system automatically assigns a status badge (`In Stock`, `Low Stock`, `Out of Stock`) to each item based on its quantity.

### 5. Customer Management
Manage your client relationships from one place.
* **Adding/Editing Customers:** Use the "Add Customer" button to save client information, including name, email, company, and customer type (e.g., Retail, Corporate).
* **Customer List:** The main view shows all your customers. You can quickly search for a specific client using the search bar.

### 6. Invoicing Workflow
Creating and managing invoices is a core feature.
1.  **Start from the Customers page:** Find the customer you wish to invoice and click the **Invoice** button in their row.
2.  **Add Products:** In the "Create Invoice" modal, select products from the dropdown menu and click "Add". The dropdown only shows products that are currently in stock.
3.  **Adjust Quantities:** Change the quantity for each line item as needed. The subtotal, tax, and grand total will update in real-time.
4.  **Save & Generate:** Once you are done, click "Save & Generate Invoice". This action is final: it saves the invoice to your records and **automatically deducts the sold quantities from your inventory**.
5.  **View & Export:** You will be taken to the invoice view, where you can **Print** the invoice directly or **Download it as a PDF**.

### 7. Reporting
Gain deeper insights into your business performance.
* **Generate Reports:** Navigate to the Reports page and click "Generate" on the report you need (Sales, Inventory, Expenses, etc.).
* **View & Export:** A modal will display the generated report. From here, you can **Export to CSV** for use in spreadsheet software like Excel or Google Sheets, or **Export to PDF** for a professional, printable document.

### 8. Settings
Manage your user account.
* **User Profile:** View the email address associated with your account.
* **Change Password:** A link or button to initiate the password change process via Firebase's secure system.