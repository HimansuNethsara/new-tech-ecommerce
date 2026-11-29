<h1 align="center">🛒 Trendy Tech E-Commerce</h1>

<p align="center">
  <img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP" />
  <img src="https://img.shields.io/badge/MySQL-00000F?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Bootstrap-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap" />
  <img src="https://img.shields.io/badge/PayHere-FF0000?style=for-the-badge" alt="PayHere" />
</p>

<p align="center">
  <strong>Trendy Tech</strong> is a full-stack PHP/MySQL e-commerce marketplace for technology products. It features robust buyer, seller, and administrator workflows, complete with real-time cart management, PayHere checkout, and dynamic sales analytics.
</p>

> *Note: This was one of my earlier full-stack projects, built to explore procedural PHP, complex relational database design, and payment gateway integration. It served as a strong foundation before moving to enterprise frameworks.*

---

## 📖 Overview

**Trendy Tech** is a server-rendered PHP monolith that serves as a complete marketplace for electronics. Unlike a basic storefront, it supports **multi-vendor functionality**, allowing users to register as sellers to list products and buyers to purchase them. 

The application relies heavily on AJAX-driven PHP endpoints to handle shopping cart updates, advanced product filtering, and seller inventory management without full page reloads. It integrates the PayHere JavaScript SDK for secure transactions and PHPMailer for email verification workflows.

## ✨ Key Features

### 🛍️ Buyer Experience
- **Advanced Search & Filtering:** Filter products by category, brand, model, color, condition, and price.
- **Smart Shopping:** Persistent cart, watchlist, and recently viewed item tracking.
- **Checkout & Invoicing:** Secure PayHere payment gateway integration with order history and invoice generation.

### 🏪 Seller Dashboard
- **Inventory Management:** Add, edit, activate/deactivate, and delete product listings.
- **Media Uploads:** Upload multiple images per product.
- **Order Tracking:** View personal product inventory and sales history.
- **Profile Management:** Update store details and postal addresses.

### ⚙️ Administrator Panel
- **Moderation:** Block/unblock user accounts and product listings.
- **Analytics:** Generate user and product reports, and view sales analytics with top-selling product charts (via Chart.js).
- **Secure Login:** Email + verification code based admin authentication.

## 🛠️ Technology Stack

| Category | Technologies |
| :--- | :--- |
| **Backend** | PHP (Procedural), MySQL/MariaDB (`mysqli`) |
| **Frontend** | HTML5, CSS3, JavaScript (jQuery 3.3), Chart.js |
| **UI Framework** | Bootstrap 5.1/5.3, Bootstrap Icons, Font Awesome |
| **Email** | PHPMailer (SMTP) |
| **Payments** | PayHere JavaScript SDK |

## 📸 System Showcase

| Storefront Home | Product Details |
| :---: | :---: |
| <img src="assets/home-page.png" alt="Home"> | <img src="assets/single-product-view-page.png" alt="Product"> |

| Shopping Cart | Admin Dashboard |
| :---: | :---: |
| <img src="assets/shopping-cart-page.png" alt="Cart"> | <img src="assets/admin-user-page.png" alt="Admin"> |

## 🗄️ Database Schema

The application uses a complex MySQL database (`final_p`) with over 20 interconnected tables. 

The schema is divided into four main domains:
1. **User Management:** `users`, `user_type`, `admin`, `users_has_address`
2. **Location:** `province`, `district`, `city`
3. **Product Catalog:** `product`, `category`, `brand`, `model`, `color`, `condition`, `product_img`
4. **E-Commerce Operations:** `cart`, `watchlist`, `recent`, `invoice`

**Entity-Relationship Diagram:**
<p align="center">
  <img src="assets/er-diagram.png" width="900" alt="ER Diagram">
</p>

## 🏗️ System Architecture

The system follows a **traditional server-rendered PHP monolith** with AJAX endpoints:

1. **Presentation Layer:** PHP files combine HTML/CSS and JavaScript. jQuery handles dynamic UI updates (like dropdown selections for brand/model).
2. **Process Endpoints:** Small PHP scripts (e.g., `payNowProcess.php`, cart update scripts) receive `$_POST` or `$_GET` requests.
3. **Data Access:** A centralized `Database` class (`Database::search()`, `Database::iud()`) executes raw SQL queries against MySQL.
4. **Integrations:** PayHere handles payment hashing and checkout, while PHPMailer manages verification and password reset emails.

## 🚀 Known Limitations & Future Enhancements

*(Note: This project follows early procedural PHP patterns. The following are identified for transition to enterprise production).*
- [ ] **Security:** Move hardcoded credentials (Database, SMTP, PayHere Secrets) to a `.env` file.
- [ ] **Security:** Implement `password_hash()` and `password_verify()` instead of storing plaintext passwords.
- [ ] **Security:** Replace string-concatenated SQL with PDO Prepared Statements to prevent SQL injection.
- [ ] **Security:** Replace plaintext "remember-me" cookies with signed, expiring session tokens.
- [ ] **Architecture:** Implement CSRF tokens and centralized authorization middleware.
- [ ] **Features:** Complete the server-side invoice generation (currently a static mockup).
- [ ] **Testing:** Add PHPUnit for backend logic and Playwright/Cypress for checkout flows.

## 👨‍💻 Author

**Himansu Nethsara Ranasinghe**
- 🎓 BSc (Hons) Software Engineering Undergraduate (JIAT / BCU)
- 🔗 [LinkedIn](https://www.linkedin.com/in/himansu-nethsara/)
- 🐙 [GitHub](https://github.com/HimansuNethsara)