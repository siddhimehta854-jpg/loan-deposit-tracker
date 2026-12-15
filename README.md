BankSphere Portal: Loan & Deposit Tracker

A responsive, single-page banking dashboard that gives staff one consolidated view of loan applications and deposit products. It is built with vanilla HTML, CSS, and JavaScript, with no frameworks or backend.

Features

• Overview dashboard: loan counts (total, under review, approved, rejected), a status-distribution bar chart, deposit totals (count, total value, active, matured), and the five most recent applications
• Loan tracking: application reference, applicant, date, product (Home, Personal, Vehicle, Education, Business, Gold), approved amount, status, and documentation notes
• Deposit tracking: Fixed, Recurring, Savings, and Tax-Saving deposits with opening date, amount, maturity date, and Active/Matured status
• Full CRUD: add, edit, and delete records through a modal form, with a confirmation prompt before deleting
• Search and filter: live text search plus a status filter
• Validation:
  ◦ required fields
  ◦ duplicate-reference detection
  ◦ maturity date cannot be before opening date
  ◦ approved amount is set to ₹0 unless the loan is Approved
• CSV export of the current records, with Excel-compatible encoding
• Data persistence in the browser via localStorage
• Indian formatting for currency (₹) and dates
• Security: user input is HTML-escaped to prevent XSS
• UX: toast notifications and empty-state messages
