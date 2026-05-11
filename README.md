# QA-odoo-testing-project

Odoo ERP - Functional Testing Portfolio
Project Overview
Repository ini berisi dokumentasi pengetesan fungsional (manual testing) pada sistem Odoo ERP (Demo Environment). Proyek ini bertujuan untuk memvalidasi alur kerja bisnis inti (Sales, Inventory, & Purchase) serta memastikan integritas data dan keamanan akses pengguna.

Scope of Testing
Modules Tested: Sales, Inventory (Gudang), Purchase, dan Accounting.

Testing Types: End-to-End (E2E) Testing, Positive & Negative Testing, User Access Validation, dan Database Integrity Check.

Tools Used: Odoo Demo, Google Sheets/Microsoft Excel (Test Case Management), dan SQL (Data Validation).

Repository Contents
Odoo_QA_Test_Cases.xlsx: File utama yang berisi 10+ skenario pengujian lengkap dengan Steps to Reproduce, Expected Result, Actual Result, dan status (Pass/Fail).

Bug_Reports/: Folder berisi tangkapan layar (evidence) dari temuan anomali atau error selama proses pengetesan.

Key Highlights
Critical Thinking: Melakukan pengujian skenario negatif (seperti input kuantitas negatif dan stok kosong) untuk memastikan ketahanan sistem.

Data Accuracy: Memanfaatkan kemampuan SQL untuk memverifikasi bahwa perubahan pada antarmuka pengguna (UI) tersimpan dengan benar di basis data.

Business Logic: Memvalidasi alur dokumen otomatis, seperti perubahan Quotation menjadi Sales Order hingga terbentuknya Invoice.
