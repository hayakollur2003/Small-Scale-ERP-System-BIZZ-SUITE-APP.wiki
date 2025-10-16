# 👨‍💻 Developer Guide

This guide is for developers who want to understand the technical architecture of BizSuite Pro, set up a local development environment, and contribute to the project.

## Core Technologies
* **Frontend:** Vanilla JavaScript (ES6+), HTML5, CSS3
* **Backend & Database:** Google Firebase (Firestore & Authentication)
* **Styling:** Tailwind CSS (via CDN)
* **Charting:** Chart.js (via CDN)
* **Dependencies:** All libraries are loaded via CDN, meaning no `npm install` step is required.

## Project Architecture
BizSuite Pro is a **serverless single-page application (SPA)**.

* **Frontend Logic:** All application logic resides in a single `index.html` file within the `<script>` tag. The application dynamically renders different "pages" by manipulating the DOM, hiding and showing sections based on user interaction. There is no client-side router; navigation is handled by simple hash changes (`#dashboard`).
* **Backend (Firebase):**
    * **Firebase Authentication** handles all user sign-up, login, and session management.
    * **Firestore** is the NoSQL database. All data (products, customers, etc.) is stored in a top-level `users` collection. Each user's data is stored in a document keyed by their unique User ID (UID), with their business data stored in subcollections. This ensures complete data isolation between users.
* **Data Flow:** Upon login, the application sets up real-time listeners (`onSnapshot`) to the user's Firestore collections. When data is added, modified, or deleted in the database, the listener fires, updates a local JavaScript array (e.g., `products`), and triggers a UI re-render function (`updateAllViews()`). This creates a seamless, real-time experience.

## Firestore Data Model
All data is scoped to the logged-in user. The structure is as follows:

* `users/{userId}`
    * `/products/{productId}` - (Collection)
        * `name`: string
        * `sku`: string
        * `category`: string
        * `quantity`: number
        * `price`: number
        * `cost`: number
        * `description`: string
    * `/customers/{customerId}` - (Collection)
        * `name`: string
        * `email`: string
        * `phone`: string
        * `company`: string
        * `type`: string (`individual`, `corporate`, etc.)
    * `/invoices/{invoiceId}` - (Collection)
        * `customerId`: string
        * `customerName`: string
        * `date`: timestamp (ISO string)
        * `items`: array of objects (`{productId, name, quantity, price, total}`)
        * `subtotal`: number
        * `tax`: number
        * `total`: number
    * `/expenses/{expenseId}` - (Collection)
        * `category`: string
        * `amount`: number
        * `date`: string (`YYYY-MM-DD`)
        * `description`: string

## Local Development Setup
1.  **Clone the Repo:** `git clone https://github.com/your-username/bizsuite-pro.git`
2.  **Create a Firebase Project:** Go to the [Firebase Console](https://console.firebase.google.com/) and create a new project.
3.  **Register a Web App:** In your Firebase project, register a new web app and copy the `firebaseConfig` object.
4.  **Update `index.html`:** Paste your `firebaseConfig` into the `<script>` tag in `index.html`.
5.  **Enable Firebase Services:**
    * Enable **Email/Password** authentication.
    * Create a **Firestore Database** in Test Mode.
6.  **Run:** Open the `index.html` file in a browser. A local web server (like the VS Code Live Server extension) is recommended for the best experience.

## How to Contribute
We welcome contributions! Please follow this workflow:
1.  **Create an Issue:** Propose your change or report a bug by creating a new issue.
2.  **Fork the Repository:** Create your own copy of the project.
3.  **Create a Feature Branch:** `git checkout -b feature/YourAmazingFeature`
4.  **Commit Your Changes:** `git commit -m 'Add some YourAmazingFeature'`
5.  **Push to the Branch:** `git push origin feature/YourAmazingFeature`
6.  **Open a Pull Request:** Submit a pull request back to the main repository for review.