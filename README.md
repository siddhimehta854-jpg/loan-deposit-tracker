🏦 BankSphere Portal – Loan & Deposit Tracker

A responsive, single-page banking dashboard that gives bank staff one consolidated view of loan applications and deposit products. Built with vanilla HTML, CSS and JavaScript – no frameworks, no backend.

⚠️ Demo project: All data is dummy data. No real customer information is used or stored.

�

Dashboard Screenshot

🔗 Live Demo

View Live Demo

🎯 Problem Statement

Loan and deposit records are often scattered across spreadsheets, which makes it hard to see what is pending, approved or matured. This project turns that data into a clear, searchable, status-driven dashboard.

✨ Features

Dashboard

• Loan summary cards: total, under review, approved, rejected
• Status-distribution bar chart
• Deposit summary: total count, total value, active and matured
• Five most recent loan applications

Loan Tracking

• Application reference, applicant, date, product and documentation notes
• Products: Home, Personal, Vehicle, Education, Business and Gold Loan
• Statuses: Under Review, Approved, Rejected, Additional Information

Deposit Tracking

• Fixed, Recurring, Savings and Tax-Saving deposits
• Opening date, amount, optional maturity date
• Statuses: Active, Matured

Core Functionality

• Full CRUD – add, edit and delete records via a modal form
• Search & filter – live text search plus status filter
• CSV export – Excel-compatible download of current records
• Persistence – data saved in the browser with localStorage
• Indian formatting – ₹ currency and en-IN dates
• Toast notifications and empty-state messages

Validation & Security

• Required-field checks
• Duplicate reference detection
• Maturity date cannot be before opening date
• Approved amount is set to ₹0 unless the loan is Approved
• Delete confirmation prompt
• HTML-escaped output to prevent XSS

🛠️ Tech Stack

Layer	Technology
Structure	HTML5
Styling	CSS3 (responsive layout)
Logic	JavaScript (ES6+)
Storage	Web Storage API (localStorage)

📁 Project Structure

loan-deposit-tracker/
├── index.html    # Page structure and layout
├── style.css     # Styling and responsive design
├── script.js     # App logic, CRUD, validation, export
└── README.md

🚀 Getting Started

1. Clone the repository
git clone https://github.com/siddhimehta854-jpg/loan-deposit-tracker.git
2. Open the folder
cd loan-deposit-tracker
3. Open index.html in any modern browser. No installation needed.

🧠 What I Learned

• Structuring a multi-view app with plain JavaScript
• Implementing CRUD with browser storage
• Writing business-rule validation for financial data
• Preventing XSS through output escaping
• Designing a clear, status-driven dashboard UI

🔮 Future Improvements

• Backend and database integration
• Role-based login (customer, employee, manager)
• Charts library for richer analytics
• Pagination and date-range filters
• Automated tests

👩‍💻 Author

Siddhi Mehta
Third-year B.Tech student | Frontend Developer (React, JavaScript, TypeScript)

GitHub · LinkedIn

📄 License

This project is for educational purposes.
