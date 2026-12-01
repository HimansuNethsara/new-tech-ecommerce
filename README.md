<h1 align="center">🛒 Trendy Tech E-Commerce</h1>

<p align="center">
  <img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP" />
  <img src="https://img.shields.io/badge/MySQL-00000F?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Bootstrap_5-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap 5" />
  <img src="https://img.shields.io/badge/PayHere-FF0000?style=for-the-badge" alt="PayHere" />
</p>

<p align="center">
  <strong>Trendy Tech</strong> is a full-stack PHP/MySQL e-commerce marketplace for technology products. It features buyer, seller, and administrator workflows, complete with real-time cart management, PayHere checkout initialization, and dynamic sales analytics.
</p>

> *Note: This was one of my earlier full-stack projects, built to explore procedural PHP, complex relational database design, and payment gateway integration. It served as a strong foundation before moving to enterprise frameworks.*

---

## 📖 Overview

**Trendy Tech** is a server-rendered PHP monolith that serves as a complete marketplace for electronics. Unlike a basic storefront, it supports **multi-vendor functionality**, allowing users to register as sellers to list products and buyers to purchase them. 

The application relies heavily on AJAX-driven PHP endpoints to handle shopping cart updates, advanced product filtering, and seller inventory management without full page reloads. It integrates the PayHere JavaScript SDK for payment checkout initialization, with server-side payment hash generation.

## ✨ Key Features

### 🛍️ Buyer Experience
- **Advanced Search & Filtering:** Filter products by category, brand, model, color, condition, and price.
- **Smart Shopping:** Persistent cart, watchlist, and recently viewed item tracking.
- **Checkout & Order Management:** Secure checkout initialization via PayHere. *(Note: While order history is managed, server-side dynamic invoice generation is currently a static mockup).*

### 🏪 Seller Dashboard
- **Inventory Management:** Add, edit, activate/deactivate, and delete product listings.
- **Media Uploads:** Upload multiple images per product.
- **Order Tracking:** View personal product inventory and sales history.
- **Profile Management:** Update store details and postal addresses.

### ⚙️ Administrator Panel
- **Moderation:** Block/unblock user accounts and product listings.
- **Analytics:** Generate user and product reports, and view sales analytics with top-selling product charts (rendered dynamically via Chart.js).
- **Secure Login:** Email + verification code based admin authentication.

## 🛠️ Technology Stack

| Category | Technologies |
| :--- | :--- |
| **Backend** | PHP (Procedural), MySQL/MariaDB (`mysqli`) |
| **Frontend** | HTML5, CSS3, JavaScript (jQuery 3.3), Chart.js |
| **UI Framework** | Bootstrap 5 (CSS & JS) |
| **Email** | PHPMailer (SMTP) |
| **Payments** | PayHere JavaScript SDK (Server-side Hash Generation) |

## 📸 System Showcase

| Storefront Home | Product Details |
| :---: | :---: |
| <img src="assets/home-page.png" alt="Home"> | <img src="assets/single-product-view-page.png" alt="Product"> |

| Shopping Cart | Admin Dashboard |
| :---: | :---: |
| <img src="assets/shopping-cart-page.png" alt="Cart"> | <img src="assets/admin-user-page.png" alt="Admin"> |

## 🗄️ Database Schema

The application uses a MySQL database (`final_p`) with a complex schema. The core domains are outlined below (see the ER diagram for full relationships):

1. **User Management:** `users`, `user_type`, `admin`, `users_has_address`
2. **Location:** `province`, `district`, `city`
3. **Product Catalog:** `product`, `product_img`, `category`, `brand`, `model`, `color`, `condition`
4. **Operations:** `cart`, `watchlist`, `recent`, `invoice`

*(Note: The SQL schema and ER diagram source files are located in the `/database` folder as `trendy_tech.sql` and `Final_p.mwb`).*

**Entity-Relationship Diagram:**
<p align="center">
  <img src="assets/er-diagram.png" width="900" alt="ER Diagram">
</p>

## 🏗️ System Architecture

The system follows a **traditional server-rendered PHP monolith** with AJAX endpoints:

1. **Presentation Layer:** PHP files combine HTML/CSS and JavaScript. jQuery handles dynamic UI updates (like dropdown selections for brand/model).
2. **Process Endpoints:** Small PHP scripts (e.g., `payNowProcess.php`, cart update scripts) receive `$_POST` or `$_GET` requests.
3. **Data Access:** A centralized database helper class (`Database::search()`, `Database::iud()`) executes raw SQL queries against MySQL. 
4. **Payment Integration:** The browser initializes the PayHere JS SDK, while a server-side PHP script (`payNowProcess.php`) generates the secure payment hash using the merchant secret. 

---

> ⚠️ **Security Notice:** This project is an educational application and is **not production-ready**. It contains known security limitations documented below. Do not commit real database, SMTP, or PayHere credentials to this repository. Use test credentials and sandbox payment configurations when running it locally.

---

## ⚙️ Local Setup

### 1. Prerequisites
- PHP 8.0 (tested environment).
- MySQL 5.7+ or MariaDB.
- A local web server environment like XAMPP, WAMP, or MAMP.

### 2. Database Setup
1. Open your database manager (e.g., phpMyAdmin).
2. Create a new database named `final_p`.
3. Import the SQL file located at `/database/trendy_tech.sql` into the new database.

### 3. Configuration
1. Open the project folder in your code editor.
2. **Database:** Update credentials in `final_project/connection.php`.
3. **Email:** Update SMTP (Gmail) credentials directly inside the mailer process files (e.g., `adminVerificationProcess.php`, `forgotPasswordProcess.php`).
4. **Payments:** Update PayHere merchant ID and secret in `final_project/payNowProcess.php`. Note that the current code uses placeholder merchant credentials and does not yet implement server-side payment notification verification.

### 4. Running the Project
1. Move the project folder to your local server's web root (e.g., `htdocs` for XAMPP).
2. Start Apache and MySQL from your control panel.
3. Open your browser and navigate to `http://localhost/your-folder-name`.

## 🚀 Known Limitations & Future Improvements

*(Note: As an early procedural PHP project, the following improvements are identified for transition to enterprise production).*
- [ ] **Security:** Move hardcoded credentials (Database, SMTP, PayHere Secrets) to a `.env` file.
- [ ] **Security:** Implement `password_hash()` and `password_verify()` instead of storing plaintext passwords.
- [ ] **Security:** Replace string-concatenated SQL with PDO Prepared Statements to prevent SQL injection.
- [ ] **Security:** Replace plaintext "remember-me" cookies with signed, expiring session tokens.
- [ ] **Security:** Strengthen the admin email verification flow so that the verification code is explicitly tied to the specific admin email session (currently only checks the code globally).
- [ ] **Architecture:** Implement CSRF tokens and centralized authorization middleware.
- [ ] **Features:** Complete the server-side invoice generation (currently a static mockup).
- [ ] **Features:** Implement robust server-side verification of the PayHere payment notification to confirm successful transactions.
- [ ] **Testing:** Add PHPUnit for backend logic and Playwright/Cypress for checkout flows.

## 👨‍💻 Author

**Himansu Nethsara Ranasinghe**
- 🎓 BSc (Hons) Software Engineering Undergraduate (JIAT / BCU)
- 🔗 [LinkedIn](https://www.linkedin.com/in/himansu-nethsara/)
- 🐙 [GitHub](https://github.com/HimansuNethsara)